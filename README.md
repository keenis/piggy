# piggy

## Install

```powershell
scoop bucket add piggy https://github.com/keenis/piggy
```

## Manifests

| App | What it is |
| --- | --- |
| `animeko` | 弹幕追番平台（Compose Multiplatform，自带 JRE） |
| `breeze` | Flutter comic reader |
| `cloudy` | Third-party NetEase Cloud Music client |
| `diskgenius-cn` | DiskGenius 中文版 |
| `dns-benchmark` | dnspy — DNS 测速 |
| `ghost-downloader-3` | Ghost Downloader |
| `lunabox` | LunaBox — 视觉小说库管理 |
| `mpv_PlayKit` | mpv-lazy 配置包 |
| `mygo-music` | 原生音乐播放器 |
| `nattypetester` | NatTypeTester — NAT 类型检测 |
| `subtitle-renamer` | 字幕批量重命名 |
| `ths-ai` | 同花顺AI版 |
| `tubatools` | 图吧工具箱（WinUI 3） |
| `unlock-music` | Unlock Music CLI (`um`) |
| `yuumi` | Yuumi — LoL 对局助手 |

## Notes

- 全部由 Excavator 自动更新。`ths-ai` 的版本号只存在于 CDN 文件名里，`checkver` 用脚本跟随 `download/id/275` 的 302 读取，别改用 `voyageversion` 接口（滞后于 CDN）。
- `mpv_PlayKit` 保留上游 camelCase 名，方便跟仓库对照。
- 数据在安装目录外、无需 `persist`：`animeko`（`%APPDATA%\Him188\Ani`）、`subtitle-renamer`（`%APPDATA%\com.nuthx.subtitle-renamer`）。
- `lunabox` 用 `env_set` 把数据根指向 persist，升级请走 `scoop update`，别用内置更新器。
- `tubatools` 需 `Data\.config_location` 为 `AppRoot` 才把状态留在 exe 旁，由 `post_install` 写入。
