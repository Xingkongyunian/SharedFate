# 同命共享 · Shared Fate

> 一根绳上的六个人。有人被咬，全队一起疼；有人倒下，全队一起掉血。

R.E.P.O. 原本每人一条独立的命。这个模组把它们绑在一起：

- **共享伤害**：任意一名玩家受伤，其他所有存活玩家承受同样的伤（默认同数值，可改成同百分比）。
- **阵亡惩罚**：任意一名玩家阵亡，其余存活玩家立刻扣除 **5% 的最大生命**。

规则带来的变化很直接——没人能再当"我血多我先冲"的坦克，队友的走位就是你的血量。但同时留了三个阀门，避免一死就全队雪崩，默认值都偏向"能玩"而不是"受虐"。

---

## 两个规则怎么结算的

| 情形 | 结果 |
| --- | --- |
| A 被怪咬掉 20 血 | B、C、D 同时掉 20 血 |
| A 掉进陷阱摔 35 血 | B、C、D 同时掉 35 血 |
| 队友误伤你 | 一样算，全队一起掉 |
| A 被打死 | A 死亡；B、C、D 各扣自己最大生命的 5% |
| A 被一击打死（如 100 血吃 120 伤害） | 只结算阵亡惩罚，这份 120 不再传给队友（可关） |
| A 已经死了 / 已退出 | 不参与共享，也不再被扣 |

受伤方的护盾、无敌帧、`godMode` 全部照旧生效：**共享的是真正落到你身上的那部分伤害**，不是纸面伤害。

---

## 安装

1. 先装 [BepInEx Pack for R.E.P.O.](https://thunderstore.io/c/repo/p/BepInEx/BepInExPack/)（5.4.x）。
2. 用 r2modman / Gale 一键装本模组，或手动解压到游戏根目录，确认 `SharedFate.dll` 位于：
   ```
   REPO\BepInEx\plugins\SharedFate\SharedFate.dll
   ```
3. 启动游戏，控制台出现 `SharedFate v0.1.0 载入完成` 即成功。

---

## 联机要求（重要）

- **主机必须安装**，否则整局不会共享。
- **客机也要装**，自己的受伤才会被上报、也才会被别人拖下水。
- 没装的客机不会报错，只是**被动退出共享**：他不掉血，也不传染别人。想完整生效就全员安装。
- 单人不触发（一个人没有"所有人"可共享）。

---

## 配置

首次启动后生成 `BepInEx/config/nilaier.sharedfate.cfg`，改完重启游戏生效。

| 段 | 键 | 默认 | 说明 |
| --- | --- | --- | --- |
| General | `Enabled` | true | 总开关 |
| General | `DebugLog` | false | 打印每次结算细节，排查联机问题用 |
| SharedDamage | `Enabled` | true | 共享伤害开关 |
| SharedDamage | `RatioPercent` | 100 | 传递百分之多少，50 = 减半，0 = 只留阵亡惩罚 |
| SharedDamage | `Mode` | SameHealth | `SameHealth` 传同数值；`SamePercent` 传同百分比（各人血量上限不同时更公平） |
| SharedDamage | `CanKill` | true | 关掉后共享伤害最多打剩 1 血 |
| SharedDamage | `SkipWhenLethal` | true | 致死一击不再传递，只走阵亡惩罚 |
| DeathPenalty | `Enabled` | true | 阵亡惩罚开关 |
| DeathPenalty | `Percent` | 5 | 每次阵亡扣最大生命的百分比 |
| DeathPenalty | `Base` | EachPlayersMax | `EachPlayersMax` 各人按自己上限扣；`DeadPlayersMax` 全队扣同一数值 |
| DeathPenalty | `CanKill` | false | 关掉后惩罚最多打剩 1 血，防止连锁团灭 |

想玩狠一点：`DeathPenalty.CanKill=true` + `SharedDamage.CanKill=true`，一次失误就可能团灭。
想玩稳一点：`SharedDamage.RatioPercent=60`、`DeathPenalty.Percent=3`，压力就变成了"别拖累队友"。

---

## 兼容性

Harmony 目标只有三个：`PlayerHealth.Awake`、`PlayerHealth.Hurt`、`PlayerAvatar.PlayerDeathRPC`。

- 与回血类模组（如 FullHealth、HealthRegen）**不冲突**：回血不走我们改的那三处。
- 与同样改 `Hurt` 的模组**可能叠加**：两边都会各扣一次，结果是伤害加倍，不是崩溃。
- 与更多人数上限（MorePlayers 一类）兼容，玩家列表直接取游戏自己的 `GameDirector.PlayerList`。

已知限制：

- 客户端的血量在极短时间内连续受击时，上报是逐次发的，网络差的环境下队友掉血会轻微延迟。
- 复活/无敌帧期间不会吃共享伤害，这是刻意的（不然刚被救起来就会被队友害死）。

---

## 从源码构建

```powershell
dotnet build SharedFate.csproj -c Release
# 游戏不在默认路径时：
dotnet build SharedFate.csproj -c Release -p:GameDir="X:\Steam\steamapps\common\REPO"
```

产物：`bin\Release\SharedFate.dll`。打包上架用仓库里的 `打包.ps1`，会自动生成可直接上传的 zip。

---

## 反馈

崩了先看 `BepInEx\LogOutput.log`，把以 `[同命]` 开头的那几行发出来即可定位。启动时模组会打印一次接口自检结果，例如：

```
[同命] 游戏接口自检：✓ PlayerHealth.health / ✓ PlayerHealth.maxHealth / ✓ PlayerHealth.playerAvatar / ✓ PlayerAvatar.deadSet / ✓ PlayerAvatar.isDisabled / ✓ PlayerAvatar.playerName
```

出现 `✗` 就说明游戏更新改了字段名，把那一行发出来，适配只需要改一个字符串。