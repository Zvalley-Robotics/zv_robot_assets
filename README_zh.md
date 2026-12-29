# Z01_std 系列描述文件说明（量产版）

本文件说明 `Z01_std*` 系列各描述文件的版本差异、选型建议、生产号码范围及目录组成。

> 状态：初版，相关内容如有更新将同步修订。

## 目录

- [1. 系列总览与继承关系](#1-系列总览与继承关系)
- [2. 版本差异与选型建议（初版）](#2-版本差异与选型建议初版)
- [3. 各描述文件目录组成与内容说明](#3-各描述文件目录组成与内容说明)
- [4. 机器人生产号码范围与选型](#4-机器人生产号码范围与选型)
- [5. 工具脚本](#5-工具脚本)

---

## 1. 系列总览与继承关系

`Z01_std` 是量产（`std`）阶段。当前包括 7 个机器人/单机场景描述目录和
1 个 RoboCup 多机场景目录：

```
Z01_std                         量产基础版（27 执行器，头固定、腰仅 yaw、串联踝）
├── Z01_std_add_head            加头版（29 执行器，头 2 自由度）
│   ├── Z01_std_add_orin        加头 + Orin 算力背包版（躯干质量/惯量/外观更新）
│   └── Z01_std_parallel_ankle  并联踝版（29 执行器，头 2 自由度）
│       └── Z01_std_football_player  并联踝版 + 单机足球场场景（足球/球门模型）
└── Z01_std_add_waist           加腰版（29 执行器，腰 3 自由度、头固定）
    └── Z01_std_parallel_waist  并联腰版（29 执行器，头固定、串联踝）

Z01_std_robocup                 3V3 足球赛场景：6 × Z01_std_parallel_ankle + 足球场
```

除 `Z01_std`（配置基准）与 `Z01_std_robocup`（无独立配置，生成物）外，
其余目录的 `urdf_to_xml.yaml` 均通过 `extends:` 继承上一级配置：

| 目录 | `urdf_to_xml.yaml` 继承自 | 特殊补丁/配置 |
|------|---------------------------|---------------|
| `Z01_std` | 无（系列配置基准，内置默认） | 头部相机挂 `torso_link`；全胶囊碰撞体 |
| `Z01_std_add_head` | `../Z01_std/urdf_to_xml.yaml` | 头部 `head_yaw`/`head_pitch` 可动；相机挂 `head_pitch_link`；头电机排在最前 |
| `Z01_std_add_orin` | `../Z01_std_add_head/urdf_to_xml.yaml` | 覆盖 `torso_link` 胶囊碰撞体；替换躯干网格与惯性 |
| `Z01_std_add_waist` | `../Z01_std/urdf_to_xml.yaml` | 仅 `urdf` 中腰部 `waist_pitch`/`waist_roll` 为 revolute，无额外 patches |
| `Z01_std_parallel_ankle` | `../Z01_std_add_head/urdf_to_xml.yaml` | 踝关节被动化 + 电机重定向 + 曲柄/足端 site + tendon/equality；`validate.strict: false` |
| `Z01_std_football_player` | `../Z01_std_parallel_ankle/urdf_to_xml.yaml` | 追加 `scene/soccer_field_assets.xml` 与 `scene/soccer_field.xml` 的 include |
| `Z01_std_parallel_waist` | `../Z01_std_add_waist/urdf_to_xml.yaml` | 腰部被动化 + 电机重定向 + 曲柄/腰端 site + tendon/equality；`validate.strict: false` |
| `Z01_std_robocup` | 无独立配置（生成物） | 由 `Z01_std_parallel_ankle` 复制组合生成 |

**配置合并约定**：`extends:` 时 `patches` 沿继承链累加（子配置只写增量补丁）；
`joints`、`motors`、`extras` 等列表整体替换，覆盖时需写全。

**通用文件语义**：

- `urdf/<模型>.urdf`：参考模型，结构/惯性/限位维护的入口；
- `csv/<模型>_joints.csv`、`csv/<模型>_links.csv`：URDF 的表格化参数表；
- `meshes/`：STL 外观网格（CAD 以 mm 导出，使用时统一 `scale="0.001 0.001 0.001"`）；
- `urdf_to_xml.yaml`：URDF → MJCF 生成配置（物理参数、电机、相机、patches、碰撞体）；
- `xml/<模型>.xml`：**仿真运行时实际加载的最终 MJCF**（自动生成结果 + patches）；
- `xml/generated/<模型>_generated.xml`：纯自动生成模板（未应用 patches，勿手改，勿直接加载）；
- 网格目录中 `left_fist.stl`、`right_fist.stl` 未被当前 URDF/XML 引用，属于保留资产。

---

## 2. 版本差异与选型建议（初版）

### 2.1 版本差异总表

| 目录 | 硬件/结构差异 | 执行器数 | 头部 | 腰部 | 踝部 | 关键文件差异 |
|------|---------------|----------|------|------|------|--------------|
| `Z01_std` | 量产标准版 | 27 | `head_yaw`/`head_pitch` 为 fixed（折叠进 `torso_link`，`depth_cam` 挂在 `torso_link`） | 仅 `waist_yaw` 可动（`waist_pitch`/`waist_roll` 为 fixed） | 串联踝（`ankle_pitch`/`ankle_roll` 主动） | URDF 33 links / 32 joints；XML 28 bodies / 94 geoms |
| `Z01_std_add_head` | 在 `Z01_std` 基础上增加可动头部 | 29 | `head_yaw`/`head_pitch` 为 revolute，各 12 N·m；`depth_cam` 挂 `head_pitch_link` | 同 `Z01_std` | 串联踝 | 执行器顺序头部 2 个在最前；无 `xml/generated/` |
| `Z01_std_add_orin` | 加头版 + Orin 算力背包组合/新躯干外观 | 29 | 同 `Z01_std_add_head` | 同 `Z01_std_add_head` | 串联踝 | `torso_link` 质量 11.3459→11.3162 kg、质心/惯量更新、`torso_link.stl` 替换、网格偏移 z −0.043→0；运动学与 `add_head` 相同 |
| `Z01_std_add_waist` | 在 `Z01_std` 基础上放开腰部 pitch/roll | 29 | 同 `Z01_std`（fixed） | `waist_pitch`/`waist_roll`/`waist_yaw` 均 revolute（pitch/roll ±0.523 rad） | 串联踝 | 33 links / 32 joints；XML 30 bodies / 96 geoms；执行器顺序：臂→腰 3 轴→腿 |
| `Z01_std_parallel_ankle` | 加头版 + 并联踝机构 | 29 | 同 `Z01_std_add_head`（2 自由度） | 仅 `waist_yaw` 可动 | 并联踝：主动 `ankle_1`/`ankle_2`，被动 `ankle_passive_pitch_joint`/`ankle_passive_roll_joint`；4 条 tendon + 4 条 equality + 足端/曲柄 site | 37 links / 36 joints；XML 34 bodies / 19 sites；无 `xml/generated/`；URDF 中 fixed 的 `waist_pitch`/`waist_roll` effort 为 50 |
| `Z01_std_football_player` | 机器人本体与 `Z01_std_parallel_ankle` 完全一致 + 足球场场景 | 29 | 同 `Z01_std_parallel_ankle` | 同 `Z01_std_parallel_ankle` | 同 `Z01_std_parallel_ankle` | URDF/CSV 内容与 `parallel_ankle` 一致（仅模型名不同）；XML 额外 `include` 两个场景文件；`meshes/` 增加 3 个场景 OBJ（共 37 文件） |
| `Z01_std_parallel_waist` | 加腰版 + 并联腰机构；头保持 fixed、串联踝 | 29 | 同 `Z01_std_add_waist`（fixed） | 并联腰：主动 `waist_1`/`waist_2`，被动 `waist_passive_pitch_joint`/`waist_passive_roll_joint`；`waist_yaw` 仍主动；2 条 tendon + 2 条 equality + 曲柄/腰端 site；被动 pitch/roll 限位 ±0.2105 / ±0.4183 rad | 串联踝 | 35 links / 34 joints；XML 32 bodies / 9 sites；URDF 中 waist_pitch/waist_roll effort 为 100 |
| `Z01_std_robocup` | 完整 3V3 足球赛场景：6 台 `Z01_std_parallel_ankle` 同场（`robot_01`..`robot_06`）+ 14×9 m 球场 + 球门 + 场心足球 | 6 × 29 = 174 | 每台同 `Z01_std_parallel_ankle` | 每台同 `Z01_std_parallel_ankle` | 每台同 `Z01_std_parallel_ankle` | 无 urdf/csv/meshes/yaml；`xml/` 下主文件与 6 个子模型为生成器产物（Large 主文件随包提供）；`timestep="0.0025"`（400 Hz）；另有 `Z01_std_robocup_large.xml`（22×14 m 场地） |

补充说明：

- **串联踝**：`ankle_pitch`/`ankle_roll` 为直接驱动的主动关节；
- **并联踝/并联腰**：URDF 中保留原关节名与连杆，XML 中通过 patches 将原 pitch/roll 关节
  替换为被动关节（`*_passive_*_joint`，带阻尼/摩擦），主动电机重定向到 `*_1`/`*_2`
  关节，并用 tendon + equality 做刚性约束；电机名仍保留逻辑名
  （如 `left_ankle_pitch_motor` 驱动 `left_ankle_1`）。
- `Z01_std_parallel_ankle`/`Z01_std_football_player` 的 URDF 中 `waist_pitch`/`waist_roll`
  为 fixed 但 `effort=50`，`Z01_std`/`add_head`/`add_waist` 为 100；对 fixed 关节不影响
  执行器（但做参数对比时需注意，数值以各自文件为准）。
- `Z01_std_add_orin` 为算力背包组合，与 `Z01_std_add_head` 运动学完全一致，差异只在
  `torso_link` 的质量/质心/惯量、外观网格和网格偏移；在选配加装背包时可使用该描述文件，
  但其躯干质量可能不准确（没有精确测量值），谨慎使用，并适当加大其随机化范围或数值。
- 根据配置差异（有没有头、有没有 Orin 背包、使不使用并联腰/踝）实际上存在很多描述文件
  组合，本包只给出最典型的几种，其它需要按需组合。
- 仿真时建议使用并联版本的 XML 文件（如 `Z01_std_parallel_ankle`、`Z01_std_parallel_waist`
  以及带场景的 `Z01_std_football_player`、`Z01_std_robocup`），以完整还原实机运行状态。
- 如果同时需要足球、球门等模型，使用 `*football_player`（本包为 `Z01_std_football_player`）；
  需要完整的 3V3 足球赛仿真，使用 `*robocup`（本包为 `Z01_std_robocup`）。

### 2.2 按用途选择版本（初版建议）

| 用途 | 建议选择的描述目录/文件 | 说明 |
|------|-------------------------|------|
| **训练（RL/动作模仿/行走等）** | 按生产号码选型（详见第 4 节）：<br>生产号码 ≤ 35：使用旧版描述文件（不在本包内，需联系技术人员获取相关描述文件）<br>生产号码 37（带腰版本）：推荐 `Z01_std_parallel_waist` / `Z01_std_add_waist`<br>其余号码：以 `Z01_std_add_head` / `Z01_std_parallel_ankle` 为基准；不需要使用头部自由度时使用 `Z01_std`<br>足球相关：单机 `Z01_std_football_player`；完整 3V3 足球赛 `Z01_std_robocup` | 以 `xml/<模型>.xml`（最终 MJCF）作为 MuJoCo 训练/导出环境基准；结构/惯性/限位溯源用 `urdf/` 与 `csv/`。不要用 `*_generated.xml` 训练（缺少 patches、碰撞、相机、并联约束等）。生产号码 37 的带腰版本头部固定；如果训练中还需要控制头部，需自行修改配置或从其它有头版本的描述文件中复制相关部分到此文件。`Z01_std_add_orin` 为算力背包组合，躯干质量可能不准确，谨慎使用并适当加大随机化范围或数值。根据配置不同存在多种描述文件组合，本包只给出最典型的几种，其它需按需组合。不同版本的关节自由度不同（27/29 执行器），动作空间、观测关节顺序和训练数据不可直接跨版本复用。 |
| **仿真（MuJoCo 运行时）** | 建议使用并联版本的 XML 文件进行仿真，以完整还原实机运行状态：<br>`Z01_std_parallel_ankle` / `Z01_std_parallel_waist`<br>需要足球、球门等模型时使用 `Z01_std_football_player`<br>完整 3V3 足球赛仿真使用 `Z01_std_robocup` | 本包只包含模型描述文件与 `header_generator.py` 工具脚本，不含仿真程序；按目标机型加载对应最终 XML 即可。`Z01_std_robocup` 主文件步长为 2.5 ms（与其它单机模型 1 ms 不同），Large 场地使用 `Z01_std_robocup_large.xml`；`Z01_std_football_player` 通过相对 `include` 引用同目录 `scene/` 与 `../meshes/`，拷贝/解压时需保持目录结构完整。 |
| **数据映射（关节/数据对齐）** | 以 `urdf/<模型>.urdf`、`csv/<模型>_joints.csv` 中的关节名与顺序为准；执行器/电机名、被动关节重命名、site/tendon/equality 以 `xml/<模型>.xml` 为准 | 映射一律**按关节名**匹配，不要假设索引一致：<br>1) 执行器数：基础版 27，加头/加腰/并联版 29；<br>2) `add_head`/`add_orin`/`parallel_ankle` XML 执行器顺序把 `head_yaw`/`head_pitch` 排在最前，`std`/`add_waist`/`parallel_waist` 以手臂开头；<br>3) 并联踝：逻辑名 `left/right_ankle_pitch/roll` 在 XML 中分别对应被动关节 `*_passive_pitch_joint`/`*_passive_roll_joint`，主动电机 `*_ankle_pitch_motor`/`*_ankle_roll_motor` 实际驱动 `*_ankle_1`/`*_ankle_2`；<br>4) 并联腰：`waist_pitch_motor`/`waist_roll_motor` 实际驱动 `waist_1`/`waist_2`，被动关节为 `waist_passive_pitch_joint`/`waist_passive_roll_joint`；<br>5) `Z01_std_football_player` 机器人本体与 `parallel_ankle` 相同；`Z01_std_robocup` 中每台机器人对象统一加 `robot_0X_` 前缀；<br>6) 若训练/控制侧以完整关节集维护配置，模型按版本裁剪，需处理 27/29 维及并联踝空间转换，实际映射需与对应模型/策略配置核对。 |

