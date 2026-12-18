# 玉关 Jade Pass v0.4.1

Godot 4.8 · MIT · 正交微俯视中式玄幻像素素材。AI 辅助原画，统一限色、切帧与锚点。保留 LICENSE 可复用素材与代码。

## 试玩

导入 project.godot 后按 F5。WASD 或方向键移动，Shift 跑动，J 或空格普攻，数字 1 至 4 为火球、冰刺、落雷和五行阵。开局敌人待机，按 F 开关追击，R 重载。

| 按键 | 用途 |
|---|---|
| Q / E | 循环选择八个职业，重置人物生命 |
| G | 切换六组普通敌人 |
| B | 轮换青龙、朱雀、白虎、玄武、六臂修罗，按 F 可激活攻击 |
| P | 轮换 25 个跟随灵宠，再按一次隐藏 |
| F2 | 查看 v0.3 的新增角色和 NPC |
| F3 | 八职业并排对照，上两行为普攻蓄力和出招，下两行为结印和释放。每两秒转向，空格暂停，左右键逐方向切换，Esc 返回庭院并重置 |

## 角色复用

把 jade 整个目录复制到目标工程 res:// 下，保持相对路径。拖入对应 .tscn，父节点开启 Y Sort Enabled。基线统一为单帧底边上方 4 px。最近邻、整数倍显示，主要色板见 palette.png。catalog.csv 列出 302 项主体，宽高为整张图，锚点相对于单帧。附属动作表、帧、特效变体和地形未重复计数。

| 文件 | 普攻 |
|---|---|
| jade/hero.tscn | 青衣剑修，剑气 |
| jade/cast/general.tscn | 赤翎枪将，直线穿透 |
| jade/cast/monk.tscn | 金刚武僧，近身拳劲 |
| jade/cast/frost.tscn | 霜羽扇修，冰刺 |
| jade/cast/shade.tscn | 夜行刺客，快速双刃 |
| jade/cast/hunter.tscn | 青林弓手，飞箭命中首个目标 |
| jade/cast/sage.tscn | 玄雷符师，定点雷击 |
| jade/cast/bard.tscn | 琵琶乐师，拨弦触发扇形花瓣音波和范围伤害 |

- 所有职业用 jade/magic/*_cast.png，每帧 64×64，横排六格依次为下、右、上，每方向结印、释放各一格，左向镜像。施法开始后锁定朝向，0.26 秒发出 impact，0.56 秒结束。同一职业的四种法术共用施法姿势，法术的命中特效不同。剑修旧 sprint.png 第四行仅保留兼容，不再用作施法。
- 剑修行走 hero.png 为 48×48，奔跑 sprint.png、战斗 actions.png 为 64×64。其余七职业的 jade/cast 主表为六列三行，单格 64×64，行序前、右、后，列序待机、迈步 A、迈步 B、普攻蓄力、出招、受击。奔跑复用步行。部分正背面普攻武器偏侧面。独立倒地动作在 magic/*_fall.png，剑修沿用 actions.png 末两格。
- 复用时连接 impact(kind, target) 到战斗逻辑。示例见 demo.gd，target 为父节点局部坐标，0 至 4 对应剑气、火球、冰刺、落雷、法阵，5 为箭矢。6 为武僧出拳，在出拳帧直接命中前方近身目标。7 为琴师音波，在 0.15 秒时结算范围伤害，见 magic/resonance.gd。普攻不再叠加 signature.gd 的线条和箭头。数字 4 仍可施放法阵。箭矢未做墙体检测。
- jade/locals 提供 16 名静态 NPC 和感应信号 approached、departed。jade/spirits 为单姿势跟随贴图。jade/trophies 为掉落图标，拾取演示只移除图像，无背包或存档。

## 敌人与地图

- 原有四敌人和 jade/wild 内 15 种新妖兽为单朝向六帧。新增妖兽单帧 64×64。jade/cast 的山君、蛇姬、骸骨卫、夜蝠为四方向。追击为直线示例，无寻路。指定 target 和 active，调用 hit(amount)，监听 strike 和 defeated。
- jade/wild/lords0 至 lords4 是五个首领，单朝向 112×112 五帧，分别为待机、蓄力、攻击、受击、死亡。攻击前预警 0.85 秒。青龙横排闪电，朱雀十字火阵，白虎直线扑击，玄武自身周围冰刺，修罗环形法阵。Boss 掉落物按顺序对应 trophies/0 至 4。
- flora、mountain、village、town 各 25 件世界物件。arms、stock、relic 各 25 枚图标。树干及建筑基座有近似碰撞，桥为装饰，需另留通道。
- TileMapLayer 使用 terrain.tres，16×16。源 0 为草地和石路，源 1 第 0、4、5 行是四帧水面、土路、山崖。横坐标按接草地的边累加，上 1、右 2、下 4、左 8。水面和山崖自带整格碰撞。

## 测试

首次导入后在工程目录执行。确认输出 PASS。

```
godot --headless --script check_basic.gd --fixed-fps 60 --quit-after 650
godot --headless --script verify.gd --fixed-fps 60 --quit-after 480
godot --headless --script check_cast.gd --fixed-fps 60 --quit-after 1700
godot --headless --script check_spells.gd --fixed-fps 60 --quit-after 6500
```

