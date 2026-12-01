# IoTJ 论文更新工作簿

> 本文件记录主稿的已确认决策与实验依据。长期术语和口径见 [Keys.md](Keys.md)。历史记录用于追溯，不代替当前正文。

## 当前主稿同步记录（2026-11-25）

- **Testbed 1**（`70b02f8`）：已同步 `evaluation.tex` 的英文和中文注释。RuleRecommendation 子集包含 2,028 个家庭、57,371 条规则。发布数据未提供房间布局和阈值，据此按家庭分别分析，将每个家庭视为单房间，并按规则语义补充阈值。已核对[归档输入配置](../../../实验结果/02_Testbed1/Large_Scale_Testing/input_packages/)，开空调的规则示例直接写成“例如，一条规则为当温度高于某一阈值，开启空调，我们将其设置为当温度高于28摄氏度，开启空调。”门、窗和加热器等安全敏感设备依据已有工作的通用安全策略选取。未更改原始输入和实验结果。
- **Evaluation 与 Design**（`9d4a30a`）：保留 Testbed 1 的 7,156 个安全敏感实体、688,831 条 RIG 交互、5,670 条 USTG 交互以及最终识别出的 2,785 对规则。Testbed 2、Testbed 3 和消融以具体案例解释结果。Design 用卧室灯和室外摄像头串联 TCAE、RIG、USTG 和断言验证。正文恢复 Testbed 2 性能图，图注不列事件总数。
- **检测用语与 IoTGuard**（`bd7a77b`、`5c94a04`）：评估统一使用“静态检测”和“动态检测”。IoTGuard 使用已发布的适用策略检查设备操作和状态，表中只统计能从测试记录确定所涉规则对的策略告警。正文不写告警逐项归类过程。
- **现行结果**：Testbed 2 使用 11 对会导致非预期状态转换的有向规则，包含 29 个手动触发场景，本工作静态与动态 TP/FP/FN 分别为 11/4/0、11/0/0。Testbed 3 的扩展静态评估使用 31 对有向规则。本工作与 IoTMediator* 的静态 F1 均为 1.000，仅按公开记录中属于本文范围的 29 对评估时均为 0.967。动态列使用 19 组交互、5 组对照的检测器实际报告。评估依据、R3/R4 复测和措辞约定见 [Testbed 3 动态检测与评估口径](../../实验结果/Testbed3-动态检测与评估口径_2026-11-30.md)。
- **规则写法**：不得擅自给规则、触发器或测试起名字。有编号就用编号，无编号则写清触发条件和设备动作，不用自造简称。
- **Testbed 3 规则编号**：正文采用 R9、R10 等简写。IoTCom 对这两条规则的重复写入报告涵盖两个方向。公开记录只收录 R9 → R10，因此 R10 → R9 在本评估中计为误报。
- **物理通道示例**：Testbed 2 的摄像头案例按卧室灯开启、R06 在 19:00 检查阳台光照强度是否低于阈值 80、摄像头是否开启来叙述。不用设置具体读数的措辞。
- **正文要求**：讲清背景、启发、设计、测试及结果。修改经过和内部统计过程只在这里记录。Metrics 只交代评估单位、方向、用于评估的规则对及 TP、FP、FN 的定义，不在此处引入住户偏好。正文和表注直接写“可能导致非预期状态转换的规则对”，首次出现时交代来源。术语禁用清单见 [Keys.md](Keys.md) 文首现行约定。

## 实验数据统一目录（2026-11-10，唯一新输出根）

用户要求所有相关测试数据集中到`E:\School\CST\3-论文\1-规则冲突检测\实验结果`，以后所有实验数据都放这里。已复制并逐文件SHA-256核验46,670个文件，约2.76GiB；原位置不删除，原始JSON/日志不改写，旧路径映射和完整清单保存在`00_索引`。历史数据中的15对、旧21组或共同激活映射不自动成为当前结果。

- [最新结果与基准](../../../实验结果/00_索引/最新结果.md)
- [完整归档说明](../../../实验结果/README.md)
- 最新中文汇总：`../../../实验结果/01_结果汇总/Testbed2-用户偏好与机器人20分钟复测_2026-11-09.md`
- 最新机器结果：`../../../实验结果/03_Testbed2_Testbed3/benchmarks/user_review_results_20261109/results.json`
- 未来新实验：`../../../实验结果/06_新增实验/`

代码入口`HomeAgent/src/experiment_paths.py`与`src/runtime_test/central_experiments.py`已设置新根目录，旧测量脚本快照保留原样。本文档下方保留的路径为历史来源；不要继续向旧`IoTJ/实验结果`写新数据。本次不改论文正文、数字、图表或原实验日志。

## 用户偏好与机器人20分钟配置复测（2026-11-09）

作者复核三对正常联动及两项误配置，最终将ICA2改为15:15，机器人工作20分钟，ICA1→MC1为静态FP。Testbed2与消融正例现11对，Testbed3仍30对。详细优先约定见Keys.md A.0.7。

用户要求实际复测并二次确认单条在线配置更新、令牌内存读取及虚拟状态操作。备份后只把ICA2 trigger.to由15:30改15:15，其余字段和其他17条规则不变。29项主测已完成，三组消融和IoTMediator两适配的反馈前后输出分别保存。不是推导结果，也不按十份检测输出计十次执行。原87次、pilot及其他旧归档全部保留。

六组TP/FP/FN为2/5/9、11/6/0、11/4/0、11/2/0、2/0/9、11/0/0。主表静态反馈前、动态反馈后，差值同时包含用户参与；固定相同用户反馈后，本工作静态11/1/0（F1=0.957），动态11/0/0（F1=1.000），仅ICA1→MC1差异属于本次部署时序断言。用户三项正常联动不再监测单独归因用户反馈。

