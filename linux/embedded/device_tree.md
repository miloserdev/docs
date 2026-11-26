---
aliases:
- device tree
- devicetree
- DTS
- DTB
- flattened device tree
- device tree overlay
tags:
  - linux
  - embedded
  - device-tree
  - dts
  - dtb
  - overlay
---

# Device tree basics
> how a board description gets from DTS source into the live tree that a driver walks at probe time

## 1. Three forms of the same tree

| Form | What it is | Who consumes it |
| --- | --- | --- |
| DTS / DTSI | text source, run through the C preprocessor | developers, `dtc` |
| DTB (FDT) | flattened binary blob | bootloader, kernel early boot |
| live tree | `struct device_node` and `struct property` | drivers, the `of_*()` API |

On an ARM board the handoff looks like this:

1. U-Boot loads the kernel image and the board DTB into RAM and passes the DTB address to the kernel (arm64: in `x0`, with a magic number in `x1`).
2. Early boot scans the **flattened** tree before paging is up: `/chosen` gives `bootargs` and `stdout-path`, `/memory` gives the RAM size, `/aliases` names the consoles.
3. Once memory management is available, the kernel unflattens the blob into `struct device_node` objects (`unflatten_device_tree()`); from here on the tree is the live one.
4. `of_platform_default_populate()`, registered as `arch_initcall_sync`, walks the live tree: every available node with a `compatible` property at the root becomes a `platform_device`; children of nodes matching `simple-bus`, `simple-mfd` or `isa` are populated recursively.
5. Bus drivers create their own children at probe time: an I2C controller registers an `i2c_client` for each child node, an SPI controller an `spi_device`, and so on.

The tools are the same everywhere:

```bash
# compile: DTS -> DTB
dtc -I dts -O dtb -o ax1-evb.dtb ax1-evb.dts

# compile and keep the labels, required if overlays will target them
dtc -@ -I dts -O dtb -o ax1-evb.dtb ax1-evb.dts

# decompile anything, including a DTB extracted from a running board
dtc -I dtb -O dts -o ax1-evb.dts ax1-evb.dtb
```

In a kernel tree you rarely call `dtc` by hand: `make dtbs` preprocesses the DTS with the C preprocessor and compiles it, and the result lands in `arch/arm64/boot/dts/<vendor>/`. The preprocessor is why `#include` and `#define` work in DTS even though DTS is not C.

## 2. A board, SoC and all

A board description is split in two files. The SoC file describes every controller the chip has, with the ones the board may not use disabled:

```dts
// ax1.dtsi - the SoC
/ {
	#address-cells = <1>;
	#size-cells = <1>;

	cpus {
		#address-cells = <1>;
		#size-cells = <0>;

		cpu@0 {
			device_type = "cpu";
			compatible = "arm,cortex-a53";
			reg = <0>;
		};
	};

	soc {
		compatible = "simple-bus";
		#address-cells = <1>;
		#size-cells = <1>;
		ranges;

		intc: interrupt-controller@10000000 {
			compatible = "acme,ax1-intc";
			reg = <0x10000000 0x1000>;
			interrupt-controller;
			#interrupt-cells = <1>;
		};

		uart0: serial@10010000 {
			compatible = "acme,ax1-uart", "ns16550a";
			reg = <0x10010000 0x1000>;
			interrupt-parent = <&intc>;
			interrupts = <5>;
			status = "disabled";
		};

		i2c1: i2c@10020000 {
			compatible = "acme,ax1-i2c";
			reg = <0x10020000 0x1000>;
			#address-cells = <1>;
			#size-cells = <0>;
			status = "disabled";
		};
	};
};
```

The board file includes it, fills in what the board actually has, and enables the used controllers:

```dts
// ax1-evb.dts - the board
/dts-v1/;

#include "ax1.dtsi"

/ {
	compatible = "acme,ax1-evb", "acme,ax1";
	model = "Acme AX1 evaluation board";

	aliases {
		serial0 = &uart0;
	};

	chosen {
		bootargs = "console=ttyS0,115200";
		stdout-path = "serial0:115200n8";
	};

	memory@80000000 {
		device_type = "memory";
		reg = <0x80000000 0x20000000>;
	};
};

&uart0 {
	status = "okay";
};

&i2c1 {
	status = "okay";
	clock-frequency = <400000>;

	sensor@48 {
		compatible = "acme,tmp48";
		reg = <0x48>;
		interrupt-parent = <&intc>;
		interrupts = <9>;
	};
};
```

