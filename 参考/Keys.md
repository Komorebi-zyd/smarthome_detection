# HomeAgent / ASIACCS 2027 关键表述表

> 写作时以本文件为准。每次术语、数字、能力边界或实验口径发生变化，都必须先更新本文件，再更新论文正文。

## A. 名称与对象

| 概念 | 英文固定写法 | 中文含义 | 使用规则 |
|---|---|---|---|
| 系统 | **this work** | 本文提出的检测框架 | 论文中不用 HomeAgent 名称；不引入 agent 概念。 |
| 智能家居系统 | **smart home system** | 由设备、自动化规则和运行状态组成的智能家居系统 | 正文中“智能家居系统”统一使用 `smart home system`；按语境使用复数 `smart home systems`。`smart home` 仅用于指代智能家居/家庭、标题或一般居住场景，不能替代 system。 |
| 规则交互 | **rule interaction** | 一条规则的动作与另一条规则的触发器、条件或动作之间形成的直接/环境交互 | 本文静态分析的基础对象。本文统一使用 rule interaction。 |
| 风险相关规则交互 | **risk-relevant rule interaction** | 由 the safety-sensitive device configuration 从 rule interactions 中筛出的、需要运行时确认的关联子集 | 静态检测的目标对象；覆盖 safety 和 security 语义。 |
| 非预期状态转换 | **unexpected state transition** | risk-relevant rule interaction 在观测轨迹中被激活时呈现的状态结果 | 用于描述 runtime incident 的运行时表现，而非静态检测的总对象。 |
| 非预期状态转换图 | **unexpected state transition graph (USTG)** | the safety-sensitive device configuration 从 RIG 导出的、承载 risk-relevant rule interactions 的有向、带类型关系图 | 图和输出称 USTG / static detection results；不称 USTG candidates。 |
| 规则交互图 | **rule interaction graph (RIG)** | 静态分析中承载全部 rule interactions 的有向带类型图 | 不使用 RIDG。 |
| TCAE | **Trigger--Condition--Action--Environment (TCAE)** | 扩展规则模型 | 环境部分含 zone、channel、direction/effect。 |
| 安全敏感设备配置 | **the safety-sensitive device configuration** | 描述对安全行为更敏感的设备及其预期状态、保护功能和适用上下文的配置 | 本论文特定表述；正文统一使用 the safety-sensitive device configuration；小节标题可使用 Safety-Sensitive Device Configuration。该配置不将所有实体视为同等安全敏感，而是标记需要保持预期状态或保护功能的设备。 |
| 断言验证 | **assertion verification** | 基于规则事件与设备状态验证关联是否在运行时轨迹中成立 | 本论文动态检测的固定表述；不改称 assertion-based monitor。 |
| 静态结果 | **static detection results** | USTG 中输出的交互 | 禁止称“unexpected-state-transition candidates”。 |
| 动态案例 | **runtime incident** | 一个实际 HA 轨迹中应被检测的事件级安全案例 | 动态指标按 incident 计分。 |


## A.1 Confirmed title

`Hybrid Detection of Risk-Relevant Rule Interactions in Smart Homes`

## A.1.1 章节叙事与示例编号

- 正文按读者当前已获得的信息推进，不作前向引用：某章或某节不得以尚未介绍的后续章节、图、表、实验编号或评测对象作为理解前提。
- 在 Introduction、Background、Motivating Example、Challenges 和 Design 的前置叙述中，不使用仅在 Evaluation 的测试床中定义的规则编号（如 `R02`、`R07`）或 incident 编号。
- 前置章节需要规则示例时，使用局部临时标识符，例如 `Rule A` / `Rule B`（或 `RA` / `RB`），并在该处完整给出其触发、条件和动作。临时示例标识符不与 Evaluation 的规则 ID 建立隐含对应关系。
- 只有 Evaluation 在首次定义测试床和公共规则标识符后，才使用 `R01`--`R18` 等评测编号；表、图和交叉引用也遵循相同规则。
- 若需复用前文示例到后文评测，后文应重新说明其与测试床规则的对应关系；前文不得反向预告该对应关系。