IoTMediator原版动态反馈后2/7/9、物理版7/7/4，同三项用户选择对两者同样生效。仍为既有HA适配，不称原生多平台重跑；IoTGuard部分映射及其他缺失动态列仍明确。正文Evaluation、Abstract、Conclusion已同步新基准、实际结果与中文注释，Testbed1/3数值不改。

汇总：`../../实验结果/Testbed2-用户偏好与机器人20分钟复测_2026-11-09.md`；原始数据：`custom_test2/benchmarks/user_review_retest_20261109_full`；计分：`user_review_results_20261109/results.json`。机器人时长由虚拟时钟与显式结束状态实现，仍不代表真实物理测量。

## 恢复实验核查与基线版本确认（2026-11-09）

读取实验核查进度存档后恢复任务。用户授权仅从src/.env选择HA_TOKEN在内存使用，HA地址更新为10.135.33.20；禁止在归档/命令行/输出写令牌。在线检查25个虚拟实体、18条原规则与本地一致，没有其他活动自动化引用；回调接收地址10.135.10.254已实际验证。未修改自动化或.env。

用户再次确认IoTMediator为原论文方法复现，IoTMediator*为接入物理通道兼容功能的版本。含semantic物理功能的发布screen执行只作补充，不能重新命名为原版并覆盖两版本设置。探索结果保留适用范围通知，修订有向静态结果另存directed_static_update_20261109_variants，具体约定见Keys.md A.0.5。

消融补测与独立核验已完成：18条原规则及15个有向正例不变，三组Runtime各29项，合计87次实际HA执行。主测为audited_ablation_20261109_v3，窗口补测为audited_ablation_20261109_supplement，统一结果为audited_ablation_20261109_summary/results.json。两轮部分记录已标interrupted_superseded，日志保留但不计分。11项本地断言回归测试通过，不将软件单测当作设备实验。

六组TP/FP/FN为5/2/10、15/2/0、15/0/0、15/2/0、5/0/10、15/0/0；TCAE+Runtime新增安全关窗FP，FullMethod与TCAE+Security仍同为满分，不宣称Runtime的全局F1增益。FullMethod全部15方向均有实际报告；光照/运动/温度/水流仍为明确人工输入，不证明真实物理因果或累积过冷。修复源无限pending、条件前后判断和重复open等问题均在新入口，不改旧输出。

正文更新Evaluation、Abstract、Conclusion及必要的IoTMediator版本说明，英文同步中文注释。Testbed2表使用15有向对；Testbed3为30有向参考一致性，其中本工作和IoTMediator*均30/2/0；原版分别保留5/7/10与22/0/8。七方法完整可比独立动态输出尚未齐全，不用共同activate填表；T2只报告本工作新动态结果，其他列标未报告；T3本轮只列静态。旧21组及79/385不作为本工作新动态结论。

汇总与全部TP证据见`../../实验结果/实验数据更新_2026-11-09.md`。Keys.md A.0.6优先于下方旧实验表；旧性能归档未重新测量，正文明确不属于新入口延迟。

## 前置章节写作调整（2026-11-06）

用户授权直接修改Introduction、Background、Challenges及Design衔接，要求每段英文配中文注释，严格沿用当前风格，尽量复用作者和师姐提供的描述，不照搬SHADOWPROV的取证对象或措辞。主线为规则交互→安全敏感设备与保护要求→已有分析能力及不足→规则/部署/安全信息的关键观察→静态分析与运行时检测。

Introduction删除长攻击分类和robot动机，按安全问题、分析能力、灯光/摄像头案例、检测需求、关键观察、方案及贡献重排。Background压缩为规则与物理通道、威胁模型、同一动机案例；Threat Model保留恶意规则组合与误配置范围，不添加设备直接攻陷能力。Challenges三项分别对应交互表示、安全判定、执行确认。Design改写Overview并补模块间过渡，保留所有公式、表格、规则建模示例和检测实现。

已有motivating_example_figure.png移到Introduction引用一次，两个旧图标签同图保留；其内容仍为Rule B在19:00触发、光照强度作为条件。Intro首次定义与预期状态偏离或保护动作被阻止相关的UST；不将普通交互本身等同UST。IoTMediator描述保留原文物理关系和动态验证能力。所有固定术语连字符规则不变。

实验核查已暂停并独立保存到`../../实验结果/实验核查进度存档_2026-11-06.md`；当前暂定结果及人工物理输入问题不得当作已验证提升写入Intro。本次不改Evaluation数据和机制。逐段修改说明在本次回复汇报，用户已有进度.md暂存删除不纳入本次提交。

## 动态检测命名与消融实际报告重计分（2026-11-04）

前次七方法动态表使用共同`activate()`进行事后映射，不是各检测器运行时输出，不能仅改名为动态检测；该表不用于覆盖论文动态实测。此次消融改为直接读取已完成45次HA测试中的各消融检测器实际报告，统一15个有向正例。三组Static为新本地构建（Security含方向相关安全门修正），三组Runtime为实际报告重计分；非新HA重跑。

消融TP/FP/FN依次5/2/10、15/2/0、15/0/0、15/1/0、5/0/10、15/0/0；F1依次0.455、0.938、1.000、0.968、0.500、1.000。原日志不改写，结果见`custom_test2/benchmarks/ablation_directed_actual_reports_20261104/results.json`，中文见`../../实验结果/消融实验-有向规则对实际报告重计分.md`。两组满分不能证明Runtime的F1增益；尚未独立触发安全的IA3→MC1，不能声称已验证其排除效果。

Testbed3两个基准外方向是T1_R12→T1_R3、T1_R12→T1_R11：开窗和加热的对立温度作用被双向展开，发布基准仅含加热引发高温开窗的方向。按固定基准计FP，不等价于证明现实中安全；IoTMediator*增加物理路径后并不保证无基准外报告。

