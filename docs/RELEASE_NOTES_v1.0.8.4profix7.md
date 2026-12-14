# Pro 专用遥操系统 v1.0.8.4profix7 — Release Notes

[中文](#中文) · [English](#english)

## 中文

2026-12-14 · Pro ARM64 维护版 · 基线 v1.0.8.4profix6。适用于天准 Orin（Ubuntu 22.04 / ROS 2 Humble）和灵镜 Thor（Ubuntu 24.04 / ROS 2 Jazzy）。Gento/Pro 统一 Core 继续使用 v1.1.7.7。

### 从 fix6 升级

- **上位机修改 Teleop 参数**。原版 1.1.7.6 桌面配置页可以读取、校验、保存、应用、查看历史和回滚。支持 position_scale（界面字段 arm_length_scale）、incremental_scale、use_incremental_control、off_user_height、pro_skeleton_retarget、robot_arm_length、operator_arm_gain 和 base_height。仅覆盖当前 Pro 机型的这八项。
- **保存与应用分开**。停止 Teleop（含回放）后确认 Apply，下次启动生效。回滚后也需要 Apply。配置按完整机型保存在 /var/lib/apex/pro-teleop。首次应用后八项快照优先于旧参数。写接口无令牌，仅在隔离的可信控制网开放。
- **独立黑匣子**。apex-blackbox.service 随开机启动。Robot 启停不再控制黑匣子。白名单有数据时持续写入运行用户的 ~/.ros/log/apex-blackbox-v1。每 30 秒或约 64 MiB 分段，托管配额 5 GiB，预留 256 MiB 空间，待写队列上限 16 MiB。过载可能丢消息，异常断电可能损失当前段。保留客户录制和旧日志，重要分段请及时另存。

### 配套版本

| 组件 | 版本 / 要求 | 获取入口 |
|---|---|---|
| **Pro Core** | `v1.0.8.4profix7`（内部包版本 `1.0.8.4profix7`） | 本 Release 资产 |
| **Common Runtime（ARM64）** | 与现有 1.0.8.4pro 环境一致（Humble/Jazzy） | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages) |
| **Common Runtime（AMD64）** | 不适用（本 Release 仅 ARM64；AMD64 统一 Core 见 `v1.1.7.7`） | — |
| **MarvinSDK** | `100343014`（现场现有环境） | 随现场 Core 环境 |
| **Gento SDK** | 不适用（Pro 线使用 MarvinSDK） | — |
| **Camera Deb** | 独立组件，按现场当前版本 | [Apex_Camera_Deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex_Camera_Deb/releases) |
| **Camera Runtime（Orin / Thor）** | 与 Camera Deb 配套 | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages) |
| **Apex Tool** | 独立组件 | [Apex-tool-deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex-tool-deb/releases) |
| **Apex UI** | `v1.1.7.6`（配置页已验证客户端协议） | [KernelMind_Apex_Web_Deb Releases](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Web_Deb/releases) |
| **VR 头显 APK** | `v1.1.1.0`（897 字节，新增左右肘）或 `v1.1.0.2` / `v1.1.0.3`（745 字节）均兼容 | [KernelMind_Apex_VR_Apk Releases](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_VR_Apk/releases) · [km_teleop_openxr Releases](https://github.com/Gento-Teleoperation-Apex/km_teleop_openxr/releases) |

### 安装与升级

[安装、校验与回退步骤](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Deb/blob/v1.0.8.4profix7/docs/GENTO_INSTALLATION_v1.0.8.4profix7.md)。先停止录制、回放、遥操及相关模块，备份旧 Deb、配置和手改的 YAML/launch。使用与 ROS 版本匹配的包，避免与 Unified Core 共用安装目录。按 Core → Camera → Tool → UI → VR APK 的顺序恢复各组件。

### 资产与验证

| 架构 | 文件 | 大小 | SHA256 |
|---|---|---:|---|
| ARM64 / Humble | `kernelmind-apex_1.0.8.4profix7_humble_arm64.deb` | 343,779,052 B | `25cacd442dfa7a23aea8410464b57ef82d014f425aaf54450fcf91f910e4dde7` |
| ARM64 / Jazzy | `kernelmind-apex_1.0.8.4profix7_jazzy_arm64.deb` | 376,899,780 B | `7face2a45e82b0e7eb3d33824be529ff8fb2e42e295d1e6a2129bcb939833e04` |

原始构建文件按原名发布，附 SHA256SUMS。Deb 内部版本 1.0.8.4profix7。复用经校验的 fix6 控制程序和镜像基础层，更新 Backend、启动和安装文件，重新编译两个平台的 C++ 黑匣子。

- Humble、Jazzy 各 6 项真实 MCAP 测试通过，覆盖运行时读回、轮转、异常退出恢复、发布者重连、排他锁和存储保护。Humble 无 Robot 启动探针通过。
- Backend 58 项、打包 14 项通过。两种 ARM64 镜像在隔离环境中通过 8 个配置接口测试。原版 1.1.7.6 配置客户端 HTTP、静态表单渲染及 Humble 启动参数解析通过。模块状态采用模拟值。
- 验证范围为软件、镜像和包。尚未执行整机升级、现场 UI 操作、整机断电或实机运动验收。源码 Apex_Deploy a8f50e0，Apex_backend 6b7d08b。

## English

2026-12-14 · ARM64 Pro maintenance release based on v1.0.8.4profix6. Targets Orin (Ubuntu 22.04 / ROS 2 Humble) and Thor (Ubuntu 24.04 / ROS 2 Jazzy). The unified Gento/Pro Core remains v1.1.7.7.

### Changes since fix6

- **Desktop configuration**. The 1.1.7.6 configuration page can read, validate, save, apply, list revisions and roll back eight settings for the current Pro model. These are position_scale (arm_length_scale in the form), incremental_scale, use_incremental_control, off_user_height, pro_skeleton_retarget, robot_arm_length, operator_arm_gain and base_height.
- **Activation**. Save, stop Teleop including playback, then confirm Apply. Restart Teleop to load the settings. Rollback also requires Apply. Each full model has its own snapshot under /var/lib/apex/pro-teleop. Applied values override local defaults. Keep this tokenless API on an isolated trusted network.
- **Independent blackbox**. The host starts apex-blackbox.service at boot. It continues across Robot stops and starts, writing only when allowlisted messages arrive. Segments rotate after 30 seconds or about 64 MiB under the service user's ~/.ros/log/apex-blackbox-v1. The managed quota is 5 GiB, the free-space reserve 256 MiB and the pending queue 16 MiB. Overload may drop messages. Power loss can leave the open segment incomplete. Customer Bags and legacy logs are separate. Archive important segments before rotation.

### Companion components

| Component | Version / requirement | Where to get it |
|---|---|---|
| **Pro Core** | `v1.0.8.4profix7` (internal package version `1.0.8.4profix7`) | Assets of this Release |
| **Common Runtime (ARM64)** | Same as the existing 1.0.8.4pro environment (Humble/Jazzy) | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages) |
| **Common Runtime (AMD64)** | Not applicable (this Release is ARM64-only; see `v1.1.7.7` for AMD64 unified Core) | — |
| **MarvinSDK** | `100343014` (existing field environment) | With the field Core environment |
| **Gento SDK** | Not applicable (the Pro line uses MarvinSDK) | — |
| **Camera Deb** | Independent component; current field version | [Apex_Camera_Deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex_Camera_Deb/releases) |
| **Camera Runtime (Orin / Thor)** | Matches the Camera Deb | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages) |
| **Apex Tool** | Independent component | [Apex-tool-deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex-tool-deb/releases) |
| **Apex UI** | `v1.1.7.6` (configuration client protocol verified) | [KernelMind_Apex_Web_Deb Releases](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Web_Deb/releases) |
| **VR headset APK** | `v1.1.1.0` (897-byte frame, adds elbows) or `v1.1.0.2` / `v1.1.0.3` (745-byte frame) | [KernelMind_Apex_VR_Apk Releases](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_VR_Apk/releases) · [km_teleop_openxr Releases](https://github.com/Gento-Teleoperation-Apex/km_teleop_openxr/releases) |

### Installation and upgrade

[Installation, verification and rollback](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Deb/blob/v1.0.8.4profix7/docs/GENTO_INSTALLATION_v1.0.8.4profix7.md). Stop recording, playback, Teleop and related modules. Back up the previous Deb, settings and local YAML/launch edits. Match the ROS distribution and avoid installing over Unified Core. Restore components in order Core → Camera → Tool → UI → VR APK.

### Assets and verification

| Architecture | File | Size | SHA256 |
|---|---|---:|---|
| ARM64 / Humble | `kernelmind-apex_1.0.8.4profix7_humble_arm64.deb` | 343,779,052 B | `25cacd442dfa7a23aea8410464b57ef82d014f425aaf54450fcf91f910e4dde7` |
| ARM64 / Jazzy | `kernelmind-apex_1.0.8.4profix7_jazzy_arm64.deb` | 376,899,780 B | `7face2a45e82b0e7eb3d33824be529ff8fb2e42e295d1e6a2129bcb939833e04` |

Original build filenames are preserved. SHA256SUMS is included. The internal package version is 1.0.8.4profix7. Verified fix6 control binaries and base image layers are reused with updated Backend, launch and installation files. Both C++ recorders were rebuilt.

- Six real MCAP tests passed on each platform, covering live readback, rotation, crash recovery, publisher reconnection, exclusive ownership and disk protection. The Humble startup probe passed without Robot.
- All 58 Backend and 14 packaging tests passed. Both ARM64 images passed eight isolated API checks. The original UI 1.1.7.6 configuration client, static form rendering and Humble launch parameters were checked with simulated module status.
- Software, image and package checks only. Full system upgrades, on-device UI operation, physical power loss and robot motion remain untested. Source revisions Apex_Deploy a8f50e0 and Apex_backend 6b7d08b.