> 以上选型建议为初版整理，具体以项目实际训练/部署流程为准，欢迎补充修订。

---

## 3. 各描述文件目录组成与内容说明

### 3.1 通用目录与文件

| 路径 | 内容说明 |
|------|----------|
| `urdf_to_xml.yaml` | URDF → MJCF 生成配置：`extends`、`freejoint.pos`、`default`/`joints`（armature 等）、`motors`（ctrlrange 策略/规则/顺序）、`visuals`、`patches`（xpath 增量补丁）、`extras`、`collisions`（胶囊碰撞体）、`validate.strict` |
| `urdf/<模型>.urdf` | 参考 URDF：连杆惯性、visual mesh、关节 origin/axis/limit，fixed/revolute 关节定义；模型名与目录名一致 |
| `csv/<模型>_joints.csv` | 关节参数表：一行一个关节（name/type/parent_link/child_link、origin xyz/rpy、axis、限位/力矩/速度、armature、damping、friction）；`armature` 为 URDF 缺失、手工维护列 |
| `csv/<模型>_links.csv` | 连杆参数表：一行一个连杆（name/mass、质心 xyz/rpy、惯性六分量、`stl_file` 及 mesh 位姿、`stl_scale`） |
| `meshes/` | 机器人外观 STL（34 个：32 个被 URDF/XML 引用 + `left_fist.stl`/`right_fist.stl` 未引用）；CAD 单位 mm，XML 中 `scale="0.001 0.001 0.001"` |
| `xml/<模型>.xml` | **最终 MJCF**：包含 patches 与胶囊碰撞体；含 freejoint、motor、imu site/传感器三件套、地面/灯光、`depth_cam` 相机，以及并联机构/场景 include |
| `xml/generated/<模型>_generated.xml` | 自动生成模板（无 patches/碰撞体/场景），仅作生成中间产物保留，勿手改，勿直接加载。当前仅有 `Z01_std`、`Z01_std_add_orin`、`Z01_std_add_waist`、`Z01_std_football_player`、`Z01_std_parallel_waist` 保留此文件 |
| `xml/scene/`（仅 football_player） | `soccer_field.xml`（14×9 m 场地/白线/球门/足球/预览点，`<worldbody>` 片段）<br>`soccer_field_assets.xml`（纹理/材质/中圈网格，`<asset>` 片段）<br>`soccer_field_large.xml`（22×14 m 场地，供 Large 场景使用） |
| `xml/robots/`（仅 robocup） | 生成器输出的 6 个子模型 `robot_01.xml`..`robot_06.xml`（各为完整 `<mujoco>` 子模型，对象名带 `robot_0X_` 前缀） |
| `xml/Z01_std_robocup{,_large}.xml`（仅 robocup） | 多机主文件：`Z01_std_robocup.xml` 由生成器产出；`Z01_std_robocup_large.xml` 为随包提供的 Large 场地主文件 |
| `README.md`（仅 robocup） | 多机场景的模型构成、Large 场地、队伍配色及关键数字等详细说明 |