What each part is for:

- **root `compatible`** — the board identity, most specific first: `"acme,ax1-evb"` then the SoC it is built around. On ARM it selects the `machine_desc` during early boot; every string used here must be documented in a binding.
- **`/chosen`** — firmware-to-kernel data that is not a device: kernel command line, console, initrd addresses. `stdout-path` is a string, usually an alias plus options, not a phandle.
- **`/aliases`** — stable short names. `serial0 = &uart0;` is an alias property, and dtc turns the label reference into the node's full path string.
- **`/memory`** — the RAM the kernel may use. `device_type = "memory"` plus `reg` (base, size).
- **`soc` + `simple-bus`** — a memory-mapped bus: child `reg` addresses are relative to the bus, and an **empty `ranges`** means the child address space is identical to the parent's (no translation).
- **`status`** — absent or `"okay"`/`"ok"` means available; `"disabled"` keeps the node in the tree but `of_device_is_available()` returns false, so no platform device is created for it. The SoC DTSI disables what a board may not wire up; the board turns it on.

## 3. Addressing rules

Three properties decide how every `reg` and `ranges` value in a subtree is parsed:

- **`#address-cells`** — how many 32-bit cells encode an address in a child's `reg`.
- **`#size-cells`** — how many cells encode the length.
- They belong to the **parent** of the node being described and apply only to its direct children. The spec requires them on every node that has children; Linux falls back to walking up the parent chain and finally to 2 address cells and 1 size cell.

Consequences:

- A node with `reg` gets a unit address, and it **must match the first address** in `reg`: `serial@10010000` with `reg = <0x10010000 0x1000>`. dtc warns when they disagree, and overlays targeting the wrong path silently fail.
- A node without `reg` must not have `@...` in its name (`chosen`, `sound`, `backlight`).
- On I2C and SPI the bus address is not memory-mapped, so those nodes set `#size-cells = <0>` and a child has a single-cell `reg`: `sensor@48 { reg = <0x48>; };`.
- 64-bit addressing uses two cells per field; the kernel coding style example is:

```dts
gpi_dma2: dma-controller@a00000 {
	compatible = "qcom,sm8550-gpi-dma", "qcom,sm6350-gpi-dma";
	reg = <0x0 0x00a00000 0x0 0x60000>;
};
```

- `ranges` translates child addresses to parent addresses as `(child address, parent address, length)` triplets, each field sized by the `#address-cells`/`#size-cells` of the node that holds `ranges` and of its parent. Empty `ranges` means 1:1; no `ranges` at all means the children are not mappable from the parent.

Kernel coding style tightens the spec: node and property names you invent use only lowercase letters, digits and dashes; labels use lowercase, digits and underscores; unit addresses use lowercase hex without leading zeros; hex values in properties are lowercase (the address part may be zero-padded).

## 4. Links: labels, phandles and `#*-cells`

A **label** (`uart0:`) exists only in the source. dtc turns every reference to it into a **phandle**, a unique 32-bit number stored in a `phandle` property on the target node; the reference itself becomes a cell containing that number.

A provider advertises how many argument cells follow its phandle:

```dts
pwm0: pwm@10030000 {
	compatible = "acme,ax1-pwm";
	reg = <0x10030000 0x1000>;
	#pwm-cells = <3>;
};

backlight: backlight {
	compatible = "pwm-backlight";
	pwms = <&pwm0 0 1000000 0>;	/* phandle + 3 cells */
};

panel {
	compatible = "acme,ax1-panel";
	backlight = <&backlight>;	/* phandle only */
};
```

- `#pwm-cells`, `#clock-cells`, `#gpio-cells`, `#interrupt-cells`, `#dma-cells` are the provider's contract; the consumer's property packs one phandle plus that many cells per entry.
- `interrupt-parent` is inherited down the tree; a node that needs a different controller sets its own. `interrupts` cells are decoded according to the parent's `#interrupt-cells`.
- `interrupt-controller` (empty property) marks the provider.
- `/aliases` and `stdout-path` are the string-based exception: they name a node by alias or path, not by phandle.

