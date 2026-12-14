# KernelMind Apex v1.0.8.4profix8 安装与升级 / Installation and upgrade

[中文](#中文) · [English](#english)

## 中文

适用于已配置 Marvin SDK 100343014、Docker 和宿主 ROS 2 的 1.0.8.4 Pro ARM64 设备。**不要在使用相同目录和服务的 Unified Core 上直接覆盖安装。** 不适用于 AMD64 或 Gento SDK。共享控制器同一时间只允许一台主机运行 Robot/Teleop。

1. 安排维护窗口，结束客户录制和回放，停止 Teleop、Robot、Camera 和 Tool。正常停止旧 Robot，让旧进程完成写盘。
2. 备份 `/etc/apex`、`/var/lib/apex/pro-teleop`、`/opt/kernelmind/apex/install/marvin_teleop/share/marvin_teleop` 与 `marvin_ros_control/share/marvin_ros_control` 下的 config/launch、重要日志和旧 Deb。手改的 YAML/Python 不会自动迁移。
3. 从[本版资产](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Deb/releases/tag/v1.0.8.4profix8)下载匹配的 Deb 和 `SHA256SUMS`，按下方命令核验。只安装与主机匹配的一行。安装后版本应为 `1.0.8.4profix8`。
4. 顺序为 Core → Camera → Tool → UI → VR APK。启动 Backend 后，在可信控制网打开 1.1.7.6 桌面上位机的系统配置，核对机型与当前值。Robot 改动需停止 Robot 和 Teleop；录制/Teleop 改动需停止 Teleop。校验、保存后确认 Apply，再手动启动对应模块。Apply 不会自动启停或运动。
5. Camera/Tool 标签由各自 Provider 决定。某个 Provider 未安装时会显示不可用或隐藏，不影响系统配置和另一个模块。Camera/Tool 的保存/应用会按各自合同重启对应模块；先在维护窗口确认硬件与录像状态。
6. 存储根只影响后续录制。跨挂载点时，Backend 回放列表需要维护窗口重建容器；旧录制数据不移动。白名单必须为绝对 ROS 话题，`global_topics` 必须是 `allowed_topics` 的子集。
7. fix7 数据首次读取时一次性迁移到 `/var/lib/apex/pro-teleop/config.json`，旧 `<机型>.json` 原字节保留在 `migrations/fix7/`。回退 fix7 时 fix7 不读取新文件，会继续使用旧文件；fix8 之后保存的新值不会出现在 fix7 中。
8. 黑匣子仍由 `apex-blackbox.service` 独立管理，本版未改其目录、配额或启停关系。仅白名单有消息时写入，目录是服务运行用户的 `~/.ros/log/apex-blackbox-v1`。掉电时当前段可能不完整。
9. 回退：停止业务模块，安装匹配的 [fix7](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Deb/releases/tag/v1.0.8.4profix7) 并恢复备份。fix7 忽略 schema-2 文件和迁移目录。若 Backend 容器挂载了新的存储根，恢复旧 Deb 后重新执行其容器安装流程。

## English

For ARM64 Pro systems running Marvin SDK 100343014, Docker and host ROS 2. Do not install over Unified Core, which uses the same paths and services. This package does not target AMD64 or Gento SDK. Only one host may run Robot/Teleop on a shared controller at a time.

1. Schedule maintenance. End customer recordings and playback, then stop Teleop, Robot, Camera and Tool. Stop the old Robot normally so pending writes complete.
2. Back up `/etc/apex`, `/var/lib/apex/pro-teleop`, the config and launch directories under `marvin_teleop/share/marvin_teleop` and `marvin_ros_control/share/marvin_ros_control`, important logs and the previous Deb. Local YAML/Python edits do not migrate automatically.
3. Download the matching Deb and `SHA256SUMS` from the [release](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Deb/releases/tag/v1.0.8.4profix8). Verify the checksum and prerequisites. Run only the install line matching the host. Expect package version `1.0.8.4profix8`.
4. Restore components in order Core → Camera → Tool → UI → VR APK. Start the Backend, then open the 1.1.7.6 desktop system configuration on the trusted network and check the model and current values. Robot changes require Robot and Teleop stopped; recording/Teleop changes require Teleop stopped. Validate, save, confirm Apply, then start the affected module manually. Apply never starts, stops or moves anything.
5. Camera/Tool tabs are owned by their providers. A missing provider hides or disables only that tab; the system page and the other module stay usable. Camera/Tool save/apply restarts the corresponding module under its own contract; confirm hardware and recording state in a maintenance window first.
6. The storage root affects future recordings only. When crossing a container mount, the Backend replay listing needs a maintenance-window container recreate; old recordings are not moved. Topics must be absolute and `global_topics` must be a subset of `allowed_topics`.
7. The first read migrates fix7 data once into `/var/lib/apex/pro-teleop/config.json`; old `<model>.json` bytes stay under `migrations/fix7/`. On a fix7 downgrade, fix7 ignores the schema-2 file and keeps using the old file; values saved after fix8 do not appear in fix7.
8. The blackbox remains managed by `apex-blackbox.service`; this release does not change its directory, quota or lifecycle. It writes only when allowlisted data arrives, under the service user's `~/.ros/log/apex-blackbox-v1`. Power loss can leave the open segment incomplete.
9. Rollback: stop application modules, install the matching [fix7](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Deb/releases/tag/v1.0.8.4profix7) and restore backups. Fix7 ignores the schema-2 file and migration directory. If the Backend container was recreated for a new storage mount, rerun the old Deb's container installation flow after restoring.

## 命令 / Commands

核验后只选一条安装命令。Verify the checksum and choose one install command.

```bash
sha256sum --check --ignore-missing SHA256SUMS
# Orin / Ubuntu 22.04 / Humble
sudo dpkg -i kernelmind-apex_1.0.8.4profix8_humble_arm64.deb
# Thor / Ubuntu 24.04 / Jazzy
sudo dpkg -i kernelmind-apex_1.0.8.4profix8_jazzy_arm64.deb
```

安装后检查 / Post-install checks

```bash
dpkg-query -W kernelmind-apex
systemctl is-enabled apex-blackbox.service
systemctl is-active apex-blackbox.service apex-backend.service
journalctl -u apex-backend-host-control.service -n 30 --no-pager
curl -fsS http://127.0.0.1:8080/api/v1/config
curl -fsS http://127.0.0.1:8080/api/v1/config/schema
curl -fsS http://127.0.0.1:8080/api/v1/module-configs
```

配置写入需要 `Content-Type: application/json`；浏览器 Origin 仅允许回环地址。模块写入在 `APEX_CONFIG_ALLOW_UNSECURED_WRITES=1` 时免令牌，否则需要 `X-Apex-Config-Token`。只在可信隔离控制网开放 8080。

Configuration writes require `Content-Type: application/json`; browser Origins are limited to loopback. Module writes require no token when `APEX_CONFIG_ALLOW_UNSECURED_WRITES=1`, otherwise `X-Apex-Config-Token`. Keep port 8080 on an isolated trusted network.
