# 09 高速约束 → 嘉立创EDA 落点与验证

本文件把 `pcb-design-rules` 的 HS-x-xxx 约束落成嘉立创EDA里**可设置的对象**与**可留存的证据**；不重述规则理由（见 01–08），流程门槛引 `embedded-hardware-design` 的 PCB-V07 等编号。

落点分四级，全文按级标注：

| 级 | 含义 | 典型位置 |
|---|---|---|
| A | API 或源文件可写可读 | `eda.pcb_Drc.*`、`eda.pcb_Primitive*.create`、`.epcb2` 源 |
| B | 只能在 GUI 规则管理器里设，API 无对应字段 | 网络类参数、差分/等长容差、层叠介电 |
| C | 无对象可设，用脚本做几何核查 | 净距、缝合孔间距、跨分割、stub |
| D | 只能人工看图/审图并写进阶段记录 | 端接位置、晶振禁区、散热通道 |

## 0. 三个前提（2026-11-09 HS约束Demo 实测，先看再落）

1. **写入成功 ≠ 已落盘**：`create*` 返回对象、`save` 返回 true，都可能没写磁盘（实测 API 建工程 + 裸窗口 `save` 恒 false）。判据是 `.epcb2` 的 mtime/大小发生变化，并能重新解析出该图元。
2. **约束对象 ≠ 执行器**：建差分对/等长组只是"声明"。布线器不会自动遵守，DRC 也不一定读；必须单独证明（实测：`USB_MATCH` 等长组建成，实际对内仍差 93.3mil）。
3. **在线核验可能整段不可用**：画布订阅失效时 `getRatlines`、`pcb_Drc.check` 全报"无相关订阅"，`openDocument` 返回 undefined。此时转**离线审计**：直接解析 `.epcb2`（格式 `<header json>||<payload json>|`），按走线端点/过孔中心做并查集连通与净距计算，并在交付里明确写"未在线核验"，不得默认通过。

## 1. 与 embedded-hardware-design 的阶段衔接

| 阶段 | 必须确定的 HS 约束 | EDA 动作（含出处） | 门槛 |
|---|---|---|---|
| 原理图（SCH-01～27） | 电源脚标电压+电流（HS-1-007）；滤波电容按 PCB 排列顺序画（HS-1-006、HS-4-061）；源端/终端电阻画在对应端（HS-1-007、HS-8-035）；关键网络标速率、走线层、长度关系（HS-1-007）；注明哪颗电容贴哪个脚（HS-4-073） | 约束载体是**网络名**（`VDD_3V3_1(200mA)` 括号内只是注释，HS-1-007），不把 EDA 参数塞进原理图；网表以 `sch_Netlist.getNetlist` 读回（`easyeda-pcb-verified-loop.md`） | ERC、SCH-23～27；电气变更需授权（SKILL.md 第 2 条） |
| PCB-V07 layout（开始大规模布线前） | 层叠/参考层定案（HS-8-011、HS-8-019、HS-8-024）；每组差分目标阻抗与叠层输入（HS-8-020、HS-7-055）；逐电源脚去耦清单（PCB-L01、PCB-L17、PCB-L20）；晶振与差分通道未被挤占（PCB-V07） | `pcb_Layer.setTheNumberOfCopperLayers(numberOfLayers)`、`getAllLayers`（`PCB_Layer.md`）；先建网络类/差分对/等长组骨架（`PCB_Drc.md`） | PCB-V07 layout 记录 + 全器件装配审查（PCB-V04） |
| 布线前规则设定 | 线宽/间距/过孔上限写入规则配置；电源与 GND 采用 20→10→20mil（PCB-R11）；过孔优先、少换层（PCB-G06、HS-8-053） | `getCurrentRuleConfiguration` 与 `saveRuleConfiguration(ruleConfiguration, configurationName, allowOverwrite)`（`PCB_Drc.md`），命名配置随板保存 | PCB-V07；规则快照哈希入记录（`pcb-stage-review.md` 第 2 条） |
| 布线后铺铜 | GND 缝合与电笼（HS-8-074、HS-8-075）；晶振下方挖空（HS-8-077）；20H 内缩（HS-8-072） | `pcb_PrimitivePour.create(net, layer, complexPolygon, pourFillMethod, preserveSilos, pourName, pourPriority, lineWidth, primitiveLock)`（`PCB_PrimitivePour.md`）；收尾 `rebuildCopperRegion` → `save` → 关闭重开复跑飞线与 DRC（`easyeda-pcb-verified-loop.md`） | PCB-G08 |
| 等长/差分复核 | 组内与组间（HS-7-056）、地址命令（HS-7-058）、时钟（HS-6-041）、对内（HS-7-059） | `pcb_Net.getNetLength(net)`（`PCB_Net.md`）、`createEqualLengthNetGroup(name, nets, color)`、`getPadPairGroupMinWireLength(padPairGroupName)`（`PCB_Drc.md`） | PCB-V07 final 的"差分阻抗计算、长度与真实参考回流" |
| 出图前复核 | 首次完整 DRC 零错误→泪滴→重铺→再零错误（PCB-V06）；逐层物理层/用途/Gerber 证据（PCB-） | `pcb_Drc.check(strict, userInterface, includeVerboseError)`（`PCB_Drc.md`）；`getGerberFile(fileName, colorSilkscreen, unit, digitalFormat, other, layers, objects)`、`getPcbInfoFile(fileName)`（`PCB_ManufactureData.md`） | PCB-V06、PCB- |

