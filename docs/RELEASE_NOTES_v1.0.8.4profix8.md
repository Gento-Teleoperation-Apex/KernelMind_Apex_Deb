# Pro 专用遥操系统 v1.0.8.4profix8 — Release Notes

[中文](#中文) · [English](#english)

## 中文

状态：草稿，等待最终发布确认｜日期：2026-12-14｜产品版本：`v1.0.8.4profix8`｜Release tag：`v1.0.8.4profix8-r2`｜基线：`v1.0.8.4profix7`｜平台：ARM64（Orin Humble / Thor Jazzy）。Gento/Pro 统一 Core 继续使用 `v1.1.7.7`，本 Release 不替代它。

> 标签说明：上一轮草稿已推送 `v1.0.8.4profix8` 源码标签。本轮修正不改写旧标签，使用新的 annotated 标签 `v1.0.8.4profix8-r2`；Deb 内部版本和产品版本仍为 `1.0.8.4profix8`。

### 从 fix7 升级

- **Robot 持久配置**。原版 1.1.7.6 系统配置页可读取、校验、保存、应用、查看历史和回滚当前 Pro 机型的 `robot_ip`、左右臂 7 关节 K/D 和左右末端动力学 10 项。停止 Robot 与 Teleop 后 Apply，再启动 Robot。未编辑时不覆盖安装 YAML 的默认值。
- **录制持久配置**。新增 `storage.bag_storage_root`、`recording.pro.allowed_topics` 和 `global_topics`。停止 Teleop 后 Apply，下次启动使用新目录和白名单。切换目录不移动旧数据；跨挂载点时 Backend 回放列表需维护窗口重建容器。
- **1084 部署修正：Camera / Tool 内置适配**。1084 Pro 实际只安装本主 Deb 和独立旧 `kernelmind-apex-tool`，二者都没有外部 manifest。Camera 由主 Deb 内置的 `gmsl_quadcam` 提供，内置适配器直接读写真实 `quad_quickview.yaml`（槽位、mosaic、WebRTC、MJPEG、recovery），Apply 后用 `apex-camera.service` 重启生效。Tool 按旧包 `tools.json` 的真实类型（`dm`/`zy`/`none`）写入 `/etc/apex/apex.env` 的 `APEX_TOOL_TYPE`，并读写旧包 `dm_gripper.yaml` 的 CAN/电机/增益/限位字段；旧的 `kernelmind-apex-tool` 未安装时只降级 Tool 标签。外部 manifest 存在时外部 Provider 优先，内置适配器不重复注册；不要求另装 Camera Deb，也不把旧 Tool 驱动合入主包。
- **通用模块网关**。Core 新增 `/api/v1/module-configs` 发现和 `/api/v1/modules/{camera,tool}/config…` 通用网关。外部 Provider 的字段、文件、历史和生命周期仍由其自身所有；未安装的模块只隐藏对应标签，不阻断系统页或另一个模块，也不复制其配置。
- **fix7 保留**。八项 Teleop 字段、历史与回滚保留。首次读取把 fix7 的模型 JSON 一次性迁移到 schema 2 的 `config.json`，旧文件原字节保留并复制到 `migrations/fix7/`。独立 `apex-blackbox.service` 未改动。
- **应用边界**。Core 与内置 Camera/Tool 适配器的 Apply 只写入“下次启动读取”的文件，不启动、停止或重启任何模块，不使能、不切模式、不发运动指令；模块页显示待重启，由操作者在既有模块控制中重启对应服务。写请求沿用可信控制网与 Origin 校验；`APEX_CONFIG_ALLOW_UNSECURED_WRITES=1` 时免令牌，否则要求 `X-Apex-Config-Token`。

### 配套版本

| 组件 | 版本 / 要求 | 获取入口 |
|---|---|---|
| **Pro Core** | `v1.0.8.4profix8`（内部包版本 `1.0.8.4profix8`） | 本 Release 资产 |
| **Common Runtime（ARM64）** | 与现有 1.0.8.4pro 环境一致（Humble/Jazzy） | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages) |
| **Common Runtime（AMD64）** | 不适用（本 Release 仅 ARM64；AMD64 统一 Core 见 `v1.1.7.7`） | — |
| **MarvinSDK** | `100343014`（现场现有环境） | 随现场 Core 环境 |
| **Gento SDK** | 不适用（Pro 线使用 MarvinSDK） | — |
| **Camera Deb** | 1084 主场景不需要另装；主 Deb 内置 `gmsl_quadcam` 与 `quad_quickview.yaml`。外部 Camera Provider（Orin `1.3.4+startapi.6`、Thor `1.3.3-video-lan.autovr.20261130.rc1`）仅作共存兼容参考 | [Apex_Camera_Deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex_Camera_Deb/releases) |
| **Camera Runtime（Orin / Thor）** | 使用外部 Camera Provider 时才需要，与其 Deb 配套 | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages) |
| **Apex Tool（旧包）** | 1084 使用独立旧 `kernelmind-apex-tool`（DM/ZY）；本轮以 1.0.7.1 参考包验证 `tools.json`、`APEX_TOOL_TYPE` 与 `dm_gripper.yaml`。未安装时只降级 Tool 标签 | 现场旧包或 [Apex-tool-deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex-tool-deb/releases) |
| **Apex Tool（新 gento 包）** | 独立 `gento-apex-tool` `2.0.1`（DM/ZY/Wuji/Wuji2/XHAND 类型）仅作外部 manifest 兼容参考，不能替代旧包验收 | [Apex-tool-deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex-tool-deb/releases) |
| **Apex UI** | `v1.1.7.6`（原版配置客户端协议已验证） | [KernelMind_Apex_Web_Deb Releases](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Web_Deb/releases) |
| **VR 头显 APK** | `v1.1.1.0`（897 字节）或 `v1.1.0.2` / `v1.1.0.3`（745 字节）均兼容 | [KernelMind_Apex_VR_Apk Releases](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_VR_Apk/releases) · [km_teleop_openxr Releases](https://github.com/Gento-Teleoperation-Apex/km_teleop_openxr/releases) |

### 安装与升级

[安装、校验与回退步骤](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Deb/blob/v1.0.8.4profix8-r2/docs/GENTO_INSTALLATION_v1.0.8.4profix8.md)。先停止录制、回放、遥操及相关模块，备份旧 Deb、`/etc/apex`、`/var/lib/apex/pro-teleop`、`/var/lib/apex/module-config` 和手改的 YAML/launch。使用与 ROS 版本匹配的包，避免与 Unified Core 共用安装目录。按 Core → Camera → Tool → UI → VR APK 的顺序恢复。

### 资产与验证

| 架构 | 文件 | 大小 | SHA256 |
|---|---|---:|---|
| ARM64 / Humble | `kernelmind-apex_1.0.8.4profix8_humble_arm64.deb` | 346,675,772 B | `17be7b57fdae39666b530a6f3b57b4b6174f8ce0596ab540eb580315875629e7` |
| ARM64 / Jazzy | `kernelmind-apex_1.0.8.4profix8_jazzy_arm64.deb` | 379,726,430 B | `fc2d8f50b12b6def4324f3cd0826f3283d90fe478173792593932dcbd7eb4555` |

原始构建文件按原名发布，附 `SHA256SUMS`。Deb 内部版本 `1.0.8.4profix8`。复用经校验的 fix7 链路（控制程序、黑匣子二进制、镜像基础层），更新 Backend Python、宿主代理、启动文件和离线镜像增量层。

- **软件/包**：Backend 66 项（新增 5 项内置适配器测试）、打包 14 项通过。两种 ARM64 包的文件差异限定在 24 个预期文件，黑匣子二进制哈希不变。
- **Humble 与 Jazzy 隔离验收**：原版 1.1.7.6 配置客户端完成 schema 2 读取、校验、保存、应用、重读、历史与回滚；模块网关经真实宿主代理完成发现、读取、schema、readiness、保存与缺失 Provider 隔离；启动解析确认 `robot_ip`、K/D、末端参数、Teleop 八项、录制目录与白名单进入真实节点参数；fix7 迁移保留值和旧文件；两平台各完成一次真实 MCAP，仅白名单话题落盘到配置目录。
- **内置 Camera/Tool 专项**：无外部 manifest 时发现内置 camera/tool；真实 fix7 `quad_quickview.yaml` 经保存、Apply、回读、回滚后交给 `quad_csi_quickview.launch.py`，确认槽位 source/flip、mosaic fps、深度源、recovery 进入真实参数；旧 `kernelmind-apex-tool` 1.0.7.1 参考包的 `tools.json` 类型、`APEX_TOOL_TYPE` 与 `dm_gripper.yaml` 写入后交给 `tool.launch.py`，确认实际 launch 选择；其他 env 行和未声明 YAML 键保留；旧包缺失只降级 Tool。Humble/Jazzy 均通过。
- **真实 Provider 只读**：100 的 Camera `1.3.4+startapi.6`、Tool `2.0.1`，121 的 Camera `1.3.3-video-lan.autovr.20261130.rc1`；121 未注册 Tool Provider，网关只降级 Tool 标签。外部 manifest 存在时内置适配器不重复注册。
- **未执行**：100/121 安装或覆盖、生产模块启停、真实 Camera/Tool 的保存/应用（会重启生产模块）、真实桌面 UI 点击渲染、Robot 节点实机连接与运动、整机断电。软件 PASS 不等于现场或实机 PASS。
- 源码：Apex_Deploy `714c1ce`（annotated tag `v1.0.8.4profix8-r2`，解引用 `714c1ce`），Apex_backend `57825c8`。上一轮草稿的 `v1.0.8.4profix8` 标签未移动。

### 注意事项

- 共享控制器同一时间只允许一台主机运行 Robot/Teleop。
- 回放旧 bag 的兼容逻辑未改变；存储根切换只影响后续录制。
- 本 Release 是 Pro Core 维护版，不是全部 P01–P08、全机型或稳定版资格。
- 旧 FAIL、Known Issues 和历史证据保持原状。

## English

Status: draft, awaiting final publication confirmation · Date: 2026-12-14 · Product version: `v1.0.8.4profix8` · Release tag: `v1.0.8.4profix8-r2` · Baseline: `v1.0.8.4profix7` · Platform: ARM64 (Orin Humble / Thor Jazzy). The unified Gento/Pro Core remains `v1.1.7.7`; this Release does not replace it.

> Tag note: the previous draft pushed the `v1.0.8.4profix8` source tag. This correction does not rewrite that tag; it uses a new annotated tag `v1.0.8.4profix8-r2`. The Deb internal version and product version remain `1.0.8.4profix8`.

### Changes since fix7

- **Persistent Robot configuration.** The original 1.1.7.6 system page reads, validates, saves, applies, lists and rolls back the current Pro model's `robot_ip`, left/right seven-joint K/D and left/right ten-value tool dynamics. Stop Robot and Teleop, Apply, then start Robot. Installed YAML defaults are not overridden until the operator edits and applies the section.
- **Persistent recording configuration.** Adds `storage.bag_storage_root`, `recording.pro.allowed_topics` and `global_topics`. Stop Teleop, Apply, then restart Teleop. Changing the root does not move old data; crossing a container mount needs a maintenance-window Backend recreate for replay listing.
- **1084 deployment correction: built-in Camera / Tool adapters.** The actual 1084 Pro deployment installs only this base Deb and the separate legacy `kernelmind-apex-tool`; neither has an external manifest. Camera comes from the base Deb's `gmsl_quadcam`, and the built-in adapter reads/writes the real `quad_quickview.yaml` (slots, mosaic, WebRTC, MJPEG, recovery); restart `apex-camera.service` after Apply. Tool uses the legacy package's real `tools.json` types (`dm`/`zy`/`none`), writes `APEX_TOOL_TYPE` in `/etc/apex/apex.env`, and reads/writes the legacy `dm_gripper.yaml` CAN/motor/gain/limit fields. When the legacy `kernelmind-apex-tool` is absent, only the Tool tab degrades. External manifests remain authoritative and suppress the built-in entry. No extra Camera Deb is required and the legacy Tool driver is not merged into the base package.
- **Generic module gateway.** Core adds `/api/v1/module-configs` discovery and the generic `/api/v1/modules/{camera,tool}/config…` gateway. External providers keep ownership of their fields, files, history and lifecycle. A missing module hides only its tab; it does not block the system page or the other module and is never copied into Core.
- **fix7 preserved.** The eight Teleop fields, history and rollback remain. The first read migrates the fix7 model JSON once into schema-2 `config.json`; the old bytes are preserved and copied to `migrations/fix7/`. The independent `apex-blackbox.service` is unchanged.
- **Apply boundary.** Core and the built-in Camera/Tool adapters only write the next-start files atomically. They never start, stop or restart a module, enable motion, change mode or send a command; the module page shows pending restart and the operator restarts the owning service in the existing controls. Writes keep the trusted-LAN and Origin checks; `APEX_CONFIG_ALLOW_UNSECURED_WRITES=1` removes the token requirement, otherwise `X-Apex-Config-Token` is required.

### Companion components

| Component | Version / requirement | Where to get it |
|---|---|---|
| **Pro Core** | `v1.0.8.4profix8` (internal package version `1.0.8.4profix8`) | Assets of this Release |
| **Common Runtime (ARM64)** | Same as the existing 1.0.8.4pro environment (Humble/Jazzy) | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages) |
| **Common Runtime (AMD64)** | Not applicable (this Release is ARM64-only; see `v1.1.7.7`) | — |
| **MarvinSDK** | `100343014` (existing field environment) | With the field Core environment |
| **Gento SDK** | Not applicable (the Pro line uses MarvinSDK) | — |
| **Camera Deb** | Not required for the primary 1084 scenario; the base Deb ships `gmsl_quadcam` and `quad_quickview.yaml`. External Camera providers (Orin `1.3.4+startapi.6`, Thor `1.3.3-video-lan.autovr.20261130.rc1`) are coexistence references only | [Apex_Camera_Deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex_Camera_Deb/releases) |
| **Camera Runtime (Orin / Thor)** | Needed only with an external Camera provider, matched to its Deb | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages) |
| **Apex Tool (legacy)** | The 1084 deployment uses the separate legacy `kernelmind-apex-tool` (DM/ZY); this round validated `tools.json`, `APEX_TOOL_TYPE` and `dm_gripper.yaml` with the 1.0.7.1 reference package. Absence degrades only the Tool tab | Field package or [Apex-tool-deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex-tool-deb/releases) |
| **Apex Tool (new gento)** | Independent `gento-apex-tool` `2.0.1` (DM/ZY/Wuji/Wuji2/XHAND types) is an external-manifest compatibility reference only; it does not replace legacy-package acceptance | [Apex-tool-deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex-tool-deb/releases) |
| **Apex UI** | `v1.1.7.6` (original configuration client protocol verified) | [KernelMind_Apex_Web_Deb Releases](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Web_Deb/releases) |
| **VR headset APK** | `v1.1.1.0` (897-byte) or `v1.1.0.2` / `v1.1.0.3` (745-byte) | [KernelMind_Apex_VR_Apk Releases](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_VR_Apk/releases) · [km_teleop_openxr Releases](https://github.com/Gento-Teleoperation-Apex/km_teleop_openxr/releases) |

### Installation and upgrade

[Installation, verification and rollback](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Deb/blob/v1.0.8.4profix8-r2/docs/GENTO_INSTALLATION_v1.0.8.4profix8.md). Stop recording, playback, Teleop and related modules. Back up the previous Deb, `/etc/apex`, `/var/lib/apex/pro-teleop`, `/var/lib/apex/module-config` and local YAML/launch edits. Match the ROS distribution and avoid installing over Unified Core. Restore components in order Core → Camera → Tool → UI → VR APK.

### Assets and verification

| Architecture | File | Size | SHA256 |
|---|---|---:|---|
| ARM64 / Humble | `kernelmind-apex_1.0.8.4profix8_humble_arm64.deb` | 346,675,772 B | `17be7b57fdae39666b530a6f3b57b4b6174f8ce0596ab540eb580315875629e7` |
| ARM64 / Jazzy | `kernelmind-apex_1.0.8.4profix8_jazzy_arm64.deb` | 379,726,430 B | `fc2d8f50b12b6def4324f3cd0826f3283d90fe478173792593932dcbd7eb4555` |

Original build filenames are preserved with `SHA256SUMS`. The internal package version is `1.0.8.4profix8`. Verified fix7 control binaries, blackbox binary and base image layers are reused with updated Backend Python, host helper, launch files and an offline image delta layer.

- **Software/packages**: 66 Backend tests (5 new built-in adapter tests) and 14 packaging tests passed. Both ARM64 packages differ in exactly 24 expected files; the blackbox binary hash is unchanged.
- **Isolated Humble and Jazzy**: the original 1.1.7.6 configuration client completed schema-2 read, validate, save, apply, re-read, history and rollback; the module gateway completed discovery, read, schema, readiness, save and missing-provider isolation through the real host helper; launch parsing confirmed `robot_ip`, K/D, tool parameters, the eight Teleop values, recorder directory and whitelist reach the real node parameters; fix7 migration preserved values and old files; each platform produced a real MCAP containing only allowlisted topics under the configured root.
- **Built-in Camera/Tool**: with no external manifest, the built-in camera/tool entries are discovered; the real fix7 `quad_quickview.yaml` was saved, applied, read back and rolled back, then consumed by `quad_csi_quickview.launch.py`, confirming slot source/flip, mosaic fps, depth source and recovery reach the real parameters; the legacy `kernelmind-apex-tool` 1.0.7.1 reference package's `tools.json` types, `APEX_TOOL_TYPE` and `dm_gripper.yaml` writes were consumed by `tool.launch.py`, confirming the real launch selection; other env lines and unmanaged YAML keys were preserved; a missing legacy package degrades only Tool. Both Humble and Jazzy passed.
- **Real providers, read-only**: Camera `1.3.4+startapi.6` and Tool `2.0.1` on 100; Camera `1.3.3-video-lan.autovr.20261130.rc1` on 121. 121 has no Tool provider; only the Tool tab degrades. An external manifest suppresses the built-in entry.
- **Not executed**: install or overwrite on 100/121, production module start/stop, real Camera/Tool save/apply (would restart production modules), full desktop UI click-through, live Robot connection/motion, full power loss. Software PASS is not field or physical PASS.
- Source: Apex_Deploy `714c1ce` (annotated tag `v1.0.8.4profix8-r2`, dereferences to `714c1ce`), Apex_backend `57825c8`. The previous draft `v1.0.8.4profix8` tag was not moved.

### Notes

- Only one host may run Robot/Teleop on a shared controller at a time.
- Old bag replay compatibility is unchanged; a storage-root change affects future recordings only.
- This is a Pro Core maintenance release, not full P01–P08, all-model or stable-release qualification.
- Historical FAILs, Known Issues and evidence remain unchanged.
