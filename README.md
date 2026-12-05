# piggy

## Install

```powershell
scoop bucket add piggy https://github.com/keenis/piggy
```

## Manifests

| App | What it is |
| --- | --- |
| `animeko` | Animeko — anime streaming/danmaku platform with Bangumi sync (Compose Multiplatform, bundled JRE) |
| `breeze` | Flutter comic reader, comic sources via plugins |
| `cloudy` | Third-party NetEase Cloud Music client (liquid-glass UI) |
| `diskgenius-cn` | DiskGenius 中文版 — partition manager / data recovery (free tier) |
| `dns-benchmark` | dnspy — bulk DNS resolver benchmark with a visual dashboard |
| `ghost-downloader-3` | Ghost Downloader — cross-platform downloader (PySide6, browser extension) |
| `lunabox` | LunaBox — visual novel library manager with playtime stats (portable, DuckDB-backed) |
| `mpv_PlayKit` | mpv-lazy config bundle (shaders, filters, Chinese-annotated conf) |
| `mygo-music` | Native plugin-extensible music player |
| `nattypetester` | NatTypeTester — check the NAT type of the current network (STUN, self-contained) |
| `subtitle-renamer` | Subtitle Renamer — batch subtitle renaming with simplified/traditional detection |
| `ths-ai` | 同花顺AI版 — the stock client formerly known as 同花顺远航版 |
| `tubatools` | 图吧工具箱 — WinUI 3 rebuild of the PC hardware diagnostics toolbox |
| `unlock-music` | Unlock Music CLI (`um`) — decrypt encrypted music files |
| `yuumi` | Yuumi — League of Legends in-game companion (Tauri, portable zip) |

## Notes

- Manifests are updated automatically by
  [Excavator](https://github.com/ScoopInstaller/GithubActions) (`checkver` + `autoupdate`),
  except the ones listed below.
- `ths-ai` has no `checkver` on purpose: the vendor's version API is a release-notes feed
  that lags behind the download CDN, so autoupdate would downgrade the pinned build.
  Bump it by hand — see the `##` key in the manifest.
- `ths-ai` was renamed from `ths-yhb` when upstream dropped the 远航版 branding for AI版.
  Renaming a manifest changes the app name, so an existing `ths-yhb` install has to be
  reinstalled to pick up this one.
- `animeko` was taken over from the `hoilc_scoop-lemon` bucket, which still hosts other
  apps here. It is not portable: settings and watch history live in `%APPDATA%\Him188\Ani`,
  cache in `%LOCALAPPDATA%\Him188\Ani`, both outside the install dir, so no `persist` is
  needed and an uninstall keeps them unless `--purge` is passed. Upstream only publishes
  `.sha1`, so `autoupdate` pulls `$url.sha1` instead of re-downloading the 300 MB zip.
- `tubatools` also came over from `hoilc_scoop-lemon`. Its 1.9.3 asset was re-uploaded
  upstream four minutes after the first upload, so the hash pinned elsewhere
  (`c8bf018c…`) no longer matches the file being served; the one here is the current
  `fed54459…`. The app keeps its state beside the exe only if `Data\.config_location`
  contains `AppRoot`, which `post_install` writes so `persist: Data` can hold it.
- `nattypetester` and `subtitle-renamer` came over from `hoilc_scoop-lemon` too, which now
  only keeps `unlock-music`. `nattypetester` is self-contained (upstream publishes with
  `dotnet publish -r win-x64`, which implies `SelfContained`), so no `windowsdesktop-runtime`
  suggest is carried. `subtitle-renamer` keeps its config in
  `%APPDATA%\com.nuthx.subtitle-renamer`, outside the install dir, so no persist either.
- `unlock-music` wraps a Gitea-hosted project (`git.um-react.app`), so it has no GitHub
  checkver: the version comes from a regex on `/releases/latest`, and `autoupdate` reads
  the vendor's own `sha256sum.txt`.
- Audit of everything taken over from `hoilc_scoop-lemon` (now zero apps depend on it):
  hashes were re-checked against the live assets for all six manifests. Only `tubatools`
  was actually broken (re-uploaded asset, stale pin); `nattypetester` merely carried a
  pointless `windowsdesktop-runtime` suggest; the rest were correct.
- `mpv_PlayKit` keeps the upstream project's camelCase name rather than this bucket's
  lowercase-hyphen style, so that it stays greppable against the upstream repo.
- `lunabox` stores its data next to the exe, so the manifest redirects the data root with
  the app's own `LUNABOX_PORTABLE_ROOT` env var (`env_set`) instead of file-level `persist`.
  Two reasons: `lunabox.db` is DuckDB, which rejects the zero-byte placeholder Scoop needs
  to persist a not-yet-existing file; and the app rewrites `appconf.json` via
  temp-file-plus-rename, which silently breaks a hard link. Side effect: the env var is
  user-wide while installed, and the data dir `%SCOOP%\persist\lunabox` is not tracked by
  Scoop, so `scoop uninstall` leaves it behind. Upgrade with `scoop update`, not with the
  bundled `LunaBoxUpdater.exe`, which would replace files Scoop thinks it owns.
