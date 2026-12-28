# Meizu M6T (M6T)

Device tree for the Meizu M6T for LineageOS 20.0.

## Specifications

| | |
| --- | --- |
| Codename | `M6T` (model M811H) |
| SoC | MediaTek MT6750 |
| CPU | 8x Cortex-A53 |
| GPU | Mali-T860MP2 |
| Display | 720 x 1440 |
| Kernel | Linux 3.18 (prebuilt) |

## Status

- Booted on hardware: untested
- Display / touch: untested
- Wi-Fi: untested
- Bluetooth: untested
- SIM / calls / data: untested
- Camera: untested
- Audio, sensors, fingerprint, GPS: untested
- SELinux: permissive

## Building

Project members can use [meizu_m6t.xml](https://github.com/ReMeizu/android_local_manifests_meizu/blob/lineage-20.0/meizu_m6t.xml).
It includes private repositories, so for a public checkout place this branch at
`device/meizu/M6T` in a LineageOS 20.0 tree and supply the dependencies below.

External inputs:

- vendor blobs in `device/meizu/M6T/proprietary/` (paths in `vendor-blobs.mk`)
- kernel source in `kernel/meizu/M6T` (used for headers)
- prebuilt kernel at `device/meizu/M6T/prebuilt/Image.gz-dtb`
- the matching legacy MediaTek framework/HAL adaptations

See the [ReMeizu project](https://github.com/ReMeizu) for
the related device, common and kernel trees.

After adding the required inputs, build from the Android source root.

```sh
source build/envsetup.sh
breakfast M6T
brunch M6T
```

## Shared product rules

Sync [device/meizu/common](https://github.com/ReMeizu/android_device_meizu_common/tree/lineage-20.0)
alongside this tree. The MT6750 product rules use this board's init, radio,
sensor and Wi-Fi files. Its own BoardConfig keeps the display and partition sizes.
