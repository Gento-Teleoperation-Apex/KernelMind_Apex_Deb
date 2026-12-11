# Gento / Pro 统一 Core v1.1.7.7 — Installation & Upgrade Guide

[中文](#中文) | [English](#english)

---

## 中文

### Gento / Pro 统一 Core v1.1.7.7 — 安装与升级说明

- 状态：已发布（2026-12-11）
- 适用 Release：`KernelMind_Apex_Deb` `v1.1.7.7`
- Core 版本：已验收的 rc.6 构建
  - ARM64：`1.1.7.7-unified-rc.6`
  - AMD64：`1.1.7.7-unified-amd64-rc.6`

#### 1. 资产

| 平台 | 资产 | 大小 | SHA256 |
|---|---|---|---|
| Jetson Orin / Thor（ARM64） | `Gento-Teleoperation-Apex_v1.1.7.7_humble_arm64.deb` | 309,950,152 B | `bf2d8767edb869525916270e63dee60ee7cb8422ad2da39cf083a73a3d7d422b` |
| x86_64（AMD64） | `Gento-Teleoperation-Apex_v1.1.7.7_humble_amd64.deb` | 310,330,664 B | `057a680a332a3a6ea86327803b75b79656d456fc659252c439d9e74af3fedf46` |

核心 Deb 已内置配套 Common Runtime 与 Gento SDK，无需单独安装 SDK。
UI、Camera、Tool 是独立组件，不包含在本 Core Deb 中。

#### 2. 配套组件

| 组件 | 版本 / 要求 | 获取入口 |
|---|---|---|
| Common Runtime（ARM64） | `v1.0.4`，ABI `humble-r2` | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages/container/teleoperation-apex-runtime/1407924047?tag=1.0.4) |
| Common Runtime（AMD64） | `v1.0.5` | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages) |
| Gento SDK | `v4.7.1`（随 Core 安装） | 本 Core Deb 内置 |
| Camera Deb | `v1.3.3` | [Apex_Camera_Deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex_Camera_Deb/releases) |
| Camera Runtime（Orin） | `1.0.0-orin-cuda12` | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages/container/teleoperation-apex-camera/1407924750?tag=1.0.0-orin-cuda12) |
| Camera Runtime（Thor） | `1.0.0-thor-cuda13` | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages/container/teleoperation-apex-camera/1408159699?tag=1.0.0-thor-cuda13) |
| Apex Tool | `v2.0.1` | [Apex-tool-deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex-tool-deb/releases) |
| Apex UI | `v1.1.7.3`（或更新的独立 Release） | [KernelMind_Apex_Web_Deb Releases](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Web_Deb/releases) |
| VR 头显 APK | `v1.1.1.0`（897 字节）或 `v1.1.0.3`（745 字节），两者均兼容 | [KernelMind_Apex_VR_Apk Releases](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_VR_Apk/releases) |

#### 3. 安装前检查

```bash
# 当前版本 / 活动 release
dpkg-query -W -f='${Version}\n' gento-apex
readlink -f /opt/kernelmind/apex/current

# 备份配置和当前环境
sudo cp -a ~/.tj_config/apex-beta ~/apex_config_backup_$(date +%Y%m%d-%H%M%S)
sudo cp -a /etc/apex/apex.env ~/apex_env_backup_$(date +%Y%m%d-%H%M%S)
```

- 机器人静止、急停可触及、控制源唯一。
- 共享控制器时，同一时间只允许一台主机运行 Robot/Teleop。
- 建议在维护窗口内停止 Robot/Teleop/Tool 后安装 Core。
- AMD64：确认配置中的 DDS 接口（如 `enp108s0`）已插线并 UP：
  ```bash
  ip -o -4 addr show <interface>
  grep APEX_CYCLONEDDS_INTERFACE /etc/apex/apex.env
  ```
  接口不可用会导致 Backend smoke 失败并自动回滚。

#### 4. 安装/升级

ARM64（Jetson Orin / Thor）：

```bash
sudo apt install ./Gento-Teleoperation-Apex_v1.1.7.7_humble_arm64.deb
# 或
sudo dpkg -i Gento-Teleoperation-Apex_v1.1.7.7_humble_arm64.deb
sudo apt install -f   # 如有依赖
```

AMD64（x86_64）：

```bash
sudo apt install ./Gento-Teleoperation-Apex_v1.1.7.7_humble_amd64.deb
```