At runtime, `of_parse_phandle()` returns the target node (refcounted); `of_parse_phandle_with_args()` additionally decodes the argument cells using the provider's `#*-cells` property. Subsystem APIs (`pwm_get()`, `clk_get()`, `gpiod_get()`) do this for you; parse phandles by hand only for a binding you own.

## 5. DTSI, board DTS and overlays

DTS files are merged by path and by label:

- `&uart0 { ... };` in the board file augments the node labelled `uart0` — properties are added or replaced, child nodes are merged by name.
- A later assignment to the same property wins; that is how the board replaces `status = "disabled"` with `"okay"`.
- `/delete-node/ &label;` and `/delete-property/ name;` remove things inherited from the DTSI.
- Include order matters: `#include "ax1.dtsi"` before the board overrides.

An **overlay** is a separate DTB compiled with `/plugin/` that is applied to a base tree at boot or at runtime:

```dts
/dts-v1/;
/plugin/;

&i2c1 {
	eeprom@50 {
		compatible = "atmel,24c02";
		reg = <0x50>;
	};
};
```

How it is glued together:

- A reference to `&i2c1` in an overlay becomes an entry in `__fixups__`; the base tree must contain `__symbols__`, which dtc emits when the base is compiled with `-@`. Without `-@` the label is unknown at apply time, and the overlay must target the path instead: `&{/soc/i2c@10020000} { ... };`.
- Local references inside the overlay are resolved at compile time through `__local_fixups__`.

Applying it in U-Boot, before `bootm`:

```text
=> fdt addr $fdt_addr
=> fdt resize 8192
=> fatload mmc 0:1 $loadaddr eeprom.dtbo
=> fdt apply $loadaddr
```

`fdt resize` makes room in the blob; an overlay that does not fit fails to apply. `fdt print` and `fdt get value` inspect the result before boot.

Applying it from kernel code (`CONFIG_OF_OVERLAY`):

```c
int ovcs_id;
int ret;

ret = of_overlay_fdt_apply ( dtbo, dtbo_size, &ovcs_id, NULL );
if (ret)
	return ret;

/* later, if the hardware goes away */
of_overlay_remove ( &ovcs_id );
```

The last argument is the base node; `NULL` applies against the live tree root. On a partial failure the changeset may already exist, and the caller is expected to call `of_overlay_remove()` with the returned id. Overlay notifiers (`OF_OVERLAY_PRE_APPLY`, `OF_OVERLAY_POST_APPLY`, `OF_OVERLAY_PRE_REMOVE`, `OF_OVERLAY_POST_REMOVE`) let drivers prepare and clean up.

Two warnings that are easy to learn the hard way:

- **Removing an overlay frees its nodes.** Any pointer to an overlay node or property kept after `OF_OVERLAY_POST_REMOVE` is a use-after-free, and the overlay code does not protect against it. Only the notifier callbacks may look at overlay nodes, and not past the callback.
- **The configfs overlay interface is not in mainline.** The `.../device-tree/overlays/` directory some vendors ship comes from out-of-tree patches (dtbocfg). Do not design a product around it without checking the kernel you actually ship.

## 6. Bindings are the contract

A binding is the documented meaning of a node: which `compatible` strings exist, which properties are required, what each cell means. It is an **ABI between firmware and the OS** (and between the OS and other OSes), not an internal kernel detail:

- `compatible = "vendor,device"` — lowercase letters, digits and dashes, starting with a letter, one comma after the vendor prefix. List the exact device first, then fallbacks it is truly compatible with: `"acme,ax1-uart", "ns16550a"`.
- Do not use wildcards or family names; document every string in `Documentation/devicetree/bindings/`.
- New properties use a vendor prefix unless they are common; do not redefine common properties.
- Node names are **not** ABI: find a device by `compatible` or by a phandle, not by path. Bindings file names follow the compatible: `vendor,device.yaml`.
- A change that breaks an old DTB is an ABI break, even if no in-tree board uses the old form.

The kernel checks both sides:

```bash
make dt_binding_check                              # validate the YAML bindings
make dtbs_check                                    # validate DTS against bindings
make dt_binding_check DT_SCHEMA_FILES=trivial-devices.yaml  # iterate faster
make W=1 dtbs                                      # stricter dtc warnings
make W=2 dtbs                                      # even stricter name checks
```

`dtbs_check` skips schemas that failed to build, so run `dt_binding_check` when a binding check looks suspiciously quiet.

## 7. Reading the tree from a driver

