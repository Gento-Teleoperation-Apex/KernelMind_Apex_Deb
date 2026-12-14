# Pro 专用遥操系统 v1.0.8.4profix6 — Release Notes

[中文](#中文) | [English](#english)

---

## 中文

- 状态：已发布（2026-12-14）
- Release tag：`v1.0.8.4profix6`
- 基线：`v1.0.8.4pro`（累计 fix1–fix5；上一修复包 `v1.0.8.4profix5`）
- 平台：ARM64（天准 Orin / Ubuntu 22.04 / ROS 2 Humble；灵镜 Thor / Ubuntu 24.04 / ROS 2 Jazzy）
- 本版为 Pro 专用 Core 维护包，不包含 Gento 线；Gento/Pro 统一 Core 仍为 `v1.1.7.7`。

### Pro 线：v1.0.8.4profix5 → v1.0.8.4profix6

- **身高与绝对虚影校准**：改为 body-relative 公式
  `torso = 0.66 × user_height`，输入 `z = position_scale × (pz − torso) + base_height`，
  反馈 `z = (EEF_z − base_height) / position_scale + torso`；修正 160/180 cm
  方向（身高更高时虚影更高）与绝对高度（`base_height` 1.133）；`position_scale`
  不再放大垂直偏移。
- **Fullbody Off**：新增 `off_user_height`（0.5–2.5 m，默认 1.65），无 9004
  身高时按该值计算。
- **Pro 骨架 retargeting**：使用 Meta 9004 骨架与 9000/9001 双手，按左右臂段
  `|torso−elbow| + |elbow−hand|` 分别计算
  `scale = robot_arm_length / (arm × operator_arm_gain)`，限幅 `[0.5, 1.6]`；
  `operator_arm_gain` 1.1；VR 重连、身体丢失或操作者身高变化（>5 cm）时重新
  锚定；双手松开对齐阶段冻结参考；无 9004 骨架超过 1 s 回退身高公式。
- **hook 对齐**：Pro 绝对模式 hook 门限由 0.1 调整为 **0.15**，与 Meta 头显
  绿灯阈值一致；增量模式保持 1.0 m 宽松窗口。
- 其它：UDP 端口参数化（默认 9000/9001/9004/9002/9003/8888 不变）；
  `control/Elbow_left/right` 改为发布 retargeting 后的肘部位置。

### 共同说明

- 本版只包含 Pro Core Deb；UI、头显 APK、Camera、Tool 为独立组件，按各自
  Release 安装。
- 不包含 Gento 线改动；`v1.1.7.7` 统一 Core 继续作为 Gento/Pro 统一主线。
- 源码在 `Apex_Deploy` 的独立 Pro 维护分支；与统一 Core 分支分开记录。

### 配套版本

| 组件 | 版本 / 要求 | 获取入口 |
|---|---|---|
| **Pro Core** | `v1.0.8.4profix6`（内部包版本 `1.0.8.4profix6`） | 本 Release 资产 |
| **Common Runtime（ARM64）** | 与现有 1.0.8.4pro 环境一致（Humble/Jazzy） | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages) |
| **Common Runtime（AMD64）** | 不适用（本 Release 仅 ARM64；AMD64 统一 Core 见 `v1.1.7.7`） | — |
| **MarvinSDK** | `100343014`（现场现有环境） | 随现场 Core 环境 |
| **Gento SDK** | 不适用（Pro 线使用 MarvinSDK） | — |
| **Camera Deb** | 独立组件，按现场当前版本 | [Apex_Camera_Deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex_Camera_Deb/releases) |
| **Camera Runtime（Orin / Thor）** | 与 Camera Deb 配套 | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages) |
| **Apex Tool** | 独立组件 | [Apex-tool-deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex-tool-deb/releases) |
| **Apex UI** | `v1.1.7.3`（现场如使用更新 UI，请按其自身 Release 安装） | [KernelMind_Apex_Web_Deb Releases](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Web_Deb/releases) |
| **VR 头显 APK** | `v1.1.1.0`（897 字节，新增左右肘）或 `v1.1.0.2` / `v1.1.0.3`（745 字节）均兼容 | [KernelMind_Apex_VR_Apk Releases](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_VR_Apk/releases) · [km_teleop_openxr Releases](https://github.com/Gento-Teleoperation-Apex/km_teleop_openxr/releases) |

### 安装与升级

完整步骤见 [安装与升级说明](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Deb/blob/main/docs/GENTO_INSTALLATION_v1.0.8.4profix6.md)。

升级前请结束录制、回放和遥操，停止相关模块，保存并 Apply 配置；安装后按原流程
启动 Teleop。按主机平台选择 Humble 或 Jazzy 资产，不要跨发行版安装。共享控制器
场景下同一时间只允许一台主机运行 Robot/Teleop。升级前备份配置与当前 Deb，
回滚使用上一稳定版本（fix5）Deb。

### 配套模块安装顺序

Core → Camera → Tool → UI → VR APK → Apply/重启 → 实机验收。

### 发布资产

| 架构 | 资产 | 大小 | SHA256 |
|---|---|---|---|
| ARM64 (Humble) | `kernelmind-apex_1.0.8.4profix6_humble_arm64.deb` | 346,484,274 B | `a8003e4121a8afdeb2e7802b25a2787bd35b8b2522cc942dede85d390e899fab` |
| ARM64 (Jazzy) | `kernelmind-apex_1.0.8.4profix6_jazzy_arm64.deb` | 379,548,408 B | `a73e1a35e0f94666ec7504d9359d269e523d14df07b4a619640b389e98d30ffe` |

> 资产为已验证的 `1.0.8.4profix6` 构建，发布时未重建；构建产物原名与 Release
> 资产名一致。**版本口径**：Release tag 为 `v1.0.8.4profix6`，Deb 内部包版本
> 为 `1.0.8.4profix6`，安装后 `dpkg-query` 显示 `1.0.8.4profix6` 属预期。

### 验证

- **软件**：Humble（124）/ Jazzy（121）ARM64 Release 全目标真实编译 PASS；
  `test_teleop_arm_gate`、`test_rtudp_receiver`、`test_pro_hook_policy`
  双平台 3/3 PASS；真实 `controller_udp` loopback 测试双平台 7/7 PASS
  （legacy、160/180、170+s=1.0、骨架、re-anchor、`off_user_height`、互逆反馈）；
  RTUDP 745/897 回归 PASS。
- **包**：相对 fix5 文件列表仅新增
  `include/marvin_teleop/pro_hook_policy.hpp`；`control` 仅 Version 不同；
  `controller_udp` / `teleop_manager` 与构建二进制 SHA 一致；AArch64；
  RUNPATH 已移除；依赖闭包检查通过。
- **安装**：NOT_RUN（未安装到 100/121/现场）。
- **实机**：NOT_RUN（160/180、hook、骨架伸展、Fullbody Off 身高需现场验收）。
  软件 PASS 不等同于实机 PASS。

### 注意事项

- 共享控制器场景下，同一时间只允许一台主机运行 Robot/Teleop。
- 旧回放包若无夹爪命令 topic，仍走反馈兼容路径，可能出现过度闭合；建议使用
  包含命令 topic 的新包。
- Core Deb 只覆盖 Core；UI / Camera / Tool 按各自交付安装，不要混装不配套的
  旧包。
- 本 Release 只有 ARM64 资产；AMD64 统一 Core 请使用 `v1.1.7.7`。
- 升级前备份配置与当前 Deb；回滚使用上一稳定版本 Deb。
- VR APK：`v1.1.1.0`（897 字节）与 `v1.1.0.2`/`v1.1.0.3`（745 字节）均兼容；
  若按键无响应，先确认 APK 版本与 Core 版本。
- `off_user_height` 在当前 Pro 维护线通过 Teleop launch 参数提供（默认 1.65），
  不是 Backend/UI 字段。
- 增量模式 `incremental_scale` 仍作用于接管后位移，并与骨架动态 scale 叠加；
  默认保持 fix4 的 1.1。若希望严格按骨架比例跟随，可设为 1.0。
- `control/Elbow_left/right` 现在发布 retargeting 后的肘部位置；TeleopManager
  的肘部订阅当前为注释状态，不影响控制。
- 1177 的 `tracking_base_link` 双静态 TF 修复不适用于本线：1084pro Pro URDF
  只有一条 `z=-0.1` TF，不存在双节点 latch 不同值的问题。
- 头显场景 `RobotArmModel` 相对 marker 的固定 prefab 偏移仍可能存在，属于
  头显场景/APK 量；Core 反馈只能整体移动 marker 与模型，不能消除相对偏移。

### 发布说明

- 本 Release 在 `KernelMind_Apex_Deb` 创建，Deb 作为 release assets；源码在
  `Apex_Deploy` 的 `fix/1084profix6-pro-height-retarget`，commit
  `2715f9357c3c8ae4198d71789a5db9f58501d225`，annotated tag
  `v1.0.8.4profix6`（tag object `790fe063b62cda4916a23df781a45d8834f0a844`）。
  两者分开记录，不把源码 tag 当作产品 Release。
- 2026-12-14 用户明确授权发布 fix6 Release。

---

## English

- Status: Published (2026-12-14)
- Release tag: `v1.0.8.4profix6`
- Baseline: `v1.0.8.4pro` (cumulative fix1–fix5; previous fix package `v1.0.8.4profix5`)
- Platforms: ARM64 (Tianzhun Orin / Ubuntu 22.04 / ROS 2 Humble; Lingjing Thor / Ubuntu 24.04 / ROS 2 Jazzy)
- Pro-only Core maintenance package; the Gento line is not included. The unified Gento/Pro Core remains `v1.1.7.7`.

### Pro line: v1.0.8.4profix5 → v1.0.8.4profix6

- **Height and absolute ghost calibration**: body-relative mapping
  `torso = 0.66 × user_height`, input `z = position_scale × (pz − torso) + base_height`,
  feedback `z = (EEF_z − base_height) / position_scale + torso`; corrected the
  160/180 cm direction (taller operator renders higher) and absolute height
  (`base_height` 1.133); `position_scale` no longer amplifies the vertical offset.
- **Fullbody Off**: new `off_user_height` (0.5–2.5 m, default 1.65) used when no
  9004 height is available.
- **Pro skeleton retargeting**: Meta 9004 skeleton plus 9000/9001 hands; per-side
  `arm = |torso−elbow| + |elbow−hand|` and
  `scale = robot_arm_length / (arm × operator_arm_gain)`, clamped to `[0.5, 1.6]`;
  `operator_arm_gain` 1.1; re-anchors on VR reconnect, body loss or operator height
  change (>5 cm); freezes the reference while both grips are released; falls back
  to the height formula after 1 s without 9004 samples.
- **Hook alignment**: Pro absolute-mode hook threshold changed from 0.1 to
  **0.15** to match the Meta green light; incremental mode keeps its 1.0 m window.
- Also: UDP ports are now parameters (defaults 9000/9001/9004/9002/9003/8888
  unchanged); `control/Elbow_left/right` now publishes retargeted elbow positions.

### Common notes

- This Release contains the Pro Core Deb only; UI, headset APK, Camera and Tool
  are independent components installed from their own Releases.
- No Gento-line changes; `v1.1.7.7` remains the unified Gento/Pro Core.
- Source lives on a dedicated Pro maintenance branch in `Apex_Deploy`, separate
  from the unified Core branches.

### Companion versions

| Component | Version / requirement | Where to get it |
|---|---|---|
| **Pro Core** | `v1.0.8.4profix6` (internal package version `1.0.8.4profix6`) | Assets of this Release |
| **Common Runtime (ARM64)** | Same as the existing 1.0.8.4pro environment (Humble/Jazzy) | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages) |
| **Common Runtime (AMD64)** | Not applicable (this Release is ARM64-only; see `v1.1.7.7` for AMD64 unified Core) | — |
| **MarvinSDK** | `100343014` (existing field environment) | With the field Core environment |
| **Gento SDK** | Not applicable (the Pro line uses MarvinSDK) | — |
| **Camera Deb** | Independent component; current field version | [Apex_Camera_Deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex_Camera_Deb/releases) |
| **Camera Runtime (Orin / Thor)** | Matches the Camera Deb | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages) |
| **Apex Tool** | Independent component | [Apex-tool-deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex-tool-deb/releases) |
| **Apex UI** | `v1.1.7.3` (install a newer UI from its own Release if the site uses one) | [KernelMind_Apex_Web_Deb Releases](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Web_Deb/releases) |
| **VR headset APK** | `v1.1.1.0` (897-byte frame, adds elbows) or `v1.1.0.2` / `v1.1.0.3` (745-byte frame) | [KernelMind_Apex_VR_Apk Releases](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_VR_Apk/releases) · [km_teleop_openxr Releases](https://github.com/Gento-Teleoperation-Apex/km_teleop_openxr/releases) |

### Installation and upgrade

See the [installation and upgrade guide](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Deb/blob/main/docs/GENTO_INSTALLATION_v1.0.8.4profix6.md).

Finish recording, replay and teleoperation and stop the relevant modules before
upgrading; save and apply the configuration, then resume. Select the Humble or
Jazzy asset for the host; do not mix distributions. With a shared controller,
only one host may run Robot/Teleop at a time. Back up the configuration and the
current Deb; roll back with the previous stable (fix5) Deb.

### Companion module install order

Core → Camera → Tool → UI → VR APK → Apply/restart → field acceptance.

### Release assets

| Architecture | Asset | Size | SHA256 |
|---|---|---|---|
| ARM64 (Humble) | `kernelmind-apex_1.0.8.4profix6_humble_arm64.deb` | 346,484,274 B | `a8003e4121a8afdeb2e7802b25a2787bd35b8b2522cc942dede85d390e899fab` |
| ARM64 (Jazzy) | `kernelmind-apex_1.0.8.4profix6_jazzy_arm64.deb` | 379,548,408 B | `a73e1a35e0f94666ec7504d9359d269e523d14df07b4a619640b389e98d30ffe` |

> Assets are the verified `1.0.8.4profix6` builds; they were not rebuilt for
> publication. Build artifact names match the Release asset names. **Version
> convention**: Release tag `v1.0.8.4profix6`, internal package version
> `1.0.8.4profix6`; `dpkg-query` shows `1.0.8.4profix6` as expected.

### Verification

- **Software**: ARM64 Release full-target builds PASS on Humble (124) and Jazzy
  (121); `test_teleop_arm_gate`, `test_rtudp_receiver`, `test_pro_hook_policy`
  3/3 PASS on both; real `controller_udp` loopback 7/7 PASS on both (legacy,
  160/180, 170+s=1.0, skeleton, re-anchor, `off_user_height`, inverse
  input/feedback); RTUDP 745/897 regression PASS.
- **Package**: compared with fix5, the only added path is
  `include/marvin_teleop/pro_hook_policy.hpp`; `control` differs only in
  Version; `controller_udp` / `teleop_manager` SHA matches the build binaries;
  AArch64; RUNPATH removed; dependency closure checked.
- **Installation**: NOT_RUN (not installed on 100/121 or any field host).
- **Physical**: NOT_RUN (160/180, hook, skeleton extension and Fullbody Off
  height require field acceptance). Software PASS is not physical PASS.

### Notes

- With a shared controller, only one host may run Robot/Teleop at a time.
- Old replay bags without a gripper command topic may still over-close; use new
  bags that contain the command topic.
- The Core Deb covers Core only; install UI / Camera / Tool separately.
- This Release has ARM64 assets only; use `v1.1.7.7` for AMD64 unified Core.
- Back up the configuration and current Deb before upgrading; roll back with the
  previous stable Deb.
- VR APK: both `v1.1.1.0` (897-byte) and `v1.1.0.2`/`v1.1.0.3` (745-byte) are
  supported. If buttons do not respond, check the APK and Core versions.
- `off_user_height` is a Teleop launch parameter in this Pro maintenance line
  (default 1.65), not a Backend/UI field.
- In incremental mode, `incremental_scale` still scales post-hook translation
  and stacks with the skeleton dynamic scale; the default stays at fix4's 1.1.
  Set it to 1.0 for a strict skeleton-ratio follow.
- `control/Elbow_left/right` now publishes retargeted elbow positions; the
  TeleopManager elbow subscription is currently commented out, so control is
  unaffected.
- The 1177 `tracking_base_link` double-static-TF fix does not apply here: the
  1084pro Pro URDF has a single `z=-0.1` TF, so there is no dual-node latch.
- The headset scene's fixed `RobotArmModel`-to-marker prefab offset may remain;
  it is a headset scene/APK quantity. Core feedback moves the marker and model
  together and cannot remove the relative offset.

### Publication notes

- Created in `KernelMind_Apex_Deb` with the Debs as release assets. Source lives
  in `Apex_Deploy` on `fix/1084profix6-pro-height-retarget`, commit
  `2715f9357c3c8ae4198d71789a5db9f58501d225`, annotated tag
  `v1.0.8.4profix6` (tag object `790fe063b62cda4916a23df781a45d8834f0a844`).
  The two identities are recorded separately.
- Published after explicit user authorization on 2026-12-14.
