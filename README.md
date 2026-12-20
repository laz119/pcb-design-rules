# PCB Design Rules

[中文](#中文说明) | [English](#english)

> 量化 PCB 设计规则库（AI Agent Skill）：**353 条**带适用条件的约束，覆盖高速信号完整性、电源完整性、层叠与阻抗、端接、EMC/ESD、DDR、晶振复位、QFN 扇出与 DFM；附 **嘉立创EDA Pro** 与 **KiCad** 落点映射、阶段评审清单与机读 `rules.json`。
>
> Quantitative PCB design rules as an AI Agent Skill: **353 verifiable constraints** covering signal integrity, power integrity, stackup & impedance, termination, EMC/ESD, DDR, clock/reset, QFN fan-out and DFM — with placement guides for **EasyEDA Pro** and **KiCad**, a stage-by-stage review checklist, and a machine-readable `rules.json`.

[![Skill](https://img.shields.io/badge/format-Agent%20Skill-blue)](#installation)
[![Rules](https://img.shields.io/badge/rules-353-green)](#whats-inside)
[![rules.json](https://img.shields.io/badge/rules.json-118%20rules-success)](#whats-inside)
[![EDA](https://img.shields.io/badge/EDA-EasyEDA%20Pro%20%7C%20KiCad-informational)](#supported-eda-tools)

---

## 中文说明

### 这是什么

把"该用多宽、该隔多远、电阻取多少、几个过孔、何时失效"这类 PCB 设计判断，整理成**可直接查阅、可被脚本读取、可被 AI 调用**的规则库。

- 每条规则 = **数值 / 判据 + 适用条件 + 失效条件 + 编号**（`HS-<域>-<序号>`），不写"尽量""适当"这类没法验收的话。
- 不绑定 EDA 工具：规则本身通用；**嘉立创EDA Pro** 与 **KiCad** 各有落点映射文件，告诉你"哪些能设、哪些只能脚本查、哪些只能人工审"。
- 在真实工程里反复跑过：自建 Demo 板与 4 层音频接收板（QFN 0.4mm、Type-C、2.4G 板载天线）的实测教训已沉淀为防复发清单。
- 是**活文档**：内置"自我改进"流程，任何 AI 使用它时遇到新坑都要回写。

### 包含什么

| 目录 / 文件 | 内容 |
|---|---|
| `SKILL.md` | AI 入口：何时用、5 步工作流、速查表、输出纪律、自我改进 |
| `references/01-highspeed-screening.md` | 高速判定：膝点频率、线长阈值、什么时候不算高速 |
| `references/02-stackup-impedance.md` | 层叠与阻抗：层数、板厚、介电、阻抗目标与参考层 |
| `references/03-si-routing.md` | 反射 / 端接 / 串扰 / 拓扑 / 过孔 / stub |
| `references/04-power-ground.md` | 电源架构、LDO/DC-DC 布局、平面分割、去耦、通流、热 |
| `references/05-clocking-reset.md` | 晶振与时钟分配、PLL 滤波、复位链路、看门狗 |
| `references/06-memory-ddr.md` | DDR/DDR2 端接、等长容差、VREF/VTT、布线顺序 |
| `references/07-emc-esd.md` | EMC 几何规则（20H/3H/电笼）、共模抑制、ESD 分级、接口防护 |
| `references/08-manufacturing-layout.md` | 结构 / 易用性 / 散热 / JTAG / 测试点 / DFM |
| `references/09-easyeda-mapping.md` | 嘉立创EDA Pro 落点与验证（A/B/C/D 四级） |
| `references/09b-kicad-mapping.md` | KiCad 落点与验证（netclass / `.kicad_dru` / `kicad-cli`） |
| `references/10-review-checklist.md` | 按阶段（S0–S8）勾选清单 + 最小放行集 |
| `references/11-requirement-to-board-flow.md` | 从需求到出图的完整推进因果链 |
| `references/12-field-lessons.md` | 实测防复发清单（会话/保存/布线/布局/网表/几何模型） |
| `references/13-placement-by-class.md` | 按器件类的通用布局规则（17 类：晶振、去耦、LDO、DC-DC、连接器、天线、QFN…） |
| `references/rules.json` | 机读规则库：118 条 / 40 主题，可脚本或 Agent 直接调用 |

**规模一览**：353 条编号规则（按域：判定 10 / 器件 35 / 电平 22 / 电源 69 / 时序 6 / 时钟复位 58 / 存储器 72 / 综合实现 81）；机读规则 118 条，每条含 `statement / params / applies_when / not_applies_when / verify / conflicts`。

### 快速速查（节选）

| 场景 | 数值 | 编号 |
|---|---|---|
| 传输线判据 | 线长 ≥ λknee/6；`Fknee = 0.5/Tr` | HS-1-002/003 |
| 阻抗目标 | 单端 50Ω（示例 55±15Ω）；差分 100Ω（±15Ω） | HS-8-014 |
| 串扰 | 3W ≈ 降 70%（中心距，只对平行段） | HS-8-044 |
| 板边 | 3H；缝合孔 100–200mil；表层地线 200–400mil | HS-8-073/074 |
| 平面 | 电源层内缩 20H；跨分割必须桥接且回流与桥重合 | HS-8-072/085 |
| 去耦 | 每脚就近；引脚两孔；0612 反转封装 ESL 最小（63pH） | HS-8-063/064 |
| 通流 | `Imax = K·T^0.44·A^0.725`；单孔≈1.5A@10℃ | HS-8-066 |
| DDR2 等长 | 数据组内 20mil / 组间 500mil / 地址组 100mil / 差分对内 10mil | HS-7-056/058/059 |
| JTAG | TCK 下拉 1kΩ、TMS/TDI 上拉 4.7kΩ、TRST 下拉 1kΩ | HS-8-121 |
| 2.4G 板载天线 | 板内四周 2mm 净空；匹配与选择器在区外 | A-105 |
| QFN 0.4mm 扇出 | 端头出 6mil，2–2.5mm 内展开到 0.8mm 过孔间距 | A-106 |
| 本体/庭院 | 同面 courtyard 间隙 ≥0.25mm | A-107 |

### 安装与使用

**方式 1：作为 Agent Skill（Qoder / Claude 等支持 SKILL.md 的工具）**

```bash
git clone https://github.com/<your-name>/pcb-design-rules.git
# 把整个目录放进技能目录，例如：
#   ~/.qoder-cn/skills/pcb-design-rules/
#   ~/.claude/skills/pcb-design-rules/
```

或下载 Release 里的 `pcb-design-rules.zip` 直接导入。

**方式 2：直接问 AI**

把 `SKILL.md` 交给 AI，或直接说："按 `pcb-design-rules` 给我这块板的约束"。触发词包括：PCB设计、PCB布局、PCB布线、DRC、高速电路、信号完整性、电源完整性、阻抗控制、端接、等长、3W、差分对、回流、跨分割、去耦、层叠、DDR、EMC、ESD、TVS、晶振、复位、QFN、KiCad、嘉立创EDA、EasyEDA。

**方式 3：脚本读取机器规则**

```python
import json
rules = json.load(open("references/rules.json", encoding="utf-8"))["rules"]
for r in rules:
    if r["topic"] == "decoupling":
        print(r["hs"], r["statement"])
```

### 工作流（技能内置）

1. **判高速**：看上升沿不看时钟频率，`Fknee = 0.5/Tr` → 线长 ≥ `λknee/6` 才按传输线处理。
2. **按问题取约束**：01–08 按主题定位，不通读。
3. **给数字 + 条件 + 编号**：缺一不可；有冲突给两套方案。
4. **落到 EDA**：A（源文件/脚本可写）、B（规则界面）、C（脚本几何核查）、D（人工审图）四级。
5. **留证**：DRC 零错误 ≠ 等长/回流/器件位置正确；写入成功 ≠ 落盘，必须读回。

### 适用 EDA

| 工具 | 映射文件 | 状态 |
|---|---|---|
| 嘉立创EDA Pro | `references/09-easyeda-mapping.md` | 已在实测工程中验证流程与脚本 |
| KiCad 7/8/9 | `references/09b-kicad-mapping.md` | 按公开行为整理，〔待实测〕；欢迎提 PR 补校准 |

规则本身与 EDA 无关，可用于任何 PCB 工具。

### 自我迭代

本仓库是**活文档**：每次用新板子踩到没覆盖或写错的规则，按 `SKILL.md`「自我改进」回写：

- 新坑/新机理 → `references/12-field-lessons.md`
- 新器件类的放法 → `references/13-placement-by-class.md`
- 新数值/纠正 → 对应主题文件 + `references/rules.json`
- 未知的标〔待验证〕，不编造

欢迎 Issue / PR 补充新规则、KiCad 实测校准、更多器件类布局。

### 边界声明

- 不覆盖：RF/微波阻抗匹配、DDR3/DDR4 写均衡、SerDes/PCIe 均衡、眼图模板、场求解、IBIS 仿真、IPC 具体条款——这些会明确回答"本库未覆盖"。
- 2.4G 板载天线只覆盖净空与布局规则；天线性能与匹配网络**未做 VNA 实测**。
- 规则是工程经验总结，最终以器件手册、板厂工艺能力和实测为准。

---

## English

### What this is

An executable **PCB design rule library** for hardware engineers and AI agents. Every rule is written as **value / criterion + when it applies + when it fails + rule ID** (`HS-<domain>-<index>`), with no vague "try to" or "as appropriate" wording.

- **EDA-agnostic rules** — the rules themselves are tool-neutral. Mapping guides cover **EasyEDA Pro** (field-tested) and **KiCad** (pending calibration), telling you what can be set via API/files, what only exists in GUI rule managers, what must be checked by geometry scripts, and what requires human review.
- **Field-tested** — lessons from real boards (a 2-layer MCU demo and a 4-layer audio receiver with QFN 0.4 mm pitch, USB Type-C and a 2.4 GHz PCB antenna) are captured as a recurrence-prevention checklist.
- **Living document** — a built-in self-improvement loop: any AI using this skill must write back new pitfalls, component-class placement rules and corrected numbers.

### What's inside

| File | Content |
|---|---|
| `SKILL.md` | Agent entry: when to use, 5-step workflow, cheat sheet, output discipline, self-improvement |
| `references/01-highspeed-screening.md` | Is this net "high-speed"? Knee frequency, critical length, exemptions |
| `references/02-stackup-impedance.md` | Layer stackup & impedance: layer count, thickness, Er, targets, reference planes |
| `references/03-si-routing.md` | Reflection / termination / crosstalk / topology / vias / stubs |
| `references/04-power-ground.md` | Power architecture, LDO/DC-DC layout, plane splits, decoupling, current capacity, thermal |
| `references/05-clocking-reset.md` | Crystals & clock distribution, PLL filtering, reset chain, watchdog |
| `references/06-memory-ddr.md` | DDR/DDR2 termination, length tolerances, VREF/VTT, routing order |
| `references/07-emc-esd.md` | EMC geometry (20H / 3H / Faraday cage), common-mode suppression, ESD classification, interface protection |
| `references/08-manufacturing-layout.md` | Mechanical / usability / thermal / JTAG / test points / DFM |
| `references/09-easyeda-mapping.md` | EasyEDA Pro mapping & verification (levels A/B/C/D) |
| `references/09b-kicad-mapping.md` | KiCad mapping & verification (netclasses / `.kicad_dru` / `kicad-cli` / `pcbnew`) |
| `references/10-review-checklist.md` | Stage-by-stage checklist (S0–S8) + minimum release set |
| `references/11-requirement-to-board-flow.md` | End-to-end flow from requirements to fabrication output |
| `references/12-field-lessons.md` | Field-verified pitfalls & prevention (session, saving, routing, placement, netlist, geometry) |
| `references/13-placement-by-class.md` | Generic placement rules by component class (17 classes: crystal, decoupling, LDO, DC-DC, connectors, antenna, QFN, …) |
| `references/rules.json` | Machine-readable rules: 118 rules / 40 topics |

**At a glance**: 353 numbered rules (screening 10 / components 35 / logic levels 22 / power 69 / timing 6 / clock & reset 58 / memory 72 / implementation 81); 118 machine-readable rules with `statement / params / applies_when / not_applies_when / verify / conflicts`.

### Cheat sheet (excerpt)

| Topic | Value | ID |
|---|---|---|
| Transmission line criterion | Length ≥ λknee/6; `Fknee = 0.5/Tr` | HS-1-002/003 |
| Impedance target | Single-ended 50 Ω (example 55±15 Ω); differential 100 Ω (±15 Ω) | HS-8-014 |
| Crosstalk | 3W spacing ≈ 70% reduction (center-to-center, parallel run only) | HS-8-044 |
| Board edge | 3H; stitching vias 100–200 mil; surface ground trace 200–400 mil | HS-8-073/074 |
| Planes | Power plane inset 20H; any split crossing must be bridged with the return path on the bridge | HS-8-072/085 |
| Decoupling | One cap per power pin, close by; two vias per pad; 0612 reverse-geometry has the lowest ESL (63 pH) | HS-8-063/064 |
| Current capacity | `Imax = K·T^0.44·A^0.725`; ≈1.5 A per via at 10 °C rise | HS-8-066 |
| DDR2 length matching | Data intra-group 20 mil / inter-group 500 mil / address group 100 mil / diff-pair intra 10 mil | HS-7-056/058/059 |
| JTAG | TCK pull-down 1 kΩ, TMS/TDI pull-up 4.7 kΩ, TRST pull-down 1 kΩ | HS-8-121 |
| 2.4 GHz PCB antenna | 2 mm copper/via/component keep-out around the antenna (in-board); matching & selector outside | A-105 |
| QFN 0.4 mm fan-out | 6 mil neck for 2–2.5 mm, then spread to 0.8 mm via pitch | A-106 |
| Body/courtyard | Same-side courtyard gap ≥ 0.25 mm | A-107 |

### Installation

**Option 1: As an Agent Skill (Qoder / Claude and other SKILL.md-aware tools)**

```bash
git clone https://github.com/<your-name>/pcb-design-rules.git
# Place the whole folder in your skills directory, e.g.:
#   ~/.qoder-cn/skills/pcb-design-rules/
#   ~/.claude/skills/pcb-design-rules/
```

Or download `pcb-design-rules.zip` from Releases and import it directly.

**Option 2: Ask an AI directly**

Give the AI `SKILL.md`, or ask: "Use `pcb-design-rules` to derive the constraints for this board." Trigger keywords: PCB design, PCB layout, PCB routing, DRC, high-speed, signal integrity, power integrity, impedance control, termination, length matching, 3W, differential pair, return path, split plane, decoupling, stackup, DDR, EMC, ESD, TVS, crystal, reset, QFN, KiCad, EasyEDA, EasyEDA Pro.

**Option 3: Read rules from scripts**

```python
import json
rules = json.load(open("references/rules.json", encoding="utf-8"))["rules"]
for r in rules:
    if r["topic"] == "decoupling":
        print(r["hs"], r["statement"])
```

### Workflow (built into the skill)

1. **Screen for high-speed**: look at rise time, not clock frequency — `Fknee = 0.5/Tr`; treat as a transmission line when length ≥ `λknee/6`.
2. **Pick rules by problem**: jump into 01–08 by topic instead of reading everything.
3. **Answer with number + condition + rule ID**: all three are mandatory; conflicts get both options.
4. **Map to EDA tools**: Level A (files/API writable), B (rule manager GUI), C (geometry script check), D (human review).
5. **Keep evidence**: DRC-clean ≠ correct length matching / return path / placement; a successful write ≠ persisted file — read it back.

### Supported EDA tools

| Tool | Mapping file | Status |
|---|---|---|
| EasyEDA Pro (嘉立创EDA Pro) | `references/09-easyeda-mapping.md` | Workflow and scripts field-verified on real projects |
| KiCad 7/8/9 | `references/09b-kicad-mapping.md` | Compiled from documented behavior, pending field calibration; PRs welcome |

The rules are tool-neutral and can be used with any PCB tool.

### Self-improvement

This repository is a **living document**. Whenever a new board exposes a gap or a wrong number, write it back per `SKILL.md`:

- New pitfall / mechanism → `references/12-field-lessons.md`
- New component-class placement rule → `references/13-placement-by-class.md`
- New or corrected value → the matching topic file + `references/rules.json`
- Unknown values are marked "to be verified" — never invented

Issues and PRs for new rules, KiCad calibration and additional component classes are welcome.

### Scope & limitations

- Not covered: RF/microwave matching, DDR3/DDR4 write leveling, SerDes/PCIe equalization, eye-diagram masks, field solving, IBIS simulation, specific IPC clauses — the skill will explicitly say "not covered".
- For the 2.4 GHz PCB antenna, only keep-out and placement rules are covered; antenna performance and matching network are **not VNA-verified**.
- Rules are condensed engineering experience; device datasheets, fab capabilities and bench measurements always take precedence.

---

## 目录结构 / Repository layout

```
pcb-design-rules/
├── SKILL.md
├── README.md
└── references/
    ├── 01..08 主题规则 / topic rules
    ├── 09-easyeda-mapping.md
    ├── 09b-kicad-mapping.md
    ├── 10-review-checklist.md
    ├── 11-requirement-to-board-flow.md
    ├── 12-field-lessons.md
    ├── 13-placement-by-class.md
    └── rules.json
```
