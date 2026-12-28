# gamescope for 4K on Linux with NVIDIA GPUs

🌐 English | [한국어](README.ko.md)

This fork of [ValveSoftware/gamescope](https://github.com/ValveSoftware/gamescope) aims to fix the problems that occur when
gamescope runs as its own session (embedded) on NVIDIA GPUs, such as screen
corruption at 4K and game slowdown while recording with Steam.

| Problem | Change | Setting | Default |
|---|---|---|---|
| Flickering and corruption at 4K on NVIDIA | [Scanout buffers allocated with GBM](#scanout-buffers-allocated-with-gbm) | `gamescope_drm_gbm_scanout` | `0` (off) |
| Game slowdown while recording at 4K | [NV12 conversion in VRAM](#nv12-conversion-in-vram) | None | Always on |
| Unnecessary GPU work while recording | [Limit on the captured frame rate](#limit-on-the-captured-frame-rate) | `gamescope_pipewire_max_fps` | `0` (no limit) |

The settings are environment variables. Set them before starting the gamescope
session.

The fix for the corruption at 4K is based on [farnoy's fork](https://github.com/farnoy/gamescope/tree/nvidia-gbm-wayland). All the work in this
repository was done by Claude, Anthropic's AI model.

## Scanout buffers allocated with GBM

**Fixes:** Screen flickering and corruption on NVIDIA, especially at 4K

gamescope allocates the scanout buffers, which are sent to the display, with
Vulkan. NVIDIA needs these buffers to be physically contiguous, but a Vulkan
allocation does not guarantee that.

This change allocates them with GBM (Generic Buffer Management), which does
guarantee it. GBM is the Mesa API for allocating buffers for DRM/KMS. The NVIDIA
driver supports it, and KWin uses it as well.

```
gamescope_drm_gbm_scanout=1
```

**Known issue:** `CreateScanoutBuffer: GBM allocation failed for 48x48` in the log

When GBM fails to allocate a buffer, gamescope allocates that buffer with Vulkan
instead. This can happen with small buffers such as the cursor, and the message
can be ignored.

**Credits:** The fix is based on [farnoy's fork](https://github.com/farnoy/gamescope/tree/nvidia-gbm-wayland). This fork extends it to the 8-bit
output images.

## NV12 conversion in VRAM

**Fixes:** 100% GPU usage and game slowdown while recording at 4K

Steam receives the screen from gamescope through PipeWire in NV12 format and
encodes it. gamescope converts every frame from RGB to NV12 for this, but
allocates both the input texture and the output buffer of the conversion shader
in system memory. The shader reads and writes them texel by texel over PCIe,
which becomes the bottleneck.

This change allocates both in VRAM. The conversion finishes inside VRAM, and only
the resulting NV12 planes are copied to the capture buffer in system memory.

Measured on an RTX 5080 with headless gamescope (4K, 144 Hz) and vkcube:

| | Upstream | This fork |
|---|---|---|
| Processing time per frame | ~49 ms | ~2.2 ms |
| Frames processed per second | ~21 | 144 |
| GPU usage | 100% | 40% |

The captured frames of a still image are byte-identical to upstream.

## Limit on the captured frame rate

**Fixes:** GPU time wasted on frames that never end up in the recording

gamescope composites, converts and copies a frame for PipeWire every time a new
one is presented. Steam does not pass its recording FPS limit on to gamescope, so
with a game running at 144 FPS, gamescope processes 144 frames per second.

This change adds a limit on the number of frames processed per second. Set it to
the recording frame rate.

```
gamescope_pipewire_max_fps=60
```

- The frame rates of the game and the display are not limited.
- The limit applies to every program that receives the screen through PipeWire,
  including Remote Play if it uses this path.

## Branches

`<version>-nvidia` is the upstream release tag `<version>` with these changes on
top.

## Building

Follow the [upstream README](../README.md). The GBM allocation needs libgbm (`mesa` on Arch
Linux). Without it, gamescope still builds, but without that feature.