## 统一有向规则对评估口径（2026-11-04，历史）

作者确认：所有阶段按有向规则对评分，静态/动态用同一标准正例；有方向的触发/条件保留原方向，无方向动作冲突双向展开，再按有向对去重。危险反向纳入正例，恢复安全状态的反向不纳入。Testbed2当前15对；Testbed3发布25条CAI记录中的9条无方向冲突展开去重后30对，不再沿用21组选首方向。

新统计为`E:\Programming\MyWork\HomeAgent\custom_test2\benchmarks\directed_shared_oracle_20261104\results.json`。所有方法预测与正例分开保存，本方案不再采用`set(expected)`；Testbed3独立映射30个命中、2个未匹配。详细汇总见`../../实验结果/Testbed2-Testbed3-有向规则对重算.md`。

当前动态表是对现有HA/模拟触发记录采用共同外部激活判据的映射，不是七方法原生动态新实测；Testbed2 IoTGuard缺少部分两规则配对证据，原始告警另列保留。本方案方向相关安全门也需要在正式检测入口复测。因此本次不把映射指标自动覆盖论文的运行时列，不修改旧归档；旧静态类型/动态incident消融表待新口径正式实测后替换。完整优先级规则见Keys.md A.0.4。

## 六组消融完整实测与标注核验（2026-11-04）（历史，计数规则已更新）

Level仅表示最终评分阶段，每组列一行。已完成三组静态重新构建与三组动态实测，保留原18条规则。作者确认增加关窗后高温重开案例，每组15次独立触发、三组共45次真实隔离HA执行，动态统计11个不同非预期状态转换。

核验后，机器人运动使关窗条件失败不能计为误报：安全配置要求窗户关闭，同一次测试却由ICA2打开窗户。ICA1→MC1条件禁用与ICA1→ICA2条件允许静态分开记录，动态合并为I06，仍只计一个转换。静态真值增至13条类型化交互；这是标注修正，不改写原始观测，也不是检测器改进。

六组TP/FP/FN依次为5/2/8、13/6/0、13/1/0、11/2/0、5/0/6、11/1/0；F1依次为0.500、0.813、0.963、0.917、0.625、0.957。FullMethod仍保留一个误报：关窗后重开测试温度保持27.1°C时报告累积制冷。没有人为改成零误报。

统一结果：`E:\Programming\MyWork\HomeAgent\custom_test\results\COMPONENT_ABLATION_UNIFIED_20261104\results.json`。42次原触发和3次补测均有事件、操作及最终状态记录，跨组触发操作已核对一致。令牌只在用户授权后由本地进程使用；.env、HA自动化配置和旧归档均未修改。连接失败记录保留但不计分。七方法主比较未重跑，不将本次标注修正悄然套用到其他实验表。详细计数见Keys.md消融节。

## 动态评估触发过程表述（2026-11-04）

Evaluation 改用具体触发过程说明动态验证，不再笼统使用“轨迹”“回放”。Testbed3 说明为手动构造触发事件后在现有模拟器中执行规则交互，保留静态结果与触发状态转换的对照验证判据，不将模拟执行改写为原生部署。消融最初使用14次/10个转换的旧归档，现已按作者确认补测并核验为每组15次测试、11个转换。按作者要求删除464个发布日志案例的补充验证中英文段落；不删除原始数据，也不改其他章节。其余实验数字保持不变。

## USTG 与规则交互的表述约定（2026-11-03）

USTG 指图；具有 direct-action、direct-trigger 等类型的是图中记录的、可能导致非预期状态转换的规则交互。Evaluation 的正文、表头和中文注释必须区分图的规模、规则交互类型及交互数量、忽略方向与类型后去重的规则对数量，不再将交互类型简称为 USTG type。具体规则见 `Keys.md` 的 A.0.2 节。本次未修改实验数字或数据来源。

## 固定术语连字符约定（2026-11-01）

`smart home`、`physical channel` 和 `device deployment information` 保持无额外连字符的固定写法，包括修饰其他名词的情况。“智能家居系统”写作 `smart home system`，按语境使用复数 `smart home systems`。保留 `safety-sensitive`、交互类型名称中的连字符及 `post-execution`。以上固定术语统一写法，不改中文、公式、类型定义或模型机制。完整规则见 `Keys.md` 的 A.0.1 节。

## 阶段和模块名称大小写约定（2026-11-01）

正文使用 `runtime detection`、`static analysis` 等句首式大小写；句首写作 `Runtime detection`、`Static analysis`，不因指代模块就改为 `Runtime Detection`。RIG、USTG、UST、TCAE 等缩写保留大写。章节标题与架构图标签保留标题式大小写，paragraph 标题保留现有句首式大小写。完整名称清单见 `Keys.md` 的 A.0 节。本次不改中文、公式或模块机制。

## 早期版本与评估材料（2026-10-28 历史快照）

> 下表保留当时的计数口径，不用于当前主稿。现行设置及结果见文首。

- 当前工程为 `IoTJ/paper`，采用 IEEEtran journal 格式。下方 AsiaCCS 会议要求及早期评估记录仅供历史追溯，不是当前投稿要求或数值依据。
- 实验结果唯一新入口：`../../../实验结果/`，即 `E:\School\CST\3-论文\1-规则冲突检测\实验结果`；旧`IoTJ/实验结果`仅作历史来源。原`paper/参考/实验结果/`不恢复。
- 当前结果及边界以 [Keys.md](Keys.md) 的文首现行约定和[统一实验结果索引](../../../实验结果/00_索引/最新结果.md)为准。正文统一用“非预期状态转换”。

