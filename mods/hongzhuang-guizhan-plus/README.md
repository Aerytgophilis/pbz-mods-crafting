# 红妆鬼斩增强（hongzhuang-guizhan-plus）

武器：红妆鬼斩（Scarlet Wraithblade，内部名 `GuiTouBlade`）。适配游戏版本：Steam build `26367565`（`CL-302256_JKS-17280`），依赖 PBZModLoader（Kintaro 分支）`2.1.0`。

## 原版行为

- 重击连段、冲刺/拔刀/闪避反击类重击、第 4 段轻攻击 `AAAA` 都会铺**一圈 6～14 朵小花**；部分终结技另铺 1 朵大花。
- 敌人站在花里：减速，每 0.3 s 掉一次杀气（`Debuff_Tick`）。玩家站在花里：获得 `GE_Hun_GuiTouBlade_InFlower`（铸魂“此恨绵绵”：杀气消耗降低、受治疗增加）。
- 花存在 3 s（Lv5 起 15 s），到期爆炸一次后消失。花的爆炸本身没有杀气伤害项。
- Lv5 起可以按 **E** 引爆全部花，花爆炸后消失；E 原版冷却 0.4 s。
- 同时存在的花上限：Lv5 前 6 朵，Lv5 起 25 朵。超上限时最旧的花立即爆炸并消失。
- Lv25 火照黄泉：处于“杀气强化”状态时按住重击，放出 1 朵白花追踪敌人，命中爆炸，结束时留下 1 朵大花。

## Mod 功能

### 效果 1：场地彼岸花（v0.1.x 已实现）

| 项 | 原版 | 本 mod |
|---|---|---|
| 存在时间 | 3 s / 15 s（Lv5+） | 默认不变（可调 15 / 25 / 60 s） |
| 自动周期爆炸 | 无 | Lv5 起每 **4 s** 爆炸一次，**花不消失**；Lv5 前（花存在 3 s）每 **1.5 s** 爆炸一次，保证到期前至少爆一次 |
| 自动爆炸杀气削减 | 无杀气伤害 | 增加杀气伤害（小花 **0.25**、大花 **0.5**，Lv5 前再乘 **0.5**）。默认 `tickCantBreak: true`：杀气只削到 0.1、不破防 |
| 自动爆炸血量伤害 | — | 默认原版单次爆炸（直击 + 灼烧）的 **40%**（仅自动爆炸打折；E 引爆、到期爆炸保持原版）。实现上保留灼烧首跳后移除灼烧，并按比例缩放直击 |
| 到期 | 爆炸一次并消失 | 不变 |
| 按 E 引爆 | 全部爆炸，花消失，冷却 0.4 s | 全部爆炸，**花不消失**，冷却 **5 s** |
| 花数量上限与超上限 | 6 / 25；超上限最旧的花爆炸并消失 | 不变 |

### 进阶特性

| 功能 | 规则 | 解锁条件 |
|---|---|---|
| **自动爆炸音量** | 默认调整为原版爆炸的 **25%**（可调）；E 引爆和到期爆炸保持原版音量 | 始终 |
| **花丛面积档位** | 0 / +25% / +40% / +80% / +200%（默认 **+25%**），按面积计算，单朵花尺寸与一圈花铺开半径均乘 $\sqrt{1+p}$ | Lv5+（铺开半径） |
| **生生不息**（默认开启） | 花丛内有敌人时延长花的寿命：Lv15 最多 +10 s、Lv20 最多 +20 s、Lv30 无上限（受安全上限 `lingerSafetyCap` 保护） | Lv15 / Lv20 / Lv30 |
| **彼岸·极**（默认开启） | 同一朵花自动爆炸满 N 次（默认 2 次）后升级，花内敌人额外承受 `GE_Hun_GuiTouBlade_Debuff_Effect_UltraFlower` 效果 | 铸魂后 Lv30（`Evolution`） |
| **断情增幅** | 断情状态期间自动爆炸间隔缩短为一半 | Lv15（断情期间） |

### 效果 2：F 蓄力白花（规划中，v0.1.x 尚未生效）

计划按武器等级将火照黄泉放出的白色彼岸花扩展至 Lv25–29 共 3 朵、Lv30 共 5 朵，每朵均留下 1 朵大花，并针对单/多目标分配轨迹。

### 预设与配置（`config.json`）

`config.json` 支持 `//` 和 `/* */` 注释。`preset` 决定基础值，文件中显式填写的单项会覆盖预设；超出安全范围的值会被自动钳制并在 `loader.log` 输出提示。修改后在游戏内按 `Alt+F5` 热重载。