安装后按模块管理方式启动 Backend/Robot/Teleop/Tool。使用 Tool overlay 的现场，
通过 systemd 管理：

```bash
sudo systemctl status apex-tool-overlay.service
sudo systemctl start apex-tool-overlay.service
```

不要用 `docker stop apex-tool-module` 代替 systemd 管理，否则会杀死 overlay 主进程。
若升级后 Tool 服务仍指向旧 release 路径而失败，重启
`apex-tool-overlay.service` 即可。

#### 5. 安装后核验

```bash
# 包身份
dpkg-query -W -f='${db:Status-Status} ${Version}\n' gento-apex
readlink -f /opt/kernelmind/apex/current

# Backend/模块健康
curl -fsS http://127.0.0.1:8080/api/v1/system/health
curl -fsS http://127.0.0.1:8080/api/v1/robot/status
```

期望：活动 release 指向本次安装的版本；Backend 健康；机器人、遥操、Tool
按现场配置处于预期运行状态，配置 revision 与安装前一致或按现场重新 Apply。

RTUDP 按键（老/新 APK 都可用）：

```bash
ros2 topic echo --qos-reliability best_effort /tj/control/buttonX
```

按头显 X/Y/A/B 时应看到对应 Bool 翻转；若头显 APK 为 v1.1.1.0 或更高，
Core 应为 rc.6 及以上。

#### 6. 回滚

```bash
# 停止 Robot/Teleop（按现场方式）
sudo dpkg -i <上一稳定版本 Deb>
readlink -f /opt/kernelmind/apex/current
```

配置备份在 `~/apex_config_backup_*`；不要删除旧 release 与旧 Deb，直到验收完成。

#### 7. 注意

- Core Deb 只覆盖 Core；UI/Camera/Tool 需按各自交付安装，不要混装不配套的旧包。
- 夹爪回放修复只对回放了 `gripperValue` 命令 topic 的 bag 生效；
  旧 bag 的反馈兼容路径仍可能过闭合。
- 共享控制器时不要同时运行多台主机的 Robot/Teleop，避免控制器抢占。
- 本 Release 采用 A 方案：资产是已验收的 rc.6 构建，
  `dpkg-query` 会显示 `1.1.7.7-unified-rc.6` / `1.1.7.7-unified-amd64-rc.6`；
  Release tag 为 `v1.1.7.7`，不重建、不改包内容。

---

## English

### Gento / Pro Unified Core v1.1.7.7 — Installation and Upgrade Guide

- Status: Published (2026-12-11)
- Applies to: `KernelMind_Apex_Deb` `v1.1.7.7`
- Core version: accepted rc.6 builds
  - ARM64: `1.1.7.7-unified-rc.6`
  - AMD64: `1.1.7.7-unified-amd64-rc.6`

#### 1. Assets

| Platform | Asset | Size | SHA256 |
|---|---|---|---|
| Jetson Orin / Thor (ARM64) | `Gento-Teleoperation-Apex_v1.1.7.7_humble_arm64.deb` | 309,950,152 B | `bf2d8767edb869525916270e63dee60ee7cb8422ad2da39cf083a73a3d7d422b` |
| x86_64 (AMD64) | `Gento-Teleoperation-Apex_v1.1.7.7_humble_amd64.deb` | 310,330,664 B | `057a680a332a3a6ea86327803b75b79656d456fc659252c439d9e74af3fedf46` |

The Core Deb carries the matching Common Runtime and Gento SDK; no separate SDK
installation is required. UI, Camera and Tool are independent components and are
not included in this Core Deb.

#### 2. Companion components