## 2. 约束 → EDA 落点 → 验证（主映射表）

### 2.1 网络类与线宽

| 约束 | 值 | EDA 落点（出处） | 验证 | 级 |
|---|---|---|---|---|
| 单端目标阻抗 | 50Ω，工程示例 55±15Ω（HS-8-014） | 网络类成员 `createNetClass(name, nets, color)`、`addNetToNetClass`（`PCB_Drc.md`） | `getAllNetClasses` 读回成员 | A |
| 差分目标阻抗 | 100Ω，示例 100±15Ω（HS-8-014）；DDR 差分 100~120Ω（HS-7-055） | 同上 + `createDifferentialPair` | `getAllDifferentialPairs` | A |
| 线宽由阻抗反算 | 表层 6mil→55.22Ω、内层 4mil→51.93Ω、内层差分 4/6mil→92.56Ω（HS-8-020） | 线宽随走线写入：`pcb_PrimitiveLine.create(net, layer, …, lineWidth, primitiveLock)`（`PCB_PrimitiveLine.md`）；"网络类线宽"参数无 typed API（见第 5 节） | 逐网读回线宽 + 阻抗表 | A/C |
| 电流定线宽/孔数 | `Imax = K·T^0.44·A^0.725`；单孔 1.5A@10℃、550mil/1oz 平面 6.1A（HS-8-066） | 线宽与并列过孔数；电源过孔多打而非加粗（HS-2-033、HS-8-065） | 按几何算截面积（C） | C |
| 平面有效宽度 | 几何 550mil 被过孔/信号割到 180mil → 2.75A（HS-2-034） | 布完平面不再穿过信号线，平面内禁密集非电源孔（HS-2-034） | 脚本按净距重算有效宽度 | C |
| 电源/GND 默认宽 | 20→10→20mil（PCB-R11） | 布线前落入规则配置（B） | 抽查最细处并记录降宽例外（`PROJECT_RULES.md` 局部降宽表） | B |
| 特殊网络 | VREF 20~25mil、与别线 ≥20mil（HS-7-061）；SPD 供电 20mil（HS-7-040） | 单独网络类 + 单独规则 | 读回线宽/间距 | A/C |

### 2.2 间距

| 约束 | 值 | EDA 落点（出处） | 验证 | 级 |
|---|---|---|---|---|
| 3W（信号对信号） | 中心距 ≥3×线宽（HS-8-044） | 网-网规则 `getNetByNetRules` / `overwriteNetByNetRules(netByNetRules)`（`PCB_Drc.md`，内容为 `Record<string, any>`，字段名未文档化） | DRC + 脚本量中心距 | B/C |
| 3H（信号对板边/参考面边缘） | ≥3×介质厚（HS-8-073） | 板边留白、平面内缩；无对应规则项 | 脚本量到板边/多边形边距离 | C |
| 20H | 电源层相对地层内缩 20×H（HS-8-072） | 铺铜多边形内缩（A） | 量内缩尺寸 | C |
| DDR 组内/组间 | 数据组内 25mil（HS-7-057）；地址组内 10mil、组间 25mil（HS-7-058） | 网-网规则或区域规则 `overwriteRegionRules(regionRules)`（`PCB_Drc.md`） | DRC + 抽查 | B/C |
| SENSE 与高速 | 同层 20mil 内不得有高速线，相邻层同查（HS-4-016） | 网-网规则 | 双开层人工 + 脚本 | B/C |
| 差分对旁边单端时钟 | ≥20mil（案例实测 2mil→20mil 好转，HS-3-038） | 网-网规则 | 脚本量最近点 | B/C |
| 安装孔 | 走线远离 ≥30mil（HS-8-078） | 区域规则/人工留白 | 脚本量孔心距 | C |
| 高压-低压 | ≥1.4mm，含相邻层，GND 属低压（HS-8-094）；GND-PGND ≥100mil（HS-8-097） | 禁布区 `pcb_PrimitiveRegion.create(layer, complexPolygon, ruleType, regionName, lineWidth, primitiveLock)`（`PCB_PrimitiveRegion.md`） | 脚本量净距 + 人工 | C |

