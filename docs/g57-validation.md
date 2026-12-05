# Mali-G57 validation on the Galaxy A07

This fork builds on [JimVulkan/mali-panvk](https://github.com/JimVulkan/mali-panvk) at
`58f2c55`. The first test release uses source commit `2324e4a` and targets
Android ARM64 devices with the stock Mali kbase kernel driver.

## Changes

- Restores complete JM job descriptors when a command buffer is resubmitted
  and fixes the Valhall v9 tiler context layout for layered rendering.
- Includes the compiler fix for collect instructions that feed fixed
  registers. These three changes come from
  [Mauricio's upstream PR #24](https://github.com/JimVulkan/mali-panvk/pull/24).
- Captures reusable job descriptors at `vkEndCommandBuffer` so allocation
  failures return `VK_ERROR_OUT_OF_HOST_MEMORY` before submission. One-time
  command buffers skip the snapshot.
- Reports JM submission failures as device loss, bounds the in-flight
  completion table, and combines waits when reusing several command buffers.
  The asynchronous JM path groups descriptor cache flushes by command buffer
  and submission chunk.
- Restores the Mesa X11 build dependencies. On kbase, the X11 swapchain renders
  on the GPU and presents by CPU copy. It propagates fence errors and splits
  large `PutImage` requests within the X server's advertised limit.

## Test environment

| Item | Configuration |
|---|---|
| Phone | Samsung Galaxy A07, SM-A075M |
| SoC and GPU | MediaTek MT6789, Mali-G57 MC2, Valhall v9 JM |
| OS | Android 17, API 37 |
| Kernel | 6.12.69, stock Android Mali kbase |
| Android package | ARM64, minimum API 31, NDK r29 sysroot |
| X11 | Termux:X11, vkmark 2025.01, XCB, 640×480, requested FIFO |

## Validation

- The official Jim build failed on the first submission in the layered
  reproduction at 3 layers. The patched X11 build subsequently completed
  100 submissions with pixel checks at each layer count from 1 through 32.
- The final Android library extracted from the published ZIP completed
  100/100 submissions with 12 layers, matched all 4,096 pixels of an
  Android hardware buffer, and verified 320 GPU markers in each of two
  submission modes (individual and grouped).
- The X11 build at `2324e4a` completed 180 swapchain presents with pixel
  readback and all seven vkmark scenes. A forced 128 KiB X11 request limit
  exercised split uploads over 60 additional frames with zero pixel
  mismatches. A limit smaller than a scanline returned
  `VK_ERROR_SURFACE_LOST_KHR`.
- In the 140-render-pass offscreen reuse test, grouping cache flushes
  reduced median submit-to-idle latency from 6.94 ms to 5.88 ms over ten
  alternating runs. The 24-pass test had no corresponding median gain.

## X11 comparison

Median FPS across three four-second samples per scene and driver. Driver
identity was checked in the vkmark output. The ARM column is the Mali path
selected by the existing Termux environment, and the wrapper column is the
alternate path selected without that environment.

| Scene | ARM Mali path | Mali wrapper | PanVK fork |
|---|---:|---:|---:|
| cube | 91 | 90 | 254 |
| texture | 91 | 90 | 277 |
| shading | 91 | 90 | 261 |

The ARM path reported 91 FPS for every scene and repeat, suggesting a
presentation pacing limit. These are end-to-end X11 results for the
tested paths, and do not establish a GPU-only speedup or emulator FPS.

## Package and scope

Import the Android ZIP intact in an emulator with a custom Vulkan driver
manager that accepts Mali drivers. The package contains `meta.json`,
`libvulkan_panfrost.so`, and `NOTICE.txt` at its root. The standalone
library was validated on the A07. Import through a specific emulator's
interface and results on other devices remain unverified.

The Android package and the Termux:X11 library are separate builds.
