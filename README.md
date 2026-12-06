# 路飞的草帽（Stardew Valley mod）

在海滩找到草帽海贼团的宝箱，戴上里面的路飞草帽，乔巴就会跟着你走。遇到怪物时他会变成大乔巴保护你、给你回血、帮你捡东西，在矿井里还会帮你开矿，按 Q 可以切换成兽形态骑着走，按 B 他会鼓成气球带你飞到别的地方；站着不动一会儿，他会坐下来吃棉花糖。

需要 Stardew Valley 1.6 和 [SMAPI](https://smapi.io) 4.0 以上，Windows 和 Mac 都可以用。

## 安装

1. 安装 [SMAPI](https://smapi.io)。
2. 在右边的 [Releases](https://github.com/chogicinc/StrawHat/releases/latest) 下载最新的 `StrawHat x.x.x.zip`。
3. 打开游戏目录（Steam 里右键星露谷 → 管理 → 浏览本地文件），把压缩包里的 `StrawHat` 文件夹放进 `Mods` 文件夹。
4. 通过 SMAPI 启动游戏，去海滩。只要身上没有草帽，岸边就会冲上来一个印着草帽海贼旗的黑色宝箱，打开它就能得到路飞的草帽，戴上后乔巴就会出现。

## 升级

有新版本时，SMAPI 启动时会在控制台里提示，并给出下载链接。

升级时先**删掉**旧的 `StrawHat` 文件夹，再放进新的。不要直接解压覆盖：Mac 会生成一个 `StrawHat 2` 文件夹，SMAPI 看到两个同样的 mod 会都不加载。

## 操作

| 操作 | 说明 |
|---|---|
| 戴上 / 摘下草帽 | 乔巴出现 / 离开 |
| Q | 在人形态和兽形态之间切换 |
| X | 让乔巴原地待命 / 重新跟随 |
| B | 选一个目的地，乔巴变成气球带你飞过去（只能在户外起飞） |
| 右键点兽形态的乔巴 | 骑上去，和骑马一样（骑着也能按 Q 和 B） |

Q、X 和 B 可以在 `config.json` 里改；装了 [Generic Mod Config Menu](https://www.nexusmods.com/stardewvalley/mods/5098) 的话，也可以在游戏设置里改。

## 大乔巴

- 不会受伤。你站在他附近时，每秒回复 10% 生命。
- 捶地会直接打死范围内的敌人，并击碎树木、大树桩、矿石和大石头。农场和温室里不会破坏任何东西。
- 会把附近地上的物品吸过来，放进你的背包。

## 飞行

- 能飞去农场、鹈鹕镇、海滩、矿井入口、煤矿森林、巴士站；铁路、卡利科沙漠、姜岛在游戏里解锁后出现。
- 其他户外场景（包括别的 mod 加的），去过一次之后也会出现在列表里。想把没去过的也列出来，把 `config.json` 里的 `FlyToUnvisitedPlaces` 改成 `true`。
- 装了 [The Stardew Squad](https://www.nexusmods.com/stardewvalley/mods/35341) 的话，你招募的队友会跟着跳进气球（最多 6 个）。