### 2.3 差分对

| 约束 | 值 | EDA 落点（出处） | 验证 | 级 |
|---|---|---|---|---|
| 建对 | 正负网成对、命名唯一 | `createDifferentialPair(differentialPairName, positiveNet, negativeNet)`（`PCB_Drc.md`） | `getAllDifferentialPairs` 读回正负网 | A |
| 对内等长 | ≤10mil，主要目的是 EMC 不是时序（HS-7-059、HS-3-039） | 等长组 + 焊盘对组 `createPadPairGroup(name, padPairs)`（`PCB_Drc.md`） | `getPadPairGroupMinWireLength` + 两网 `getNetLength` 差值 | A/C |
| 同层与换层成对 | 尽量同层，换层两线一起换（HS-7-059） | 走线层不可在差分对象上锁定（无字段） | 脚本按层分类统计各自段长 | C |
| 阻抗一致 | 线宽、铜厚、对内间距、到参考面距离四量决定；间距全程不变（HS-3-039） | 叠层输入 + 线宽/间距（B、A） | 分段抽查线宽与间距 | B/C |
| 表层不走差分 | 表层 Er 不确定（HS-8-018） | 层选择 | 脚本统计表层差分线段长度 | C |

### 2.4 等长与走线长度

| 约束 | 值 | EDA 落点（出处） | 验证 | 级 |
|---|---|---|---|---|
| 延时换算 | 外层 140ps/in、内层 180ps/in（HS-5-004） | 换算表写进项目规则，跨层分段累加 | 脚本按层累加长度×单位延时 | C |
| 组内/组间 | 组内 20mil、组间 500mil、同层、过孔数相同、完整地参考（HS-7-056） | `createEqualLengthNetGroup(name, nets, color)` + `addNetToEqualLengthNetGroup`（`PCB_Drc.md`） | `getNetLength` 逐网比；过孔用 `getAllPrimitivesByNet(net, [EPCB_PrimitiveType.VIA])` 计数（`PCB_Net.md`、`EPCB_PrimitiveType.md`） | A/C |
| 地址/命令组 | 100mil（HS-7-058） | 单独等长组 | 同上 | A/C |
| 时钟组 | 同一驱动器各输出 ±100mil、同层、同过孔数、同负载（HS-6-041） | 单独等长组 | 同上；负载差按 1pF≈50ps 另记（HS-6-041） | A/C |
| 时钟"等谁" | 把 `Tflight-data − Tflight-clk` 调进 Tsu/Th 同时为正的窗口（HS-5-010） | 只在项目规则写目标方向，不落在 EDA 参数里 | 人工核算 + 实测 | D |
| 容差本身 | 差分对内/等长组容差 | `IPCB_EqualLengthNetGroupItem`、`IPCB_DifferentialPairItem` 只有 name/nets/color 与正负网，无容差字段 | 容差写进项目规则，用脚本判 | B/C |

> **执行器警告**：等长组/差分对**不改变布线行为**。实测中 4 批自动布线的 USB 对内长度差 93.3mil，而 `USB_MATCH` 组一直存在。判等长只能量 `getNetLength` 或离线累加，然后人工/脚本补蛇形。

### 2.5 过孔

