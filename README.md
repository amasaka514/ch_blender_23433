# Silas · GT #23433

写实成年男性角色，着深靛蓝工装外套、米色针织内搭、黑色斜纹裤与系带皮靴。使用 **Blender 5.2.6 LTS** 与 **Cycles** 渲染，公制单位（1 unit = 1 m），第 1 帧，默认相机为 `Hero`。

打开 [Silas.blend](Silas.blend) 即可直接编辑与渲染。工程内置文本块 **`READ ME • Silas`** 汇总了相机、控制器与主要部件索引。

---

## 五张 Cycles 实渲

| 文件 | 相机 | 分辨率 | 最大采样 | 视线控制 (`CTRL • Gaze` X) |
| --- | --- | --- | ---: | ---: |
| [01_Hero.png](01_Hero.png) | `Hero` | `1260 × 2080` | 32 | `0 m` |
| [02_Portrait.png](02_Portrait.png) | `Portrait` | `1628 × 1661` | 56 | `0.543 m` |
| [03_Jacket.png](03_Jacket.png) | `Jacket` | `1664 × 1584` | 40 | `0 m` |
| [04_Twill.png](04_Twill.png) | `Twill` | `1380 × 1980` | 40 | `0 m` |
| [05_SideStudy.png](05_SideStudy.png) | `SideStudy` | `1596 × 1650` | 48 | `0 m` |

色彩管理采用 `AgX` 与 `AgX - Medium High Contrast`。五张实渲均由异目录重开的同一工程副本直接渲染生成。

---

## 原生结构、可编辑性与范围边界

### 场景与原生资产统计

- **网格**：`149` 个独立网格对象，原始顶点 `1,057,906`、原始面 `1,050,177`（视口细分后 `5,212,638` 面）；孤点 `0`、极小面（`< 10⁻¹⁴ m²`）`0`、非有限坐标 `0`。保留头部、虹膜缘和瞳孔等局部开放边共 `1,664` 条。
- **曲线与毛发**：`107` 个服装压线/缝线曲线对象（`6,504` 条路径）；`21` 个原生毛发曲线对象（`55,710` 根发丝 / `1,156,177` 控制点）。
- **材质与环境**：`30` 套纯程序化原生节点材质、`4` 盏棚拍灯光、`57` 台主相机及检查相机、`4` 个空物体。
- **原生修改器与约束**：保留 `149` 个 `Subdivision Surface`、`44` 个 `Solidify`、`2` 个 `Smooth` 修改器，以及双眼的 `2` 条 `Damped Track` 约束（未 Apply 删除）。
- **依赖与自包含**：外部贴图 `0`、缺失文件 `0`、外链库 `0`、运行时脚本/插件依赖 `0`。

### 分件编辑定位

- **衣身与袖山**：`Chore coat | back and fronts` 的 `Armscye.L` / `Armscye.R` 顶点组与 `Gathered sleeve.L` / `.R` 的 `Sleeve cap` 对应，两块裁片独立保留，每侧包含 `236` 对坐标与次序一致的共边界点（细分后 `472` 对）。修改肩宽时须同步移动两组边界；可用 `SetIn`、`BackJoint` 相机检查。
- **领部**：`Turn-down collar` 与 `Collar stand | inner return` 独立可编辑；可用 `Spread`、`Stand` 相机检查开度与折返。
- **袖口**：`Rolled cuff`（`Turned edge`）、`Reversed cuff`（`Slant overlap`）、`Fold keeper`、`Cuff stud` 分别独立；可用 `Cuff`、`Facing`、`Roll` 相机检查。
- **裤脚**：`Work jean.L` / `.R` 的 `Hem return` 包含向内折返的裤边，前缘高于后缘约 `18 mm`（左 `18.16 mm`、右 `18.15 mm`）；可用 `Drop`、`Hem`、`Heel` 相机检查。
- **面部、耳部与手部**：头部含 `Nasal rim`、`Philtrum`、`Commissure` 选区；`Auricle.L` / `.R` 各保留 `Helix`、`Antihelix`、`Concha`、`Tragus and notch`、`Lobule` 五组选区；手部连前臂表面连续，指甲独立成件。
- **UV 与属性**：各裁片采用独立 `Pattern` 局部 UV，`Denim direction` 控制斜纹方向，`Wear` 点属性控制面料磨损表现（无全身统一烘焙贴图集）。
- **整体与视线控制**：`CTRL • Silas` 移动角色整体，`CTRL • Gaze` 调节双眼视线。

