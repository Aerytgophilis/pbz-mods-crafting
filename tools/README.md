# 工具与脚本说明

第三方工具请自行下载并放在 `tools/bin/<名称>-<版本>/`（已被 `.gitignore` 忽略，不进仓库）。

## 常用第三方工具参考

| 工具 | 版本 | 来源 URL | SHA-256 | 本地建议位置 | 用途 |
|---|---|---|---|---|---|
| FModel | nov-2026 (2026-10-31) | https://github.com/4sval/FModel/releases/tag/nov-2026 | `209bef15402dd58010cdb6bad03a799471f2100d671f8d5a52c1e613549b7de1`（FModel.zip） | `tools/bin/FModel-nov-2026/` | 浏览/导出 UE5 IoStore 资产（GPL-3.0） |
| AESDumpster | 1.2.5 | https://github.com/GHFear/AESDumpster/releases/tag/1.2.5 | `2c0c0de4853eb4988c4739c9714f6960a928b61527b9c98a7badca7291c917bb` | `tools/bin/AESDumpster-1.2.5/` | 从本地 `PBZ.exe` 提取 AES key（key 仅存本地，不进仓库） |
| PBZ usmap | v1.1 (2026-11-04) | https://github.com/KintaroModding/phantombladezero_pbzusmap/releases/tag/v1.1 | `77a983a7f9df632a3e133487b1eafc2483185f9f98548303386b69dbc9701d78` | `tools/bin/pbzusmap-v1.1/` | `ProjectPBZ-5.7.4-302256-full.usmap`（适配 build 26367565，MIT） |
| PBZModLoader（Kintaro 分支） | 2.1.0 (2026-11-07) | https://github.com/KintaroModding/phantombladezero_pbzmodloader/releases/tag/v2.1.0 | `50ac906c2687d774757b02c74906da68c23976f683fe9b26873a57afd536c853`（win64.zip） | `tools/bin/PBZModLoader-2.1.0/` | JS mod 加载器（GPL-3.0） |

## 仓库内置脚本（`tools/scripts/`）

所有 PowerShell 脚本均支持通过 `-Game "<游戏根目录>"` 或环境变量 `PBZ_GAME_DIR` 指定游戏目录（包含 `ProjectPBZ` 文件夹的那一层）。

| 脚本 | 用途 |
|---|---|
| `install-loader.ps1` | 将已解压的 PBZModLoader 2.1.0 安装到游戏目录（仅新增文件，绝不覆盖已有文件；`-Uninstall` 卸载） |
| `switch-loader-entry.ps1` | 切换加载器入口 DLL（`hid` / `version` / `winmm` / `dsound` / `dxgi`），仅操作哈希匹配的加载器 DLL |
| `deploy-mod.ps1` | 将 `mods/<id>/src/` 同步到游戏目录的 `ProjectPBZ\PBZModLoader\mods\<id>\`（`-Remove` 删除） |
| `kismet2txt.py` | 将 FModel 导出的 Blueprint JSON（需勾选 Serialize Script Bytecode）转成可读伪代码与 CDO 默认值。用法：`python -I tools/scripts/kismet2txt.py <export.json> > out.txt` |
