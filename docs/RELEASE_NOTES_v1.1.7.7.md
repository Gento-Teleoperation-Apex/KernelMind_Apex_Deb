# Gento / Pro 统一 Core v1.1.7.7 — Release Notes

[中文](#中文) | [English](#english)

---

## 中文

- 状态：已发布（2026-12-11）
- Release tag：`v1.1.7.7`
- 基线：`v1.1.7.6`（2026-11-25）
- 平台：ARM64（Jetson Orin / Thor）、AMD64（x86_64）
- 本版为统一 Core：同一份 Core 源码覆盖 Gento 与 Pro，按机型与配置选择；
  ARM64 与 AMD64 分别构建。

### Gento 线：v1.1.7.6 → v1.1.7.7

- PICO9 RTUDP 同时兼容老 APK（≤1.1.0.3，745 字节）和新 APK（≥1.1.1.0，
  897 字节，新增左右肘；按键 853、CRC 895）。
- Home / IK / 录制相关配置项完善；夹爪回放、力矩反馈、关节锁与性能修复。
- FX 传输对齐 FX Server V1。

### Pro 线：v1.1.7.6 → v1.1.7.7

- Pro 头显身高与绝对模式白色虚影校准：恢复并修正
  `offset = 0.66 × user_height − base_height`，输入与反馈互为逆变换；修正
  160/180 cm 的方向与绝对高度（`base_height` 1.133 对齐）；Fullbody Off 新增
  `off_user_height`（0.5–2.5 m）配置。
- Pro 骨架 retargeting：Meta 9004 骨架按左右臂段比例与肘参考重定向；VR 重连、
  身体丢失或操作者身高变化时重新锚定；Effortless Fullbody 模式启用 9004
  body/身高输入并参与 retargeting。
- Pro launch 对齐：`tracking_base_link` 静态 TF 与 Pro URDF/MJCF 的 z=-0.1
  一致，修复绝对模式白色虚影/hook 反馈偏移；hook 门限 0.15；
  `operator_arm_gain` 1.1。
- 遥操作 schema 新增 `active_profile.teleop.incremental_scale`（「增量比例」，
  默认 1.0，0.1–3.0）；前端按 schema 自动显示。仅缩放接管后的双手平移，
  1.0 保持现有映射；旋转、绝对模式、接管门槛、EEF 反馈与 `position_scale` 不变，
  旧配置自动补 1.0。
- PICO9 RTUDP 745/897 双包长；RTUDP 为 XYAB 唯一来源，不存在 JSON
  `vr_buttons` 重复路径。
- 录制导出（与 Gento 通用）、Home/IK 设置、FX Server V1 及其它统一 Core 修复
  同步进入 Pro。

### 共同说明

- 录制导出（Pro / Gento 通用）：`recording.export_format` 是全局配置，分别渲染到
  Pro `data_bag_recorder` 与 Gento `gento_replay_node`；支持仅 MCAP / CSV /
  HDF5，停止录制后后台导出，带 `export/manifest.json`，失败写
  `export-error.json`。Pro 与 Gento 的录制器都支持，不是 Gento 专用。
- Gento / Pro Core 保持统一主分支；UI / Camera / Tool 为独立组件，不包含在
  Core Deb。
- 发布资产为已验收的 rc.6 构建，仅统一命名，未重建；SHA256 不变。
- AMD64 打包修复：recorder 的 HDF5 wheel 按构建架构选择正确 pinned wheel。该修复只在 `feature/pro-gento-unified-amd` 分支；ARM64 unified 分支与 PR 不包含 AMD64 改动。

### 配套版本

| 组件 | 版本 / 要求 | 获取入口 |
|---|---|---|
| Gento Apex Core | `v1.1.7.7`（内部包版本 `1.1.7.7-unified-rc.6` / `...amd64-rc.6`） | 本 Release 资产 |
| Common Runtime（ARM64） | `v1.0.4`，ABI `humble-r2` | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages/container/teleoperation-apex-runtime/1407924047?tag=1.0.4) |
| Common Runtime（AMD64） | `v1.0.5` | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages) |
| Gento SDK | `v4.7.1`，随 Core 一并安装，无需单独安装 | 本 Release 内置 |
| Camera Deb | [v1.3.3](https://github.com/Gento-Teleoperation-Apex/Apex_Camera_Deb/releases/tag/v1.3.3) | [Apex_Camera_Deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex_Camera_Deb/releases) |
| Camera Runtime（Orin） | [1.0.0-orin-cuda12](https://github.com/orgs/Gento-Teleoperation-Apex/packages/container/teleoperation-apex-camera/1407924750?tag=1.0.0-orin-cuda12) | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages) |
| Camera Runtime（Thor） | [1.0.0-thor-cuda13](https://github.com/orgs/Gento-Teleoperation-Apex/packages/container/teleoperation-apex-camera/1408159699?tag=1.0.0-thor-cuda13) | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages) |
| Apex Tool | [v2.0.1](https://github.com/Gento-Teleoperation-Apex/Apex-tool-deb/releases/tag/v2.0.1o) | [Apex-tool-deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex-tool-deb/releases) |
| Apex UI | [v1.1.7.3](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Web_Deb/releases)（现场如使用更新 UI 构建，请按其自身 Release 安装） | [KernelMind_Apex_Web_Deb Releases](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Web_Deb/releases) |
| VR 头显 APK | [v1.1.1.0](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_VR_Apk/releases/tag/v1.1.1.0)（897 字节）；[v1.1.0.3](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_VR_Apk/releases/tag/v1.1.0.3)（745 字节）仍兼容 | [KernelMind_Apex_VR_Apk Releases](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_VR_Apk/releases) |

### 安装与升级

完整步骤见 [安装与升级说明](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Deb/blob/main/docs/GENTO_INSTALLATION_v1.1.7.7.md)。

升级前请结束录制、回放和遥操并停止相关模块；保存配置并 Apply 后恢复运行。
ARM64 与 AMD64 使用各自资产，不要跨架构安装。使用 Tool overlay 的现场通过
`systemctl` 管理 `apex-tool-overlay.service`，不要直接 `docker stop` Tool 模块。

### 发布资产

| 架构 | 资产 | 大小 | SHA256 |
|---|---|---|---|
| ARM64 | `Gento-Teleoperation-Apex_v1.1.7.7_humble_arm64.deb` | 309,950,152 B | `bf2d8767edb869525916270e63dee60ee7cb8422ad2da39cf083a73a3d7d422b` |
| AMD64 | `Gento-Teleoperation-Apex_v1.1.7.7_humble_amd64.deb` | 310,330,664 B | `057a680a332a3a6ea86327803b75b79656d456fc659252c439d9e74af3fedf46` |

> 资产按 Release 统一命名；构建产物原名为
> `..._v1.1.7.7-unified-rc.6_humble_arm64.deb` /
> `..._v1.1.7.7-unified-amd64-rc.6_humble_amd64.deb`，SHA256 不变。
>
> **版本口径（A 方案）**：发布已验收的 rc.6 构建；Deb 内部包版本为
> `1.1.7.7-unified-rc.6` / `1.1.7.7-unified-amd64-rc.6`，Release tag 为
> `v1.1.7.7`。安装后 `dpkg-query` 显示 `...-rc.6` 属于预期。

### 验证

- 软件：RTUDP gtest（745/897、非法长度、坏 CRC）；真实 `controller_udp` E2E
  （745/897 交替、坏帧忽略、超时四键释放）；两架构 Deb 包清单/ELF/RPATH/
  source manifest 校验 PASS。
- 安装：100 `vision`、121 `ms-thor` 安装 rc.6 ARM64（backend healthy，
  config revision 保持）；166/26 安装 rc.6 AMD64（backend healthy，
  `enp108s0`/6.6.7.166 正式有线，安装后 RTUDP E2E 复测 PASS）。
- 真实头显 v1.1.1.0 的现场效果仍需按现场流程验收；软件层已覆盖新旧两种帧长。

### 注意事项

- 共享控制器场景下，同一时间只允许一台主机运行 Robot/Teleop。
- 旧回放包若无夹爪命令 topic，仍走反馈兼容路径，可能出现过度闭合；建议使用包含
  命令 topic 的新包。
- Core Deb 只覆盖 Core；UI / Camera / Tool 按各自交付安装，不要混装不配套的
  旧包。
- AMD64 安装前确认配置的 DDS 接口（如 `enp108s0`）已插线并 UP，否则 Backend
  smoke 会失败并自动回滚；必要时先修正 `deployment.ros.cyclonedds_interface`。
- 升级前备份配置与当前 Deb；回滚使用上一稳定版本 Deb。
- 老 APK 与新 APK 的 XYAB 都由 RTUDP 提供；若按键无响应，先确认 APK 版本与
  Core 是否为 rc.6 及以上。
- 头显场景 `RobotArmModel` 相对 marker 存在约 35 mm 的固定 prefab 偏移，可能
  表现为绿灯触发点与白色虚影有固定上下偏差；这是头显场景/APK 侧量，Core 的
  反馈只能整体移动 marker 与模型，不能消除该相对偏移。

### 发布说明

- 本 Release 在 `KernelMind_Apex_Deb` 创建，Deb 作为 release assets；
  源码在 `Apex_Deploy` 的 `ci/rc6-rtudp-897-20261211` 与
  `feature/pro-gento-unified-amd`，两者分开记录。
- 2026-12-11 用户确认 rc.6 验收并通过后授权发布。

---

## English

- Status: Published (2026-12-11)
- Release tag: `v1.1.7.7`
- Baseline: `v1.1.7.6` (2026-11-25)
- Platforms: ARM64 (Jetson Orin / Thor), AMD64 (x86_64)
- Unified Core: one Core source covers Gento and Pro; ARM64 and AMD64 are built
  separately.

### Gento line: v1.1.7.6 → v1.1.7.7

- PICO9 RTUDP accepts both the legacy 745-byte frame (APK <= 1.1.0.3) and the
  897-byte frame (APK >= 1.1.1.0, adds left/right elbows; buttons 853, CRC 895).
- Home/IK/recording settings, gripper replay, torque feedback, joint locks and
  performance fixes.
- FX transport alignment with FX Server V1.

### Pro line: v1.1.7.6 → v1.1.7.7

- Pro headset height and absolute-mode ghost calibration:
  `offset = 0.66 × user_height − base_height` with inverse input/feedback
  transforms; corrected 160/180 cm direction and absolute height
  (`base_height` 1.133); Fullbody Off gains `off_user_height` (0.5–2.5 m).
- Pro skeleton retargeting: Meta 9004 skeleton retargeting with per-side
  segment scale and elbow reference; re-anchors on VR reconnect, body loss or
  operator height change; Effortless Fullbody enables the 9004 body/height
  input and participates in retargeting.
- Pro launch alignment: `tracking_base_link` static TF matches the Pro
  URDF/MJCF z=-0.1, fixing absolute-mode ghost/hook feedback offset; hook
  threshold 0.15; `operator_arm_gain` 1.1.
- New schema field `active_profile.teleop.incremental_scale` ("增量比例",
  default 1.0, range 0.1–3.0), rendered automatically by the UI. It scales only
  the post-hook hand translation; 1.0 keeps the existing mapping. Rotation,
  absolute mode, hook distance, EEF feedback and `position_scale` are unchanged.
- PICO9 RTUDP 745/897; RTUDP is the only XYAB source, with no duplicate JSON
  `vr_buttons` path.
- Recording export (shared with Gento), Home/IK settings, FX Server V1 and
  other unified fixes.

### Common notes

- Recording export (Pro / Gento shared): `recording.export_format` is a global
  setting rendered into the Pro `data_bag_recorder` and the Gento
  `gento_replay_node`; MCAP-only, CSV and HDF5 are supported for both, with
  background export, `export/manifest.json` and `export-error.json`. It is not
  a Gento-only feature.
- Gento / Pro Core stays on one unified main branch; UI / Camera / Tool remain
  independent components and are not bundled in the Core Deb.
- Assets are the accepted rc.6 builds, renamed only and not rebuilt.
- AMD64 packaging: the recorder HDF5 wheel is selected by build architecture. This fix lives only on `feature/pro-gento-unified-amd`; the ARM64 unified branch/PR carries no AMD64 change.

### Companion versions

| Component | Version / requirement | Where to get it |
|---|---|---|
| Gento Apex Core | `v1.1.7.7` (internal `1.1.7.7-unified-rc.6` / `...amd64-rc.6`) | Assets of this Release |
| Common Runtime (ARM64) | `v1.0.4`, ABI `humble-r2` | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages/container/teleoperation-apex-runtime/1407924047?tag=1.0.4) |
| Common Runtime (AMD64) | `v1.0.5` | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages) |
| Gento SDK | `v4.7.1`, bundled with Core | This Release |
| Camera Deb | [v1.3.3](https://github.com/Gento-Teleoperation-Apex/Apex_Camera_Deb/releases/tag/v1.3.3) | [Apex_Camera_Deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex_Camera_Deb/releases) |
| Camera Runtime (Orin) | [1.0.0-orin-cuda12](https://github.com/orgs/Gento-Teleoperation-Apex/packages/container/teleoperation-apex-camera/1407924750?tag=1.0.0-orin-cuda12) | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages) |
| Camera Runtime (Thor) | [1.0.0-thor-cuda13](https://github.com/orgs/Gento-Teleoperation-Apex/packages/container/teleoperation-apex-camera/1408159699?tag=1.0.0-thor-cuda13) | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages) |
| Apex Tool | [v2.0.1](https://github.com/Gento-Teleoperation-Apex/Apex-tool-deb/releases/tag/v2.0.1o) | [Apex-tool-deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex-tool-deb/releases) |
| Apex UI | [v1.1.7.3](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Web_Deb/releases) | [KernelMind_Apex_Web_Deb Releases](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Web_Deb/releases) |
| VR headset APK | [v1.1.1.0](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_VR_Apk/releases/tag/v1.1.1.0) (897-byte); [v1.1.0.3](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_VR_Apk/releases/tag/v1.1.0.3) (745-byte) still supported | [KernelMind_Apex_VR_Apk Releases](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_VR_Apk/releases) |

### Installation and upgrade

See the [installation and upgrade guide](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Deb/blob/main/docs/GENTO_INSTALLATION_v1.1.7.7.md).

Finish recording, replay and teleoperation and stop the relevant modules before
upgrading; save and apply the configuration, then resume. Use the asset for the
target architecture. Manage the Tool overlay with
`apex-tool-overlay.service` via systemd, not `docker stop`.

### Release assets

| Architecture | Asset | Size | SHA256 |
|---|---|---|---|
| ARM64 | `Gento-Teleoperation-Apex_v1.1.7.7_humble_arm64.deb` | 309,950,152 B | `bf2d8767edb869525916270e63dee60ee7cb8422ad2da39cf083a73a3d7d422b` |
| AMD64 | `Gento-Teleoperation-Apex_v1.1.7.7_humble_amd64.deb` | 310,330,664 B | `057a680a332a3a6ea86327803b75b79656d456fc659252c439d9e74af3fedf46` |

> Assets are named uniformly for this Release. Original build artifacts were
> `..._v1.1.7.7-unified-rc.6_humble_arm64.deb` /
> `..._v1.1.7.7-unified-amd64-rc.6_humble_amd64.deb`; SHA256 is unchanged.
>
> **Version convention (Plan A)**: accepted rc.6 builds are published; internal
> package versions are `1.1.7.7-unified-rc.6` /
> `1.1.7.7-unified-amd64-rc.6`, Release tag is `v1.1.7.7`.

### Verification

- Software: RTUDP gtest (745/897, invalid length, bad CRC); real `controller_udp`
  E2E (alternating 745/897, bad frames ignored, timeout release); package
  manifest/ELF/RPATH/source checks for both architectures.
- Installation: rc.6 installed on 100 `vision` and 121 `ms-thor` (backend healthy,
  config revision preserved); rc.6 installed on 166/26 AMD64 (backend healthy,
  wired `enp108s0`/6.6.7.166, RTUDP E2E re-run PASS).
- On-site headset v1.1.1.0 behaviour still requires field acceptance.

### Notes

- With a shared controller, only one host may run Robot/Teleop at a time.
- Old replay bags without a gripper command topic may still over-close.
- The Core Deb covers Core only; install UI / Camera / Tool from their own
  deliveries.
- On AMD64, ensure the configured DDS interface (e.g. `enp108s0`) is cabled and
  UP before installing; otherwise the Backend smoke test fails and rolls back.
- Back up the configuration and current Deb before upgrading; roll back with the
  previous stable Deb.
- XYAB comes from RTUDP for both old and new APKs; if buttons do not respond,
  check the APK version and that Core is rc.6 or newer.
- The headset scene has a fixed ~35 mm prefab offset between `RobotArmModel`
  and the marker, which may show as a fixed vertical gap between the green
  hook point and the white ghost; that is a headset scene/APK quantity. Core
  feedback moves the marker and model together and cannot remove the relative
  offset.

### Publication notes

- Created in `KernelMind_Apex_Deb` with the Debs as release assets; source lives
  in `Apex_Deploy` on `ci/rc6-rtudp-897-20261211` and
  `feature/pro-gento-unified-amd`.
- Published after user acceptance of rc.6 on 2026-12-11.