A platform driver matches on the compatible string and gets its private data from the match entry:

```c
static const struct of_device_id ax1_panel_of_match[] = {
	{ .compatible = "acme,ax1-panel" },
	{ }
};
MODULE_DEVICE_TABLE ( of, ax1_panel_of_match );

static struct platform_driver ax1_panel_driver = {
	.probe = ax1_panel_probe,
	.driver = {
		.name = "ax1-panel",
		.of_match_table = ax1_panel_of_match,
	},
};
```

Inside `probe`, `dev->of_node` is the node; `device_get_match_data ( dev )` returns the `.data` of the matched entry:

```c
static int ax1_panel_probe ( struct platform_device *pdev )
{
	struct device *dev = &pdev->dev;
	struct device_node *np = dev->of_node;
	struct device_node *child, *backlight;
	u32 width, height;
	int ret;

	ret = of_property_read_u32 ( np, "width-mm", &width );
	if (ret)
		return dev_err_probe ( dev, ret, "width-mm is required\n" );

	ret = of_property_read_u32 ( np, "height-mm", &height );
	if (ret)
		return dev_err_probe ( dev, ret, "height-mm is required\n" );

	backlight = of_parse_phandle ( np, "backlight", 0 );
	if (!backlight)
		return -EPROBE_DEFER;

	for_each_available_child_of_node ( np, child )
		if (of_device_is_compatible ( child, "acme,panel-port" ))
			break;
	/* breaking out leaves the reference on the matched child */
	of_node_put ( child );
	of_node_put ( backlight );

	return 0;
}
```

The API surface worth knowing:

| Call | Returns | Notes |
| --- | --- | --- |
| `of_property_read_u32 ( np, name, &v )` | 0, `-EINVAL`, `-ENODATA`, `-EOVERFLOW` | missing, valueless, or too short |
| `of_property_read_u32_array ( np, name, v, n )` | same | reads exactly `n` cells |
| `of_property_count_u32_elems ( np, name )` | count or negative errno | size a `devm_kcalloc` |
| `of_property_present ( np, name )` | bool | boolean properties |
| `of_property_read_string ( np, name, &s )` | 0 or negative errno | string points into the tree |
| `of_get_child_by_name ( np, name )` | node or `NULL` | refcounted |
| `for_each_child_of_node ( np, child )` | iterator | `for_each_available_child_of_node` skips disabled |
| `of_parse_phandle ( np, name, i )` | node or `NULL` | refcounted |
| `of_parse_phandle_with_args ( np, name, "#*-cells", i, &args )` | 0 or negative errno | put `args.np` |
| `of_device_is_available ( np )` | bool | `status` check |
| `of_device_is_compatible ( np, str )` | bool | single string check |

Reference counting has two rules that cover almost every leak:

- `of_get_child_by_name()`, `of_find_node_by_path()`, `of_get_parent()`, `of_parse_phandle()`, `of_parse_phandle_with_args()` and friends return a node with a reference you must drop with `of_node_put()`. `of_node_put ( NULL )` is safe.
- The `for_each_*` macros release the previous node on each step, but if you `break` out you hold the current node and must put it. The `_scoped` variants (`for_each_child_of_node_scoped()`, `for_each_available_child_of_node_scoped()`) release it automatically; they need the cleanup helpers that `<linux/of.h>` already includes.