| 约束 | 值 | EDA 落点（出处） | 验证 | 级 |
|---|---|---|---|---|
| 数量一致 | 同组过孔数相同（HS-7-056） | 手工控制；无"每组孔数上限"规则字段 | 逐网计数比对 | C |
| 回流孔 | 换层时信号孔旁加同属性参考孔，≤50mil（HS-8-042） | `pcb_PrimitiveVia.create(net, x, y, holeDiameter, diameter, viaType, designRuleBlindViaName, …)`（`PCB_PrimitiveVia.md`） | 脚本量信号孔到最近同网孔距离 | A/C |
| 电源孔 | 每颗去耦电容两孔（HS-8-064）；电源孔多打（HS-2-033）；可用花焊盘（HS-8-065） | 同上；焊盘`heatWelding`参数见 `PCB_PrimitivePad.md` | 计数 + 截图 | A |
| 少换层 | 过孔是容性负载（HS-8-053） | 布线约束（人工） | 逐网计数 | C |
| stub | 走靠外层，或背钻（HS-8-054） | 无起止层字段（见第 5 节） | 按栈层手算，写入制造备注 | C/D |

### 2.6 铺铜与缝合

| 约束 | 值 | EDA 落点（出处） | 验证 | 级 |
|---|---|---|---|---|
| 板边电笼 | 边缘每 100–200mil 一个地孔；表层 200–400mil 地线串起；信号层 20–40mil；信号线不出笼；不连成环（HS-8-074） | 逐点建 GND 过孔 + 表层地线（A）；无"缝合间距"规则 | 脚本按孔序量间距与环闭合 | C |
| 表层铺地 | 充分打孔、禁孤立铜箔（HS-8-075） | `preserveSilos` 保持 `false`（`easyeda-pcb-verified-loop.md`） | 覆盖率 + 填充数 + 截图 | A |
| 散热片接地 | 接地铜箔充分打孔（HS-8-076） | 同 2.5 | 截图 | A |
| 晶振区 | 正下方挖空、不走线、不铺电源面（HS-8-077） | 禁布区 + 挖空多边形 | 双开层看图 | C |
| 铜皮连通性 | 铺铜不参与连通判定，仅靠铜皮相连的焊盘仍需走线（`easyeda-pcb-verified-loop.md`） | 补线而非补铜 | 飞线与 DRC 复跑至 0 | A |

### 2.7 层叠

| 约束 | 值 | EDA 落点（出处） | 验证 | 级 |
|---|---|---|---|---|
| 层数 | 由飞线密度与电源种类估，先布局后定层（HS-8-012）；四先决条件：层数/板厚/目标阻抗/Er（HS-8-011） | `setTheNumberOfCopperLayers(numberOfLayers)`（`PCB_Layer.md`） | `getAllLayers` 读回层数与类型 | A |
| 参考层 | 取几何最近的地/电源层（HS-8-019）；电源与地紧邻放板中央（HS-8-023）；分割电源层上方只走低速（HS-8-024） | 层属性 + 走线层选择（A/D） | 双开层检查回流（HS-8-002） | C/D |
| 板厚与削边 | ≤14 层常用 1.6mm，≥16 层 2mm 以上，削边区不得有信号（HS-8-013） | 板框/削边多边形 | 人工 + 板框坐标 | D |
| 对称 | 材料与厚度上下对称（HS-8-021） | 无叠层介电字段（见第 5 节） | 板厂叠层图人工比对 | B/D |
| 阻抗计算 | 选模型→输 Er/铜厚/H/目标 Z0→得 W→按板厂线宽取整→回算（HS-8-020） | EDA 外计算，结果只落成线宽 | 回算记录入 `PROJECT_RULES.md` | C |

### 2.8 电源平面分割与跨分割

| 约束 | 值 | EDA 落点（出处） | 验证 | 级 |
|---|---|---|---|---|
| 禁跨缝 | 高速线跨越平面缝隙即回流绕行（HS-8-040） | 走线层与平面归属人工规划 | 同时打开走线层与参考层（HS-8-002） | D |
| 必须跨时桥接 | 电容/磁珠桥接，且信号回流与桥位置重合（HS-8-085、HS-8-083） | 桥接器件放置（A）+ 走线 | 人工审图 + 截图 | D |
| 电源面当参考 | 需层间距近、耦合好（HS-8-041）；电源分块会让参考不完整（HS-8-016） | 分割用按 net 分块的 `pcb_PrimitivePour.create` | 脚本求走线与分割多边形交点 | C |
| 平面内禁走信号 | 电源平面路径上禁走信号、禁密集非电源孔（HS-2-034） | 布线约束 | 脚本按 net 图元与平面多边形求交 | C |

### 2.9 器件布局

