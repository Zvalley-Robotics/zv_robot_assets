# Z01_std_robocup

RoboCup 多机器人场景模型：**同一片足球场上放置 6 台 `Z01_std_parallel_ankle` 机器人**，
每个 MuJoCo 模型包含 6 台机器人与 6 路深度相机。

## 生成物，不要手改

```
xml/Z01_std_robocup.xml        主文件：全局设置 + 6 行 <include> + 场地/光源/足球
xml/Z01_std_robocup_large.xml  Large 22x14 场地主文件（可选，默认不加载）
xml/robots/robot_0X.xml        6 台机器人各自的**完整子模型**：本体 + actuator/sensor/tendon/equality
```

小场地主文件与 6 个机器人子模型由生成器产出，请勿手改。

`Z01_std_robocup_large.xml` 为随包提供的 Large 场地主文件。

**为什么拆成 6 个子模型 include**：MuJoCo 3.1.1 对重名对象是硬报错，而 3.1.1 没有任何
"带改名复用"的 MJCF 机制（`<attach>`/`<replicate>` 是 3.2+/3.4+ 的能力，3.1.1 会报
`unrecognized element`），所以 6 台必须各自拥有带 `robot_0X_` 前缀的名字。把每台放在
独立的 `robots/robot_0X.xml`（根标签 `<mujoco>`，**完整子模型**而非 body 片段）后：
`<include>` 会把它的 worldbody / actuator / sensor / tendon / equality 各自合并到主模型
对应段里（body、执行器、传感器按 include 顺序排列、qpos 顺序 = 文档顺序），
主 XML 因此只剩全局设置与 6 行 include，不再有 6 段近乎重复的描述。机器人的唯一真源是
`Z01_std_parallel_ankle/xml/Z01_std_parallel_ankle.xml`：修改后重新生成即可同步 6 台。

## 模型构成

| 部分 | 来源 |
| --- | --- |
| 机器人本体 | `Z01_std_parallel_ankle/xml/Z01_std_parallel_ankle.xml`，生成到 `xml/robots/robot_0X.xml`（对象名加 `robot_0X_` 前缀，含 site/tendon/equality 引用与各台的 actuator/sensor） |
| 足球场（草坪/白线/双方球门/足球/放置预览点） | `Z01_std_football_player/xml/scene/soccer_field.xml`（**内联**，便于把足球放到场心） |
| 纹理/材质/中圈网格 | `<include file="../../Z01_std_football_player/xml/scene/soccer_field_assets.xml"/>` |
| 网格文件 | `<compiler meshdir="../../Z01_std_football_player/meshes/"/>`（该目录同时含机器人 STL 与 `center_circle_ring.obj`，零网格重复） |

## Large 场地（可选）

`xml/Z01_std_robocup_large.xml`（22×14m，草皮 26×18m，球门 x=±11.02）内联
`Z01_std_football_player/xml/scene/soccer_field_large.xml`，并引用：

- `soccer_field_assets.xml` 中新增的 `field_mat_large`、`center_circle_ring_large_mesh`、
  `corner_arc_ring_mesh`（均为新增声明，小场地模型不引用，行为不变）；
- `xml/fifa_trionda_ball_world_cup_2026/` 的足球视觉网格（`ball.obj` +
  `textures/basic_fx_baseColor.png`，CC-BY-4.0，署名见 `license.txt`）；
  物理碰撞仍是解析球体 `ball_geom`，外观为 group 0 的 `ball_visual`，不影响球感。

## 队伍配色

6 台机器人按起始边线分成两队，生成器只把**躯干网格**（`torso_link`）换成队伍材质，
四肢、头部等其余部件保持模板原配色：

| 机器人 | 起始位置 | 队伍 | 材质 |
| --- | --- | --- | --- |
| robot_01..03 | +y 边线外 | 蓝队 | `team_blue_mat` |
| robot_04..06 | -y 边线外 | 红队 | `team_red_mat` |

- 材质只在主 XML 的 `<asset>` 里定义一次；`robots/robot_0X.xml` 里的躯干 geom 用
  `material` 引用，不再带 `rgba`，其余 geom 不变。
- 改配色只改生成器的 `TEAM_COLORS` / `TEAM_OF_ROBOT`，然后重跑生成器；
  机器人本体（`Z01_std_parallel_ankle`）保持原样。

与 `Z01_std_football_player` 的两处差异：

1. **足球位于场心 `(0, 0, 0.11)`**。football_player 把球藏在 `z=-100`，由它的
   "足球模式"显隐控制；RoboCup 场景里球常显，所以内联场地时改到场心。
2. **放置预览点 `ball_preview` 藏在地面下方 1m**（而不是 `z=-100`）。原来藏在
   -100 会把模型包围盒撑到 107m（`stat.extent`），进而放大深度相机的远近平面；
   放到 -1m 后 `stat.extent≈23`，与场地尺度一致。

## 关键数字（`--check` 输出）

```
nq=247 nv=240 nu=174 ncam=6 ngeom=392
robot_01..06 基座 free joint: qpos = 0 / 40 / 80 / 120 / 160 / 200
足球 free joint:              qpos = 240
```

- 单台机器人 40 个 qpos（7 浮动基座 + 33 转动关节），6 台连续占据 qpos 前段，
  足球在最后 —— 使用方一律按**名字查地址**，不假设偏移。
- `<size njmax="4000" nconmax="2000"/>`：6 台人形互相碰撞时 `ncon≈340`、
  `nefc≈1600`（单机约 57 / 277）；arena 因此是 ~900MB **虚拟**内存，
  但 RSS 只有 ~95MB（1000 步后 `maxuse_arena≈2.1MB`）。

## 修改说明

- 机器人本体与足球场场景分别来源于 `Z01_std_parallel_ankle` 与
  `Z01_std_football_player/xml/scene/soccer_field.xml`，生成文件请勿手改。
- `Z01_std_robocup_large.xml` 为随包提供的 Large 场地主文件。