### 3.2 各版本目录树

#### `Z01_std/`（量产基础版，27 执行器）

```
Z01_std/
├── urdf_to_xml.yaml                 # 系列基准配置
├── urdf/Z01_std.urdf                # 33 links / 32 joints（27 revolute + 5 fixed）
├── csv/Z01_std_joints.csv           # 32 行关节
├── csv/Z01_std_links.csv            # 33 行连杆
├── meshes/                          # 34 个 STL
└── xml/
    ├── Z01_std.xml                  # 最终 MJCF：27 motors，depth_cam 挂 torso_link
    └── generated/Z01_std_generated.xml
```

#### `Z01_std_add_head/`（加头版，29 执行器）

```
Z01_std_add_head/
├── urdf_to_xml.yaml                 # extends ../Z01_std/urdf_to_xml.yaml
├── urdf/Z01_std_add_head.urdf       # 头部 head_yaw/head_pitch 为 revolute
├── csv/Z01_std_add_head_joints.csv
├── csv/Z01_std_add_head_links.csv
├── meshes/                          # 34 个 STL（与 Z01_std 相同）
└── xml/
    └── Z01_std_add_head.xml         # 最终 MJCF：29 motors（head 2 个在前），depth_cam 挂 head_pitch_link
```

> 无 `xml/generated/` 目录。