| Component | Version / requirement | Where to get it |
|---|---|---|
| Common Runtime (ARM64) | `v1.0.4`, ABI `humble-r2` | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages/container/teleoperation-apex-runtime/1407924047?tag=1.0.4) |
| Common Runtime (AMD64) | `v1.0.5` | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages) |
| Gento SDK | `v4.7.1` (bundled) | This Core Deb |
| Camera Deb | `v1.3.3` | [Apex_Camera_Deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex_Camera_Deb/releases) |
| Camera Runtime (Orin) | `1.0.0-orin-cuda12` | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages/container/teleoperation-apex-camera/1407924750?tag=1.0.0-orin-cuda12) |
| Camera Runtime (Thor) | `1.0.0-thor-cuda13` | [GitHub Packages](https://github.com/orgs/Gento-Teleoperation-Apex/packages/container/teleoperation-apex-camera/1408159699?tag=1.0.0-thor-cuda13) |
| Apex Tool | `v2.0.1` | [Apex-tool-deb Releases](https://github.com/Gento-Teleoperation-Apex/Apex-tool-deb/releases) |
| Apex UI | `v1.1.7.3` (or newer from its own release) | [KernelMind_Apex_Web_Deb Releases](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Web_Deb/releases) |
| VR headset APK | `v1.1.1.0` (897-byte) or `v1.1.0.3` (745-byte); both supported | [KernelMind_Apex_VR_Apk Releases](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_VR_Apk/releases) |

#### 3. Pre-installation checks

```bash
dpkg-query -W -f='${Version}\n' gento-apex
readlink -f /opt/kernelmind/apex/current

sudo cp -a ~/.tj_config/apex-beta ~/apex_config_backup_$(date +%Y%m%d-%H%M%S)
sudo cp -a /etc/apex/apex.env ~/apex_env_backup_$(date +%Y%m%d-%H%M%S)
```

- Robot at rest, emergency stop reachable, single control source.
- With a shared controller, only one host may run Robot/Teleop at a time.
- Stop Robot/Teleop/Tool in a maintenance window before installing Core.
- AMD64: confirm the configured DDS interface (e.g. `enp108s0`) is cabled and UP:
  ```bash
  ip -o -4 addr show <interface>
  grep APEX_CYCLONEDDS_INTERFACE /etc/apex/apex.env
  ```
  An unavailable interface makes the Backend smoke test fail and roll back.

#### 4. Install / upgrade

ARM64 (Jetson Orin / Thor):

```bash
sudo apt install ./Gento-Teleoperation-Apex_v1.1.7.7_humble_arm64.deb
```

AMD64 (x86_64):

```bash
sudo apt install ./Gento-Teleoperation-Apex_v1.1.7.7_humble_amd64.deb
```

Start Backend/Robot/Teleop/Tool per the site module workflow. Tool overlay sites
manage it via systemd:

```bash
sudo systemctl status apex-tool-overlay.service
sudo systemctl start apex-tool-overlay.service
```

Do not use `docker stop apex-tool-module` instead of systemd. If the Tool service
still points at the previous release after upgrade, restart
`apex-tool-overlay.service`.

#### 5. Post-install verification

```bash
dpkg-query -W -f='${db:Status-Status} ${Version}\n' gento-apex
readlink -f /opt/kernelmind/apex/current

curl -fsS http://127.0.0.1:8080/api/v1/system/health
curl -fsS http://127.0.0.1:8080/api/v1/robot/status
```

Expected: the active release points to the installed version; Backend healthy;
robot/teleop/tool in the site's expected state; config revision unchanged or
re-applied per site.

RTUDP buttons (works for old and new APKs):

```bash
ros2 topic echo --qos-reliability best_effort /tj/control/buttonX
```

X/Y/A/B on the headset should toggle the matching Bool. For APK v1.1.1.0 or
newer, Core must be rc.6 or newer.

#### 6. Rollback

```bash
sudo dpkg -i <previous stable Deb>
readlink -f /opt/kernelmind/apex/current
```

Keep `~/apex_config_backup_*`, the previous release and the previous Deb until
acceptance is complete.

#### 7. Notes

- Core Deb covers Core only; install UI/Camera/Tool from their own deliveries.
- The gripper replay fix applies to bags containing the `gripperValue` command
  topic; legacy feedback-only bags may still over-close.
- Do not run Robot/Teleop on multiple hosts sharing one controller.
- Version convention (Plan A): assets are the accepted rc.6 builds;
  `dpkg-query` shows `1.1.7.7-unified-rc.6` /
  `1.1.7.7-unified-amd64-rc.6`, while the Release tag is `v1.1.7.7`.

---

## 配套模块安装顺序（现场参考）

1. Core Deb（本 Release）
2. Camera Deb / Camera Runtime（按 Orin/Thor 选择）
3. Tool（`v2.0.1`，Tool overlay 用 systemd 管理）
4. UI（`v1.1.7.3` 或更新）
5. VR 头显 APK（`v1.1.1.0` 或 `v1.1.0.3`）
6. 按现场配置 Apply 并重启 Robot/Teleop，最后做头显实机验收。