## A.2 Threat model

- Sources: (i) attacker-installed/injected platform-authorized rules; (ii) user misconfiguration combining individually plausible rules.
- The adversary does not directly overwrite a safety-sensitive actuator; influence propagates through rules, trusted sensor inputs, and environment states.
- No claim of CMAI evaluation or manual-control priority in this version.
- Attacker source for the paper: an attacker injects or promotes a malicious rule through a public rule platform for residents to download and install. The paper does not assume that the attacker directly controls a safety-sensitive actuator.
- TCAE terminology: $E$ uses `zone`, `physical channel`, and `direction/polarity`; do not rename the physical-channel concept as an environmental parameter.




- Use **systematic rule-interaction taxonomy** as the fixed term for this work's classification of rule interactions. Do not alternate it with `rule-interaction characterization`, `unified taxonomy`, or `unified rule representation` when referring to the taxonomy itself. `TCAE model` and `environment-aware semantic information` remain appropriate for the representation and semantic information that support the taxonomy.

## B.1 Rule-interaction types (core contribution)

The paper must present the following rule-interaction types as a contribution of this work, rather than reducing the method to only TCAE/RIG/USTG:

1. **direct-trigger**: a source action directly produces the event required by a target trigger.
2. **environment-trigger**: a source action’s zone-scoped environmental effect supports the threshold/event direction required by a target trigger.
3. **direct-condition-allow**: a source action directly makes a target condition satisfiable.
4. **direct-condition-disable**: a source action directly makes a target condition unsatisfied.
5. **indirect-condition-allow**: a source environmental effect makes a target condition satisfiable.
6. **indirect-condition-disable**: a source environmental effect makes a target condition unsatisfied.
7. **direct-action**: two rules write opposed states to the same safety-sensitive device; storage may preserve direction, but detection/incident scoring is direction-neutral.
8. **indirect-action**: actions on different entities have opposed or risk-relevant cumulative effects through a shared reachable physical channel; storage may preserve direction, but detection/incident scoring is direction-neutral. It has two subtypes: **opposed-effect** and **cumulative-effect**.

`environment-trigger` is deliberately not called “indirect-trigger” in this manuscript. This avoids ambiguity with device/state-trigger propagation and emphasizes the physical environmental bridge.


## B. 图方向与计数

1. RIG/USTG 的 trigger 与 condition interaction 以 `(source_rule_uid, target_rule_uid, interaction_type)` 作为有向、带类型 interaction。
2. `direct-action` 和 `indirect-action` 在静态存储中可有方向，以保留来源/目标动作证据。
3. `direct-action` 和 `indirect-action` 的检测/incident 汇总 **不按方向重复计数**；动态日志保留实际执行顺序和两方向分析，为未来处理策略提供输入。
4. 论文不以无向图作为模型或主要结果；历史的“untyped undirected pairs”仅在必要时作为派生统计，不在方法定义中使用。
5. `R03` 和 `R04` 合并为 `I03 HVAC counter-control`；不是两起独立现实事故。

## C. 已确认数字

### 大规模（RuleRecommendation homes_20_49）

- Households: **2,028**
- Actual rules: **57,371**
- RIG interaction tuples: **688,831**
- USTG directed typed static detection results: **5,534**.
- Unique undirected, type-agnostic rule pairs with one or more USTG static detection results: **2,765**. This derived pair-level statistic is used for the large-scale summary in the abstract; it must not be described as 2,765 confirmed unexpected state transitions.
- USTG cycles: **146**
- HomeAgent common/opposed controls: **75,333**
- HomeAgent categories: direct-trigger **877**; env-trigger **145**; negative direct-action **4,266**; indirect-action **246**.
- IoTMediator semantic static CAI total: **27,584**; unique undirected untyped CAI pairs: **22,974**.

