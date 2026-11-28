# OpenList Mobile DBFix

[English](README_EN.md) · [DBFix Release](https://github.com/Tom0324/OpenList-Mobile/releases/tag/OpenList-Mobile-v4.2.9-dbfix-20261127) · [License](LICENSE)

> 基于 OpenList 官方 OpenList-Mobile 的个人 fork。保留 OpenList backend / frontend `v4.2.9`，只修复自动 WAL checkpoint 与 WebDAV 并发冲突导致的 `SQLITE_BUSY` / `HTTP 500` 问题，并产出 `CN=Trim` 签名的 arm64 自用 APK。

---

## 项目概览

| 项目 | 当前值 |
|---|---|
| 上游 | [OpenListTeam/OpenList-Mobile](https://github.com/OpenListTeam/OpenList-Mobile) |
| 本仓库定位 | 个人 fork + DBFix 稳定性修复 |
| 修复分支 | `dbfix-20261127` |
| 当前 Release | [`OpenList-Mobile-v4.2.9-dbfix-20261127`](https://github.com/Tom0324/OpenList-Mobile/releases/tag/OpenList-Mobile-v4.2.9-dbfix-20261127) |
| APK | `OpenList-Mobile-v4.2.9-dbfix-20261127_arm64_CNTrim.apk` |
| SHA256 | `196c897631a9e6054b630f639b65f55f177b1cb0cb3ed35e32c271a3feb708f3` |
| 架构 | 仅 `arm64-v8a` |
| 签名 | `CN=Trim`，v1 / v2 / v3 有效 |
| OpenList backend / frontend | `v4.2.9`，未改动 |
| 协议 | AGPL-3.0 |

---

## DBFix 修复内容

本 fork 只做两类自动 WAL checkpoint 的关闭：

- **禁用周期性 checkpoint**
  `OpenListService.startDatabaseSyncTask()` 不再启动周期任务，只停止已有任务并输出：

```text
Periodic database sync disabled by dbfix
```

- **禁用生命周期触发的即时 checkpoint**
  `OpenListService.forceImmediateDbSync()` 不再强制 TRUNCATE checkpoint，只输出：

```text
Immediate database sync disabled by dbfix
```

保留内容：

- 服务启动 / 停止路径保留。
- `stopDatabaseSyncTask()` 保留。
- OpenList backend / frontend 仍为 `v4.2.9`。
- 配置格式不变，可用原 JSON 备份恢复。

---

## 问题背景

在 WebDAV 活跃读写时，自动 WAL checkpoint 可能与 `PROPFIND`、存储写入和数据库更新并发，触发：

```text
SQLITE_BUSY
HTTP 500
目录浏览或文件访问偶发失败
```

SQLite WAL 本身具备崩溃安全性；DBFix 只移除自动强制 checkpoint，不改变数据库结构，也不关闭业务读写。

---

## 构建

构建入口：

```text
.github/workflows/build_dbfix_unsigned.yml
```

关键环境：

| 项目 | 版本 |
|---|---|
| Go | `1.25.0` |
| Java | Temurin 17 |
| Android NDK | `r25c` |
| Flutter | `3.32.7` |
| OpenList backend tag | `v4.2.9` |
| OpenList frontend tag | `v4.2.9` |
| OpenList commit | `0497ee8` |
| 构建输出版本 | `v4.2.9-dbfix-20261127` |

构建步骤：

1. checkout `dbfix-20261127`。
2. 初始化 OpenList `v4.2.9` 源码与前端。
3. 构建 gomobile AAR。
4. 校验 DBFix patch 标记仍存在。
5. 执行 `flutter build apk --release --split-per-abi --target-platform android-arm64`。
6. 上传 unsigned APK 供本地 `CN=Trim` 签名。

---

## 下载与校验

Release：
[OpenList-Mobile-v4.2.9-dbfix-20261127](https://github.com/Tom0324/OpenList-Mobile/releases/tag/OpenList-Mobile-v4.2.9-dbfix-20261127)

APK 直链：
[OpenList-Mobile-v4.2.9-dbfix-20261127_arm64_CNTrim.apk](https://github.com/Tom0324/OpenList-Mobile/releases/download/OpenList-Mobile-v4.2.9-dbfix-20261127/OpenList-Mobile-v4.2.9-dbfix-20261127_arm64_CNTrim.apk)

| 项目 | 值 |
|---|---|
| 大小 | 63,923,418 B |
| SHA256 | `196c897631a9e6054b630f639b65f55f177b1cb0cb3ed35e32c271a3feb708f3` |
| 包名 | `com.openlist.mobile` |
| versionCode | `157` |
| 签名 | `CN=Trim`，v1 / v2 / v3 有效 |

安装提示：

- 与官方签名不同，覆盖安装前请先卸载官方 APK。
- 配置可通过此前备份的 JSON 文件恢复。
- 仅提供 arm64-v8a 构建。

---

## 与 XNPlayer 的关系

本 APK 是 XNPlayer 的外部配套服务，不被打包进 XNPlayer，也不参与 XNPlayer 编译。

XNPlayer 通过 WebDAV 访问本机 OpenList 服务：

```text
http://127.0.0.1:5244/dav
```

XNPlayer 主仓库：[Tom0324/XNPlayer](https://github.com/Tom0324/XNPlayer)（私有，仅维护者可见）

---

## 来源与链接核实

| 项目 | 链接 | 用途 | 当前状态 |
|---|---|---|---|
| OpenList-Mobile 官方 | [OpenListTeam/OpenList-Mobile](https://github.com/OpenListTeam/OpenList-Mobile) | 上游 Flutter App | 上游参考，未修改 |
| OpenList 后端 | [OpenListTeam/OpenList](https://github.com/OpenListTeam/OpenList) | backend / WebDAV 服务 | `v4.2.9`，未修改 |
| 本仓库 | [Tom0324/OpenList-Mobile](https://github.com/Tom0324/OpenList-Mobile) | DBFix fork 与自用 APK 发布 | 当前仓库 |
| XNPlayer | [Tom0324/XNPlayer](https://github.com/Tom0324/XNPlayer) | 外部 WebDAV 客户端 | 私有，不参与本仓库构建 |

---

## 私有化影响

本仓库是独立 APK 项目，不被任何其它仓库的构建流程依赖。

改成 private 后：

- 本仓库自己的 Actions 构建不受影响。
- XNPlayer 构建不受影响。
- 本仓库 Release 页面和 APK 直链会变为仅授权用户可访问。
- 普通用户将无法匿名下载 DBFix APK。

若 APK 仅自用，可以直接私有化；若需要分享给他人，请保留 public 或使用单独的公开分发渠道。

---

## 项目原则

1. 只修 WAL checkpoint 触发条件，不改 OpenList backend / frontend 版本。
2. 不打包进 XNPlayer，保持播放器与服务解耦。
3. 构建走 GitHub Actions，产物落到 Release asset。
4. 发布前校验 DBFix patch 标记、ABI 与 SHA256。
5. 配置保持兼容原 OpenList JSON 备份。

## License

本 fork 继承上游 [AGPL-3.0](LICENSE)。第三方依赖与上游项目许可以其各自仓库为准。