| 实验 | 当前规模与口径 | 本工作结果 |
|---|---|---|
| Testbed1 | 2,028家庭、57,371规则，仅静态；Zone为合成whole_home | RIG 688,831；USTG 5,670；唯一规则对2,785 |
| Testbed2主比较 | 18规则；静态12条类型化交互投影成11个忽略方向/类型的唯一规则对；15轨迹/11个运行时非预期状态转换 | 静态与运行时TP/FP/FN均11/0/0 |
| Testbed3主比较 | 14规则；25条CAI记录归并为21组、每组选定一个方向；静态参考集合一致性、Python独立场景回放 | 21组均覆盖；不是原生多平台部署或独立静态发现验证 |
| Testbed3补充 | 464个发布event-operation案例，79正例/385负例 | TP/FP/TN/FN为79/0/385/0，与21组主实验分开 |
| 六组消融 | 18规则、13条类型化静态交互、每组15次测试/11个动态转换 | 静态5/2/8、13/6/0、13/1/0；动态11/2/0、5/0/6、11/1/0 |
| 静态性能 | 16规则、7次完整分析 | 中位数709.586 ms、P95 802.614 ms |
| 运行时性能 | 12场景、52个HA规则事件；服务器收到事件至检测完成 | 中位数2.168 ms、P95 5.866 ms |

- 基线统一称 IoTMediator*；IoTMediator+E、IoTMediator+C+Z、IoTMediator+Channel+Zone 均为历史别名。只有本工作与IoTMediator*额外使用Zone/可达区域。
- HA中的IoTMediator及IoTGuard行为是外部适配；DIAC、IoTCheck、IoTCom运行时结果是外部轨迹回放，不宣称原生运行时部署。
- Testbed3脚本对本工作及IoTMediator*采用发布参考集合，动态判据为已构造场景发生且规则对属于相应静态集合。论文应直接说明该复用边界。
- 指标使用Precision、Recall、F1；Testbed3正例场景运行时使用Coverage。原Accuracy及FPR公式分别实际为Recall和1−Precision，已纠正名称。
- Testbed2与Testbed3各使用一张静态/运行时合并表，标签为 `tab:testbed2-results` 和 `tab:testbed3-results`，不混合左右统计单位。
- 当前四个RQ：大规模静态结构、两个测试平台的检测结果、组件消融、本工作检测延迟。消融和性能为独立归档，不声称重新按主比较规模完成。
- 2026-10-28仅核对文稿；2026-11-04完成静态消融与45次隔离HA动态执行，单独记录真值标注修正，未覆盖旧实验。
- 逐项核对依据与尚需实验验证的问题见 [评估一致性核对](评估一致性核对.md)。

---

## 历史写作与决策记录（其中旧评估数值不再生效）

## 1. 会议要求（已核验）

- **会议**：ACM Asia Conference on Computer and Communications Security (ASIACCS) 2027，澳门，2027-07-12 至 2027-07-16。
- **最相关 track**：Hardware, Side Channels, and Cyber Physical Systems；必要时也可评估 Software Security, Formal Methods, and Programming Languages。
- **格式**：英文 PDF；最新版 ACM Sigconf 双栏格式；不得修改边距或字体。
- **篇幅**：技术论文正文最多 **12 页**；参考文献与清晰标记的附录总计最多另加 **10 页**。审稿人不必阅读附录。
- **匿名**：双盲；不得出现作者、单位、致谢、可识别 URL 或自我识别的 PDF 元数据。
- **强制附录**：参考文献后必须有 Open Science，至多半页；涉及伦理/安全问题时必须有 Ethical Considerations，至多半页。
- **截止日期（AoE）**：Cycle 1 提交 2026-08-21；Cycle 2 提交 2026-12-11。当前系统时间为 2026-08-19，Cycle 1 时间非常紧张。
- **Open Access**：2027 年 ACM Open 模式；需由作者自行核查机构是否参与 ACM Open/是否适用 APC。

官方来源（2026-08-19 核验）：

- https://asiaccs2027.cityu.edu.mo/home/index.html
- https://asiaccs2027.cityu.edu.mo/call-for-papers/index.html

## 2. 当前材料与有效性状态

### 论文材料

- 当前 LaTeX 根目录：`..\`
- 初始论文：`初始论文.docx`（仅作旧设计和叙述材料参考，**其中旧实验结论、旧图、旧性能结果不可复用**）。
- 语言风格样本：`sampler.pdf`。
- 当前草稿使用 `acmart` / `sigconf` / anonymous，方向正确；但各节仍大量使用旧术语和旧实验，必须系统重写。

### 已归档的新实验材料

位于 `实验结果\`：

- `HA_test.xlsx`：统一汇总大规模、静态、动态、性能结果。
- `LATEST_STEP4_STEP5_METRICS_SYNC_
## 8. 已确认的正文大纲（写作基线，2026-08-20）

> 目标：先形成约 14 页双栏正文草稿，随后由作者进行删减以满足 AsiaCCS 的 12 页正文限制。当前草稿仍必须遵守双盲、真实引用、真实实验边界；不为凑篇幅虚构结果或机制。

```text
Abstract
1 Introduction
2 Background and Problem Statement
  2.1 Rules, execution contexts, and environmental effects
  2.2 Threat model
  2.3 Three field problems
3 Motivating Example
  ET1→ET2: smoke → sprinkler → water_flow → safety-relevant main-valve closure
4 Design Challenges
  C1 TCAE-based low-cost environment-aware association representation
  C2 RAG→USTG safety filtering
  C3 UST reporting and reviewable reports
5 Design
  5.1 Overview
  5.2 Rule Modeling
  5.3 RAG Construction
  5.4 USTG Extraction
  5.5 Runtime Event Monitoring
  5.6 Assertion Verification
  5.7 UST Reporting
6 Evaluation
  6.1 Experimental setup and metrics
  6.2 RQ1: rule-association structure in real-world configurations
  6.3 RQ2: static-analysis and runtime-detection effectiveness
  6.4 Reviewable report examples
  6.5 RQ3: component contribution
  6.6 RQ4: static-analysis and runtime-detection latency
7 Related Work
8 Conclusion
Appendix: Open Science; Ethical Considerations; optional detailed rule/oracle tables
```