For memory-mapped devices, prefer the device-managed helpers over raw `of_*`: `devm_platform_ioremap_resource ( pdev, 0 )` instead of `of_iomap ( np, 0 )`, and `platform_get_irq ( pdev, 0 )` (which reads `interrupts` with the parent's cells) instead of open-coding the interrupt parsing.

## 8. Inspecting a running system

The live tree is exposed twice, as a userspace ABI:

```bash
ls /proc/device-tree/                    # symlink to /sys/firmware/devicetree/base
ls /sys/firmware/devicetree/base/
cat /sys/firmware/devicetree/base/model
tr -d '\0' < /sys/firmware/devicetree/base/compatible
hexdump -C /sys/firmware/devicetree/base/#address-cells
```

- Every node is a directory, every property is a file with the property's **raw bytes**: strings are NUL-terminated, cells are big-endian 32-bit values.
- `name` inside each directory is the node name; `compatible` is a list of NUL-terminated strings.
- `/sys/firmware/fdt` is the original blob the kernel received (mode `0400`, root only, CRC-checked). Decompile it when the source is lost:

```bash
sudo dtc -I dtb -O dts -o /tmp/live.dts /sys/firmware/fdt
```

- In U-Boot, before booting: `fdt print /soc/i2c@10020000`, `fdt get value bootargs /chosen bootargs`.

A node that is present but has no driver shows up as a device without a bound driver in sysfs (`/sys/bus/platform/devices/...` with no `driver` symlink); a node that never became a device is usually `status = "disabled"`, lacks `compatible`, or sits under a parent that did not populate its children.

## Pitfalls

- **Forgetting `#address-cells`/`#size-cells` on a bus node.** The child `reg` is then parsed with the fallback 2/1 rule and every address comes out wrong. They are per-node, not inherited from the root.
- **A unit address that does not match `reg`.** dtc warns, but the DT still boots; overlays and `fdt` commands that target the path then miss.
- **Leaving a controller disabled.** The SoC DTSI ships `status = "disabled"`; a board that never sets `"okay"` gets no device and no error message.
- **Finding nodes by path in a driver.** Paths and node names are not ABI; use `compatible` and phandles.
- **Leaking `of_node` references.** Every `of_get_*`/`of_parse_*` needs a put; a `break` from a `for_each_*` loop needs a put too.
- **Applying an overlay whose base lacks `-@`.** Label targets cannot be resolved; build the base with `dtc -@` or target the path.
- **Keeping pointers into an overlay after removal.** The nodes are freed; the overlay notifiers are the only safe window.
- **Expecting configfs overlays upstream.** They are not; runtime overlays are a kernel API (`of_overlay_fdt_apply()`) or a bootloader feature.
- **Editing a live DTB by hand.** Use the source; a hand-patched blob loses the labels and drifts from the binding.

## Related

- [[kernel_modules]] — module matching, `probe()`, module parameters
- [[drivers]] — the platform driver that binds to a populated node
- [[cross_platform_build]] — building the kernel and its DTBs for arm64
- [[buildroot_custom_board]] — where the board DTS lives in a `BR2_EXTERNAL` tree
- [[debugging_kernel]] — dynamic debug and printk in a failing probe
- [[sysfs]] — the device model the populated tree ends up in

## Sources

- [Devicetree Specification v0.4](https://devicetree-specification.readthedocs.io/en/latest/) — node names, `compatible`, `status`, `#address-cells`/`#size-cells`, `reg`, `ranges`, phandles
- [Linux and the Devicetree](https://docs.kernel.org/devicetree/usage-model.html) — identification, `/chosen`, unflattening, platform population, `simple-bus`
- [Devicetree Overlay Notes](https://docs.kernel.org/devicetree/overlay-notes.html) — `-@`, `/plugin/`, fixups, `of_overlay_fdt_apply()`, notifier lifetime
- [DTS Coding Style](https://docs.kernel.org/devicetree/bindings/dts-coding-style.html) — naming, unit addresses, property order, DTSI layout
- [DOs and DON'Ts for DT bindings](https://docs.kernel.org/devicetree/bindings/writing-bindings.html) — compatible rules, ABI, node names are not ABI
- [Writing bindings in json-schema](https://docs.kernel.org/devicetree/bindings/writing-schema.html) — `dt_binding_check`, `dtbs_check`, `DT_SCHEMA_FILES`
- [`include/linux/of.h`](https://elixir.bootlin.com/linux/v6.12/source/include/linux/of.h) — `of_property_read_*`, iterators, scoped variants
- [`drivers/of/base.c`](https://elixir.bootlin.com/linux/v6.12/source/drivers/of/base.c) — refcount contracts, `of_device_is_available()`, `/proc/device-tree`
- [`drivers/of/platform.c`](https://elixir.bootlin.com/linux/v6.12/source/drivers/of/platform.c) — `of_platform_default_populate()`, `simple-bus` match table
- [`drivers/of/overlay.c`](https://elixir.bootlin.com/linux/v6.12/source/drivers/of/overlay.c) — `of_overlay_fdt_apply()` semantics and exports
- [U-Boot fdt command](https://docs.u-boot.org/en/latest/usage/cmd/fdt.html) — `fdt addr`, `fdt resize`, `fdt apply`, `fdt print`
- [dtc](https://github.com/dgibson/dtc) — the compiler and the `-@` symbol option