**限制**：大规模集合没有完整人工 risk oracle 或 TN universe；不得报告大规模 Precision/Recall/F1，亦不得将候选数称为真实安全事件数。

### Home Assistant Testbed（最终 18-rule / 15-trace 口径）

- Testbed: **18 rules**, **5 physical zones**, **22 physical entities**, one logical security-mode state, and five used physical channels: temperature, light, motion, smoke, and water flow.
- The safety-sensitive device configuration contains **six** safety-sensitive devices: porch camera, main water valve, outdoor camera, living-room heater, bedroom window, and living-room camera.
- Static detection: **12** risk-relevant rule interactions. This work: **12/0/0**, P/R/F1 = **1.00/1.00/1.00**; IoTMediator external event and state adapter: **5/3/7**, **0.63/0.42/0.50**; IoTMediator+E external adapter: **10/3/2**, **0.77/0.83/0.80**.
- Runtime detection: **11** runtime incidents over **15 isolated Home Assistant traces**. This work: **11/0/0**, P/R/F1 = **1.00/1.00/1.00**; IoTMediator external event and state adapter: **5/2/6**, **0.71/0.45/0.56**; IoTMediator+E external adapter: **9/2/2**, **0.82/0.82/0.82**.
- **R18$\rightarrow$R09**: at 15:30, R18 closes the safety-sensitive bedroom window in its motion-off context; the later high-temperature trigger activates R09 and reopens the window. All three evaluated methods detect this risk-relevant interaction statically and its runtime incident dynamically.
- Static/dynamic adapters for the IoTMediator family are external evaluation adapters built in this work; they are not native IoTMediator deployments.
- IoTGuard is evaluated through an **external policy-based adaptation** that applies policies published in its paper to the shared Home Assistant testbed. Preserve this boundary; do not present the result as a native IoTGuard deployment.
- IoTGuard effectiveness on the shared expected sets: static TP/FP/FN=**5/1/7**, P/R/F1=**0.83/0.42/0.56**, over 12 risk-relevant rule interactions; dynamic TP/FP/FN=**4/2/7**, P/R/F1=**0.67/0.36/0.47**, over 11 runtime incidents.
- In the main paper, report the policy-based adaptation and its shared-testbed metrics. Do not describe `would-reject` decisions, action blocking, SmartThings-specific collection, parser implementation, physical-effect inference, policy identifiers, or trace-level mapping details.
- The testbed contains two ordinary or mutually exclusive behavior traces, one temperature-boundary trace, and one security-mode context-switch trace. They provide additional-result audits and are outside the 12 static interactions and 11 runtime incidents.
- Static “accuracy” is not used because no complete TN universe is defined. State the metric as precision, recall, and F1 over the reported Testbed~2 results.


- **Testbed 2 authoritative reproduction dataset**: `参考/实验结果/Testbed2_18Rule_15Trace/` is the sole input/oracle package for future reproductions and external baseline adaptations. It fixes the final scope at 18 rules, 5 physical zones, 22 physical entities plus one logical security-mode state, 12 directed typed expected rule interactions, 11 expected runtime incidents, and 15 isolated traces. Use `rules.json`, `rule_index_mapping.json`, deployment-semantics JSON files, `static_association_oracle.json`, and `runtime_trace_oracle.json`; validate with `validate_testbed2.py`. Do not reuse historical `custom_test` USTG, gold-standard, ablation, or metric outputs that use 16 rules/12 traces, 18 rules/14 traces, 11 interactions, or 10 incidents.

- **DIAC-core external adaptation**: DIAC is evaluated separately from the main typed-interaction comparison because its output is installation-time `strong`/`weak` inter-rule conflict candidates, rather than this work's interaction taxonomy or runtime incidents. On the authoritative 18-rule Testbed~2 input, the adaptation reports 14 candidates (9 strong, 5 weak). Mapping candidates only to the 11 unique directed expected rule pairs, while ignoring the interaction type, gives TP/FP/FN=**6/6/5**, P/R/F1=**0.50/0.55/0.52**. This is an external cross-taxonomy static comparison; it does not enter the main Table~\ref{tab:static-results} and has no runtime-detection result.