| 约束 | 值 | EDA 落点（出处） | 验证 | 级 |
|---|---|---|---|---|
| 去耦 | 就近、引线越短越好、加粗收益<20%（HS-8-063）；每电容两孔（HS-8-064）；INTVCC 与外置 C20 紧贴引脚（HS-4-060、HS-4-073） | 器件坐标（A）；距离无规则字段 | 人工 + 阶段记录逐脚证据（PCB-L01、PCB-L17、PCB-L20） | D |
| 晶振 | 磁珠+电容紧贴电源脚；下方挖空；第二层非地层则铺地多孔（HS-8-077） | 坐标 + 禁布区 | 截图 + 双开层 | D |
| 端接位置 | 源端靠输出脚、终端靠输入脚；放中间等于加 stub（HS-3-065、HS-8-035）；RT 放在最后一个负载之后（HS-7-062） | 器件坐标 | 距引脚距离量测 | D |
| ESD 器件 | 分级 放电管→压敏→TVS，TVS 最靠近被保护器件（HS-8-091）；必须在接口主干上（HS-8-093） | 器件坐标 | 距离 + 拓扑截图 | D |
| 散热通道 | 散热齿/连接器顺风向、高功耗放出风侧、高度沿风向递增（HS-8-111）；温度敏感件远离热源（HS-8-110） | 器件坐标与朝向 | 平面图人工核对 | D |
| 器件不重叠 | 本体/庭院不重叠（PCB-L22） | 坐标 | 脚本或 DRC 辅助 | C |

## 3. DRC 查得到 / 查不到

| 查得到（`pcb_Drc.check(strict, userInterface, includeVerboseError)`，`PCB_Drc.md`） | 限制 |
|---|---|
| 安全间距（Clearance 类） | 当即可信（`easyeda-pcb-verified-loop.md`） |
| 断连（Connection 类） | 先与飞线对照，避免缓存误判 |
| 线宽/孔径/环宽/板边等规则管理器已有项 | 只查**已配置**的规则；未设的网络类不会被查（PCB-R11 等默认值须先落规则） |

| 只能脚本或人工 | 手段 |
|---|---|
| 等长、组间、差分对内长度差（HS-7-056/058/059、HS-6-041） | `getNetLength` 差值 + 分段按层累加（HS-5-004） |
| 过孔数一致（HS-7-056） | `getAllPrimitivesByNet(net, [EPCB_PrimitiveType.VIA])` 计数 |
| 3W/3H/20H（HS-8-044、HS-8-073、HS-8-072） | 坐标几何量测 |
| 缝合孔间距与电笼完整性（HS-8-074） | 孔序排序后量间距 |
| 跨分割与回流路径（HS-8-040、HS-8-041） | 双开层看图 + 图元与多边形求交 |
| stub 与换层成对（HS-8-054、HS-7-059） | 逐网按层统计段数与层序 |
| 去耦/晶振/端接/ESD/散热位置（HS-8-063/077/035/091/111） | 人工审图，写 PCB-V07 记录 |
| 铜箔有效宽度与载流（HS-2-034、HS-8-066） | 按实际几何算 A 后套公式 |

## 4. 最小可执行约束表（直接抄进 `PROJECT_RULES.md` 的"网络类与信号"表）

| 网络/组 | 类型 | 线宽(mil) | 间距(mil) | 阻抗(Ω) | 等长容差 | 过孔上限 | 来源 HS |
|---|---|---|---|---|---|---|---|
| CLK_* | 单端时钟 | 6（示例） | 3W  | 50±15 | 同驱动器 ±100 | 同层同孔数 | HS-8-020、HS-8-044、HS-8-014、HS-6-041 |
| DQ 组（DQ+DQS+DM） | 单端数据 | 4（内层示例） | 组内 25 | 50~60 | 组内 20 / 组间 500 | 组内相同 | HS-8-020、HS-7-057、HS-7-055、HS-7-056 |
| DQS±、CK± | 差分 | 4/对内 6（示例） | 对内最小且恒定 | 100~120 | 对内 10 | 成对换层 | HS-8-020、HS-3-039、HS-7-055、HS-7-059 |
| ADDR/CMD | 单端 | 4 | 组内 10 / 组间 25 | 50~60 | 100 | 组内相同 | HS-7-058、HS-7-055 |
| VREF | 模拟偏置 | 20~25 | ≥20 | — | — | 少 | HS-7-061 |
| 3V3/1V8 | 电源 | 20→10→20（PCB-R11）+ 载流回算 | 3H  | — | — | 按 `Imax` 反算（HS-8-066） | PCB-R11、HS-8-073、HS-8-066 |
| GND | 地/铺铜 | 表层 200~400、信号层 20~40 | 缝合孔 100~200 | — | — | 不连成环 | HS-8-074 |
| 普通信号 | — | 默认 | 3W  | — | — | 少换层 | HS-8-044、HS-8-053 |
| RESET | 单端 | 默认 | 不与被采样脚长距离并行 | — | — | ≤2 | HS-6-005 |

