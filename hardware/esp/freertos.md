---
aliases:
- FreeRTOS on ESP
- ESP32 FreeRTOS guide
tags:
  - espressif
  - esp32
  - esp8266
  - freertos
  - rtos
  - embedded
  - tasks
  - cheatsheet
---

# FreeRTOS on ESP: tasks, queues, event loops
> the concurrency model every ESP application is built on

## 1. The model

ESP-IDF is FreeRTOS all the way down: the WiFi driver, the TCP/IP stack and your code are all tasks on a preemptive priority scheduler. The tick rate defaults to 100 Hz (`CONFIG_FREERTOS_HZ`), so one tick is 10 ms — always convert with `pdMS_TO_TICKS()`, never assume.

- ESP8266: one core, one task runs at a time.
- ESP32: two cores, two tasks truly in parallel; the scheduler balances tasks across cores unless you pin them.

Your `app_main()` is itself a task. Everything below runs "next to" the system tasks, not instead of them.

## 2. Tasks

```c
static void worker_task (void *arg)
{
	while ( 1 ) {
		/* work */
		vTaskDelay ( pdMS_TO_TICKS ( 1000 ) );   /* mandatory: give up the CPU */
	}
}

xTaskCreate ( worker_task, "worker", 4096, NULL, 5, NULL );
```

- **Stack size is in bytes on ESP-IDF** — vanilla FreeRTOS uses words. `4096` here is 4 KB. printf-family and JSON parsing want 3–4 KB minimum; a stack overflow shows up as a corrupted-state crash, not a clean error. Check headroom with `uxTaskGetStackHighWaterMark(NULL)`.
- **Priority**: 0 is the idle task's level — a busy task at priority 0 starves idle and trips the watchdog. Real work: 4–10. Above ~20 you start preempting system tasks.
- ESP32 only: `xTaskCreatePinnedToCore(&fn, "name", stack, arg, prio, &handle, 1)` pins a task to a core — useful to keep a latency-sensitive loop off the core that runs WiFi.
- A task ends with `vTaskDelete(NULL)` on itself; whoever created it can `vTaskDelete(handle)`.

## 3. Time

```c
vTaskDelay ( pdMS_TO_TICKS ( 500 ) );            /* sleep at least 500 ms */

/* exact-period loop: schedule against the previous wake time, drift-free */
TickType_t last = xTaskGetTickCount ();
for ( ;; ) {
	vTaskDelayUntil ( &last, pdMS_TO_TICKS ( 10 ) );
	do_periodic_work ();
}
```

`vTaskDelay` sleeps *at least* N ticks from now; `vTaskDelayUntil` keeps a fixed cadence — use it for sensor polling and periodic transmits. A loop with no delay at all is a bug, not an optimization (see watchdog, section 9).

## 4. Queues

Queues are the way to move data between tasks, and between ISRs/callbacks and tasks. Items are copied in:

```c
QueueHandle_t q = xQueueCreate ( 8, sizeof ( my_event_t ) );

my_event_t evt = { .id = 42, .len = n };
xQueueSend ( q, &evt, portMAX_DELAY );           /* blocks when full */

my_event_t got;
if ( xQueueReceive ( q, &got, portMAX_DELAY ) == pdTRUE )
	/* handle got */
```

From interrupt/callback context use the `FromISR` variants (`xQueueSendFromISR(q, &evt, &hp_woken)`) — the plain ones may block, and blocking in an ISR crashes.

**Ownership pattern for variable-size payloads:** the producer heap-allocates the payload, the queue carries a pointer, the consumer frees it. One rule, no shared buffers:

```c
/* producer: copy the data, queue the pointer */
evt.data = malloc ( len );
memcpy ( evt.data, src, len );
xQueueSend ( q, &evt, portMAX_DELAY );

/* consumer: after handling */
free ( evt.data );
```

Driver queues follow the same shape — `uart_driver_install(..., &uart_queue, ...)` hands you a `QueueHandle_t` that delivers `uart_event_t` records (`UART_DATA`, `UART_FIFO_OVF`, ...) to a task you write; you never poll the UART.

## 5. The event-loop pattern

Several producers (WiFi events, ESP-NOW receive callbacks, UART, timers) and one place that decides what to do. The pattern that scales: **one queue, one dispatcher task, typed events**:

```c
typedef struct {
	int    id;        /* APP_WIFI_..., APP_ESPNOW_..., app-specific */
	void  *data;      /* heap copy, owned by the consumer */
	size_t len;
} app_event_t;

static QueueHandle_t event_q;

bool raise_event ( int id, const void *data, size_t len )
{
	app_event_t evt = { .id = id, .len = len, .data = NULL };
	if ( len ) {
		evt.data = malloc ( len );
		memcpy ( evt.data, data, len );
	}
	return xQueueSend ( event_q, &evt, portMAX_DELAY ) == pdTRUE;
}

static void event_loop_task (void *arg)
{
	app_event_t evt;
	while ( xQueueReceive ( event_q, &evt, portMAX_DELAY ) == pdTRUE ) {
		switch ( evt.id ) {
		case APP_EVENT_ESPNOW_RX:  handle_command ( evt.data, evt.len ); break;
		case WIFI_EVENT_STA_DISCONNECTED: esp_wifi_connect ();           break;
		default: break;
		}
		free ( evt.data );
	}
}

/* init: */  event_q = xQueueCreate ( 8, sizeof ( app_event_t ) );
             xTaskCreate ( event_loop_task, "events", 8192, NULL, 5, NULL );
```