| 预设 | 含苞（`bud`，接近原版） | **盛放（`bloom`，默认）** | 花海（`sea`，爽快） |
|---|---|---|---|
| 花丛面积 | 0 | +25% | +80% |
| 存在时间 | 15 s | 15 s | 25 s |
| 自动爆炸间隔 | 6 s | 4 s | 3 s |
| 自动爆炸伤害倍率 | 0.25 | 0.4 | 0.5 |
| 生生不息 | 关 | 开 | 开 |
| 彼岸·极 | 关 | 开 | 开 |

> `+200%` 面积和 `60 s` 寿命属于高强度选项，不进默认预设，需手动配置。

**常用项**

| 参数 | 默认（盛放） | 说明 |
|---|---|---|
| `enabled` | `true` | 总开关；`false` 时 mod 不生效 |
| `preset` | `"盛放"` | `含苞` / `盛放` / `花海`（或 `bud` / `bloom` / `sea`） |
| `flowerAreaScale` | `0.25` | 花丛面积增量：`0` / `0.25` / `0.4` / `0.8` / `2.0` |
| `flowerLifetime` | `15` | Lv5 起花的存在时间：`15` / `25` / `60` 秒 |
| `tickVolume` | `0.25` | 自动爆炸音量（相对原版，0～1） |
| `lingerEnabled` | `true` | 生生不息开关 |
| `ultraEnabled` | `true` | 彼岸·极开关（铸魂后 Lv30） |

**高级项**

| 参数 | 默认 | 范围 | 说明 |
|---|---|---|---|
| `tickInterval` | `4`（花海 3、含苞 6） | 1.5～30 | Lv5 起的自动爆炸间隔（秒） |
| `tickDamageScale` | `0.4`（花海 0.5、含苞 0.25） | 0～1 | 自动爆炸伤害占原版一次爆炸的比例（保留灼烧首跳，约 17%） |
| `manualCooldown` | `5` | 0.4～60 | E 引爆冷却（秒） |
| `manualKeepsFlower` | `true` | — | `false` 时回到原版“引爆即消失” |
| `tickShake` | `false` | — | 自动爆炸是否震屏、震手柄（E 引爆和到期爆炸始终保持原版） |
| `lingerMaxLv15` / `lingerMaxLv20` | `10` / `20` | 0～120 | 生生不息在 Lv15 / Lv20 的最大延长秒数 |
| `lingerSafetyCap` | `120` | 0 或 30～600 | 单朵花安全寿命上限（秒），`0` 为无上限 |
| `ultraAfterTicks` | `2` | 1～10 | 同一朵花自动爆炸几次后升级为“极” |
| `tickCantBreak` | `true` | — | 自动爆炸杀气只削到 0.1，避免花把近处小怪打破防后触发角色自动简易处决；设为 `false` 可允许破防 |
| `ultraCantBreak` | `true` | — | 彼岸·极杀气同样停在 0.1；设为 `false` 使用原版计算器 |
| `areaSpreadRings` | `true` | — | 面积档位是否同时扩大一圈花的铺开半径（Lv5 前 3 s 花不铺开） |
| `debugLog` | `false` | — | 是否在 `loader.log` 输出详细调试日志 |

`extraWhiteFlowersLv25`、`extraWhiteFlowersLv30`、`whiteFlowerTargeting` 为效果 2 预留参数，v0.1.x 暂不生效。

## 实现要点

- 自动爆炸通过子弹攻击模块（`BulletAttackModule`）添加临时伤害修正，不修改共享 BD 的伤害定义，避免波及 E 引爆和到期爆炸。
- 每朵花按独立游戏时间（`GetTimeSeconds`）计时，同一圈花在 0.4 s 内合批爆炸，单批限制最多 4 个音效与 16 个特效。
- 寿命延长与生生不息通过同步暂停 `Explode Timer` 与父类 `Lifetime Timer` 实现，停用或卸载 mod 时恢复原状。
- 距离判定使用花的碰撞半径与敌人胶囊半径之和，避免 `Overlapping Actors` 漏判。

## 安装与卸载

前置要求：PBZModLoader（Kintaro 分支）`2.1.0`。

目录结构：

```text
<游戏根目录>/ProjectPBZ/PBZModLoader/mods/hongzhuang-guizhan-plus/
├─ main.js
├─ config.json
└─ README.txt
```

1. **先备份存档**：`<游戏根目录>\ProjectPBZ\Saved\SaveGames\`（还原存档前请先关闭 Steam 云同步）。
2. 将 `src/` 内文件放到 `<游戏根目录>\ProjectPBZ\PBZModLoader\mods\hongzhuang-guizhan-plus\`。
3. 启动游戏，检查 `ProjectPBZ\PBZModLoader\loader.log` 出现 `[hongzhuang-guizhan-plus] 0.1.1 started` 即加载成功。
4. 卸载：直接删除 `ProjectPBZ\PBZModLoader\mods\hongzhuang-guizhan-plus\` 文件夹即可，本 mod 不修改存档。

详细变更记录见 [CHANGELOG.md](CHANGELOG.md)。
