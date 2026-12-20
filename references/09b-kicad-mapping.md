# 09b 约束 → KiCad 落点与验证

> 定位：与 `09-easyeda-mapping.md` 同一套 A/B/C/D 分级，工具换成 KiCad（7/8/9 通用语义）。
> **验证状态**：本文件的落点为 KiCad 公开行为整理，**未在本机实测**（〔待实测〕）；落地时以你安装版本的 Board Setup / DRC 结果为准，并把差异回写本文件。
> 不重述规则理由（见 01–08）。

| 级 | 含义 | KiCad 里的典型位置 |
|---|---|---|
| A | 源文件 / 脚本可写可读 | `.kicad_pro`（netclass、design settings）、`*.kicad_dru`（自定义规则）、`.kicad_pcb`（S-expression）、Python `pcbnew`、`kicad-cli` |
| B | 只能 GUI 规则界面设（或手改易错） | Board Setup → Physical Stackup；netclass 图形分配；DRC 排除项 |
| C | 无对象可设，脚本几何核查 | 3W/3H、缝合孔间距、跨分割、stub、有效铜宽、网表差集 |
| D | 人工审图并写记录 | 去耦/晶振/ESD/端接位置、散热通道、工艺可实现性 |

**与嘉立创EDA 的差异（先知道）**：
- KiCad 的 DRC 引擎是本地规则求值，规则改了立刻生效（无需"订阅画布"），且 `kicad-cli pcb drc` 可无界面跑 → 比 EDA 更适合把 **C 级几何核查脚本化**。
- KiCad **不做**阻抗计算；层叠里填介电常数/厚度只用于记录与部分计算器，阻抗需外部场求解或 PCB Calculator。
- KiCad 没有"自动布线器"内建于稳定流程；差分对/等长靠交互式路由器 + Tune Length，**约束声明 ≠ 实际等长**，必须量。

## 1. 约束 → KiCad 对象对照

| 约束（HS 例） | KiCad 落点 | 级 | 怎么验 |
|---|---|---|---|
| 最小线宽/线距（HS-8 系列、板厂能力） | Board Setup → Design Rules → Constraints；或 `.kicad_dru` 的 `track_width` / `clearance` | A/B | `kicad-cli pcb drc --format json`，看 `track_width` / `clearance` 违规为 0 |
| 网络类线宽/间距（电源 20mil、信号 10mil） | `.kicad_pro` → `net_settings.classes`（pattern 匹配 net 名）；或 `.kicad_dru` 按 `in_net_class(...)` | A | 读回 netclass 定义 + DRC |
| 差分对阻抗/对内间距（HS-8-014、HS-7-055） | netclass 里的 diff pair width/gap；或 `.kicad_dru`：`(constraint diff_pair_gap (opt 0.2mm))` | A/B | 交互式路由器按 netclass 走；DRC 报 `diff_pair_gap` / `diff_pair_uncoupled`；实际间距另用脚本量 |
| 等长容差（HS-7-056/058/059） | netclass / custom rule 的 `length` 约束；Tune Length / Tune Diff Pair Skew | A/C | 必须脚本或 GUI 量实际长度（`pcbnew` 遍历 track 长度或 Net Inspector），**不能只看约束存在** |
| 层叠、板厚、介电（HS-8-011/013/015） | Board Setup → Physical Stackup（写入 `.kicad_pcb` 的 `stackup` 段） | B | 读回 stackup；阻抗用 PCB Calculator/场求解复核 |
| 3W 串扰间距（HS-8-044） | 无内建对象 | C | 脚本对同层平行走线段算中心距 ≥3×线宽 |
| 3H 板边 / 缝合孔 100–200mil（HS-8-073/074） | 板边间距可设 `edge_clearance`；缝合孔间距无对象 | A/C | `edge_clearance` 交给 DRC；缝合孔用脚本量间距与覆盖 |
| 20H 电源层内缩（HS-8-072） | 画 zone 时手动内缩 | C | 脚本比对电源 zone 与地 zone 边界，或人工按坐标核 |
| 跨分割 / 回流（HS-8-085） | 无对象 | C/D | 导出走线层与参考层，脚本投影检查是否跨过参考面缝隙；人工复核桥接 |
| 晶振下方挖空（HS-8-077） | Rule Area（禁铺铜/禁走线）+ 手工布局 | A/D | 读回 zone rule area；目视 + 坐标核查 |
| 2.4G 天线净空（A-105） | Rule Area（禁铜/孔/焊盘/器件）+ 天线区放板边 | A/D | 脚本查净空区内图元数 = 0 |
| 本体/庭院间隙（A-107） | Board Setup → Design Rules → `courtyard_clearance`；Footprint 自带 `F.CrtYd` | A/B | DRC `courtyard_overlap`（按版本名为准）为 0 |
| 去耦/晶振/ESD 布局位置（HS-8-063/064、HS-6-018、HS-8-110） | 无对象 | D | 人工审图 + 记录坐标距离（去耦到引脚、晶体到 MCU 脚） |
| 通流/过孔数（HS-8-066、HS-8-042） | 无内建；可写 `.kicad_dru` 的 `via_count` 约束兜底 | A/C | 脚本按公式核算有效铜宽/孔数/温升 |
| 铺铜/网表连通（A-112/A-113） | DRC 的 `unconnected_items`（飞线未连） | A/C | DRC 报告 + 脚本做 `nets(板) − nets(铜∪铺铜)` 差集 + 逐焊盘并查集 |
| 直角折角（A-108） | 无对象 | C | 脚本查同层相邻段夹角 90°；天线本体除外 |