### 8.1 2026-08-20 方法修订记录

- 将 **Safety-Sensitive Device Configuration semantic information** 移至 **RAG Construction and USTG Extraction** 之前。
- 以 $q=\langle\eta,\sigma^{safe},\kappa\rangle$ 定义 safety predicate，并以 association-specific USTG retention predicates 覆盖八类 rule association。
- 为八类 USTG 类型分别给出运行时断言：source execution、target event/condition/action-ready、环境观测（适用时）和关系特定 live-assertion verification $M_\rho$；不引入统一固定时间窗口。
- 将长 USTG 集合公式拆为 `align` 两行；将 indirect-action retention 公式拆为表格内两行。
- Evaluation 已扩展为五个 RQ；F1 图 legend 已移到右上方图外区域，避免覆盖柱状标签。
- 删除论文正文中对 earlier draft / previous version / safety score / `intime(\cdot,\delta)` 的提及，并进行 `not` 模式的叙事性清理。



### 8.2 参考文献恢复与来源核验（2026-08-20）

当前 `paper.bib` 与初始仓库 `wasa-github-bk/Detection/paper.bib`、`wasa-github-bk/Prevention/paper.bib` 均含 29 个相同条目；此前 PDF 仅显示 22 条的原因是 ACM BibTeX 只输出正文实际引用的条目。

本次恢复前逐篇核验了候选论文的正式出版来源和具体内容，仅恢复与正文论述直接对应的 5 篇：

| Key | 正式出版核验 | 本文引用位置与用途 |
|---|---|---|
| `huang2023survey` | ACM Computing Surveys, DOI `10.1145/3629517` | Related Work 开头：IoT smart home conflict detection 的综述、taxonomy 与方法分类。 |
| `chen2019multi` | IEEE ICPADS 2019, IEEE Xplore `8975726` | Rule/application association：IoTIE 对 SmartThings/IFTTT 的物理与跨应用 interaction extraction。 |
| `wang2019charting` | ACM CCS 2019, DOI `10.1145/3319535.3345662` | Physical environment interactions：iRuler 对 trigger-action IoT platform attack surface 的分析。 |
| `yagita2015application` | IEEE/ACM workshop paper, 2015 | Rule/application association：smart home application-conflict detection system。 |
| `shehata2007using` | Science of Computer Programming, DOI `10.1016/j.scico.2006.11.002` | Feature interactions：smart home policy interaction 的 semi-formal detection。 |

未恢复：`alharithi2019detecting`（博士论文）与 `hamza2022hsas`（IoT app malware / deep-learning analysis，与本文 rule association/USTG 主线不直接对应）。当前正文实际引用 27 条，`paper.bbl` 为 27 条；没有 arXiv-only 或预印本引用。



### 8.3 运行时多类型联合告警语义（2026-08-20）

- 已核验受控运行时检测记录：同一执行事件的 JSONL `detections` 集合可以保留多个已确认 association。IA1$\rightarrow$IA2 在 I03 可同时具有 `env-trigger`（R03）和 `indirect-action`（R04）证据。
- 正文将此明确为 **one joint runtime warning**：当一个 rule-execution episode 中多条 USTG association 的断言同时满足时，告警一次性列出所有 matched types，并为每一类型提供独立的 rule/TCAE/safety-sensitive device configuration/assertion-verification evidence。
- 评分层将该联合告警作为一个 runtime incident，避免对同一执行 episode 重复计数；association-level audit 保留所有命中的类型。因此受控实验有 11 条 static association positives 和 10 个 runtime incidents，I03 是唯一的 2-to-1 聚合。



### 8.4 五组消融实验纳入记录（2026-08-20）

- 用户提供的已有资产已核验：`E:\Programming\MyWork\HomeAgent\custom_test\ablations`、`module_ablations` 和 `tca_family_static`。其中旧 `TCA_FAMILY_STATIC_RESULTS.json` 使用旧 rule UID/10-positive oracle，不能直接用于当前论文。
- 已按当前 16-rule / 5-zone、11 association / 10 incident oracle 重建统一消融汇总，并归档：`实验结果\PAPER_ABLATION_20260820_final.json`、`实验结果\PAPER_ABLATION_20260820_final_ZH.md`。
- 完整运行时重放在隔离 HA 虚拟测试实体上完成；检测仅返回 `default`，不拦截或修改自动化。敏感凭据未写入实验日志、汇总或论文。
- 新增论文 `RQ4: Component Ablation` 和 `figure/ablation_results.pdf`；原性能问题顺延为 `RQ5`。
- 五组设置：TCA-only、TCAE、TCAE+Safety、TCAE+Runtime、Full framework。静态 association-level 与 runtime incident-level 指标严格分表，并保留 I03 的 one joint warning / two matched types 语义。
- 原始运行时重放审计记录保留在 `E:\Programming\MyWork\HomeAgent\runtime_logs\paper_ablation_20260820_abl2_tcae_runtime_*` 与 `...\paper_ablation_20260820_abl1_full_method_*`；汇总脚本为 `src\runtime_test\analyze_paper_ablations.py`。归档结果不含 HA token。



### Confirmed writing rules

