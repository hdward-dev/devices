**English** | [简体中文](README.zh-CN.md)

# Nothing Phone (2) (`pong`) — Stage 0 (Early Bring-up / Proposed)

Device manifest and capability index for **Nothing Phone (2) (`pong`, Qualcomm Snapdragon 8+ Gen 1 / SM8475)**.

> **Status: proposal / Stage 0.** No BSP or kernel bring-up has been published yet. The
> `device.yaml` values are the target engineering parameters used to validate the recipe and
> generate a BYOF synthesis plan offline; they are not yet hardware-verified.

## Feasibility Notes

- **Bootloader**: Nothing officially supports unlocking via `fastboot flashing unlock`; a relockable
  A/B slot layout exists — good prerequisite for non-destructive Stage 0/1 work.
- **Kernel (decided)**: forward-port the latest **Linux 6.18 GKI** line (`6.18.67`) to SM8475 in
  `PaeoniaOS-Devices/nothing-sm8475-kernel`. Stock ships 5.15 GKI, so 6.18 is the chosen forward-port
  target, not the stock version; `PaeoniaOS/gki-sdk` gates the 6.18 KMI/ABI before any flash.
- **GPU**: Adreno 730 has mature open-source Mesa **Turnip** (Vulkan) + **Zink** support → Stage 2
  graphical bring-up via open-source Mesa is realistic without proprietary GPU blobs.
- **Peripherals**: the Nothing **Glyph LED** MCU is a device-specific peripheral, planned as an
  isolated Sidecar service or a native driver; modem/camera/audio follow the standard Qualcomm
  Sidecar bridge (VIDC/SPECTRA/Hexagon/RIL).

## Related Repositories (`PaeoniaOS-Devices`)

- **Hardware Adaptation**: `PaeoniaOS-Devices/nothing-sm8475-bsp` (`profiles/nothing/pong/`)
- **Kernel & DeviceTree**: `PaeoniaOS-Devices/nothing-sm8475-kernel` (`main`)

## Files in This Directory

- [`device.yaml`](device.yaml): Declarative device manifest validated against `PaeoniaOS/builder/schemas/device.schema.json`.
- [`capabilities.json`](capabilities.json): Hardware feature flags consumed by the system control center.
- [`tier0-preload.txt`](tier0-preload.txt): Critical shared libraries kept uncompressed (`>= 64 KiB` hot code) under the unified 16-worker EROFS profile.

## Local Recipe Validation

```bash
paeonia-builder validate-device devices/nothing/pong/device.yaml
paeonia-builder byof-plan --device devices/nothing/pong/device.yaml --dry-run
```