单位与落位约定：PCB 侧坐标 1 单位=1mil（`easyeda-api/SKILL.md` 坐标单位表）；表内每个数值都要能在 `PROJECT_RULES.md` 找到对应的"计算/取整/例外"记录，模板本身不作为通过结论。

## 5. 诚实边界：当前文档未发现的做法

以下 8 类在 easyeda-api 文档中没有可用接口或字段，**按人工或脚本几何核查**，不得按猜测写 API 名。

| 类别 | 文档证据（缺什么） | 替代做法 |
|---|---|---|
| 网络类线宽/间距参数 | `IPCB_NetClassItem` 只有 name/nets/color（`IPCB_NetClassItem.md`）；`createNetClass(name, nets, color)` 只带成员与颜色（`PCB_Drc.md`） | GUI 规则管理器设置；或改 `.epcb` 源里的 `RULE`/`RULE_SELECTOR` 行（`format/pcb/rule.md`：选择器支持 `["NET_CLASS", …]`、`ruleOrder` 0–5，但 `ruleContext` 内容为"decided by EDA"，未文档化） |
| 差分/等长规则的容差 | `IPCB_DifferentialPairItem` 只有 name/positiveNet/negativeNet；`IPCB_EqualLengthNetGroupItem` 只有 name/nets/color | 容差写进项目规则；`getNetLength` 差值脚本判定 |
| 层叠介电与阻抗 | `IPCB_LayerItem` 只有 color/id/name/type；`IPCB_SubstratePhysicalProperties` 只有 numberOfLayers/substrateMaterial；`getCurrentPhysicalStackingConfiguration` 只回 name/layerCount/list | EDA 外算阻抗（HS-8-020），EDA 只设层数（`setTheNumberOfCopperLayers`） |
| 过孔起止层与 stub | `PCB_PrimitiveVia.create(net, x, y, holeDiameter, diameter, viaType, designRuleBlindViaName, …)` 无起始/终止层参数（`PCB_PrimitiveVia.md`） | 按栈层与板厚手算 stub（HS-8-054），背钻写制造备注 |
| 跨分割与回流路径 | 无"参考平面/回流路径"查询接口 | 同时打开走线层与参考层看图（HS-8-002）+ 图元与平面多边形求交脚本 |
| 缝合/电笼/20H/禁布区 | `pcb_PrimitiveRegion.create` 只有 `ruleType` 名与多边形，无规则内容字段；无缝合孔规则 | 逐点建孔与多边形内缩（A），间距用脚本量（HS-8-072/074） |
| 器件布局类距离 | 无"器件-器件最小距离""禁布区"之外的距离规则 | 人工审图并写入 PCB-V07 layout 记录（`pcb-stage-review.md` 第 3 条） |
| DRC 覆盖范围 | `check` 只返回通过/违规数组，文档未列出等长、差分、3W、缝合的判定项 | 一律按第 3 节第二张表逐项脚本复核 |

A 级写入后必须读回（`easyeda-pcb-verified-loop.md` 的"写入即验证"清单）：写线宽/孔/铺铜后读回对象与网表，再复跑飞线与 DRC；只改视觉不改铜路的操作不算核验。

## 6. 脚本化布线的落点补充（2026-11 音频接收板实测）