- Background/problem may draw on the initial thesis (`初始论文.docx`) and current old manuscript for factual scaffolding, but old experimental results, old figures, and superseded claims are not reused.
- Instrumentation is an implementation detail rather than a method contribution. The body describes dynamic detection as monitoring rule events and device states, traversing relevant USTG associations, and applying assertion verification; it does not present instrumentation, source-code location, protocol, function, or line-level implementation detail.
- TCAE's environment component $E$ includes zone (including reachable zones), channel, and direction/polarity.
- The method stages are **static analysis** and **runtime detection**. UST reporting produces a **reviewable report**; this presentation mechanism is not an independently evaluated usability result.
- P3 is **the deployment and operating cost of dynamic detection**. Environment parameter computation/update is a supporting example, not the topic of P3.
- The requested working length is approximately 14 double-column pages before author-directed shortening.
- **Draft status (2026-08-20)**: a full rewritten LaTeX draft was generated and compiled as `..\paper.pdf`. The current compiled document is **13 pages including references and appendices**. It includes eight PDF figures (architecture, motivating water-flow chain, large-scale concentration, controlled-oracle effectiveness, component ablation, runtime stages, template-based report structure, and direction-aware action scoring), formal TCAE/RAG/USTG definitions, the safety-sensitive device configuration table, a detailed controlled oracle table, reporting-evidence analysis, and a five-setting component-ablation table. It is a coherent content baseline approaching the requested approximately 14-page working draft. Any final expansion must use further justified formal detail, testbed/oracle analysis, and figures rather than padding prose or reusing retired images.