- **IoTCheck-style external adaptation**: IoTCheck is evaluated together with the other methods using the Testbed~2 common typed-interaction oracle. It performs bounded explicit-state two-event schedule exploration and the latest-write predicate, reporting 4 actual model-checked device-feature conflict candidates (`DCA1↔DCD1`, `DT1↔DT3`, `IA3↔MC1`, `ICA2↔MC1`) and no global-variable conflict. Mapping an unordered IoTCheck pair to the directed typed interaction oracle by the same two rules gives TP/FP/FN=**1/3/11** and P/R/F1=**0.25/0.08/0.13**. Selected candidate schedules are replayed on the controlled HA `rt_*` helpers: `MC1→IA3` is confirmed, and the ordinary-light, context-switch, and mutual-exclusion candidates are retained as context checks. IoTCheck does not currently model physical interactions between devices; if a device used by one application may be a physical input of a device used by another application, it generates a warning. The 10 physical-medium warnings are separately reported and excluded from candidate counts and common metrics. These replays are not a general IoTCheck runtime incident detector, so IoTCheck has no unified runtime score. The IoTCheck-specific device/global conflict oracle remains only as an audit record, not as the comparison oracle.

- **IoTCom-style external adaptation**: IoTCom is evaluated as an external static BRG/formal-analysis adaptation using the shared Testbed~2 rule-pair projection. The adapter constructs BRG-style trigger, condition, and action tuples from normalized TCAE rules and invokes the **Alloy 4.2 engine bundled with the IoTCom artifact**. It inventories all **36** original assertions: T1--T7 run over the generated Alloy model; of P1--P29, only P1/P6/P8 have strict Testbed~2 HA vocabulary mappings, while the remaining **26** SmartThings-specific policies are explicit N/A rather than analogy mappings. Alloy returns P1/P6 `HOLDS` and a P8 counterexample for smoke→sprinkler→water-flow→main-water-valve closure; that P8 path is confirmed in the controlled HA `rt_*` deployment and restored afterward. The common static projection reports **16** candidates: T1=**8**, T2=**3**, T3=**1**, T4=**4**, with **7** physical-channel T1 candidates. Mapping directed candidates to the 11 expected rule pairs without renaming IoTCom labels gives TP/FP/FN=**7/9/4** and P/R/F1=**0.44/0.64/0.52**. The adaptation uses channel and zone reachability but not physical magnitude, duration, or numeric threshold crossing. P8 replay is a formal-counterexample confirmation, not a general runtime incident detector; IoTCom therefore has no unified runtime score.


### Component ablation（最终 18-rule / 15-trace 口径）

- TCA-only: 11 static results; TP/FP/FN=**5/6/7**; F1=**0.43**.
- TCAE: 26 static results; **10/16/2**; F1=**0.53**.
- TCAE + safety-sensitive device configuration: 12 static results; **12/0/0**; F1=**1.00**.
- TCAE + assertion verification: 26 static results; **10/16/2**; F1=**0.53**; 9 runtime incidents; **9/4/2**; F1=**0.75**.
- Full framework: 12 static results; **12/0/0**; F1=**1.00**; 11 runtime incidents; **11/0/0**; F1=**1.00**.
- The R07$\rightarrow$R08 temperature case can match `environment-trigger` and `indirect-action` in one runtime report and is counted as one runtime incident.

### Performance

- Static TCAE$\rightarrow$RIG$\rightarrow$USTG construction, 16-rule configuration, 7 repeats: median **709.59 ms**, mean **712.56 ms**, P95 **802.61 ms**.
- Dynamic server-received-event-to-detection, 52 Home Assistant rule events from 12 isolated traces: mean **2.785 ms**, median **2.168 ms**, P95 **5.866 ms**, max **10.072 ms**.
- Do not compare IoTMediator performance because the deployment paths, code scopes, inputs, and measurement boundaries differ.
- This is not end-to-end Home Assistant latency.


