**简体中文** | [English](README.md)

# Nothing Phone (2)（`pong`）— Stage 0（早期启动 / 提案）

**Nothing Phone (2)（`pong`，高通骁龙 8+ Gen 1 / SM8475）** 的设备清单与能力索引。

> **状态：提案 / Stage 0。** 目前尚未发布 BSP 或内核启动工作。`device.yaml` 中的数值为用于
> 离线校验配方并生成 BYOF 合成计划的目标工程参数，尚未经真机验证。

## 可行性说明

- **引导加载程序**：Nothing 官方支持通过 `fastboot flashing unlock` 解锁，具备可重锁的 A/B 分区布局，是非破坏性 Stage 0/1 工作的良好前提。
- **内核**：出厂为 **5.15 GKI** 内核。`PaeoniaOS/gki-sdk` 面向 **Linux 6.x GKI**，因此 Stage 1 需要在 SM8475 上完成 6.x GKI 起步，或新增 5.15 验证轨道。
- **GPU**：Adreno 730 具备成熟的开源 Mesa **Turnip**（Vulkan）+ **Zink** 支持，Stage 2 图形起步用开源 Mesa 即可实现，无需专有 GPU blob。
- **外设**：Nothing **Glyph LED** 由 MCU 控制，属设备专属外设，计划作为隔离的 Sidecar 服务或原生驱动实现；modem/相机/音频沿用标准高通 Sidecar 桥（VIDC/SPECTRA/Hexagon/RIL）。

## 相关仓库（`PaeoniaOS-Devices`）

- **硬件适配**：`PaeoniaOS-Devices/nothing-sm8475-bsp`（`profiles/nothing/pong/`）
- **内核与设备树**：`PaeoniaOS-Devices/nothing-sm8475-kernel`（`main`）

## 本目录文件

- [`device.yaml`](device.yaml)：声明式设备清单，按 `PaeoniaOS/builder/schemas/device.schema.json` 校验。
- [`capabilities.json`](capabilities.json)：供系统控制中心使用的硬件特性开关。
- [`tier0-preload.txt`](tier0-preload.txt)：统一 16 工作线程 EROFS 配置下保持不压缩（热代码 `>= 64 KiB`）的关键共享库列表。

## 本地配方校验

```bash
paeonia-builder validate-device devices/nothing/pong/device.yaml
paeonia-builder byof-plan --device devices/nothing/pong/device.yaml --dry-run
```
