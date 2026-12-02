---
aliases:
- CMake C project
- pkg-config in CMake
- optional dependencies
tags:
  - cmake
  - build
  - ctest
  - pkg-config
  - dependencies
  - cheatsheet
---

# CMake for a C project: pkg-config, a static core and optional backends
> one core library, one executable, and a configure step that turns missing libraries into missing features instead of errors

## 1. Baseline

A C project needs three decisions at the top of `CMakeLists.txt`: the minimum CMake version, the language, and the C standard. Everything else is targets.

```cmake
cmake_minimum_required(VERSION 3.20)
project(terminal LANGUAGES C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
```

`LANGUAGES C` is the language list, not a standard name: `project(app C11)` fails because CMake looks for a compiler named `C11`. The standard is set through `CMAKE_C_STANDARD`, or per target with `set_target_properties(... C_STANDARD 11)`.

CMake ≥ 3.20 is a common floor for modern targets, presets and `cmake_path`, and it is old enough to be available on every current distribution.

## 2. Dependencies through pkg-config

Most C libraries ship a `.pc` file. `FindPkgConfig` turns it into an imported target that carries include directories, libraries, compile options and link options in the right order:

```cmake
find_package(PkgConfig REQUIRED)

pkg_check_modules(SDL3 REQUIRED IMPORTED_TARGET sdl3>=3.2)
pkg_check_modules(FREETYPE REQUIRED IMPORTED_TARGET freetype2)
```

- `IMPORTED_TARGET` creates `PkgConfig::SDL3`; link that instead of spelling out `${SDL3_LIBRARIES}` and `${SDL3_INCLUDE_DIRS}`.
- A version constraint after the module name (`sdl3>=3.2`) fails configuration when the installed version is older.
- `REQUIRED` means "stop if missing". It belongs only on dependencies the program cannot exist without.
- `PKG_CONFIG_PATH` extends the search path for libraries installed under a non-standard prefix; `pkg-config --modversion sdl3` is the fastest way to confirm what CMake will see.

The imported target is why the link line is correct: it preserves the `-l` order and the `-pthread`/`-lm` style flags a `.pc` file declares.

## 3. A static core library and the executable

Compile everything into one static library, then link the executable and the tests against it. Rebuilds stay incremental and tests reuse the exact same objects:

```cmake
add_library(core STATIC
	src/core.c
	src/render.c
	src/terminal.c
)
target_include_directories(core PUBLIC
	${CMAKE_CURRENT_SOURCE_DIR}/src
	${CMAKE_CURRENT_SOURCE_DIR}/third_party
)
target_link_libraries(core PUBLIC
	PkgConfig::SDL3
	PkgConfig::FREETYPE
)
target_compile_definitions(core PRIVATE _GNU_SOURCE)

add_executable(app src/main.c)
target_link_libraries(app PRIVATE core)
```

`PUBLIC` usage requirements propagate to anything linking `core`; `PRIVATE` stays inside the library. A static library does not link at build time, so its `PRIVATE` dependencies still reach the final link line as link-only requirements — putting SDL3 in `PUBLIC` is correct when public headers include `SDL3/SDL.h`.

Feature macros go through `target_compile_definitions`, not a global `add_definitions()`. Code then guards optional blocks with `#ifdef HAVE_DRM` and compiles on a system that has no DRM headers at all.

## 4. Optional dependencies

An optional backend is detected, not required:

```cmake
pkg_check_modules(DRM IMPORTED_TARGET libdrm)
pkg_check_modules(WAYLAND IMPORTED_TARGET wayland-client)

if(DRM_FOUND)
	target_sources(core PRIVATE src/backend_drm.c)
	target_link_libraries(core PRIVATE PkgConfig::DRM)
	target_compile_definitions(core PRIVATE HAVE_DRM=1)
endif()

if(WAYLAND_FOUND)
	target_sources(core PRIVATE src/blur.c)
	target_link_libraries(core PRIVATE PkgConfig::WAYLAND)
	target_compile_definitions(core PRIVATE HAVE_BLUR=1)
endif()
```

The pattern is always the same three lines: add the source, link the dependency, define the feature macro. The `if` is the entire degradation strategy — a missing library removes a source file, and the rest of the build never knows.

Not every library ships a `.pc` file. A decoder library can install headers and a `.so` without one — several distributions package [[giflib]] that way — and `pkg_check_modules` reports it missing while the library is present. The fallback is `find_path` plus `find_library`, wrapped in an interface target so the rest of the build sees one name:

```cmake
pkg_check_modules(GIFLIB IMPORTED_TARGET giflib)
if(NOT GIFLIB_FOUND)
	find_path(GIFLIB_INCLUDE_DIR gif_lib.h)
	find_library(GIFLIB_LIBRARY NAMES gif)
endif()

if(GIFLIB_FOUND)
	set(GIF_TARGET PkgConfig::GIFLIB)
elseif(GIFLIB_INCLUDE_DIR AND GIFLIB_LIBRARY)
	add_library(gif_dep INTERFACE)
	target_include_directories(gif_dep INTERFACE ${GIFLIB_INCLUDE_DIR})
	target_link_libraries(gif_dep INTERFACE ${GIFLIB_LIBRARY})
	set(GIF_TARGET gif_dep)
endif()

if(GIF_TARGET)
	target_link_libraries(core PRIVATE ${GIF_TARGET})
	target_compile_definitions(core PRIVATE HAVE_GIFLIB=1)
endif()
```