#### `Z01_std_add_orin/`（加头 + Orin 算力背包版，29 执行器）

```
Z01_std_add_orin/
├── urdf_to_xml.yaml                 # extends ../Z01_std_add_head/urdf_to_xml.yaml；覆盖 torso 胶囊
├── urdf/Z01_std_add_orin.urdf       # torso_link 惯性/偏移更新，其余与 add_head 相同
├── csv/Z01_std_add_orin_joints.csv
├── csv/Z01_std_add_orin_links.csv   # torso_link 质量 11.3162 kg
├── meshes/                          # 34 个 STL；torso_link.stl 为新版躯干网格
└── xml/
    ├── Z01_std_add_orin.xml         # 最终 MJCF：29 motors
    └── generated/Z01_std_add_orin_generated.xml
```

> `*add_orin` 为算力背包组合，在选配加装背包时可使用；但其躯干质量可能不准确
> （没有精确测量值），谨慎使用并适当加大随机化范围或数值。

#### `Z01_std_add_waist/`（加腰版，29 执行器；头固定）

```
Z01_std_add_waist/
├── urdf_to_xml.yaml                 # extends ../Z01_std/urdf_to_xml.yaml
├── urdf/Z01_std_add_waist.urdf      # waist_pitch/waist_roll 为 revolute，头为 fixed
├── csv/Z01_std_add_waist_joints.csv
├── csv/Z01_std_add_waist_links.csv
├── meshes/                          # 34 个 STL
└── xml/
    ├── Z01_std_add_waist.xml        # 最终 MJCF：29 motors（臂 14 + 腰 3 + 腿 12）
    └── generated/Z01_std_add_waist_generated.xml
```