| 需求 | 可用做法 | 判定要点 |
|---|---|---|
| 芯片移动后重布线 | 先 `dump_router_pads.js` 导出当前焊盘（含旋转后的局部宽高），再生成扇出，再布线 | 扇出坐标写死的脚本在芯片移动后必错；顺序固定为 挪件→导出→扇出→布线 |
| 大量图元写入 | `lceda-pro.exe invoke --session <id> --ext-uuid eda --code-file <js>` | `--code "$(cat …)"` 在 Windows 会 "Argument list too long"；超过约 32KB 一律用 `--code-file` |
| 写入后画布丢失 | 关文档再开文档，然后空转等待（原理图约 6s、PCB 约 14–16s）再操作 | 重启 EDA / 电脑后画布订阅会失效，空转是必需的，不是慢 |
| DRC 明细 | `pcb_Drc.check(false,false,true)` 后立刻读 `errData` | `errData` 只在刷新后首次检查时通常有值，再查就空；需要明细就"刷新→查一次→立刻落盘" |
| 违规对象定位 | 用 `errData.obj1`（真实图元 id）取对象 | `obj1Suffix` 是描述后缀，不是 API id，拿它删对象会删错 |
| 板载天线 | 天线本体用单独网络（`ANT`/`ANT_PCB`），2mm 净空区用多边形+脚本双向核查 | EDA 无"天线净空"规则类型，只能建禁布区 + 脚本量距 |
| 0Ω 天线选择器 | 两个相邻焊盘（如 `R19_1/R19_2`）+ 外接天线通孔，放在净空区外 | 原理图网表里可能没有这个跳线，交付说明里必须写"贴=板载 / 不贴=外接" |
| 90° 折角审计 | 按 网+层+端点 配对中心线，算夹角，切 45°（切角 ≤0.2mm） | 天线本体排除；固定 stub 最容易残留直角 |
| 过孔规则 | EDA 板级"最小过孔外径"可能固定 0.5mm 且改不动 | 嘉立创 0.3 孔 / 0.4~0.45 外径免费，但 EDA 规则不认时按 0.6mm 外径布线 |
| 通孔避让 | 所有钻孔（含 SLOT）按全层避让绘制掩膜 | 焊盘 SLOT 值 <10 时按 0.01inch×10 解释；槽长轴跟焊盘长边 |
| 备份文件 | 备份 `.epcb2` 放工程目录**外** | 放进工程目录会让文档改名、`save` 静默失败 |

### 6.1 收尾判定的离线脚本（2026-11-17 补充）

| 需求 | 可用做法 | 判定要点 |
|---|---|---|
| 判断"是否布完" | 解析 `.epcb2` 的 LINE/VIA/POURED + 网表，做 `nets(板) − nets(铜) = ∅` | 布线器自报 `failed=[]` 不算；硬编码 ORDER 必漏网（实测漏 `SW_DCDC`） |
| 找孤立焊盘 | 逐焊盘并查集：pad ↔ 同网线/孔/铺铜相交，同网 pad 同分量 | 按 料号+脚号+坐标 点名；GND 与真漏网分开报 |
| plan 与板是否一致 | 应用后重新 dump 实际板子，对**实际铜**做连通/净距 | 实测 plan 857 段 vs 板 927 段；存在悬空尾巴与自交 |
| 读铺铜坐标 | `POURED.pourFill` 单位是 **0.01 inch（10 mil）** | 直接按 mil 读会把整板铺铜读成小块 |
| TH 环铜/槽孔掩膜 | 画 pad 外形（环）与 SLOT 跑道形，对所有层生效；钻孔另画 | 只画钻孔 → 实测 17 处 TH Pad→Track、6 处 Slot→Track |
| 线宽/间距核验 | 按 RULE `safeSpacing` 矩阵：Track-Track 0.102mm，其余 0.152mm，Slot/Region 0.3mm | 0.152mm 在文件里存成 5.9843（mil 表示） |

### 6.2 原理图符号"全灰"的诊断（2026-11-18 补充）

| 步骤 | API | 判据 |
|---|---|---|
| 读元件绑定 | `sch_PrimitiveComponent.getAll` → `getState_Symbol` | 返回 `{uuid, libraryUuid}`；libraryUuid 多为系统库 0819… |
| 查系统库 | `lib_Symbol.get(uuid, libraryUuid)` | 返回 undefined = 系统库里没有这个符号 → 渲染灰块 |
| 查工程库 | `lib_Symbol.get(uuid, 'project')` | 返回对象 = 符号其实在工程库（副本），只是 libraryUuid 标错 |
| 找同名正品 | `lib_Symbol.search(name)` | 取 `name` 相同、libraryUuid=系统库的项 |
| 验证几何 | `lib_Symbol.getRenderImage` 两者字节 hash | hash 相同才可安全重绑（引脚位置一致，导线不断） |
| 修复 | GUI「更新器件」或改元件 Symbol 属性 | 重绑后需重启 EDA 复验渲染；本版本重开文档会丢画布且 save=false |
