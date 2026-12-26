# ☁️ 好用的备份插件 (WebDAV Cloud Backup)

[中文](README.md) | English | [Русский](README.ru.md)

## ⬇️ Download

**[Download ayu_webdav_backup.plugin v2.0.0](https://github.com/Wuzhenshi8874/ayu-webdav-backup/releases/download/v2.0.0/ayu_webdav_backup.plugin)**

Import the single `.plugin` file into AyuGram / exteraGram. No unzipping needed. Min version 13.1.1.

## Description

Standard WebDAV backup and multi-device incremental sync plugin for AyuGram / exteraGram plugins, settings, and enabled states.

## ✨ Features

- **Standard WebDAV:** Works with any WebDAV server (URL, username, masked password dialog, custom folder). No vendor presets.
- **Manual Full Snapshots (`v2/snapshots/<device_id>/`):** Each device keeps its own isolated snapshot history, supports locking important snapshots, and prunes only unlocked snapshots of the current device.
- **3 Restore Modes:** Overwrite Restore, Merge Restore, and Selective Restore.
- **Multi-Device Incremental Sync (`v2/`):** Bidirectional, Receive-Only, and Backup-Only modes with SHA-256 deduplication, 3-way settings auto-merge, default sensitive-key exclusion, and a Conflict Center.
- **Safety & Encryption:** Automatic local rollback snapshot before updates/restores, per-plugin rollback on install failure, optional AES-256-GCM encryption, ETag `If-Match` concurrency, and read-only migration from v1 backups.

## 📖 How to Use

1. Open plugin settings and enter your WebDAV Server URL, Username, Password, and Folder, then tap **Test Connection**.
2. Tap **Backup Now** to create a manual full snapshot on WebDAV.
3. To restore on another device, open **Cloud Snapshots**, select a snapshot, and choose **Overwrite Restore**, **Merge Restore**, or **Selective Restore**.
4. (Optional) Choose a **Device Mode** and tap **Sync Now** for incremental sync.