ZH.md`：大规模重分析指标。
- `CONTROL_CONFLICT_STATISTICS_LATEST_ZH.md`：大规模 direct/action control 支撑统计。
- `DYNAMIC_CANDIDATE_PRECISION_AUDIT_FINAL_ZH.md`：动态 incident 级审计。
- `PERFORMANCE_REPORT_20260819_ZH.md`：性能测量边界和结果。

### 评估记录有效性

本段旧版16规则/10转换与旧大规模5,534/2,765统计已停用；当前数值和独立归档边界见本文顶部及 `Keys.md` 的“C. 当前评估口径”。历史消融记录保留用于追溯，不可直接套用主比较的15轨迹/11转换。

## 3. 已确认的术语与写作约束

1. 正文中“智能家居系统”统一使用 **smart home system**；按语境使用复数 **smart home systems**。`smart home` 仅用于指代智能家居/家庭、标题或一般居住场景，不能替代 `smart home system`。
2. 禁止将研究对象统称为 **rule conflict** 或 **rule interaction**。统一使用：
   - **rule association（规则关联）**：静态层发现的直接或经环境传播的规则关系；
   - **unexpected state transition（非预期状态转换）**：在安全语义下值得在运行时确认的关联；
   - **static detection results（静态检测结果）**：静态 USTG 输出的总称，不能称“非预期状态转换候选”。
3. 允许在 related work 中准确复述已有论文的原始术语，如 IoTMediator 的 CAI / potential race condition；不得把其术语扩展为本工作的总概念。
4. 图模型统一以**有向、带类型的 rule association / USTG association**叙述。
5. `direct-action` 与 `indirect-action`：静态存储可使用有向表示以保留证据；**检测/incident 汇总不按方向重复计数**。动态日志保留两个方向的实际执行分析，供未来处理策略选择；本稿不实现或评估处理。
6. 不得主张 HomeAgent 目前实现 CMAI、手动控制优先级或运行时拦截/回滚。当前动态服务器只返回 `default`。
7. 不得将静态关系或 testbed positive 直接称为现实中“已确认危害”；动态轨迹证明的是受控 HA 轨迹中的 incident 复现。
8. IoTMediator+Channel+Zone 为 **external adaptation baseline**，不是原生 IoTMediator 功能。
9. 性能节只报告本工作测量值与边界，不做 IoTMediator 性能优劣比较。
10. 禁止 AI 式“先否定、再肯定”对照句式；使用直接、可核验的陈述。
11. 禁止使用旧的“消除九个 IoTMediator FP”、17-rule/32-device/7-zone、DeepSeek 外部审计、旧合成性能曲线等结论。

## 4. 初步重写蓝图（待用户逐项确认）

| 部分 | 当前问题 | 建议的新内容 | 状态 |
|---|---|---|---|
| Abstract | 沿用旧 RCDG/冲突术语、旧“9 FP”结论 | 聚焦 zone-aware TCAE、RAG→USTG、state-machine runtime confirmation，以及新的大规模/HA 结果 | 待确认 |
| Introduction | 问题表述泛化，贡献不匹配新证据 | 从“association ≠ unexpected transition”切入；介绍 physical channel、safety semantic information、runtime confirmation | 待确认 |
| Motivating Example | 卧室/温室不对应当前 HA 实测 | 采用 **forged-presence → SM1 → DCA1/DT2/DCD1** 摄像头保护链；展示同一 security_mode 写入同时使条件成立、使条件失效及关闭安全设备 | 待确认 |
| Definitions & Threat Model | 当前没有严谨 threat model；TCAE/RIDG/RCDG 旧定义不一致 | 给出 home、zone、channel、TCAE、association、USTG、safety-sensitive device configuration、incident、attacker capability 与非目标 | 待确认 |
| Method | RCDG/safety score/固定时间阈值与当前实现不一致 | **八类 rule association 是本工作的方法发现与核心贡献**：direct-trigger、environment-trigger、direct-condition-allow、direct-condition-disable、indirect-condition-allow、indirect-condition-disable、direct-action、indirect-action。`indirect-action` 采用广义定义，含 opposed-effect 与 cumulative-effect 两个子型。TCAE/RAG/USTG、physical polarity/zone reachability、safety-sensitive device configuration 与 assertion verification 共同实现对八类关联的建模、静态筛选和运行时确认。**分类贡献与静态语义/图构造贡献合并为一项。**不创造总流程名称；仅说明 future resolution interface | 已确认 |
| Evaluation | 旧 17-rule 结果、旧图、旧性能不能使用 | 研究问题：RQ1 大规模结构；RQ2 静态；RQ3 HA 动态；RQ4 本工作性能。明确 oracle 与 incident 口径 | 待确认 |
| Related Work | 可保留骨架，但需术语、论断、引用核验 | 分安全策略、物理影响、状态机/混合检测；客观比较能力与输入假设 | 待确认 |
| Conclusion | 旧冲突处理主张无效 | 总结“检测框架与证据”，不主张 prevention enforcement 已验证 | 待确认 |
| Appendix | 已有 Open Science / ethics，但匿名 artifact 链接尚未准备 | 形成半页 Open Science + 半页 ethics；附加完整 association table、oracle、HA scenario trace 说明 | 待确认 |

## 5. 已确认的第一轮写作决策（2026-08-19）

### 5.1 威胁模型与来源

- 非预期状态转换可由两类来源造成：
  1. 攻击者注入恶意规则；
  2. 用户错误配置规则。
- 大规模数据中“相同触发器、相反动作”等配置现象可作为错误配置的动机和支撑统计，但不应直接将每条此类规则标为真实危害。
- 威胁模型将参考 IoTMediator：攻击者可引入规则或操纵可被规则信任的输入；本文不假定攻击者直接控制安全敏感执行器。

### 5.2 物理语义与部署输入

- Channel 和 zone 被定位为用户应提供的基本部署信息，而不是本文自动推断的知识。
- 本工作使用这些输入建立可达性和作用方向关系；不主张从少量实验自动获得跨季节、跨建筑均有效的精确物理效应模型。
- IoTSafe 类依赖计算/预测的物理模型时，开门、开窗、外界天气和季节变化会使估计偏离实际。该点应作为“为什么运行时状态确认仍然必要”的问题背景，不夸大为对已有工作的全面否定。

### 5.3 命名和标题

- 论文中不使用 `HomeAgent`。统一称 **this work**，不引入 agent 概念。
- **[已确认] 标题**：`Hybrid Detection of Safety-Relevant Unexpected State Transitions in Smart Homes`。
- 首次出现使用 `automation rules (rules)`；后文统一使用 **rules**。

### 5.4 Motivating Example 的方向

- **[已确认] 主 motivating example**：ET1→ET2 消防水流链。ET1（烟雾→喷淋）提高 `water_flow`；ET2（高水流→关闭安全相关总水阀）可由用户误配为节水/漏水规则，或由攻击者注入。该链展示“规则动作→环境变化→后续规则触发”。论文只将其表述为安全相关设备可用性的非预期状态转换，不宣称 HA 虚拟状态已证明真实管路必然断供。IoTMediator 论文也使用类似的 space-heater→temperature-threshold→window 物理连锁例子作为动态验证动机。
- **[已确认] 第二例**：I03 HVAC 对冲用于解释慢性阈值跨越；I04/I05（空调与开窗的同向累计 effect）用于展示本工作相对于两个基线的明确覆盖增益。
- 来源叙事：规则可来自用户误配置或攻击者注入；不在图中断言所有 ET2 实例均恶意。
- 目标：展示原生 IoTMediator 的 candidate taxonomy 不含环境 trigger；C+Z adapter 可建立环境关联，但不保留同向累计 effect。慢性环境变化、外部扰动和季节性说明预标定物理幅度不能单独提供反事实因果归因；本工作运行时确认关联在轨迹中被激活。


### 5.5 威胁模型

- **[已确认] 双来源模型**：攻击者可安装/注入具备平台权限的 rule；用户也可能错误组合原本各自合理的 rules。
- 两类来源均不直接篡改安全敏感执行器；影响经 rule action、被信任传感器输入和环境状态传播。
- 该模型在正文中与 IoTMediator 的多控制来源/动态监控背景对齐，但本工作不评估 CMAI 或手动控制优先级。

## 6. 当前需要讨论并确认的第二轮问题

## 7. 论文结构、领域问题、实施挑战与贡献（第四稿，待确认）

### 7.1 采用的论文叙事结构

参考 `sampler.pdf` 的“背景/观察或问题 → 示例 → 设计挑战 → 方案 → 评估”推进方式，本稿拟采用：

```text
1. Introduction
   背景、规则（automation rules 的首次定义）、威胁来源、三个领域问题、贡献概览。
2. Background and Problem Statement
   TCA、Home Assistant 规则与环境关系背景；系统说明三个领域问题。
3. Motivating Example
   ET1→ET2 消防水流链；说明误配置/注入 rule 如何经 environment-trigger 导致安全相关状态转换。
4. Design Challenges
   三项“实现本工作时遇到的挑战”，按后续方案顺序展开。
5. Design
   TCAE → 八类 rule association → RAG → the safety-sensitive device configuration / USTG → 静态—动态确认与结果呈现。
6. Evaluation
   大规模结构、静态 association oracle、HA runtime incident、仅本工作的性能。