Both paths produce `HAVE_GIFLIB` and a link dependency, so the code does not care which one found the library. When neither finds it, the GIF loader and the converter tool are compiled out and the program still builds and runs.

> [!tip] Keep the feature list in configure output
> A missing optional dependency should be visible: `message(STATUS "DRM backend: disabled")`. Silent degradation turns into a bug report about a backend that was never compiled.

## 5. Vendored code

Two kinds of vendored code appear in C projects:

- **Headers for an ABI consumed at runtime** — a library loaded with `dlopen` and called through a C API. Only the headers are needed at build time: `target_include_directories(core PRIVATE third_party/browser_api)`. No link line, no `find_library()`.
- **A header-only library** — a single `.h` compiled into the consumer. An `INTERFACE` target models it:

```cmake
add_library(args_dispatcher INTERFACE)
target_include_directories(args_dispatcher INTERFACE third_party/args_dispatcher)
target_link_libraries(app PRIVATE args_dispatcher)
```

Vendored headers must match the runtime library exactly. The C API version constant compiled into the headers is checked against the binary at startup; a mismatch is an ABI failure that the build system cannot catch, because nothing was linked ([[abi]]).

Keeping vendored code in `third_party/` and out of the include path of unrelated targets prevents a vendored header from shadowing a system one.

## 6. Tests with ctest

```cmake
enable_testing()

add_executable(test_layout tests/test_layout.c)
target_link_libraries(test_layout PRIVATE core)
add_test(NAME layout COMMAND test_layout)
```

`enable_testing()` must run in the top-level directory. `ctest` discovers the tests, runs each in its own process, and reports pass/fail:

```console
$ cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
$ cmake --build build -j
$ ctest --test-dir build --output-on-failure
```

Because the tests link the static core, they exercise the real layout, terminal, theme, renderer and pixel-conversion code without starting a window. That is the reason to keep rendering and platform code behind a thin boundary: unit tests on a headless CI machine cannot open a Wayland surface, but they can call the layout engine.

Useful per-test properties: `WORKING_DIRECTORY`, `TIMEOUT`, `LABELS` (then `ctest -L unit`), and `set_tests_properties(... ENVIRONMENT ...)` for paths to fixture files.

## 7. External tools at runtime

An encoder such as ffmpeg is not a link dependency. It is a process fed through a pipe, which means the build only needs to know whether it exists:

```cmake
find_program(FFMPEG_EXECUTABLE ffmpeg)
if(FFMPEG_EXECUTABLE)
	message(STATUS "recording: ${FFMPEG_EXECUTABLE}")
else()
	message(STATUS "recording: ffmpeg not found, disabled at runtime")
endif()
```

Embedding the absolute path with `target_compile_definitions(... FFMPEG_PATH="...")` works but makes the binary non-relocatable and stale after a package upgrade. Looking the tool up on `PATH` at runtime keeps the build reproducible; the configure-time check exists to warn, not to hard-code.

The same reasoning covers any external converter or dumper: pipe and process, never `target_link_libraries`.

## 8. Dependency detection and degradation

```mermaid
flowchart TD
  pc["pkg-config module (.pc)"] --> found{"pkg_check_modules found?"}
  found -->|yes| imported["PkgConfig:: target: includes, libs, flags"]
  found -->|no| req{"REQUIRED?"}
  req -->|yes| err["configuration error"]
  req -->|no| probe["find_path + find_library"]
  probe -->|found| iface["INTERFACE target"]
  probe -->|missing| off["source omitted, HAVE_X undefined"]
  imported --> build["core library and executable"]
  iface --> build
  off --> build
```

Every optional feature ends in one of three states: imported target, hand-built interface target, or compiled out. The executable must build in all three.

## 9. Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| configure fails on a minimal system | `REQUIRED` on an optional library | drop `REQUIRED`, guard with `if(X_FOUND)` |
| library installed but not found | no `.pc` file | `find_path`/`find_library` fallback |
| link error only in the executable | dependency marked `PRIVATE` but used in a public header | move it to `PUBLIC` |
| undefined reference with correct flags | static-library link order | use imported targets, let CMake order the line |
| build succeeds, program crashes at startup | vendored headers do not match the runtime binary | pin the API version, check it before first call |
| tests fail only on CI | a test opens a window or needs a device | keep unit tests windowless, link only the core |
| binary breaks after installation elsewhere | absolute paths baked in at configure time | look tools up at runtime |
| feature silently missing | no configure-time status message | report each optional dependency |

## Related

- [[args_dispatcher]] — the vendored single-header dependency linked as an interface target
- [[cross_platform_build]] — toolchains and cross-compilation for the same project
- [[buildroot_custom_board]] — packaging the resulting binary into an image
- [[abi]] — why vendored headers must match the runtime library
- [[offscreen]] — the runtime-loaded C API whose headers are vendored
- [[processes_signals]] — the pipe-and-fork mechanics behind the external encoder