## 2. 自定义规则文件 `*.kicad_dru`（A 级，S-expression）

放在工程根目录，文件名与工程同名（如 `board.kicad_dru`），Board Setup → Design Rules → Custom Rules 可编辑。示例：

```lisp
(version 1)

(rule "power 0.5mm"
  (constraint track_width (min 0.5mm))
  (condition "A.in_net_class('Power')"))

(rule "dcdc clearance 0.3mm"
  (constraint clearance (min 0.3mm))
  (condition "A.in_net_class('DCDC')"))

(rule "usb diff pair gap 0.2mm"
  (constraint diff_pair_gap (opt 0.2mm))
  (condition "A.in_net_class('USB')"))
```

要点：
- 规则之间取**最严**约束；先给默认 netclass，再用规则覆盖特殊网络。
- `condition` 里的 `A`/`B` 是两个被检查对象，可用 `A.in_net_class('…')`、`A.NetName == '…'`、`A.Type == 'Track'` 等（语法随版本可能有增减，写后看 DRC 是否报语法错）。
- `.kicad_dru` 是文本，适合脚本生成/版本管理；改完必须跑一次 DRC 确认规则被解析（语法错会被忽略或报错）。

## 3. 脚本与 CLI 留证（推荐 C 级都用它）

| 目的 | 做法 | 备注 |
|---|---|---|
| 无界面 DRC | `kicad-cli pcb drc board.kicad_pcb --format json -o drc.json` | 参数随版本略有差异，先 `kicad-cli pcb drc --help` 核对 |
| 解析板子 | Python `import pcbnew`（走 KiCad 自带 Python）；或直接解析 `.kicad_pcb` S-expression | 脚本读走线/焊盘/zone 做 3W、缝合间距、网表差集 |
| 导出生产文件 | `kicad-cli pcb export gerber` / `drill` | 出图前按 `10-review-checklist.md` 复核 |

**边界**：DRC 报告为 0 只说明已设的 clearance/width/diff pair 等规则满足；不等于等长、3W、3H、回流、阻抗、器件位置正确。在线/CLI DRC 都不可用时，按离线几何核查交付，并标"未在线核验"。