### 明确的范围边界

本项目为静态着装展示角色，**不含**全身骨骼绑定（Rig）、表情形态键、时间轴动画、布料或其他物理模拟（Simulation）、几何节点（Geometry Nodes）以及脱衣用完整躯干建模；静帧项目**无 MP4**。褶皱、布层与缝线按当前站姿塑形，修改姿态或裁片时需同步调整相邻缝线曲线与扣件。

---

## 可拆解、可量化验证任务

### 任务 A · 胸前贴袋组件开关与像素差验证（主验证项）

1. 选择 `Bodice` 相机，分辨率 `840 × 824`（100%），Cycles `8` 采样，随机种子 `23`，保持其他参数不变。
2. 在大纲视图关闭集合 `08 | Task • chest pocket` 的渲染开关（共 `9` 个对象：`Envelope • chest`、`Lockstitch • chest`、`Bound edge • chest`、`Welt • chest`、`Pointed flap`、`Flap stitch`、`Pocket snap`、`Bar tack 0`、`Bar tack 1`），渲染 [before.png](evidence/before.png)。
3. 重新开启该集合的渲染开关（工程保存时默认为开启），渲染 [after.png](evidence/after.png)。
4. 以图像左上角为原点，在矩形 `x ∈ [422, 608]`、`y ∈ [248, 429]`（`roi_xyxy: [422, 248, 609, 430]`）内统计 8-bit RGB 最大通道绝对差 `> 15` 的像素数。
   - **验收目标**：ROI 内 `> 1,000` 像素。
   - **实测结果**：ROI 内 **`2,181`** 像素（平均通道差 `5.617`），ROI 外 **`0`** 像素。详见 [task_check.json](evidence/task_check.json)。

*(注：不同硬件或降噪后端可能导致少量像素波动。)*

### 任务 B · 双眼 `Damped Track` 视线约束验证（辅助任务）

1. 将空物体 `CTRL • Gaze` 的本地 X 由 `0 m` 移动至 `-0.485 m`。
2. 测量左右眼球朝向变化并归零：实测两眼分别转动 **`14.63°`** 与 **`14.75°`**，归零后视向向量误差为 **`0.0`**。详见 [fit_and_contact.json](evidence/fit_and_contact.json)。

---

## 异目录重开与质检证据

- [audit.json](evidence/audit.json)：在独立目录以 `--factory-startup --disable-autoexec` 重开副本，验证 SHA-256 与原工程完全一致，缺失路径 `0`、外部未打包图像 `0`、链接库 `0`、默认相机 `Hero`、任务集合 `08 | Task • chest pocket` 开启且含 `9` 个对象。
- [fit_and_contact.json](evidence/fit_and_contact.json)：
  - 袖窿/袖山接缝：每侧 `236` 对原始边界点与 `472` 对细分采样点，最大间隙 **`0.0 mm`**；接缝邻圈外袖身/衣身相交 **`0`** 对。
  - 裤脚与皮靴：`Work jean.L` / `.R` 与靴面、侧帮、后条、鞋带及检查孔眼相交 **`0`** 对。
  - 裁片自交：`13` 块主要裁片非邻接自交 **`0`**、内部边绕向错误 **`0`**；领口与颈部、袖口与前臂接触穿插 **`0`** 对。
  - 缝线贴合：`4,630` 条曲线路径（`292,860` 个采样点）离面超 `0.02 mm` 为 **`0`**；`8,752` 个短针端点全部进入布面。
  - 耳廓拓扑：左右耳原始与细分非邻接重叠 **`0`**。

---

## 来源与授权

- **参考图来源**：本项目造型与局部参考图（`turnaround.png`、`detail.png`）系我方依据自拟角色设定，使用 GPT Image 为本单专门生成，仅用于本地建模目检与比例对照，未嵌入 `.blend` 材质，也不随交付包分发。
- **原创制作声明**：工程中的全部三维几何、毛发曲线、缝线曲线、程序化材质节点、灯光、相机与渲染图均为本单原创制作（AI 辅助程序化 Blender 建模）。未导入任何第三方人物模型、三维扫描件、贴图库、HDRI、外部脚本、字体或音乐，不含真实生产数据、个人隐私、有效凭证或受限第三方素材。
- **使用授权**：依据 ClawHunt 订单 `#23433` 约定，委托方及客户可将本次交付的 Blender 工程、渲染图及说明文档用于 AI 模型训练、评测与内部分析，并允许改写加工、反向拆解及衍生新的 Blender 评测任务与材料。
