# KernelMind Apex v1.0.8.4profix7 安装与升级 / Installation and upgrade

[中文](#中文) · [English](#english)

## 中文

适用于已配置 Marvin SDK 100343014、Docker 和宿主 ROS 2 的 1.0.8.4 Pro ARM64 设备。**不要在使用相同目录和服务的 Unified Core 上直接覆盖安装。** 不适用于 AMD64 或 Gento SDK。共享控制器同一时间只允许一台主机运行 Robot/Teleop。

1. 安排维护窗口，结束客户录制和回放，停止 Teleop、Robot、Camera 和 Tool。正常停止旧 Robot，让 fix6 保存内存日志。
2. 备份 /etc/apex、/opt/kernelmind/apex/install/marvin_teleop/share/marvin_teleop 下的 config 和 launch、已有 /var/lib/apex/pro-teleop 及旧 Deb。保留重要日志副本。手工修改的 YAML 或 Python 不会自动迁移。
3. 从[本版资产](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Deb/releases/tag/v1.0.8.4profix7)下载匹配的 Deb 和 SHA256SUMS，按下方命令核验。只安装与主机匹配的一行。确认依赖已满足，安装后版本应为 1.0.8.4profix7。
4. 顺序为 Core → Camera → Tool → UI → VR APK。按需恢复各组件。在可信控制网打开 1.1.7.6 桌面上位机的系统配置，核对机型和当前值。验证、保存后停止 Teleop，再确认 Apply。下次启动 Teleop 时生效。回滚会建立待应用的新版本。首次 Apply 后八项完整快照优先于 YAML 和 launch，同一臂型的不同支架分开存储。仅在可信隔离网络开放 8080，配置接口无令牌。
5. 黑匣子由 apex-blackbox.service 自动启动。Robot 停止时服务仍应 active。仅白名单有消息时写入，目录是服务运行用户的 ~/.ros/log/apex-blackbox-v1。不要在里面存放客户文件。掉电时当前段可能不完整。低空间或目录冲突会在 journal 留下记录，进程失败后 60 秒重试。关机前等待服务正常结束。
6. 现场验收先核对配置和黑匣子，确认现场允许后再按既有流程验收遥操。回退时停止业务模块，先执行 sudo systemctl disable --now apex-blackbox.service，再安装匹配的 [fix6](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Deb/releases/tag/v1.0.8.4profix6) 并恢复其备份。fix6 忽略 fix7 快照，重新由 Robot 管理日志。

## English

For ARM64 Pro systems running Marvin SDK 100343014, Docker and host ROS 2. Do not install over Unified Core, which uses the same paths and services. This package does not target AMD64 or Gento SDK. Only one host may run Robot/Teleop on a shared controller at a time.

1. Schedule maintenance. End customer recordings and playback, then stop Teleop, Robot, Camera and Tool. Let fix6 finish flushing the old Robot log.
2. Back up /etc/apex, the config and launch directories under /opt/kernelmind/apex/install/marvin_teleop/share/marvin_teleop, existing /var/lib/apex/pro-teleop, important logs and the previous Deb. Local YAML and Python edits do not migrate automatically.
3. Download the matching Deb and SHA256SUMS from the [release](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Deb/releases/tag/v1.0.8.4profix7). Verify the checksum and prerequisites. Run just the install line matching your system. Expect package version 1.0.8.4profix7.
4. Restore components in order Core → Camera → Tool → UI → VR APK. Check model and values in the 1.1.7.6 desktop system configuration page. Validate and save, stop Teleop and confirm Apply. The next Teleop start loads the snapshot. Rollback creates a pending revision. All eight applied fields override local YAML and launch values. Profiles are separate per full model including stand. Keep port 8080 on an isolated trusted network. The config API has no token authentication.
5. The blackbox service starts automatically and remains active when Robot stops. It only writes when allowlisted data arrives. Reserve ~/.ros/log/apex-blackbox-v1 under the service account for managed logs. The open segment may be incomplete after power loss. Check the journal for disk or ownership errors. Failed processes retry after 60 seconds.
6. Verify settings and logs before on-site operation. To downgrade, stop application modules, run sudo systemctl disable --now apex-blackbox.service, reinstall the matching [fix6](https://github.com/Gento-Teleoperation-Apex/KernelMind_Apex_Deb/releases/tag/v1.0.8.4profix6) and restore backups. Fix6 ignores fix7 snapshots and manages logs with Robot again.

## 命令 / Commands

核验后只选一条安装命令。Verify the checksum and choose one install command.

```bash
sha256sum --check --ignore-missing SHA256SUMS
# Orin / Ubuntu 22.04 / Humble
sudo dpkg -i kernelmind-apex_1.0.8.4profix7_humble_arm64.deb
# Thor / Ubuntu 24.04 / Jazzy
sudo dpkg -i kernelmind-apex_1.0.8.4profix7_jazzy_arm64.deb
```

安装后检查 / Post-install checks

```bash
dpkg-query -W kernelmind-apex
systemctl is-enabled apex-blackbox.service
systemctl is-active apex-blackbox.service apex-backend.service
journalctl -u apex-blackbox.service -n 30 --no-pager
curl -fsS http://127.0.0.1:8080/api/v1/config
```