#### `Z01_std_parallel_ankle/`（并联踝版，29 执行器）

```
Z01_std_parallel_ankle/
├── urdf_to_xml.yaml                 # extends ../Z01_std_add_head/urdf_to_xml.yaml；并联踝 patches
├── urdf/Z01_std_parallel_ankle.urdf # 37 links / 36 joints（含 ankle_1/ankle_2）
├── csv/Z01_std_parallel_ankle_joints.csv
├── csv/Z01_std_parallel_ankle_links.csv
├── meshes/                          # 34 个 STL
└── xml/
    └── Z01_std_parallel_ankle.xml   # 最终 MJCF：29 motors，被动踝关节 + 4 tendon + 4 equality + 19 sites
```

> 无 `xml/generated/` 目录。

#### `Z01_std_football_player/`（并联踝 + 单机足球场，29 执行器；足球/球门模型）

```
Z01_std_football_player/
├── urdf_to_xml.yaml                 # extends ../Z01_std_parallel_ankle/urdf_to_xml.yaml；场景 include patches
├── urdf/Z01_std_football_player.urdf  # 本体与 parallel_ankle 一致
├── csv/Z01_std_football_player_joints.csv
├── csv/Z01_std_football_player_links.csv
├── meshes/                          # 37 个文件：34 个机器人 STL + 3 个场地 OBJ
│                                    #   （center_circle_ring.obj / center_circle_ring_large.obj / corner_arc_ring.obj）
└── xml/
    ├── Z01_std_football_player.xml  # 最终 MJCF：本体 + 两个场景 include
    ├── generated/Z01_std_football_player_generated.xml
    └── scene/
        ├── soccer_field.xml
        ├── soccer_field_assets.xml
        └── soccer_field_large.xml
```