Why this shape: callbacks from protocol stacks ([[wifi|WiFi]], [[espnow|ESP-NOW]], [[bluetooth|BLE]]) run in *system task context* — heavy work or blocking there breaks the stack that called you. The callback copies and queues; your task does the work at your pace, with your stack. ESP-IDF's own `esp_event_loop_create_default()` is this same pattern as a library — use it for system events, and a private queue like the above for application events.

## 6. Synchronization

- **Mutex** (`xSemaphoreCreateMutex` / `xSemaphoreTake` / `xSemaphoreGive`): protects shared state; has priority inheritance, so a low-priority holder can't starve a high-priority waiter forever. Never take a mutex from an ISR.
- **Binary semaphore**: one-shot signal from ISR/callback to task (`xSemaphoreGiveFromISR`).
- **Counting semaphore / queue**: N resources or N pending items.
- Keep critical sections short; never hold a lock across a blocking call or a send that can block.

## 7. Timers

- FreeRTOS software timers (`xTimerCreate`, callback fires in the timer service task) — fine for coarse periodic logic; keep callbacks short, they share one service task.
- `esp_timer` (`esp_timer_create`, `esp_timer_start_periodic`) — ESP-IDF's microsecond-resolution timer, the better default on ESP; callbacks run in a dedicated high-priority task.

## 8. Memory

There is no MMU: `malloc` failure and heap corruption are the everyday failures.

- Free heap: `esp_get_free_heap_size()`; by capability: `heap_caps_get_free_size(MALLOC_CAP_8BIT)` (regular RAM) vs `MALLOC_CAP_DMA` (DMA-capable).
- **Leak-delta logging**: a debug macro that prints free heap and the delta since the previous call on every instrumented line turns "somewhere it leaks" into "this handler leaks N bytes per call" — cheap and brutally effective.
- Pairs to audit: every `malloc` in a callback path needs a visible `free` on every exit path (including error paths and "ignore this packet" branches).

## 9. ESP specifics

- **Watchdog**: the task watchdog expects the idle task to run. A `while(1)` without `vTaskDelay` on priority ≥ 0 eventually prints `E (xxx) task_wdt: Task watchdog got triggered` and reboots. Every loop yields.
- **ISR rules**: short, no blocking, no `printf`, only `...FromISR` FreeRTOS calls, and `portYIELD_FROM_ISR(hp_woken)` when you woke a higher-priority task.
- **Core affinity**: on ESP32 the default event loop and WiFi run on core 0; heavy DSP/encoding work is often pinned to core 1.
- Tick granularity is 10 ms by default — `vTaskDelay(pdMS_TO_TICKS(1))` may sleep up to 10 ms. For sub-tick timing use `esp_timer`/`ets_delay_us`, not task delays.

## Common pitfalls

- **Treating stack size as words** — `xTaskCreate(..., 2048, ...)` is 2 KB on ESP, not 8 KB; JSON + printf + TLS will overflow it.
- **Priority 0 tasks** — same level as idle; the task watchdog fires. Start at 4–5.
- **Blocking call inside a WiFi/ESP-NOW/BLE callback** — you are inside a system task; queue the work (section 5) instead. Symptom: the whole radio stalls, then resets.
- **`xQueueSend` from an ISR** — use `xQueueSendFromISR`; the plain call can assert or corrupt the scheduler state.
- **Payload pointer queued, buffer reused by the producer** — the consumer reads garbage when the queue backs up. Copy into a heap block per event (ownership pattern, section 4).
- **`vTaskDelayUntil` with a recomputed `xTaskGetTickCount()` inside the loop** — destroys the drift-free property; capture `last` once.
- **Assuming 1 tick = 1 ms** — it's 10 ms at the default 100 Hz. `pdMS_TO_TICKS` everywhere, including `vTaskDelayUntil`.
- **Freeing in the producer after queueing a pointer** — use-after-free on the consumer side; ownership moved with the queue send.

## Related

- [[esp_idf_project]] — project layout and the `app_main` entry point
- [[wifi]] — event handlers built on this model
- [[espnow]] — receive callbacks and the queue pattern
- [[bluetooth]] — GATT and advertising callbacks in the host task
- [[rtos_tasks]] — TCBs, task states and the context switch behind `xTaskCreate`
- [[rtos_scheduling]] — preemptive priority scheduling and the tick in theory
- [[rtos_synchronization]] — semaphores, mutexes and priority inheritance
- [[rtos_ipc]] — bounded queues, ISR-safe put and event-loop patterns