7. Related Work
8. Conclusion
```

“领域问题”是为什么需要本工作；“设计挑战”是实现本工作方案时必须解决的具体困难；“贡献”是本文实际交付的机制和证据，三者不混写。

### 7.2 本工作解决的三个领域问题（Problem Statement）

| 领域问题 | 现有方法的具体局限 | 本工作解决方向 |
|---|---|---|
| **P1：需要系统化规则关联分类** | 现有 taxonomy 常围绕 race、potential race、chained execution 等模式。部分模式存在嵌套；以 IoTMediator 为例，其原生 CAI candidate taxonomy 没有系统覆盖 environment-trigger、环境条件允许/禁止、或同向累计 physical effect。 | 基于 TCAE 定义 systematic rule-association taxonomy。 |
| **P2：静态检测结果的误报空间大** | 静态模式匹配得到的是结构候选，不等于安全相关非预期状态转换。以相反动作为 potential race 的候选前提会生成大量待验证对象；同一关联在不同家庭安全目标下也可能具有不同含义。 | 用 the safety-sensitive device configuration 与 association-specific semantic information 从 RAG 筛出 USTG；仅让安全相关 static detection results 进入运行时确认。 |
| **P3：动态检测的部署和运行代价高** | 动态检测若直接覆盖大量 rules 或静态候选，需要持续获取状态、匹配事件并维护运行上下文，部署与在线开销会随监测范围扩大。为处理区域和物理环境影响，IoTSafe 一类方案还需额外计算环境参数；设备、环境或布局变化后，这类参数不易及时更新，可能需要重新测试、训练或校准。 | 使用静态检测先将一般 rule associations 筛为 USTG，再仅对 USTG association 进行动态检测；TCAE 使用用户提供的离散部署语义，不以精确环境幅度模型作为持续运行前提。 |

### 7.3 本工作实施时的三个挑战（Design Challenges）

挑战顺序与方案顺序一致：先构建规则环境模型和关联语义，再筛选 USTG，最后完成面向用户的结果呈现与轨迹确认。

| 实施挑战 | 为什么实施困难 | 本工作处理方式 | 论文表述边界 |
|---|---|---|---|
| **C1：以统一且低成本的语义描述规则与环境关联** | 需要同时表达直接状态关联、经环境触发/影响条件的关联，以及不同实体的动作经共同通道产生相反或累计 effect；又不能把每次部署变化都变成重新训练精确环境模型的问题。 | TCAE 中的环境部分 $E$ 直接包含 **zone、channel 和 direction/polarity**；其中 zone 配置包含可达区域信息。基于 TCAE 定义八类 rule association，并构造 RAG。 | 不在 TCAE 后额外并列“reachability/effect direction”模块；不估计物理 effect magnitude，不声称唯一物理因果。 |
| **C2：从大量一般关联中筛出需运行时确认的非预期状态转换** | 单纯关联不等于安全问题。若将全部 RAG 关系持续送入动态检测，状态获取、匹配和用户审核的开销都会增加。 | the safety-sensitive device configuration 标记安全敏感设备及其安全语义；association-specific rules 从 RAG 构造 USTG，仅对 USTG 关系进行静态结果解释和运行时确认。 | 大规模中 RAG 688,831 tuples 与 USTG 5,534 directed typed static detection results 的差异是结构筛选证据，不是危害频率或全局 accuracy。 |
| **C3：以用户可理解的方式呈现已确认的关系及其运行时状态** | YAML/API、entity IDs 和类型化图边难以让普通用户判断误配置或注入 rule 的影响；同时静态结果还需结合实际轨迹解释是否已激活。 | 使用 translation templates，将 association type、两条 rule 的动作/触发或条件、TCAE 环境证据、safety predicate 和运行时 observation 组织为可审阅说明；运行时侧采用静态—动态结合和 assertion verification。 | 采用与 IoTMediator 处理选项说明相似的“表格 + 示例 + 模板化说明”呈现思路；不把“易理解”作为经过独立可用性实验验证的性能结论，也不将插桩或具体代码位置作为方法内容。 |

### 7.4 贡献如何对应上述问题与挑战

贡献不是挑战的同义改写。最终 contribution 列表暂定为：

1. **Association semantic information, RAG construction, and USTG extraction.** TCAE uses zone (including reachable areas), physical channel, and direction/polarity to represent rule associations. Static analysis constructs the RAG and extracts the USTG through association-specific predicates in the safety-sensitive device configuration. This contribution addresses P1, P2, C1, and C2.
2. **Runtime detection and UST reporting.** Runtime event monitoring observes rule events and device states, traverses relevant USTG associations, and applies assertion verification on observed traces. UST reporting uses templates, tables, and examples to generate a reviewable report containing association evidence, environmental evidence, safety context, and runtime observations. This contribution addresses P2, P3, and C3. The body does not present instrumentation or source-code locations as method content, and the report is not an independently evaluated usability result.
3. **Evaluation with separated evidence scopes.** 在 2,028 households / 57,371 rules 上报告静态结构结果；在受控 HA Testbed 上评估 11 条 association oracle、10 个 runtime incidents 和 FP 压力轨迹；单独报告本工作性能并给出测量边界。

### 7.5 旧稿如何写、与新稿有什么差异

旧稿没有单列 “Challenges” 小节。其 Introduction 和 Motivating Example 隐含讨论：物理传播/zone 语义、用户情境下的安全含义、以及静态分析过近似；随后以 TCAE、Physical Channel Configuration、the safety-sensitive device configuration、RIDG/RCDG 和 assertion verification 响应。旧稿的逻辑与上述背景—问题—示例—挑战—设计推进方式相近，但三类内容没有显式分层。

新稿保留该清晰推进方式，同时完成以下替换：

1. `rule conflict` / `rule interaction`、RIDG/RCDG、Safety-Sensitive Device Configuration 和 safety score，替换为 rule association、unexpected state transition、RAG/USTG、the safety-sensitive device configuration 和 association-specific retain semantic information。
2. 旧六类关系替换为八类 association，并将其作为第一项方法贡献贯穿定义、图和评估。
3. 旧稿以 `intime(\cdot,\delta)`（默认 0.01 s）表述动态逻辑；新稿使用无统一固定时间窗口的 event/assertion verification state machine。
4. 旧稿的“generated reports preserve sufficient causal and safety information”一类未经针对性评估的易理解性结论不保留；新稿仅陈述 template-based reporting 的设计与呈现方式。

