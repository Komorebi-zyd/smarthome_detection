# IoTJ 论文关键表述表

> 写作以本文件的现行约定、当前主稿和对应实验记录为准。下方旧方案、旧计分及旧路径仅供追溯。术语、数字或实验口径有变化时，同步更新本文件、工作簿和正文。

## 当前写作与评估口径（2026-11-25）

- 主稿呈现完整的研究：背景、启发、设计、实验设置和结果。修改过程、告警逐项归类和统计中间操作留在工作记录。正文只保留理解实验和结果所需的计量单位、测试条件和案例解释。
- 评估中使用“静态检测”（`static detection`）和“动态检测”（`runtime detection`）。比较多种方法时明确写“比较各方法的检测结果”。Design 中 `static analysis` 仍指构建 RIG 和提取 USTG 的分析阶段。
- 用“使设备偏离预期状态”描述检测对象。条件禁用时，写清条件为何失效及设备实际保持在哪个状态。正文、图表与中文注释不用“保护动作”或 `protective action`，也不用“映射”或 `map`、`mapped`、`mapping` 来代称实验操作。正文、表注和中文注释写“可能导致非预期状态转换的规则对”（`rule pairs that may lead to unexpected state transitions`），不用“参考规则对”、`reference pairs` 或 `positive pairs` 代称。交代来源和计数后，后文可写“其中……对”。正文不使用“计分”，也不使用 `score` 作动词或 `scoring` 来描述实验评估。直接说明结果针对哪些规则对，给出方向、TP、FP、FN 的定义以及 Precision、Recall 和 F1 的计算方式。Metrics 不引入住户偏好。
- 涉及物理通道的测试按设备动作、物理通道效应、目标规则求值时的阈值关系和设备结果来叙述。不要写“将光照强度设为某值”或“将读数设为某值”。测试中的阈值关系不是对设备实际影响幅度的独立测量。
- Testbed 1 的单房间布局、规则阈值及统计见本文件 [Testbed 1](#testbed-1仅静态检测)。阈值示例直接描述规则：例如，一条规则为当温度高于某一阈值，开启空调，我们将其设置为当温度高于28摄氏度，开启空调。这里配置的是规则中的阈值。
- Testbed 2 按 11 对会导致非预期状态转换的有向规则对评估，在 Home Assistant 上手动触发 29 个场景。动态检测结果来自本工作、IoTMediator 和 IoTMediator* 实际生成的报告。IoTCom、IoTCheck、DIAC 提供静态检测结果。IoTGuard 使用已发布的适用策略检查设备操作和状态，表中只统计可根据测试记录确定所涉规则对的策略告警。
- Testbed 3 的扩展静态评估用 31 对有向规则：29 对来自 IoTMediator 公开记录，两对来自 IoTGuard 已发布的设备预期状态要求（加热器开启时窗户应关闭）。仅缺少自身限制条件而独立执行的 R9/R10 不纳入评估。公开记录口径与扩展口径分开。动态检测用 19 组交互及 5 组对照，逐场景使用三个检测器的实际报告。详见 [Testbed 3 动态检测与评估口径](../../实验结果/Testbed3-动态检测与评估口径_2026-11-30.md)。
- 正文按测试配置与实际执行结果解释动态检测，不使用“固定住户偏好”一类措辞，也不把静态与动态结果的全部差异归于断言验证。
- 不擅自给规则、触发器或测试起名字。已有编号时直接用编号。没有编号时，写明规则何时触发、满足什么条件、执行什么设备动作，不用“高温触发器”或“开窗规则”等自造简称。
- Testbed 3 的正文直接使用 R3、R9、R10 等规则编号，不加 `T1_` 前缀。归档中的完整标识和原始记录保持不变。
- 性能图为 `figure/runtime_latency_testbed2.pdf`，图注写 Testbed 2，不列事件总数。静态中位数/P95 为 709.586/802.614 ms，动态为 2.168/5.866 ms。动态计时从服务器开始处理规则事件到得出检测结果。静态归档使用 16 条规则，不将其写成 18 条规则的复测数据。

## A. 名称与对象

| 概念 | 英文固定写法 | 中文含义 | 使用规则 |
|---|---|---|---|
| 系统 | **this work** | 本文提出的检测框架 | 论文中不用 HomeAgent 名称；不引入 agent 概念。 |
| 智能家居系统 | **smart home system** | 由设备、自动化规则和运行状态组成的智能家居系统 | 正文中“智能家居系统”统一使用 `smart home system`；按语境使用复数 `smart home systems`。`smart home` 仅用于指代智能家居/家庭、标题或一般居住场景，不能替代 system。 |
| 规则交互 | **rule interaction** | 一条规则通过设备状态或物理通道影响另一条规则的触发器、条件或动作 | 本文静态分析的基础对象。本文统一使用 rule interaction。 |
| 风险相关规则交互 | **risk-relevant rule interaction** | 由 the safety-sensitive device configuration 从 rule interactions 中筛出的、需要运行时确认的关联子集 | 静态检测的目标对象；覆盖 safety 和 security 语义。 |
| 非预期状态转换 | **unexpected state transition** | 规则交互使安全敏感设备偏离预期状态，包括设备在应达到预期状态时仍停留在另一状态 | 静态检测识别可能导致这种结果的交互，动态检测判断这种结果是否在本次执行中发生。 |
| 非预期状态转换图 | **unexpected state transition graph (USTG)** | the safety-sensitive device configuration 从 RIG 导出的、承载 risk-relevant rule interactions 的有向、带类型关系图 | 图和输出称 USTG / static detection results；不称 USTG candidates。 |
| 规则交互图 | **rule interaction graph (RIG)** | 静态分析中承载全部 rule interactions 的有向带类型图 | 不使用 RIDG。 |
| TCAE | **Trigger--Condition--Action--Environment (TCAE)** | 扩展规则模型 | 环境部分含 zone、channel、direction/effect。 |
| 安全敏感设备配置 | **the safety-sensitive device configuration** | 描述安全敏感设备的预期状态及适用上下文的配置 | 本论文特定表述；正文统一使用 the safety-sensitive device configuration；小节标题可使用 Safety-Sensitive Device Configuration。该配置用于从 RIG 中选出可能使设备偏离预期状态的交互。 |
| 断言验证 | **assertion verification** | 根据规则事件与设备状态验证交互是否在本次执行中成立 | 本论文动态检测的固定表述；不改称 assertion-based monitor。 |
| 静态结果 | **static detection results** | USTG 中输出的交互 | 禁止称“unexpected-state-transition candidates”。 |
| 运行时非预期状态转换 | **runtime unexpected state transition** | 运行时评估中发生并需要检测的非预期状态转换 | 以当前实验协议为计数依据；原始归档中的 incident 不翻译为“突发事件”，也不把不同归档的计数单位混合。 |


## A.0.8 实验数据统一保存位置（2026-11-10，优先于下方历史路径）

- 用户指定统一根目录：`E:\School\CST\3-论文\1-规则冲突检测\实验结果`。所有后续实验输入归档、原始日志、结果、消融、性能及汇总均放这里，不再写到IoTJ/实验结果或代码工程的results/benchmarks/runtime_logs。
- 从paper/参考访问统一目录使用`../../../实验结果/`。最新入口`../../../实验结果/00_索引/最新结果.md`；中文汇总在`01_结果汇总`；已归档benchmark在`03_Testbed2_Testbed3/benchmarks`；新实验在`06_新增实验/<测试集>/<run_id>`。
- 已非破坏性复制46,670个文件约2.76GiB：完整Large_Scale_Testing复现包、Testbed2/3所有benchmark版本、受控输入、原始运行/性能日志、发布操作记录及相关适配和脚本。每个复制文件的SHA-256与源一致，原文件不删除。
- 原JSON/JSONL中的路径、原始观测、事件时间及哈希不改写；旧绝对路径通过统一目录`00_索引/路径映射.json`定位。下方历史路径仅说明当时来源，不作为今后新输出位置。
- 统一路径模块`HomeAgent/src/experiment_paths.py`；默认安全运行入口`src/runtime_test/central_experiments.py`，默认只打印路径；在线操作仍需用户授权，离线计分可直接使用统一归档。
- 不复制.env、凭据、设备数据库、缓存、Office临时文件或无关材料；Testbed1选择完整最终复现包，重复早期批次及旧端点失败日志保留原处但不混入当前队列。
- 本次只整理文件和路径，不改变测试结果、用户偏好、正例、论文实验数字或检测机制。

## A.0.7 用户复核基准与新时序复测（2026-11-09，优先于A.0.6）

- 作者确认DT1→DT2、SM1→DCA1、SM1→DT2是正常执行，计为用户反馈前静态FP；用户取消对这三个有向联动的关注后，动态不再监测它们。不删除规则、不停止动作、不用评分脚本事后隐藏告警。同等选择用于具有用户偏好处理的IoTMediator及IoTMediator*适配。
- MC1→IA3保留为误配置/恶意规则组合的正例：用户希望过热且有人在家时才开窗，无人在家仍应关窗，但当前IA3缺少该条件。SM1→DCD1保留为正例：居家时关安防，但夜间仍期望开启夜间保护；先前模式改变阻止所需夜间动作。当前DCD1实际动作为开启摄像头，不能误写成该规则实际已经开启安防模式。
- 作者最终修订ICA2触发时刻为15:15；ICA1于15:00启动机器人，工作时长20分钟，15:20结束，机器人导致的运动输入随之结束；MC1仍15:30检查无运动并关窗。ICA1→ICA2仍为正例，ICA1→MC1改为当前部署不会发生的静态FP，不能再强行保持运动到15:30。旧15分钟/ICA2 15:30的提法不生效。
- Testbed2及消融统一正例15减去上述3个普通交互与ICA1→MC1，共11个有向正例。静态参考与动态参考保持一致；原15对版本作为历史不覆盖。Testbed3保持原30对，不应用本次用户标签。
- 用户再次要求实际复测并明确二次授权：仅从src/.env选择HA_TOKEN、连接10.135.33.20、操作25个虚拟实体/虚拟时钟、备份并仅修改ICA2在线trigger[0].to由15:30为15:15。其他配置不可改，原日志保留。基准与源文件版本为testbed2_user_review_20261109，新在线复测独立归档user_review_retest_20261109_full。
- 同一实际回调独立送入三组消融和两个IoTMediator适配的反馈前/反馈后实例，10份输出不冒充10次HA执行。动态前后完整流分别保存；用户取消关注在初始化加载候选时生效，不读取真值做告警过滤。
- 主表按作者要求列“静态用户反馈前”“动态用户反馈后”；这种差值同时包含用户参与和断言验证，不能全归功Runtime。必须同时给出使用相同用户反馈的静态对照，从而单独观察ICA1→MC1因实际工作结束而不成立的运行时作用。
- 机器人20分钟在虚拟时钟中显式设置结束、释放运动；这是HA真实规则执行下的受控时序复测，不是20分钟实体机器人实测，不宣称测得传感器真实物理因果。
- 新29项实际HA场景执行与10份独立检测输出均完成并核验。结果为user_review_results_20261109/results.json；6项pilot单独保留不与主测重复计数，之前87次归档保留为历史配置。
- 六组消融的静态为反馈前、动态为反馈后：TP/FP/FN依次2/5/9、11/6/0、11/4/0、11/2/0、2/0/9、11/0/0；F1依次0.222、0.786、0.846、0.917、0.308、1.000。不将此跨阶段差异全部解释为Runtime增益。
- 固定相同用户反馈后，本工作静态11/1/0（F1=0.957），仅多ICA1→MC1；实际FullMethod11/0/0（F1=1.000）。这单项差异由20分钟机器人工作结束后的断言检查产生。实际动态反馈前FullMethod11/3/0，反馈后11/0/0，三项差异属于用户选择。
- IoTMediator实际动态适配反馈前2/10/9、反馈后2/7/9；IoTMediator*反馈前7/10/4、反馈后7/7/4。两版本均实际在初始化应用同三对用户取消关注，未加入本工作断言。保留原适配source pending等局限，不宣称新原生多平台部署。
- Testbed2静态用户反馈前：本工作11/4/0、IoTMediator2/10/9、IoTMediator*7/10/4、IoTGuard部分映射3/2/8、IoTCom7/15/4、IoTCheck1/7/10、DIAC2/4/9。IoTCom/IoTCheck/DIAC针对新ICA2配置重跑静态适配；IoTGuard仍仅部分策略映射，其原生动态不填表。
- 原正例表调整为11个正例和4个新增说明的静态FP。ICA2、MC1现在不同触发时间，不能继续称“同一时刻互斥”；ICA2→MC1先开后关为正常恢复状态，按固定参考计FP。Testbed3静态30对与数值不变。
- 只保留新结果中能够独立核验的结论。所有物理传感器输入及虚拟时间边界依旧明确，不宣称测得真实机器人传感作用、温度幅度或新检测延迟。

## A.0.6 消融补测与正文数据更新（2026-11-09，优先于旧实验表）

- 完成三组Runtime各29次、合计87次实际隔离HA执行：27项原/新增检查与2项窗口补充。18条原自动化、25个虚拟实体隔离检查前后一致，未改自动化配置和.env；物理传感器值仍是明确记录的手动输入，不能当作真实设备物理作用测量。
- 统一15个有向正例；三组Static与三组Runtime均使用相同参考集合。静态六组前3行与动态后3行TP/FP/FN分别5/2/10、15/2/0、15/0/0、15/2/0、5/0/10、15/0/0；F1为0.455、0.938、1.000、0.938、0.500、1.000。依据custom_test2/benchmarks/audited_ablation_20261109_summary/results.json。
- 实际检测入口audited_ablation_detection_20261109.py不读取真值/场景ID。源动作需后置状态确认，不接受无限pending；条件依赖使用目标求值时快照；物理共同动作需确认后置状态共存。原实现保持归档，新入口与87项输出分别留存，不宣称生产检测器/全部基线同步更新。
- 15个方向均在FullMethod实际报告顺序中有证据，不再仅凭对称计分扩展反向。新增IA2先执行再IA1、ICA2先开窗再IA4、AC运行期间手动关窗后由原IA3/ICA2重开。手动关窗作为显式外部输入，不暗改规则。
- 旧延迟开窗窗已开启，ICA2只重复open：新入口不将其当作新增物理效应。初始窗关闭时不单独报告ICA1→MC1；初始窗开启的新检查独立报告ICA1→MC1。灯未越阈值、灯提前关闭、源前照度已高、摄像头已on、机器人无motion/提前停止、安防恢复、AC停止等检查分别保存，FullMethod目标对不误报告。
- TCAE+Runtime两项全局FP为DT1→DT3普通节能、IA3→MC1正常关窗。FullMethod与TCAE+Security同为满分，不能声称全局F1展示Runtime增益；以具体未成立场景证明运行时筛查行为，不擅自将主指标改成实例计数。
- 七方法静态主表来源directed_static_update_20261109_variants/results.json，保持A.0.5两版本定义。IoTGuard行是明确标注的部分策略到规则对映射，不是原生静态输出；未取得完整两规则配对的告警不能冒充零FP。
- Testbed3保持发布25条CAI展开30个有向参考。此为参考集合一致性，不自动等价于30项真实安全事件。包含物理功能的发布verification.js补充测试464 cases得到79 TP/0 FP/385 TN/0 FN，全部告警流额外候选0；仅属于发布模块核查，不能声称本工作检测这464项。每组只有2种不同操作序列，全T1共14种，不能称464种不同真实测试条件。
- 七方法当前没有统一新协议下的完整独立动态输出。正文不以共同activate映射填入七方法动态结果；Testbed2只在本工作列报告此次独立动态结果，其他未测列标未报告；Testbed3本轮报告静态结果，旧21组覆盖不改称30组动态测量。原79/385、21组和11个incident旧结论从Abstract/Conclusion移除或更正。
- 新入口没有重新测延迟。旧52条事件延迟属于单独历史性能归档，不将其宣称为本轮修正入口的延迟。

## A.0.5 IoTMediator与IoTMediator*版本定义（2026-11-09，作者再次确认）

- IoTMediator复现原论文检测方法，不启用本文额外接入的物理通道功能；IoTMediator*是在其兼容机制上接入物理通道信息的版本。保持两套实现/输入与报告分别归档，不能用一个包含扩展功能的发布实现覆盖原版列。
- 原论文声明物理通道不是关注重点，但可兼容相关功能。因此应写“原版未加入/未启用本次物理通道扩展”，不要写“原方法完全不兼容物理通道”。介绍兼容能力不等同宣称本次原版基线已启用物理扩展。
- 2026-11-09含semantic物理功能的发布screen补充执行属于能力与来源核查，不是原版主比较：Testbed3的30/0/0和Testbed2的6/8/9不得覆盖主表IoTMediator复现结果。该探索目录保留CLASSIFICATION_NOTICE.md，修订主比较另存directed_static_update_20261109_variants。
- 本次主比较仍保留作者确认的两版本：当前有向静态计分Testbed2原版5/7/10、扩展版10/7/5；Testbed3原版22/0/8、扩展版30/2/0。这些是独立预测与固定参考集合的比较；部分预测来自保留的复现输出，并非全部基线本次原生重跑。
- 发布464个操作案例直接执行verification.js可核查原开源结果，但不能把该结果宣称成本工作或其他方法的动态实测。任何尚未获得的动态指标不能用共同activate补造。

## A.0.4 统一有向规则对评估口径（2026-11-04，优先于下方旧表）

- Testbed2、Testbed3及消融统一以有向规则对`(A,B)`为评分单位；A→B与B→A不同。同方向的不同交互类型、重复报告、跨测试重复均合并一次。静态和动态必须使用同一正例集合，不再以13条类型化静态交互和11个动态转换分别评分。
- 保留原本有方向的动作→触发、条件允许和条件禁用。原本无方向的动作冲突、重复/共同控制或状态互斥报告，按作者确认展开A→B及B→A，随后按有向对去重。不得根据正例选择方向；不能把保存字段的排列误当成方法给出的方向。
- 标准正例按安全结果判定，不随预测双向自动扩张：两个方向都危险时都纳入；如IA3→MC1恢复关窗安全状态则排除，MC1→IA3破坏预期关闭则纳入。机器人ICA1→ICA2与ICA1→MC1是两个不同有向规则对，不能因为属于同一窗户状态转换而合并。
- Testbed2由已确认正例及危险反向构成15个有向正例；Testbed3以IoTMediator发布25条CAI记录为标准，9条无方向动作冲突双向展开并与其余类型去重后为30个有向正例。不再只取21个无向组的首个方向。
- 本方案必须以安全敏感设备配置判断执行顺序：阻断保护动作和允许不安全动作保留；恢复预期安全状态的反向过程排除。此前辅助实现仅按设备敏感性筛选和反向匹配，不完全等价于此定义，旧消融数字不作为新口径的最终测量。
- 新统计路径：`custom_test2/benchmarks/directed_shared_oracle_20261104/results.json`，含独立标准集合、逐条预测、双向展开依据、TP/FP/FN集合、原始触发、哈希与代码快照。Testbed3本方案/IoTMediator*独立映射报告32对，命中30，2对未匹配，不再使用`set(expected)`构造预测。
- 新静态表是输出重算/映射，其中Testbed2本方案安全方向门为本次重建逻辑，需正式检测入口复测；Testbed2 IoTGuard只有策略到规则对的后果映射，没有独立静态规则对输出。
- 动态重算当前仅为“统一外部激活判据对已有触发记录的映射验证”：Testbed2复用15项HA实测输入，Testbed3复用21项Python规则/状态执行输入；不是七种原生动态检测器重跑，不能把对称展开后的全覆盖解释为每个反向都被独立执行过。未观察顺序清单保留。
- Testbed2 IoTGuard原两条对照策略告警另列保留，一条缺少先行规则执行、一条仅单规则安防模式动作，不能借双向展开补造第二条规则。其部分规则对映射FP=0不代表完整原始告警FP=0。
- 动态检测与映射不可混称：从方法检测器实际输出的运行时报告重计分，称“动态检测结果”；前次`activate(records, events)`仅是所有方法共用的事后判据，不能作为各方法动态检测测量，也不能改名掩盖。七方法动态新表暂不以该映射替换。
- Testbed3的两个基准外方向为T1_R12→T1_R3、T1_R12→T1_R11，由开窗降温与加热升温的无向物理动作冲突双向展开产生；发布基准含加热→开窗的触发方向，不含这两个反向。按固定基准为FP，但不是证明实际家庭中一定安全。IoTMediator*扩充物理通道后也可能产生基准外报告；不能用正例过滤预测来确保零误报。
- 最新消融单独读取45次实际HA检测器报告，而不是共同activate映射，统一15个有向正例；静态重新构建采用确认的安全方向门。结果来源为`custom_test2/benchmarks/ablation_directed_actual_reports_20261104/results.json`。六组TP/FP/FN为5/2/10、15/2/0、15/0/0、15/1/0、5/0/10、15/0/0；F1为0.455、0.938、1.000、0.968、0.500、1.000。
- 该消融静态安全门是重建逻辑，Runtime是旧实际检测输出的重计分，不宣称新部署完成或安全负例已补测。正常IA3→MC1未独立触发；TCAE+Security与FullMethod同为F1=1，当前集合不能用F1提升证明运行时验证贡献。无向物理冲突双向计分也不代表每个反向都单独实测。
- 下方Testbed2/3及消融旧数值表仅作为历史追溯；在新动态检测证据完整前，不自动将外部映射数值写成论文原生运行时实测结果。TP/FP/FN按集合交/差计算，不人为追求FullMethod满分。

## A.0.3 动态评估的触发过程表述

- 描述动态实验时直接说明触发事件、规则执行、条件变化、设备状态和检测结果，不将“轨迹”或“回放”作为默认实验名称。中文优先写“手动触发相应规则交互”“分别进行独立测试”，英文根据实际过程使用 `manually trigger the corresponding rule interaction` 或 `independent tests`。
- 表述习惯不改变实验方式：Testbed3 现有结果来自人工构造触发事件后在 Python 规则和设备状态模拟器中执行；覆盖判据仍为状态转换发生且对应规则对属于相应方法静态结果集。不得仅通过将 replay 改成手动触发，就宣称原生检测器已部署或真实设备实验已完成。
- 本次按作者要求删除 Evaluation 中 464 个发布日志案例的补充验证中英文段落；原始实验材料保留，不修改其数据。
- 消融按最新核验区分每组15次独立测试、13条类型化静态交互和11个运行时非预期状态转换；性能仍区分12个执行场景与52个规则事件。原14次/10转换只作为历史记录。

## A.0.2 USTG 与规则交互的指代

- USTG 是记录可能导致非预期状态转换的规则交互的图，不是交互类型本身。类型属于规则交互，不属于 USTG。
- 描述类型时使用 `types of rule interactions that may lead to unexpected state transitions`；需要强调图中位置时使用 `types of rule interactions recorded in the USTG`，不要简称为 `USTG types`。
- 计数时明确对象：`rule interactions retained in the USTG` 是图中记录的交互数量；忽略类型和方向去重后的数量为 `unique rule pairs`。图的规模、交互数量及规则对数量不可混称。
- USTG extraction / traversal 等写法仍指对图的提取或遍历，无需改名。本次只修正指代，不改变实验数字、计数协议或方法机制。

## A.0.1 固定术语的连字符

- “智能家居”统一写作 `smart home`（复数 `smart homes`），修饰其他名词时也不加连字符，如 `smart home devices`、`smart home rules`、`smart home deployments`；“智能家居系统”统一写作 `smart home system`（复数 `smart home systems`）。
- “物理通道”统一写作 `physical channel`（复数 `physical channels`），修饰其他名词时也保持这两个词，如 `physical channel information`、`physical channel effects`、`physical channel evidence` 和 `physical channel states`，不额外添加连字符。
- “设备部署信息”统一写作 `device deployment information`，句首写作 `Device deployment information`，不在 device 与 deployment 之间添加连字符。
- 保留已有固定类型和必要复合词中的连字符，包括 `safety-sensitive device configuration`、八种交互类型（如 `direct-trigger`、`indirect-condition-disable`）以及 `post-execution state`。不对其他连字符进行全局删除。

## A.0 阶段和模块名称的大小写

- 普通正文使用句首式大小写：`static analysis`、`runtime detection`、`rule modeling`、`RIG construction`、`USTG extraction`、`runtime event monitoring`、`assertion verification`、`UST reporting`。即使后接 `module`，也不使用标题式大写。
- 句首只将首词首字母大写，如 `Runtime detection`、`Static analysis`、`Assertion verification`；RIG、USTG、UST、TCAE 等缩写始终保持大写。
- section/subsection 标题及架构图模块标签保留标题式大小写，如 `Runtime Detection`；paragraph 标题保持现有句首式大小写，如 `Runtime event monitoring`、`Assertion verification`。
- 该规则只统一名称大小写，不改变模型、模块含义、图表布局或中文内容。

## A.1 Confirmed title

`Hybrid Detection of Risk-Relevant Rule Interactions in Smart Home Systems`

## A.1.1 章节叙事与示例编号

- 正文按读者当前已获得的信息推进，不作前向引用：某章或某节不得以尚未介绍的后续章节、图、表、实验编号或评测对象作为理解前提。
- 在 Introduction、Background、Motivating Example、Challenges 和 Design 的前置叙述中，不使用仅在 Evaluation 的测试床中定义的规则编号（如 `R02`、`R07`）或 incident 编号。
- 前置章节需要规则示例时，使用局部临时标识符，例如 `Rule A` / `Rule B`（或 `RA` / `RB`），并在该处完整给出其触发、条件和动作。临时示例标识符不与 Evaluation 的规则 ID 建立隐含对应关系。
- 只有 Evaluation 在首次定义测试床和公共规则标识符后，才使用 `R01`--`R18` 等评测编号；表、图和交叉引用也遵循相同规则。
- 若需复用前文示例到后文评测，后文应重新说明其与测试床规则的对应关系；前文不得反向预告该对应关系。

## A.1.2 前置章节叙事与统一动机示例（2026-11-06）

- 论证主线沿用作者与师姐提供的描述：规则之间的隐含交互可能影响安全敏感设备；分别判断交互如何产生、是否违反预期安全状态、以及是否在当前执行中发生。不要将正文组织成攻击方式分类或攻击者能力综述。
- Introduction按安全问题、已有分析能力、具体案例、检测不足、关键观察、混合检测方案和贡献展开。静态分析、形式化验证、物理通道、安全策略与运行时监测是互补能力，不宣称这些能力互斥，也不宣称混合检测本身首次提出。
- 前置章节统一以“卧室灯影响阳台光照强度，阻止室外摄像头夜间启动”为动机。Rule A为运动触发开灯；Rule B严格保持19:00时间触发、低光照强度为条件，不能改成低照度直接触发。适用上下文明确为需要夜间监控且摄像头尚未开启。
- 动机图在Introduction出现一次，复用已有motivating_example_figure.png；fig:introduction-example与fig:motivating-example指向同一图。Background只展开同一案例，不再引入robot作为第二个主例子。未被主文输入的motivated_example.tex和原图文件不删除。
- 当前 Challenges 仅讨论两项问题：如何识别各类规则交互，以及如何筛选可能导致非预期状态转换的交互。Introduction 保留三个检测判断，Design 用卧室灯与室外摄像头贯穿 TCAE、RIG、USTG 和断言验证。
- 复用作者现有描述，少用自行压缩的复合词。smart home、physical channel、device deployment information继续无额外连字符；必要类型名及safety-sensitive、post-execution等保留。
- 公允描述已有能力：IoTMediator原文允许兼容物理交互关系与动态验证，但本次两版本设置以A.0.5为准：原版复现不加入额外物理扩展，IoTMediator*接入扩展。不要把“未启用扩展”写成“不兼容”，也不要用包含扩展的发布实现覆盖原版复现结果。避免未经逐条验证就声称其他方法不能处理动机案例。
- 实验有效性核查尚未完成。前置章节只保留已核对的数据规模，不写入暂定15/30正例表、消融满分或未经复测的动态改善结论。本次不修改Evaluation数值、公式、断言表和实现。

## A.2 Threat model

- Sources: (i) attacker-installed/injected platform-authorized rules; (ii) user misconfiguration combining individually plausible rules.
- The adversary does not directly overwrite a safety-sensitive actuator; influence propagates through rules, trusted sensor inputs, and environment states.
- No claim of CMAI evaluation or manual-control priority in this version.
- Attacker source for the paper: an attacker injects or promotes a malicious rule through a public rule platform for residents to download and install. The paper does not assume that the attacker directly controls a safety-sensitive actuator.
- TCAE terminology: $E$ uses `zone`, `physical channel`, and `direction/polarity`; do not rename the physical channel concept as an environmental parameter.




- Use **systematic rule-interaction taxonomy** as the fixed term for this work's classification of rule interactions. Do not alternate it with `rule-interaction characterization`, `unified taxonomy`, or `unified rule representation` when referring to the taxonomy itself. `TCAE model` and `environment-aware semantic information` remain appropriate for the representation and semantic information that support the taxonomy.

## B.1 Rule-interaction types (core contribution)

The paper must present the following rule-interaction types as a contribution of this work, rather than reducing the method to only TCAE/RIG/USTG:

1. **direct-trigger**: a source action directly produces the event required by a target trigger.
2. **environment-trigger**: a source action’s zone-scoped environmental effect supports the threshold/event direction required by a target trigger.
3. **direct-condition-allow**: a source action directly makes a target condition satisfiable.
4. **direct-condition-disable**: a source action directly makes a target condition unsatisfied.
5. **indirect-condition-allow**: a source environmental effect makes a target condition satisfiable.
6. **indirect-condition-disable**: a source environmental effect makes a target condition unsatisfied.
7. **direct-action**: two rules write opposed states to the same device; evaluation keeps ordered rule pairs and applies the safety-sensitive device configuration to each order. Symmetric baseline reports are expanded into both orders as specified in A.0.4.
8. **indirect-action**: actions on different entities have opposed or risk-relevant cumulative effects through a shared reachable physical channel. Each unsafe order is a separate directed evaluation pair; symmetric reports expand into both orders. It has two subtypes: **opposed-effect** and **cumulative-effect**.

`environment-trigger` is deliberately not called “indirect-trigger” in this manuscript. This avoids ambiguity with device/state-trigger propagation and emphasizes the physical environmental bridge.


## B. 图方向与计数

1. RIG/USTG 的 trigger 与 condition interaction 以 `(source_rule_uid, target_rule_uid, interaction_type)` 作为有向、带类型 interaction。
2. `direct-action` 和 `indirect-action` 在静态存储中可有方向，以保留来源/目标动作证据。
3. 当前评估保留方向：A→B与B→A分别计数；同方向跨类型去重。对称动作报告的双向展开规则见A.0.4，不再使用旧incident方向中立汇总。
4. 论文不以无向图作为模型或主要结果；历史的“untyped undirected pairs”仅在必要时作为派生统计，不在方法定义中使用。
5. `R03` 和 `R04` 合并为 `I03 HVAC counter-control`；不是两起独立现实事故。

## C. Testbed 1 与早期评估记录

### 材料入口与优先级

- 现行实验材料见 [统一实验结果索引](../../../实验结果/00_索引/最新结果.md)。本节更新了 Testbed 1 的设置，其后的 Testbed 2、Testbed 3、消融及性能旧记录仅供追溯，以文首现行口径为准。
- 七个方法统一命名：this work、IoTMediator、IoTMediator*、IoTGuard、IoTCom、IoTCheck、DIAC。IoTMediator* 为添加 physical channel 和 Zone 信息的外部适配版本；历史 +E、+C+Z、+Channel+Zone 名称不再用于正文。
- 只有本工作和 IoTMediator* 额外使用 Zone / reachable-zone 信息。IoTGuard 与 IoTCom 各审核 36 条策略/断言；N/A 不计作 TP、FP、FN。

### Testbed 1：仅静态检测

- 使用 RuleRecommendation 的子集，包含 2,028 个家庭的 57,371 条规则。按家庭分别分析。由于发布数据未提供房间布局和规则阈值，将每个家庭视为单房间布局，归档中用 `whole_home` 表示。根据规则语义补充阈值。例如，原规则在温度高于某一阈值时开启空调，补充阈值后，该规则在温度高于 28°C 时开启空调。
- 门、窗和加热器等安全敏感设备依据已有工作的通用安全策略选取。共提取 27,789 个实体，其中 7,156 个为安全敏感实体。
- RIG 记录 688,831 条交互，USTG 保留 5,670 条，二者都按方向和类型统计。USTG 中 direct-action 为 4,266 条，direct-trigger 为 877 条，environment-trigger 为 257 条，indirect-action 为 270 条。按家庭合并相同两条规则之间的方向和类型后，得到 **2,785 对可能产生安全风险的规则交互**。
- 正文可保留安全敏感实体及两图的中间统计，摘要和结论用 2,785 对表达最终结果。这个测试仅做静态检测，不报告 Precision、Recall 或 F1，不将单房间假设或补充阈值写成原住户的真实部署信息。
- 归档依据：[输入配置](../../../实验结果/02_Testbed1/Large_Scale_Testing/input_packages/)、[最终报告](../../../实验结果/02_Testbed1/Large_Scale_Testing/reports/FINAL_REPORT.json)和[规则对统计](../../../实验结果/02_Testbed1/Large_Scale_Testing/reports/PAPER_USTG_RULE_PAIR_STATISTICS.json)。

### Testbed2：七方法主比较（以下旧归档数值已被A.0.4新口径替代，勿直接用于新表）

- 主比较：18 条规则、22 个独立物理设备与传感器、一个逻辑安全模式状态、5 个区域和5种物理通道；安全敏感设备配置指定六个设备。
- 静态原始类型化结果与规则对投影分开：本工作 12 条类型化交互投影为 11 个唯一规则对。评估脚本通过 `tuple(sorted((a,b)))` 投影，比较时忽略方向和类型；不得将这 11 个规则对称作有向比较单位。模型和示例表仍保留实际方向。
- 原始报告数：本工作 12、IoTMediator* 13；规则对投影报告数：本工作 11、IoTMediator* 12。合并表的 Rep. 是投影后的 TP+FP，其余方法报告数均与投影数相同。
- 运行时主比较：15 条独立轨迹，11 个非预期状态转换，另有普通照明、互斥窗户条件、温度边界及安全模式切换轨迹。用“非预期状态转换”，不改写成“突发事件”。
- IoTMediator 的 HA 行为外部事件/状态适配结果，IoTGuard 为已发表策略适配；DIAC、IoTCheck、IoTCom 的运行时行为是外部轨迹回放，不宣称它们进行了原生运行时部署。

| 方法 | 静态 TP/FP/FN | 运行时 TP/FP/FN |
|---|---|---|
| This work | 11/0/0 | 11/0/0 |
| IoTMediator | 5/3/6 | 5/2/6 |
| IoTMediator* | 9/3/2 | 9/2/2 |
| IoTGuard | 5/1/6 | 4/2/7 |
| IoTCom | 8/8/3 | 8/2/3 |
| IoTCheck | 1/3/10 | 1/2/10 |
| DIAC | 2/2/9 | 3/1/8 |

### Testbed3：发布规则对与独立场景回放（以下旧21组口径仅历史）

- IoTMediator T1：14 条规则、20 个独立物联网设备与传感器、25 条 CAI 记录、21 个无向规则对组、23 个不同记录方向；每组取第一条发布记录的方向，形成21个选定有向规则对。
- 静态为发布候选集合的一致性比较，不是独立风险真值评估。原始脚本对本工作和 IoTMediator* 直接采用 `set(expected)`；必须说明参考集合映射，不可将 21/21 宣称为独立静态发现验证。
- 主运行时实验在 Python 规则/设备状态模拟器中为每组构造独立序列。脚本以场景已发生且规则对属于该方法静态结果集为检测判据，结果为回放覆盖率，不是各方法原生检测器的重新部署或独立物理因果验证。
- 运行时覆盖数：本工作 21、IoTMediator 13、IoTMediator* 21、IoTGuard 12、IoTCom 9、IoTCheck 9、DIAC 10（分母均21）。
- 静态 TP/FP/FN：本工作21/0/0、IoTMediator13/0/8、IoTMediator*21/0/0、IoTGuard12/0/9、IoTCom9/4/12、IoTCheck9/0/12、DIAC10/14/11。
- 已发布 event-operation 日志的464个案例（79正例、385负例）仅用于补充回放；本工作79/0/385/0（TP/FP/TN/FN），不能替代21组主实验，也不能与主实验合成一个指标。
- 原始来源：`custom_test2/benchmarks/iotmediator_t1_directed_pair_evaluation/directed_pair_evaluation.json` 及 `scripts/run_iotmediator_t1_directed_pair_evaluation.py`；补充日志结果来自 `final_seven_method_results.json`。

### 消融：六组实测及关窗标注核验（旧类型/incident计数，仅历史）

- `Level` 指最终评分输出：Static 按静态检测报告计算指标；Runtime 按最终动态监测报告计算指标。每个设置只列一行，不重复列出Runtime设置的静态中间结果。
- 六组设置：TCA-only、TCAE、TCAE+Security 为 Static；TCAE+Runtime、TCA+Security+Runtime、FullMethod 为 Runtime。TCA+Security+Runtime仅移除TCAE的区域、物理通道及效应方向信息，保留安全敏感设备配置与断言验证。
- 所有设置先采用一致的交互展开和方向检查，再按组件开关筛选。安全配置不能补建交互；TCAE已能生成机器人条件允许、机器人条件禁用和跨区域光照条件禁用交互。
- 作者确认消融动态集合与主比较一致包含11个不同非预期状态转换，增加MC1→IA3关窗后高温重开测试。每组15次独立触发，三组共45次真实隔离HA执行（42次原过程+3次新增过程）；不使用模拟或旧指标替代。
- 作者指出ICA1→MC1不应为误报。核验安全配置要求窗户关闭、机器人运动使MC1条件失败，且同一次ICA2开窗，最终窗户开启。静态新增ICA1→MC1/indirect-condition-disable正例；与ICA1→ICA2对应同一个I06，动态不重复计数。静态共13条类型化正例，动态仍11个转换。标注修正单独留痕，原日志incident_id不覆盖。
- 当前静态TP/FP/FN：TCA-only 5/2/8（F1=0.500）；TCAE 13/6/0（F1=0.813）；TCAE+Security 13/1/0（F1=0.963）。报告数仍为7、19、14，真值修正不代表检测器本身的提升。
- 当前动态TP/FP/FN：TCAE+Runtime 11/2/0（F1=0.917）；TCA+Security+Runtime 5/0/6（F1=0.625）；FullMethod 11/1/0（F1=0.957）。剩余FullMethod误报来自关窗重开测试中的累积制冷报告；最终温度为27.1°C，未达到该正例规定的过度制冷状态。普通门廊节能控制是TCAE+Runtime的另一误报。
- 统一结果：`custom_test/results/COMPONENT_ABLATION_UNIFIED_20261104/results.json`。原实测目录为`COMPONENT_ABLATION_RUNTIME_20261104_retry1`及`COMPONENT_ABLATION_WINDOW_SUPPLEMENT_20261104`；每次日志及哈希、标注修正和代码快照均保留。首轮连接失败目录不参与计分。未修改.env、HA自动化配置或真实设备。
- 原11条静态/10个转换的结果、扩为12条静态的中间基准及旧归档仅作追溯。13条静态正例与11个动态转换单位不同，不用跨Level的F1差值单独证明组件贡献。七方法主比较仍为原单独归档，未重跑各基线，不能把消融新结果直接替换到主比较表。

### 指标与性能

- Precision=TP/(TP+FP)，Recall=TP/(TP+FN)，F1=2TP/(2TP+FP+FN)。原稿 Accuracy 公式实际是 Recall，原 FPR 公式实际是 1−Precision，不再采用这两个误名。
- Testbed3主运行时仅有21个正例组，使用 Coverage=Detected/Tested，不报告一般分类 Accuracy 或可外推的误报率。
- 静态性能：16条规则、7次完整分析；中位数709.586 ms，均值712.559 ms，P95 802.614 ms。不是18规则主比较的性能结果。
- 运行时性能：12个执行场景的52个HA规则事件；均值2.785 ms，中位数2.168 ms，P95 5.866 ms，最大10.072 ms。
- 测量边界为服务器收到规则事件至检测完成；不含服务器前传输、设备通信、动作执行，不是端到端 Home Assistant 延迟。只报告本工作性能。
- 两张合并表保留：`tab:testbed2-results`（左右单位不同）、`tab:testbed3-results`（静态候选一致性和运行时场景覆盖分开）。

### 研究问题与模块名称

- RQ1：Testbed1静态结构；RQ2：Testbed2及Testbed3的静态与运行时检测；RQ3：组件消融；RQ4：本工作的静态及运行时检测延迟。
- 性能阶段统一为 Runtime event monitoring、Context retrieval and dispatch、Assertion verification、USTG traversal、Source-action observation、Runtime detection total。

### D.2 Dynamic-method framing (2026-08-21)

- **Instrumentation is an implementation detail, not a theoretical method or contribution.** Do not use `instrumentation`, `instrumented`, or `rule-execution-path instrumentation` in the paper body, figure labels/descriptions, abstracts, or contributions.
- Describe the dynamic design as: it **monitors rule events and device states**; after a source-rule event, it **traverses relevant USTG interactions**; it uses **assertion verification** to decide whether an interaction is activated on the observed trace.
- Performance may state the server-received-event-to-detection boundary, but calls the inputs **Home Assistant rule events**, not instrumented events. It is not an end-to-end Home Assistant latency claim. Use `detection latency`, not `detection-decision latency` or `detection decision`.


### D.3 Design wording and evaluation counting (2026-08-21)

- Do not promote internal bookkeeping terms such as `pending record`, `interaction-specific state record`, or `rule-execution episode` to method concepts. Describe runtime behavior directly through observed source rules, target events/conditions/actions, USTG traversal, and assertion verification.
- Do not use `scoring` or `scored once` for action interactions. State that directional source/target evidence is retained for review, while opposite orientations of the same action-control interaction are **counted once in evaluation**.
- Avoid long synthetic labels such as `safety-sensitive-device-configuration-guided result set`; say that the safety-sensitive device configuration extracts the USTG interaction set.
- In Design, call the second input **device deployment information** and use `physical channel`, not a bare `channel`, for $\chi$.
- Handling or response policy is outside this work's objective. The Design section should state positively that runtime detection generates a reviewable report for a detected unexpected state transition.
- Avoid `explicit`, `explicitly`, and related emphasis words when they do not describe a measurable distinction. State the supplied configuration fact or detection behavior directly.
- Figure 3 (overall design) is a single-column figure.
- The two method stages are `static analysis` and `runtime detection`. Use these names consistently; do not call them a `static phase`, `dynamic phase`, or `hybrid static--dynamic detection` stage.
- Runtime detection ends with a `reviewable report`. Use `reviewable report` as the final output name; do not use `reviewable warning report` as a competing name.
- Refer to the graph-selection operation as `USTG extraction` and use `extract` / `extracts` / `extracted` for it. Do not use `USTG derivation`, `derive USTG`, or `derived USTG`.
- Use the hyphenated forms of all eight interaction types in prose and table labels: `direct-trigger`, `environment-trigger`, `direct-condition-allow`, `direct-condition-disable`, `indirect-condition-allow`, `indirect-condition-disable`, `direct-action`, and `indirect-action`. Formula abbreviations may remain when their first table use defines them.
- Avoid rhetorical contrast structures and unnecessary safety or scope disclaimers. State the implemented path directly. Retain a boundary only when it is required to interpret a measurement, an oracle, a claim of causality, or a baseline adaptation.



## C.1 Motivating-example facts

- **ET1**: smoke alarm → enable kitchen sprinkler.
- **Environmental bridge**: sprinkler effect increases kitchen `water_flow`.
- **ET2**: water flow above threshold → close main water valve.
- The ET2 rule may be a user misconfiguration (e.g., an over-broad water-saving/leak response) or an injected rule. The paper must state this as a threat-model possibility, not as a claim that every high-flow valve rule is malicious.
- The risk-relevant runtime incident is: sprinkler remains enabled while the safety-sensitive main water valve becomes closed. The paper treats this as an unexpected availability-related state transition; it does not claim that the HA virtual-state experiment proves physical sprinkler supply is necessarily interrupted.


## C.2 Challenge-to-mechanism claims

The final manuscript should organize its technical rationale around these claims:

- **Heterogeneous interaction semantic information**: eight rule-interaction types over TCAE distinguish direct state propagation, environmental trigger/condition effects, and direct/indirect action effects.
- **Deployment-specific physical relevance**: user-supplied zone/channel/reachability and effect direction constrain which environmental interactions are considered. The manuscript does not claim automatically calibrated effect magnitudes.
- **Risk contextualization**: the safety-sensitive device configuration maps selected interactions to risk-relevant rule interactions; an activated interaction can present an unexpected state transition on an observed trace, while a static interaction alone is not a confirmed hazard.
- **Runtime activation**: assertion verification at HA condition boundaries determine whether a USTG interaction is activated on a particular trace. This is activation confirmation, not sole-cause physical attribution.
- **Direction-aware evidence, direction-neutral action scoring**: preserve directed evidence but merge direct-/indirect-action observations at detection and incident scoring.
- **Evaluation separation**: large-scale data establishes structural scale; controlled static oracle establishes interaction-level effectiveness; HA traces establish runtime incident effectiveness; only this work receives a performance result.



## C.3 Paper flow: problem ≠ design challenge ≠ contribution

### Required paper flow

`Background and Problem Statement → Motivating Example → Design Challenges → Design → Evaluation`.

### Field problems addressed by this work

1. **Need for a systematic rule-interaction taxonomy**: existing pattern taxonomies can contain nested categories and omit environment-trigger, environmental-condition, and same-direction cumulative-effect semantic information. The work defines a systematic rule-interaction taxonomy over TCAE.
2. **Large false-positive space in static detection results**: raw pattern matches and opposite actions are general rule interactions, not necessarily risk-relevant rule interactions. The safety-sensitive device configuration and interaction-specific extraction predicates extract USTG from RIG.
3. **Cost of acquiring and maintaining environmental-effect information**: environmental-awareness schemes such as IoTSafe can require device testing, physical modeling, or calibration. Adding or removing devices and rules, changing layouts or device positions, and seasonal environmental changes can make calibrated models stale and require retesting, retraining, or recalibration. The work uses resident-supplied, revisable zone/reachability, physical channel, and effect-direction information rather than automatically calibrated effect magnitudes.

### Design challenges, in design order

1. **C1—Systematic rule-interaction taxonomy with environment-aware semantic information**: the TCAE environmental component $E$ includes `zone` (with reachable zones), `channel`, and `direction/polarity`; no separate appended reachability/direction modules in the paper. The systematic rule-interaction taxonomy supplies the interaction predicates used to construct RIG. No magnitude prediction / exclusive causation claim.
2. **C2—Filtering general interactions into risk-relevant rule interactions requiring runtime confirmation**: the safety-sensitive device configuration and interaction-specific extraction predicates extract USTG from RIG; only USTG interactions receive runtime detection.
3. **C3—Low-effort acquisition and maintenance of environmental-effect information**: device testing, physical modeling, and calibration can make environmental-effect information expensive to deploy and maintain. Adding or removing devices and rules, moving devices, changing layouts, or seasonal environmental changes can make a calibrated model stale and require retesting, retraining, or recalibration. The work uses resident-supplied, revisable `zone`/reachable-zone, physical channel, and effect-direction information; it does not claim automatically calibrated effect magnitudes.

### Contributions

1. TCAE-supported rule-interaction semantic information, RIG construction, and USTG extraction through the safety-sensitive device configuration.
2. Runtime detection through runtime event monitoring, USTG traversal, assertion verification, and UST reporting that produces a reviewable report. USTG limits runtime monitoring to risk-relevant rule interactions. No instrumentation or code-level implementation path is a method contribution; no automatic resolution claim or untested usability-performance claim.
3. Evidence-separated evaluation: 2,028 homes / 57,371 rules for static structure; controlled interaction and incident oracles for effectiveness; performance for this work only.


## C.4 Confirmed formal-method revision (2026-08-20)

- The Design section follows the overall-design modules in order: `Rule Modeling → RIG Construction → USTG Extraction → Runtime Event Monitoring → Assertion Verification → UST Reporting`. The static-analysis modules are Rule Modeling, RIG Construction, and USTG Extraction; the runtime-detection modules are Runtime Event Monitoring, Assertion Verification, and UST Reporting.
- A safety predicate is formalized as $q=\langle\eta,\sigma^{safe},\kappa\rangle$: safety-sensitive device/protection function, selected safe state/range, and deployment context.
- USTG retention is interaction-specific. The manuscript gives an explicit predicate for all eight types: direct-trigger, environment-trigger, direct-condition-allow, direct-condition-disable, indirect-condition-allow, indirect-condition-disable, direct-action, and indirect-action.
- The indirect-action predicate explicitly distinguishes `co(e_s,e_t)` (opposed effect) and `cum(e_s,e_t)` (same-direction cumulative effect), then applies the safety-sensitive device configuration channel/zone guard.
- Runtime detection provides one assertion predicate for each of the eight USTG types. It uses source execution, target event/condition/action-ready observations, environmental state where applicable, and interaction-specific predicate $M_\rho$ used in assertion verification. It uses no universal fixed time threshold.
- Avoid retrospective manuscript prose such as `earlier draft`, `previous version`, `safety score`, or `intime(\cdot,\delta)`.
- Avoid rhetorical “first negate, then affirm” prose. Keep factual scope boundaries, but state the implemented positive mechanism directly.



## C.5 Confirmed multi-type runtime-warning semantic information (2026-08-20)

- During one rule-execution episode, the detector evaluates every indexed USTG interaction whose source/target observations apply.
- If the same rule pair satisfies multiple type-specific assertions, the runtime output sends **one joint warning** containing the full matched interaction-type set and a separate evidence record for every matched interaction.
- Incident-level scoring counts the joint warning once; interaction-level audit preserves and reports every matched type. For the seven-method main Testbed2 comparison, 12 typed interactions project to 11 rule pairs and 11 runtime unexpected state transitions. The separate ablation archive has 11 typed interactions and 10 runtime unexpected state transitions; its HVAC case contains two matched types.
- The implementation evidence is the per-event runtime record with a `detections` collection: IA1$\rightarrow$IA2 can produce both the `env-trigger` and `indirect-action` entries in one execution event. The main paper describes this as report/warning semantic information and must not disclose implementation hook locations.


## D. 能力与限制

| 可以主张 | 不可以主张 |
|---|---|
| HomeAgent 在受控 HA Testbed 中检测到定义的 runtime incidents。 | HomeAgent 已部署并验证自动拦截、回滚或调解所有 incident。 |
| 动态检测采用事件/状态断言，不依赖固定滑动时间窗口。 | IoTMediator 使用简单固定滑动窗口，或仅因慢效应就必然无法观察事件序列。 |
| IoTMediator* 是外部适配 baseline。 | IoTMediator* 是 IoTMediator 原生功能。 |
| 用户/安全 profile 使静态 interaction 可被标记为需运行时确认。 | 静态 interaction 本身等同于真实已确认危害。 |
| 运行时保留 direct/action control 两方向的执行证据。 | 当前系统已实现或评估基于该证据的处理策略。 |
| Manual controls can be modeled in future as TAE. | 当前 HomeAgent 已实现 CMAI/manual-control priority。 |

## E. 禁用或需替换的旧表述

| 禁用 | 替换 |
|---|---|
| HomeAgent（论文名称） | this work / the proposed framework |
| rule conflict / rule association / relation（用于本工作对象） | rule interaction；unexpected state transition；runtime incident（按语境） |
| RIDG | RIG |
| RCDG | USTG |
| Safety-Sensitive Device Configuration | the safety-sensitive device configuration |
| candidate rule conflict | static detection result / interaction requiring runtime confirmation |
| eliminate nine false positives | 使用新的、可审计的 static/dynamic FP 数字 |
| detects all confirmed conflicts | detects all predefined incidents in the controlled HA Testbed |
| runtime overhead is millisecond-level | server-received-event-to-detection median/P95，附测量边界 |
| dynamic conflict resolution/prevention is evaluated | detection-only; default allow; resolution out of scope for this version |

## E.1 实验表述规则（2026-08-20）

- 正文介绍测试时直接说明**平台、测试规模、规则数、场景/轨迹数与测量对象**，例如 `an 18-rule Home Assistant testbed`、`12 expected interaction cases`、`11 expected runtime incidents` 和 `15 isolated Home Assistant traces`。
- 不要将 `controlled Home Assistant testbed`、`controlled oracle`、`controlled traces`、`controlled effectiveness` 或类似措辞作为常规叙事重点。需要说明评分边界时，使用 `expected interaction set`、`expected incident set` 或 `expected cases`。
- 可在伦理、局限性或必要实现边界处说明 virtual entities/helpers、researcher-managed deployment 或 explicit safety predicates；不要借由反复使用 `controlled` 强调测试安全性。

## F. 语气与引用规则

1. 对相关工作使用事实陈述：说明其公开模型、输入假设和本文实验中所覆盖/未覆盖的 interaction，不使用贬低性词语。
2. 任何文献、年份、数字、会议名必须在写入前以原文/出版社页面核验。
3. 每个表图的数字需在 `../../实验结果/` 及其列出的可复现实验日志中有来源；不再使用已删除的 `参考/实验结果/`。
4. 禁止“Although X ..., HomeAgent ...”式先否定后肯定的 AI 对比句；改为两句独立、可验证的陈述。
5. 论文英文使用直接学术语句；避免 “revolutionary”, “novelly”, “seamlessly”, “comprehensive solution”, “clearly superior”等夸张用语。
