# Battle Brothers in 3D 海伦的战场兄弟 3D 战斗模组

按 V 在原版棋盘和 3D 战场间切换。自由拉近镜头看盾墙交锋，或为队员绑定二次元模型、声线与立绘。  
Press V to switch between the classic board and a 3D battlefield. Zoom in on your shield wall or give individual mercenaries anime models, voices and portraits.

> [!WARNING]
> **安全提示 / Security notice · 1.9.28**  
> Nexus Mods 已隔离此版本。上传时，VirusTotal 有 4/57 个检测引擎告警，原因尚未查明。这里的 ZIP 与被隔离的文件内容相同，未确认安全，建议先等待复核。请勿关闭安全软件或跳过系统警告。  
> Nexus Mods quarantined this version. At upload, 4 of 57 VirusTotal engines flagged it. The cause is unresolved. This ZIP is identical to the quarantined file. We recommend waiting for review. Do not disable security software or bypass warnings.  
> [VirusTotal 检测报告 / Scan report](https://www.virustotal.com/gui/file/fe26fbaff3ac89989faa4b976f6745f2ab74047c904a06683fd465390ec88e3c) · [Nexus Mods 文件状态 / File status](https://www.nexusmods.com/battlebrothers/mods/1380?tab=files)

[最新版本 / Latest release](https://github.com/harlan-pz/battle-brothers-3d-releases/releases/latest) · [历史版本 / All releases](https://github.com/harlan-pz/battle-brothers-3d-releases/releases) · [Nexus Mods](https://www.nexusmods.com/battlebrothers/mods/1380)

[安装教程与实机演示 / Bilibili](https://www.bilibili.com/video/BV1VVSjzGEsh/) · [Early gameplay / YouTube](https://www.youtube.com/watch?v=eTeMnZkqIjg) · [Discord](https://discord.gg/Hw8c9qE2H)

## 发布文件 / Release files

**Windows · 1.9.28 · 简体中文 / English**  
`battle-brothers-3d-1.9.28.zip` · 427.1 MiB · [SHA256SUMS.txt](https://github.com/harlan-pz/battle-brothers-3d-releases/releases/download/v1.9.28/SHA256SUMS.txt)

SHA-256 仅用于核对文件一致性，不能证明文件安全。 / This checksum verifies file identity only. It does not establish safety.

`fe26fbaff3ac89989faa4b976f6745f2ab74047c904a06683fd465390ec88e3c`

同一个安装包包含中英文，GitHub 自动生成的 Source code 压缩包不含模组。  
Both languages share one installer. GitHub’s automatic Source code archives do not contain the mod.

## 安装与升级 / Installation and updates

**简体中文**

1. 先备份战役，关闭游戏和启动器。需要 Windows、.NET Framework 4.8 和支持 OpenGL 3.3 的显卡驱动。
2. 复核通过后，完整解压安装包，保留同级的 `payload` 文件夹。运行 `Setup.exe`，选择现有游戏环境，再选包含 `data`、`win32` 的游戏根目录。不要把发布 ZIP 直接放进 data。
3. 原版、女武神用 `win32/BattleBrothers.exe`，星恒用整合包专属启动器。战役中按 **V** 切换视角，按 **Shift + 鼠标中键** 切换运镜。
4. 在大地图名册选中队员，点「模型绑定」并搜索角色。「替换立绘」可以独立开关。保存绑定后再保存战役。未绑定队员使用通用模型，显示实际装备。

**English**

1. Back up your saves and close the game and launcher. Requires Windows, .NET Framework 4.8 and a graphics driver with OpenGL 3.3 support.
2. Once the release has cleared review, extract the entire archive. Keep `payload` next to `Setup.exe`. Run the installer, select your existing setup and choose the Battle Brothers folder containing `data` and `win32`. Do not drop this ZIP in data.
3. Use the normal game executable for vanilla or Battle Valkyries. Use the dedicated pack launcher for Xingheng. Press **V** in a campaign battle to switch views and **Shift + middle mouse button** to cycle camera modes.
4. From the world map roster, select a mercenary and search for a model. Portrait replacement has its own switch. Save the binding, then save your campaign. Unbound mercenaries use generic models that show their gear.

## 兼容性 / Compatibility

| 环境 / Setup | 说明 / Notes |
| --- | --- |
| 原版 / Vanilla | 英文或可选简体中文。安装器含 Modding Script Hooks，预选 Modern Hooks 和 MSU。 / English or Simplified Chinese. Modding Script Hooks included, Modern Hooks and MSU preselected. |
| 英文传奇 / Legends | 先装英文传奇与资源包。 / Install English Legends and its matching assets first. |
| 星恒传奇 / Xingheng | 已单独实测 v14。 / Tested separately on v14. |
| 战场女武神 / Battle Valkyries | 中文版 6.24.0，Saber 自动绑定专属模型。 / Chinese 6.24.0, with automatic model binding for Saber. |

星恒 v15 和近期传奇版本与女武神混装可能不稳定，建议分开安装。已使用新增物品的战役请保留内容模组。  
Combining Battle Valkyries with Xingheng v15 or recent Legends builds may be unstable. Keep those installs separate. Keep the content module enabled for saves using its items.

[Modding Script Hooks](https://www.nexusmods.com/battlebrothers/mods/42) · [Modern Hooks](https://www.nexusmods.com/battlebrothers/mods/685) · [MSU](https://www.nexusmods.com/battlebrothers/mods/479) · [战场女武神 / Battle Valkyries](https://github.com/harlan-pz/battle-valkyries-releases)