#### `Z01_std_parallel_waist/`（并联腰版，29 执行器；头固定、串联踝）

```
Z01_std_parallel_waist/
├── urdf_to_xml.yaml                 # extends ../Z01_std_add_waist/urdf_to_xml.yaml；并联腰 patches
├── urdf/Z01_std_parallel_waist.urdf # 35 links / 34 joints（含 waist_1/waist_2）
├── csv/Z01_std_parallel_waist_joints.csv
├── csv/Z01_std_parallel_waist_links.csv
├── meshes/                          # 34 个 STL
└── xml/
    ├── Z01_std_parallel_waist.xml   # 最终 MJCF：29 motors，被动腰关节 + 2 tendon + 2 equality + 9 sites
    └── generated/Z01_std_parallel_waist_generated.xml
```

#### `Z01_std_robocup/`（6 机 3V3 RoboCup 足球赛场景，无独立机器人参数文件）

```
Z01_std_robocup/
├── README.md                        # 场景细节：模型构成、队伍配色、关键数字
└── xml/
    ├── Z01_std_robocup.xml          # 6 机小场地主文件（生成器产出）
    ├── Z01_std_robocup_large.xml    # 6 机 Large 场地主文件（随包提供，生成器默认不重建该文件）
    ├── robots/
    │   ├── robot_01.xml             # 每台为完整 <mujoco> 子模型（对象名 robot_01_ 前缀）
    │   ├── robot_02.xml
    │   ├── robot_03.xml
    │   ├── robot_04.xml
    │   ├── robot_05.xml
    │   └── robot_06.xml
    └── fifa_trionda_ball_world_cup_2026/
        ├── ball.obj                 # Large 场景足球视觉网格（CC-BY-4.0，见 license.txt）
        ├── license.txt
        └── textures/basic_fx_baseColor.png
```

