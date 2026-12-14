# KernelMind Apex v1.0.8.4profix6 安装与升级 / Installation and Upgrade

[中文](#中文) | [English](#english)

---

## 中文

### 适用范围

- 产品：KernelMind Apex **Pro 专用** Core `v1.0.8.4profix6`
- 平台：
  - 天准 Orin：Ubuntu 22.04 / ROS 2 Humble，ARM64
  - 灵镜 Thor：Ubuntu 24.04 / ROS 2 Jazzy，ARM64
- 不包含 Gento 线；Gento/Pro 统一 Core 请使用 `v1.1.7.7`。
- 本 Release 只有 ARM64 资产。

### 前置条件

1. 结束录制、回放和遥操，停止 Camera/Robot/Teleop/Tool 相关模块。
2. 保存并 Apply 当前配置，确认 Backend healthy。
3. 共享控制器场景下，同一时间只允许一台主机运行 Robot/Teleop。
4. 备份当前配置与上一稳定版本 Deb（fix5）。
5. 确认主机平台与资产匹配，不要跨 Humble/Jazzy 安装。
6. 头显 APK 使用 `v1.1.1.0`（897 字节）或 `v1.1.0.2` / `v1.1.0.3`
   （745 字节）；两者均由本 Core 兼容。

### 安装

```bash
# 天准 Orin / Humble
sudo dpkg -i kernelmind-apex_1.0.8.4profix6_humble_arm64.deb

# 灵镜 Thor / Jazzy
sudo dpkg -i kernelmind-apex_1.0.8.4profix6_jazzy_arm64.deb

# 版本确认
dpkg-query -W -f='${Version}\n' kernelmind-apex
# 期望：1.0.8.4profix6
```

安装后按原流程启动 Backend 与 Teleop，再按顺序恢复 Camera、Tool、UI 和头显。

### 配套模块顺序

Core → Camera → Tool → UI → VR APK → Apply/重启 → 实机验收。

### 配置说明

- `off_user_height`（0.5–2.5 m，默认 1.65）：Fullbody Off / 无 9004 身高时
  的操作者身高。当前 Pro 维护线通过 Teleop launch 参数提供，不是 Backend/UI
  字段。
- `incremental_scale`：增量模式下接管后位移比例，默认 1.1；与骨架动态 scale
  叠加。如需严格按骨架比例跟随，设为 1.0。
- `position_scale`：绝对/增量映射的臂长比例，默认 1.1；不再影响垂直高度对齐。
- `base_height`：由 launch 按 `stand_height_m + (1.133 − 1.121)` 计算，
  默认支架为 1.133 m。

### 现场验收清单

1. **Fullbody Off**：设置 `off_user_height` 为操作者身高，检查白色虚影高度。
2. **Effortless Fullbody 160/180**：180 cm 操作者的虚影应高于 160 cm；
   绝对高度与操作者对齐。
3. **hook**：绿灯亮起后按握键应能直接 enable（绝对模式 0.15）。
4. **骨架 retargeting**：双手前伸可完全伸直；换人/重连后左右虚影齐平；
   对齐阶段松开双手时虚影保持不动。
5. **回退**：切 Fullbody Off 超过 1 s，确认使用 `off_user_height` 公式。
6. **按键/夹爪**：RTUDP 745/897 按键与夹爪链路正常。

### 回滚

```bash
# 使用上一稳定版本（fix5）Deb 回滚
sudo dpkg -i kernelmind-apex_1.0.8.4profix5_humble_arm64.deb   # 或 jazzy
dpkg-query -W -f='${Version}\n' kernelmind-apex
```

回滚后恢复备份配置并按原流程重启模块。

### 已知限制

- 本 Release 未在 100/121/现场安装；安装与实机验收由现场执行。
- 1177 的 `tracking_base_link` 双静态 TF 修复不适用于本线；1084pro Pro URDF
  只有一条 `z=-0.1` TF。
- 头显 `RobotArmModel` 相对 marker 的固定 prefab 偏移属于头显场景/APK 量，
  Core 不能消除。
- `control/Elbow_left/right` 现在发布 retargeting 后的肘部位置；TeleopManager
  的肘部订阅当前为注释状态。

---

## English

### Scope

- Product: KernelMind Apex **Pro-only** Core `v1.0.8.4profix6`
- Platforms:
  - Tianzhun Orin: Ubuntu 22.04 / ROS 2 Humble, ARM64
  - Lingjing Thor: Ubuntu 24.04 / ROS 2 Jazzy, ARM64
- Does not include the Gento line; use `v1.1.7.7` for the unified Gento/Pro Core.
- This Release provides ARM64 assets only.

### Prerequisites

1. Finish recording, replay and teleoperation; stop Camera/Robot/Teleop/Tool modules.
2. Save and apply the current configuration; confirm the Backend is healthy.
3. With a shared controller, only one host may run Robot/Teleop at a time.
4. Back up the current configuration and the previous stable Deb (fix5).
5. Match the host platform to the asset; do not mix Humble and Jazzy.
6. Use headset APK `v1.1.1.0` (897-byte frame) or `v1.1.0.2` / `v1.1.0.3`
   (745-byte frame); both are supported by this Core.

### Installation

```bash
# Tianzhun Orin / Humble
sudo dpkg -i kernelmind-apex_1.0.8.4profix6_humble_arm64.deb

# Lingjing Thor / Jazzy
sudo dpkg -i kernelmind-apex_1.0.8.4profix6_jazzy_arm64.deb

# Verify the version
dpkg-query -W -f='${Version}\n' kernelmind-apex
# Expected: 1.0.8.4profix6
```

After installation, start the Backend and Teleop as usual, then restore Camera,
Tool, UI and the headset.

### Companion module order

Core → Camera → Tool → UI → VR APK → Apply/restart → field acceptance.

### Configuration notes

- `off_user_height` (0.5–2.5 m, default 1.65): operator height used when
  Fullbody is Off / no 9004 height is available. In this Pro maintenance line it
  is a Teleop launch parameter, not a Backend/UI field.
- `incremental_scale`: post-hook translation ratio in incremental mode, default
  1.1; it stacks with the skeleton dynamic scale. Set it to 1.0 for a strict
  skeleton-ratio follow.
- `position_scale`: arm-length ratio for absolute/incremental mapping, default
  1.1; it no longer affects vertical height alignment.
- `base_height`: computed by the launch as `stand_height_m + (1.133 − 1.121)`;
  the standard stand is 1.133 m.

### Field acceptance checklist

1. **Fullbody Off**: set `off_user_height` to the operator height and check the
   white ghost height.
2. **Effortless Fullbody 160/180**: a 180 cm operator must render higher than
   160 cm; absolute height must align with the operator.
3. **Hook**: after the green light, pressing the grip must enable directly
   (absolute mode 0.15).
4. **Skeleton retargeting**: full forward extension; left/right ghosts level
   after an operator change or reconnect; the ghost stays put while both grips
   are released during alignment.
5. **Fallback**: switch Fullbody Off for more than 1 s and confirm the
   `off_user_height` formula is used.
6. **Buttons/gripper**: RTUDP 745/897 buttons and gripper path work.

### Rollback

```bash
# Roll back with the previous stable (fix5) Deb
sudo dpkg -i kernelmind-apex_1.0.8.4profix5_humble_arm64.deb   # or jazzy
dpkg-query -W -f='${Version}\n' kernelmind-apex
```

Restore the backed-up configuration and restart the modules.

### Known limitations

- This Release was not installed on 100/121 or any field host; installation and
  physical acceptance are performed in the field.
- The 1177 `tracking_base_link` double-static-TF fix does not apply here; the
  1084pro Pro URDF has a single `z=-0.1` TF.
- The headset `RobotArmModel`-to-marker fixed prefab offset is a headset
  scene/APK quantity; Core cannot remove it.
- `control/Elbow_left/right` now publishes retargeted elbow positions; the
  TeleopManager elbow subscription is currently commented out.
