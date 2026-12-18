# Hypnostasis Mod 分享用一键安装补丁包

本目录包含三个**相互独立**的单 Mod 一键安装补丁包，可直接把对应的 `.zip` 发给别人使用：

| Mod | 压缩包（发这个即可） | 大小 | 包内 exe | 功能 |
| --- | --- | --- | --- | --- |
| `quick_save` | `HypnostasisMod_quick_save_Patch.zip` | 9.37 MB | `HypnostasisMod_quick_save_Installer.exe`（10,022,657 B，MD5 `c15183a7ff3aef1273ccb774d8480a7d`） | 快速存读档：F5 存档到槽 90 / F9 读档；读档界面追加同款黑色 `[Quick Save]` 条目可点击加载 |
| `auto_stack` | `HypnostasisMod_auto_stack_Patch.zip` | 9.36 MB | `HypnostasisMod_auto_stack_Installer.exe`（10,018,738 B，MD5 `671babfcc4545bddf16429b0887a1cbc`） | 背包自动堆叠、堆叠上限统一 999，额外让绳索可堆叠 |
| `sanity_display` | `HypnostasisMod_sanity_display_Patch.zip` | 9.36 MB | `HypnostasisMod_sanity_display_Installer.exe`（10,018,737 B，MD5 `07ecf13227f813d313032275f6ba8129`） | HUD 理智条右侧显示当前理智数值（如 `63/100`） |

压缩包 MD5：
- `HypnostasisMod_quick_save_Patch.zip`: `ad3a0227d558555bf0fc9906dec3062e`
- `HypnostasisMod_auto_stack_Patch.zip`: `d8f8dc7e8b15d63775df8ca2a620c56c`
- `HypnostasisMod_sanity_display_Patch.zip`: `24811e0cefb8d62adc1d7a66f11dfa74`

## 接收方怎么用

1. 完全退出游戏（Steam 中确认未运行）。
2. 解压 zip，双击其中的 `HypnostasisMod_<mod>_Installer.exe`（单文件、约 10 MB，**不需要安装 Python 或其它运行库**）。
3. 安装器会自动从 Steam 注册表 / libraryfolders.vdf 定位 Hypnostasis 游戏目录（`hypnostasis.exe` 所在文件夹）；若没找到会提示粘贴路径。
4. 按提示完成即可；之后正常通过 Steam 或游戏目录的 `hypnostasis.exe` 启动游戏生效。
   - 三个包共用同一个 Mod 加载器，可任意单独安装或依次叠加；已装过加载器时只复制对应 pck。
   - 详细说明见各包内 `使用说明.txt`。

## 适配版本与兼容性

- 游戏：Steam 版 Hypnostasis（AppID 3611760），单机，不涉及联机/反作弊。
- 安装器只对以下**原版** `hypnostasis.exe` 打补丁（先校验 MD5）：
  - `4a607dc824b33b4a6ccfb14ceea4b7a7`（2026-12-18 Steam 重新下载版，**已实测**）
  - `9ce0c868da195b907af99d15dd00b144`（旧版，兼容）
- 若对方游戏版本不同（游戏更新后 exe 哈希变化），安装器会安全退出并提示，不会改任何文件；此时需要按新版原版 exe 重新生成补丁（见工程 `installer/build_installers.py`）。
- 若对方已经装过本套加载器（如已装其它两个 Mod），安装器会识别 `mod_loader/boot.gd` 并跳过 exe 打补丁。

## 安装器做的事（安全说明）

1. 若 exe 尚无加载器：先备份原版为 `hypnostasis_original.exe`，复制一份临时副本（约 1.7 GB），仅做两处注入（把 `scripts/crash_diag.gd.remap` 指向新增的 `mod_loader/boot.gd`，并追加加载器脚本与目录表），校验通过后再替换 `hypnostasis.exe`；不改动游戏剧本/资源/存档。
2. 把对应 `<mod>.pck` 复制到 `<游戏目录>/mods/` 并校验 MD5。
3. 全程不写 `%APPDATA%\Godot\app_userdata\Hypnostasis\` 下的任何存档。
4. 包内**不包含游戏本体或修改后的 exe**，只含安装器（内含 pck_tool、加载器、对应 pck）。

## 卸载 / 回滚

- 单独停用某 Mod：删除 `<游戏目录>/mods/<mod>.pck`；或运行对应安装器 `--uninstall`（保留加载器供其它 Mod 使用）。
- 完全还原原版：退出游戏后运行安装器 `--restore-original`（把 `hypnostasis_original.exe` 还原为 `hypnostasis.exe`），或手动重命名；再清理 `mods/` 下的 pck。

## 已验证记录（2026-12-18）

- 在隔离测试目录（游戏 DLL 硬链接 + 新版原版 exe 副本）依次运行三个安装器：
  quick_save 首次打补丁成功（原版备份 MD5 `4a607dc8…` → 打补丁后 exe MD5 `7955cda3…`）；auto_stack、sanity_display 识别到已有加载器跳过打补丁并正确部署 pck；
- 测试目录执行 `hypnostasis.exe -- --mod-selftest` 退出码 0，`mod_loader.log` 三个 Mod 全部 `OK`；
- `--uninstall` 仅移除对应 pck；`--restore-original` 成功还原 exe 为原版哈希；`--game-dir` 无效/非 Godot exe 时安全报错（退出码 2，不改文件）；
- 全程 `user://` 下全部 `.save` 文件 MD5 不变；隔离测试目录已删除。
- 在本机真实游戏目录以无参方式运行 quick_save 安装器：自动定位成功，检测到已装加载器与相同 pck 后无改动（NOOP）。

> 注：此处的 `.zip` 是面向分享的最小补丁包；`HypnostasisMods/README.md` 里的 `build/mods/*.pck` 与 `build_installers.py` 为源工程文件。