> `Z01_std_robocup` 的唯一真源是 `Z01_std_parallel_ankle/xml/Z01_std_parallel_ankle.xml`；
> 修改机器人本体或场地后需重新生成对应文件。网格复用
> `Z01_std_football_player/meshes/`，场景资产通过相对路径 include，移动目录时需保持相对结构。

---

## 4. 机器人生产号码范围与选型

| 生产号码范围 | 推荐描述文件 | 说明 |
|--------------|--------------|------|
| 生产号码 ≤ 35 | 旧版描述文件（不在本包内） | 目前生产号码小于等于 35 号的机器人均使用旧版描述文件；如需使用请联系技术人员获取相关描述文件 |
| 生产号码 37 | `Z01_std_parallel_waist` / `Z01_std_add_waist`（带腰版本） | 推荐用于训练；该版本头部固定，如果训练中还需要控制头部，需自行修改配置或从其它有头版本的描述文件中复制相关部分到此文件 |
| 其余号码 | 以 `Z01_std_add_head` / `Z01_std_parallel_ankle` 为基准 | 其余号码的机器人均使用这两个版本为基准的描述文件进行训练；不需要使用头部自由度时可使用 `Z01_std` |

### 4.1 场景与配置组合补充

- **仿真**：建议使用并联版本的 XML 文件进行仿真，以完整还原实机运行状态
  （`Z01_std_parallel_ankle`、`Z01_std_parallel_waist`，以及对应足球场景版本）。
- **配置组合**：根据不同的配置（有没有头、有没有 Orin 背包、使不使用并联腰/踝）实际上有
  很多描述文件组合，本包只给出了最典型的几种，其它需要按需组合。
- **算力背包（Orin）**：`*add_orin` 为算力背包组合，在选配加装背包时可使用该描述文件
  （`Z01_std_add_orin`）；但躯干质量可能有误（没有精确测量值），谨慎使用并适当加大其
  随机化范围或数值。
- **足球/球门模型**：如果同时需要足球、球门等模型，使用 `*football_player`
  （`Z01_std_football_player`）。
- **3V3 足球赛仿真**：需要完整的 3V3 足球赛仿真，使用 `*robocup`（`Z01_std_robocup`）。

---

## 5. 工具脚本

本包 `utils/` 仅包含 `header_generator.py`，用于从最终 MJCF 生成 C++ 头文件：

```bash
python3 utils/header_generator.py <模型>/xml/<模型>.xml -o <输出.h> --namespace <命名空间>
```

- `xml_file`：输入 MuJoCo XML；
- `-o/--output`：输出头文件路径（缺省为 `<namespace 小写>_config.h`）；
- `--namespace`：生成的头文件命名空间（缺省 `Robot`）。