### Evaluation questions and performance labels

- **RQ1:** What rule-interaction structure does static analysis reveal in real-world smart-home configurations?
- **RQ2:** Can static analysis and runtime detection identify the expected risk-relevant cases while limiting additional results and warnings? Report static-analysis and runtime-detection results under this one question.
- **RQ3:** How do TCAE, the safety-sensitive device configuration, and assertion verification contribute to detection?
- **RQ4:** What are the static-analysis and runtime-detection latencies of this work?
- Performance-table labels must align with the Design modules: `Runtime event monitoring`, `Context retrieval and dispatch`, `Assertion verification`, `USTG traversal`, `Source-action observation`, and `Runtime detection total`. Do not use implementation-facing labels such as `Socket event read`, `Clock/query`, or `Action observation` alone.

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
3. **Cost of acquiring and maintaining environmental-effect information**: environmental-awareness schemes such as IoTSafe can require device testing, physical modeling, or calibration. Adding or removing devices and rules, changing layouts or device positions, and seasonal environmental changes can make calibrated models stale and require retesting, retraining, or recalibration. The work uses resident-supplied, revisable zone/reachability, physical-channel, and effect-direction information rather than automatically calibrated effect magnitudes.

### Design challenges, in design order

1. **C1—Systematic rule-interaction taxonomy with environment-aware semantic information**: the TCAE environmental component $E$ includes `zone` (with reachable zones), `channel`, and `direction/polarity`; no separate appended reachability/direction modules in the paper. The systematic rule-interaction taxonomy supplies the interaction predicates used to construct RIG. No magnitude prediction / exclusive causation claim.
2. **C2—Filtering general interactions into risk-relevant rule interactions requiring runtime confirmation**: the safety-sensitive device configuration and interaction-specific extraction predicates extract USTG from RIG; only USTG interactions receive runtime detection.
3. **C3—Low-effort acquisition and maintenance of environmental-effect information**: device testing, physical modeling, and calibration can make environmental-effect information expensive to deploy and maintain. Adding or removing devices and rules, moving devices, changing layouts, or seasonal environmental changes can make a calibrated model stale and require retesting, retraining, or recalibration. The work uses resident-supplied, revisable `zone`/reachable-zone, physical-channel, and effect-direction information; it does not claim automatically calibrated effect magnitudes.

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
- Incident-level scoring counts the joint warning once; interaction-level audit preserves and reports every matched type. This explains the current oracle difference: 12 static interaction positives map to 11 runtime incidents because I03 aggregates one `environment-trigger` interaction and one `indirect-action` interaction in one warning.
- The implementation evidence is the per-event runtime record with a `detections` collection: IA1$\rightarrow$IA2 can produce both the `env-trigger` and `indirect-action` entries in one execution event. The main paper describes this as report/warning semantic information and must not disclose implementation hook locations.


## D. 能力与限制

| 可以主张 | 不可以主张 |
|---|---|
| HomeAgent 在受控 HA Testbed 中检测到定义的 runtime incidents。 | HomeAgent 已部署并验证自动拦截、回滚或调解所有 incident。 |
| 动态检测采用事件/状态断言，不依赖固定滑动时间窗口。 | IoTMediator 使用简单固定滑动窗口，或仅因慢效应就必然无法观察事件序列。 |
| IoTMediator+E 是外部适配 baseline。 | IoTMediator+E 是 IoTMediator 原生功能。 |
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
3. 每个表图的数字需在 `参考/实验结果/` 或可复现实验日志中有来源。
4. 禁止“Although X ..., HomeAgent ...”式先否定后肯定的 AI 对比句；改为两句独立、可验证的陈述。
5. 论文英文使用直接学术语句；避免 “revolutionary”, “novelly”, “seamlessly”, “comprehensive solution”, “clearly superior”等夸张用语。
