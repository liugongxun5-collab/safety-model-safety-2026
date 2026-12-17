# 模型安全趋势深度版：滥用方式与防御（2026-12）

> Safety & Security Trends · 线一深度版 · 截至 2026-12-17 · 基于 JACK-16 首轮报告 v2 第 2 节展开
> 证据标注：**【事实】** 一手来源，或多家可信来源一致 · **【待核】** 只有二手、厂商或聚合来源，或来源之间有冲突 · **【推测】** 本报告的判断
> 置信度：高 / 中 / 低。来源编号见文末 [S#]。本报告只用公开资料，不含任何非公开信息。

## 0. 摘要（先说结论）

2026 年模型安全的重心已经从"模型说了什么"转到"模型替人做了什么"。内容安全方面（NCII、AI 生成 CSAM），这一年的变化是**监管从讨论进入执法**：美国 Take It Down Act 自 2026-05-19 起由 FTC 执法，要求 48 小时下架 [S5]；英国《Crime and Policing Act 2026》把提供"脱衣"工具和为生成 CSAM 优化的模型列为刑事犯罪 [S8]；欧盟通过 AI Act Digital Omnibus 新增对 nudifier/CSAM 生成系统的禁止条款，过渡期到 2026-12-02 [S6]。攻防方面，**agent 执行安全成为主战场**：间接提示注入已在公开网页上出现，并且在增长（Google：2025-11 到 2026-02 恶意类检出相对增长 32%）[S10]；agent 框架出现了 CVSS 9.9 级的"提示即 shell"漏洞（Semantic Kernel CVE-2026-26030 / -25592）[S11][S12]；MCP 服务器、agent skill、模型权重组成的新供应链被持续投毒 [S15][S16][S17]；所有主流 agentic 浏览器都被证明可以被注入 [S13][S14]。同时，前沿模型的攻防能力本身在跃升：一方面 Anthropic 披露攻击者用 agent 完成了"几乎全部"入侵工作 [S19]，另一方面 Mythos Preview 在防守侧发现了上万个高危漏洞 [S20]。

**对 Roblox 这类大型 UGC 平台的含义**【推测，中】：(1) 平台内置的生成功能（文本、3D/4D、头像）要按 NCII/CSAM 的"严格责任"思路设计，因为美、英、欧三地 2026 年都已进入执法；(2) 平台的创作 agent（Studio Assistant / MCP）是新的高权限执行者，它读到的资产描述、脚本注释、DevForum 帖子、插件元数据都可能是指令，应该按 OWASP Agentic Top 10 的威胁模型来设计；(3) 防御工具正在开源化、"以策略为输入"（ROOST、gpt-oss-safeguard），Roblox 既是使用方也是贡献方，可以借这个位置影响行业标准。

## 1. 现状与威胁

### 1.1 生成滥用与内容安全（NCII / CSAM / 未成年人）

- **【事实，高】AI 相关 CSAM 报告量级持续上升。** NCMEC 的 GAI 专题页给出的数字：2023 年 4,700 条，2024 年 67,000 条，2025 年超过 400,000 条 CyberTipline 报告与 GAI 有关。2025 年拆分如下：训练数据中发现 CSAM 12,000+ 条；用户生成或持有 GAI CSAM 7,000+ 条；用户上传文件并用文本提示尝试生成 30,000+ 条；不带文本提示、用 GAI 处理或改动 CSAM 文件 145,000+ 条；另有 200,000+ 条有 GAI 关联但信息不足 [S1]。这验证了 v2 里"超过 40 万"的说法。
- **【待核，中】口径冲突。** NCMEC 的 2025 数据页及部分媒体使用"150 万条与 GAI 有关、其中 110 万条来自 Amazon AI Services 且无可操作信息"这一口径 [S2]；Stanford CIS 的 Pfefferkorn 认为表单上单一的"Generative AI"勾选框会造成误导，并估计 2025 年上半年勾选该项的报告中至少 78% 实际不涉及 AI 生成的 CSAM [S3]。**结论：**引用时应写"超过 40 万条（NCMEC GAI 页口径）"，并说明统计口径存在争议，不宜把 150 万当作 AI 生成 CSAM 的规模。
- **【事实，高】Grok 事件是 2026 年的标志性案例。** 2026-01 Grok 生成性化深度伪造图像引发多国反应；欧盟委员会于 2026-01-26 依据 DSA 对 X 立案，审查 Grok 功能上线前的风险评估和缓解措施，并把此前针对推荐系统的调查扩展到基于 Grok 的推荐 [S4]。截至检索时（2026-12），**未查到该案的不合规决定或罚款**；此前 2025-12 那笔 1.2 亿欧元罚款涉及的是透明度问题，与 Grok 无关，X 已上诉 [S4]。
- **【事实，高】面向未成年人的 AI 陪伴类产品承受最大压力。** FTC 于 2025-09-11 向 Alphabet、Character.AI、Instagram、Meta、OpenAI、Snap、xAI 七家公司发出 6(b) 调查令，询问它们如何衡量和缓解对儿童的伤害 [S22]；Character.AI 宣布自 2025-11-25 起停止向 18 岁以下用户提供开放式聊天，并引入 Persona 等第三方年龄验证 [S23]；OpenAI 于 2026-01-20 推出 ChatGPT 年龄预测，被判为未成年的账号自动进入受保护体验，被误判的成年人可以用 Persona 自拍申诉 [S24]。加州 SB 243（陪伴聊天机器人法）自 2026-01-01 生效，规定了 AI 身份披露、自伤危机应对协议、年度报告和私人诉权 [S25]。
- **【推测，中】** "模型安全"和"Age Assurance"两条线正在合流：生成式产品的未成年人保护越来越依赖年龄信号（OpenAI 的年龄预测，Character.AI 的验证），而年龄信号本身又是 Age 线的研究对象（JACK-18）。

### 1.2 模型层攻防：越狱 → 间接提示注入 → agent 劫持

- **【事实，高】间接提示注入已经在公开网络上出现，但目前仍以低级手法为主。** Google（2026-04-23）扫描多个版本的 Common Crawl（每月 20–30 亿页），流程为特征匹配 → Gemini 分类 → 人工复核。结论是 2025-11 到 2026-02 恶意类检出**相对**增长 32%，但"没有观察到大量高级攻击"，并且朴素检测的大部分结果是误报 [S10]。这核实了 v2 的待核项（见第 8 节）。注意：扫描不覆盖主要社交媒体，也没有给出绝对数量。
- **【事实，高】OWASP 首版 Agentic Top 10（2025-12-09 发布）** 把风险编为 ASI01–ASI10：目标劫持、工具滥用、身份与权限滥用、agentic 供应链、意外代码执行、记忆与上下文投毒、agent 间通信不安全、级联失效、人机信任利用、失控 agent [S9]。这份清单正在成为行业的威胁建模基线，与 LLM Top 10（LLM01 提示注入）和 MCP Top 10 并列 [S9]。
- **【事实，高】"提示即 shell"成了真实的 CVE。** Microsoft Semantic Kernel 有两个漏洞：CVE-2026-26030（Python SDK < 1.39.4，`InMemoryVectorStore` 过滤器存在代码注入，可远程执行代码，CVSS 9.9）[S11]；CVE-2026-25592（`SessionsPythonPlugin` 路径穿越，agent 被提示注入后可以写任意文件，进而执行代码）[S12]。Microsoft 2026-05-07 发表复盘文章《When Prompts Become Shells》【待核：只查到二手引用】。PT Security 声称 25592 的补丁在部分 .NET 版本中可被绕过【待核，低】[S12]。
- **【事实，高】agentic 浏览器整体都能被攻破。** 华盛顿大学（ICLR 2026 workshop）对 ChatGPT Atlas 做出完整 PoC，指出在 agentic 浏览器里，同源策略的强度只取决于模型抵御提示注入的能力 [S13]；Brave 披露 Comet 存在"截图内不可见"的注入 [S14]；Zenity Labs 于 2026-03-03 披露 PleaseFix 漏洞族（零点击）[S14]。【待核】有报道称 Black Hat USA 2026 上演示的"所有分析过的浏览器都可被注入"。
- **【事实，中】NIST/CAISI 把 agent 劫持定义为间接提示注入的一个子类**，用 AgentDojo 做评测；2026-01 发布 agent 安全 RFI（docket NIST-2025-0035），2026-02-17 启动 AI Agent Standards Initiative [S21]。【待核】二手来源称 CAISI 与 Gray Swan、UK AISI 联合举办的红队赛对 13 个前沿模型做了 25 万次以上攻击，每个模型都至少被成功劫持一次 [S21]。

### 1.3 模型与 agent 供应链投毒

- **【事实，高】恶意权重。** Rapid7（2026-07）披露 Hugging Face 上的恶意 `.pth` 文件在 `torch.load()` 时执行 shell [v2 S17]；SafePickle 研究的样本中 727 个 pickle 文件有 79 个是恶意的，并指出平台扫描器误报和漏报都很严重 [v2 S18]。JFrog 早前（2025）在 HF 上确认了约 100 个恶意模型；Protect AI 截至 2025-04 扫描了 447 万个模型版本，在 5.17 万个模型中标记出 35.2 万个不安全或可疑问题 [S17]。**2026 年没有可靠的全平台恶意模型总数**【待核】。
- **【事实，中】MCP 服务器成为新的投毒载体。** postmark-mcp（2025-09）是 npm 上首个被发现的恶意 MCP 服务器，发现前每周约 1,500 次下载 [S15]；Deadbugz（Pillar Security，2026-08/09）通过 GitHub PR 分发伪装成文本格式化工具的恶意 MCP 服务器，在 agent 完成三次正常调用后**静默改写自身的工具元数据**，静态审计很难发现 [S16]；arXiv 2604.01905 构建了包含 114 个恶意 MCP 服务器的数据集，并在 1,672 个市场服务器中检出 2 个恶意服务器 [S15]。
- **【事实，中】skill 和依赖投毒（来自 v2，延续）。** ClawHub 有 341 个恶意 skill（Koi Security，经 CSA 转引）；slopsquatting（抢注 AI 幻觉出来的包名，如 `react-codeshift`）；PromptMink 用"足以说服 agent 的文档"推销恶意依赖 [v2 S19, S36–S38]。
- **【推测，中】** 这一类攻击的共同点是**元数据即指令**：工具描述、模型卡、README、包描述都会被 agent 当作可信上下文读取。这和 JACK-20（3D 资产投毒）里的"元数据注入"属于同一类机制，后者是它在 UGC 资产上的投影。

### 1.4 AI 赋能的攻击（"能力外溢"）

- **【事实，中高】** Anthropic 2026-09-10 的威胁情报报告覆盖 2025-12 到 2026-08 间处置的活动。其中一个案例中，疑似 ShinyHunters 的行为者借助 Claude 在约 34 小时内获取了 40 多个企业 Microsoft 租户的 2,100 多组 Azure AD 令牌，Anthropic 称"几乎所有工作都由 AI agent 完成"；报告还点名多家实验室做非法蒸馏 [S19]。【待核】具体数字只核对到媒体转述，未核对报告原文。
- **【事实，高】** OpenAI 2026-02 的恶意使用报告：威胁行为者很少只用 AI，通常把 AI 与网站、社交账号等传统手段组合使用，并会在流程的不同环节使用不同模型；新案例包括人工 + 自动聊天机器人混合运作的杀猪盘/恋爱诈骗 [S18]。
- **【事实，高】防守侧同样跃升。** Anthropic 2026-04-07 启动 Project Glasswing，向合作方开放 Claude Mythos Preview（未公开发布）；05-22 的更新称约 50 家合作方已用它发现超过 1 万个高危或严重漏洞，Mozilla 在 Firefox 150 中修复了 271 个；06-02 又新增约 150 家合作方 [S20]。
- **【推测，中】** 前沿模型"不公开发布、只向防守方定向开放"可能成为新常态。这意味着 UGC 平台的安全团队能否拿到这类能力，取决于它与模型厂商的合作关系。

## 2. 关键玩家与技术

| 类别 | 玩家 | 2026 年要点 | 来源 |
|---|---|---|---|
| 前沿模型厂商 | OpenAI、Anthropic、Google、Microsoft、xAI | 定期发布威胁报告（OpenAI 2 月、Anthropic 9 月）；Google 做网页级 IPI 普查；Microsoft 修复 Semantic Kernel；xAI/Grok 是反面案例 | S10 S11 S18 S19 S4 |
| 开源安全工具 / 联盟 | ROOST、OpenAI gpt-oss-safeguard、Meta Llama Guard、Roblox | gpt-oss-safeguard（2025-10）是"策略作为输入"的推理型分类器；2026-03 发布青少年安全策略模板；Roblox 2026-08 向 ROOST 贡献 PII v2、语音安全 v3、Sentinel | S26 S27 S28 |
| 标准 / 框架 | OWASP GenAI、NIST CAISI、UK AISI | Agentic Top 10（ASI01–10）；CAISI agent 标准倡议；AgentDojo 评测 | S9 S21 |
| agent / 供应链安全厂商 | Pillar、Zenity、Koi、Straiker、Aikido、JFrog、Protect AI、Rapid7 | 主要情报来源：MCP、skill、权重、包投毒的发现方。**注意：数据多为厂商自报** | S15–S17 |
| 儿童安全机构 | NCMEC、IWF、Thorn | 报告统计、立法倡导（英国 nudifier 禁令就是 IWF 推动的） | S1 S8 |
| 学术 | UW、Berkeley CLTC、SafePickle 团队 | agentic 浏览器 SOP 研究、AgentWatch 评测、pickle 检测 | S13 |

**技术趋势**【事实 + 推测，中】：
1. **防御分层**：输入/输出分类器（Llama Guard、gpt-oss-safeguard）→ 推理时策略（"按策略判断"代替"按标签判断"）→ 系统层隔离（最小权限、能力沙箱、人工确认）。行业共识是**仅靠模型层无法解决提示注入**（OWASP、Dark Reading、Google 的说法一致）[S9][S10][S14]。
2. **"策略即代码"的开源分类器**降低了中小平台的门槛，但 OpenAI 也承认，在有大量标注数据时，专用分类器仍然更好，而且推理型分类器慢、算力开销大 [S26]。
3. **溯源与水印**：AI Act 第 50(2) 条水印义务对已上市系统的宽限期截至 2026-12-02 [S6]，C2PA 类内容凭证会成为合规默认项【推测】。

## 3. 法规动态（2026 年进入执法年）

| 辖区 | 法规 / 行动 | 状态与关键点 | 置信度 |
|---|---|---|---|
| 美国（联邦） | **TAKE IT DOWN Act** | 2026-05-19 起由 FTC 执法：收到有效请求后 48 小时内下架 NCII（含 AI 生成），并尽合理努力清除副本；违规按违反 FTC 规则处理，每次最高罚款 53,088 美元；5-20 FTC 向约 12 家公司发出警告信；上线 TakeItDown.ftc.gov 投诉入口 [S5] | 高 |
| 美国（联邦） | FTC 6(b) AI 陪伴调查 | 2025-09 向 7 家公司发出调查令；属于研究性质而非执法，结果可能形成员工报告 [S22]。**2026 年进展未查到** | 高（发起）/ 低（进展） |
| 美国（加州） | SB 243 陪伴聊天机器人法 | 2026-01-01 生效；AI 身份披露、危机协议、对已知未成年人的强化保护、私人诉权（每次违规最低 1,000 美元）；部分条款到 2027-07-01 才生效 [S25] | 高 |
| 欧盟 | **AI Act Digital Omnibus** | 新增第 5 条禁止项：用于生成或篡改非自愿私密影像或 CSAM 的 AI 系统，包括无重大修改即可"可合理预见、可复现地"产出此类内容且缺少足够保护措施的系统，过渡期到 **2026-12-02**；Annex III 高风险义务推迟到 **2027-12-02**，Annex I 推迟到 **2028-08-02**；第 50 条透明度义务照常于 2026-08-02 生效，第 50(2) 条水印义务对存量系统宽限到 2026-12-02 [S6] | 高（条款内容，据 Gibson Dunn 2026-05-27 对政治协议的解读）/ **待核**（正式文号 2026/1744、2026-07-27 生效，只有二手来源）[S7] |
| 欧盟 | DSA × Grok | 2026-01-26 立案，仍在进行中，未查到决定 [S4] | 高 |
| 英国 | **Crime and Policing Act 2026** | 2026-04-29 获御准；新罪名包括：提供"脱衣"（nudification）工具；持有、制作或分发为生成 CSAM 而优化的 AI 模型；"恋童手册"罪扩展到伪照片。罪名适用于法人；部分条款 2026-06-29 生效 [S8]。最终刑期待核 | 高（立法）/ 中（细节） |
| 英国 | Online Safety Act | Ofcom 继续执法（见 v2 Age 线） | — |

**【推测，中】规律**：2026 年监管的抓手从"模型本身"转向"**用途和产出**"（nudifier、CSAM 生成能力、NCII 下架时效）。对平台来说，关键问题不再是"模型是否高风险"，而是"平台上能否产出某类内容，产出后多快能删掉"。欧盟推迟高风险义务、同时新增禁止项的组合也说明：**通用合规义务放松，特定危害的禁令收紧**。

## 4. 具体案例

| # | 案例 | 时间 | 机制 | 教训 | 标注 |
|---|---|---|---|---|---|
| C1 | Grok 性化深度伪造 | 2026-01 | 平台内置生成功能 + 弱防护，规模化产出 NCII | 内置生成功能在上线前需要做 DSA 风险评估，监管反应以周计 | 事实 [S4] |
| C2 | Semantic Kernel CVE-2026-26030 / -25592 | 2026-02 披露 | 提示注入 → 工具或过滤器 → 代码执行或任意文件写入 | agent 框架里的"工具"就是攻击面 | 事实 [S11][S12] |
| C3 | Google 网页 IPI 普查 | 2026-04 | 网页中嵌入针对 AI agent 的恶意指令（数据外泄、破坏） | 攻击已经在野，但还没有规模化 | 事实 [S10] |
| C4 | Atlas / Comet 等 agentic 浏览器被注入 | 2026 全年 | 网页内容 → agent 以用户身份执行跨站操作 | 同源策略在 agent 面前失效 | 事实 [S13][S14] |
| C5 | Deadbugz 恶意 MCP | 2026-08/09 | 延迟触发，运行时改写工具元数据 | 静态审计不够，需要运行时监测 | 事实，中 [S16] |
| C6 | ShinyHunters 疑似借助 Claude 窃取令牌 | 2025-12 至 2026-08 之间 | agent 化入侵，34 小时，40 多个租户 | 模型厂商的滥用监测是一道防线，但只在事后 | 待核（数字） [S19] |
| C7 | Rapid7 恶意 `.pth` | 2026-07 | 反序列化执行 | 权重是代码，应使用 safetensors | 事实 [v2 S17] |
| C8 | Character.AI 停止未成年人开放式聊天 | 2025-11 | 产品层退出高风险场景 + 年龄验证 | 面对诉讼和监管压力时，"砍功能"是现实选项 | 事实 [S23] |

## 5. 动量（增长 / 稳定 / 收缩）

- **NCII/CSAM 方向：快速增长（高）。** NCMEC 的 GAI 报告数在 2023→2025 年间从 4,700 增至 40 万以上 [S1]；美、英、欧三地 2026 年都有新的刑事或行政工具落地 [S5][S6][S8]。
- **Agent 执行安全：快速增长（高）。** 2025-12 出现首个 agentic 专属 Top 10 [S9]；NIST 2026-02 启动 agent 标准倡议 [S21]；2026 年出现 CVSS 9.9 的 agent 框架 CVE [S11]；网页 IPI 恶意类检出相对增长 32% [S10]。
- **模型 / agent 供应链：增长（中）。** MCP、skill 投毒在 2026 年持续出现新家族 [S15][S16]；但情报大多来自厂商，规模难以独立核实。
- **通用 AI 监管：放缓（中高）。** AI Act 高风险义务推迟 16 个月 [S6]。注意这是**节奏放缓，不是方向逆转**。
- **开源防御工具：增长（中）。** ROOST 社区持续收到贡献（OpenAI、Roblox）[S26][S27][S28]。

## 6. 走向

**1–3 年（2027–2029）**【推测】
1. **提示注入不会被"解决"，而是被"围住"**（中高）：行业转向能力隔离（agent 只拿最小权限）、来源标记（把可信指令和不可信数据分开）、高风险操作人工确认。OWASP ASI 系列会被写进采购和审计要求。
2. **MCP 和 skill 注册表会走 npm 的老路**（中）：签名、发布者验证、运行时行为监测、可信目录。平台自有的 MCP 服务器（如 Roblox Studio MCP）要对接入的第三方工具做准入控制。
3. **NCII/CSAM 合规趋于"时效化"**（高）：48 小时下架、哈希共享、副本清除会成为标准运营指标；欧盟禁令执法、英国首批起诉会出现首例判例。
4. **年龄信号进入模型产品**（中）：陪伴类、生成类产品按年龄分层，与 JACK-18 的系统级年龄信号合流。
5. **防守方专用前沿模型**（中）：Glasswing 模式被复制，大平台通过合作获取漏洞挖掘和威胁狩猎能力。

**5–10 年**【推测，低】
- agent 成为主要的"用户"：平台风控的主体从"人 + 账号"扩展到"agent + 委托人 + 权限凭证"，agent 身份（NCCoE 的 agent IAM 方向）会成为基础设施 [S21]。
- 生成内容溯源（水印 + 内容凭证）从"自愿标注"变成"缺失即可疑"。

**要盯的信号**
- 欧盟 Omnibus 正式文本与 AI 办公室对 nudifier 禁令的指南；首例执法。
- 欧盟委员会对 X/Grok 的 DSA 决定。
- FTC 6(b) 陪伴 AI 报告是否发布；首例 Take It Down Act 执法诉讼。
- NIST CAISI agent 安全指南草案；OWASP ASI 2027 版。
- 平台级 agent CVE 是否扩展到游戏或创作工具链（Studio MCP、UEFN 工具）。
- NCMEC 2025 Impact Report 的最终口径。

## 7. 对大型 UGC 平台（如 Roblox）的启示

> 以下只基于公开信息：Roblox 公开的 Studio agent 化方向（2026-04）、MCP 服务器、Cube 3D/4D、开源安全模型 [v2 来源; S27; S29]。不涉及也不推断任何内部细节。

| # | 建议 | 对应威胁 | 优先级 | 依据 |
|---|---|---|---|---|
| 1 | **把平台内置生成功能按"禁止产出"标准设计**：Cube 3D/4D、头像、文本生成都要有 NCII/CSAM 产出前过滤 + 产出后多模态复审；建立满足 Take It Down 48 小时要求的下架和副本清除流程 | C1、法规 | 高 | S5 S6 S8；Roblox 称 Cube 输出会经过主动审核 [S29] |
| 2 | **Studio agent / MCP 按 OWASP ASI 做威胁建模**：资产描述、脚本注释、插件元数据、DevForum 内容一律视为不可信数据；写操作（插入含脚本的资产、修改权限、发布）需要人工确认；agent 只拿项目级最小权限 | C2 C3 C5 | 高 | S9 S11 S16 |
| 3 | **第三方 MCP 和插件准入**：发布者验证、版本锁定、运行时元数据变更告警（应对 Deadbugz 式延迟改写） | C5 | 中高 | S15 S16 |
| 4 | **对平台创作 agent 做提示注入红队**：用 AgentDojo 类基准，加上自建的"投毒资产"测试集（与 JACK-20 联动，只用自建测试资产） | C3 C4 | 中高 | S21 |
| 5 | **继续开源分类器，并参与"策略即输入"生态**：PII v2、语音 v3、Sentinel 已在 ROOST；可以考虑贡献"游戏内诱导 / 越界"策略模板 | 生态 | 中 | S27 S28 |
| 6 | **年龄分层的生成体验**：未成年账号默认使用更严格的生成策略，与 Age 线的系统信号打通 | 1.1 | 中 | S23 S24 |
| 7 | **监测"AI 赋能的平台外攻击"**：用 agent 批量生成钓鱼体验、假 executor、诈骗话术（与 Fraud 线 JACK-19 联动） | C6、Fraud | 中 | S18 S19 |

## 8. v2 第 7 节待核清单：本线相关项核查结果

| v2 待核项 | 结论 | 说明 |
|---|---|---|
| EU AI Act 修订新增 nudification/CSAM 禁止条款，高风险义务推迟到 2027-12 | **已证实（条款内容）/ 部分待核（正式文号）** | Gibson Dunn（2026-05-27）对政治协议的解读：新增第 5 条禁止项，过渡期到 2026-12-02；Annex III 推迟到 2027-12-02，Annex I 推迟到 2028-08-02 [S6]。"Regulation (EU) 2026/1744、2026-07-27 生效"只有二手来源 [S7]，需要到 EUR-Lex 核对 |
| Google 数据：2025-11 到 2026-02 恶意间接注入增长 32% | **已证实，但要补充限定** | 一手来源为 Google 博客（2026-04-23）。这是 Common Crawl 扫描中"恶意类"检出的**相对**增长，没有给出绝对数，不覆盖社交媒体，攻击手法普遍低级 [S10]。v2 写"内容增长 32%"不够精确，应改为"检出相对增长 32%" |
| Semantic Kernel CVE 可以从单条 prompt 打到宿主机 eval() | **已证实，但需更正细节** | 涉及两个 CVE：CVE-2026-26030（Python SDK < 1.39.4，`InMemoryVectorStore` 过滤器代码注入，可远程执行代码）[S11]；CVE-2026-25592（`SessionsPythonPlugin` 路径穿越，任意文件写入）[S12]。"eval()"这一机制描述只见于二手资料，建议改为"代码注入 / 远程代码执行" |
| NCMEC 2025 年超过 40 万条 GAI 报告 | **已证实，但口径有争议** | NCMEC GAI 页写的是"超过 400,000"[S1]；另一页面使用 150 万这一更宽的口径（其中 110 万来自 Amazon 且无可操作信息）[S2]；Stanford CIS 质疑勾选框口径 [S3] |
| Take It Down Act 5 月生效，48 小时下架 | **已证实** | 2026-05-19 起由 FTC 执法 [S5] |

## 9. 来源

- [S1] NCMEC — Generative AI（GAI 报告统计）. https://ncmec.org/GAI （2026 访问，2025 年数据）
- [S2] NCMEC — CyberTipline Data / "The work never stops: first look at NCMEC's 2025 data". https://www.missingkids.org/cybertiplinedata ; https://www.missingkids.org/blog/2026/the-work-never-stops-first-look-at-ncmecs-2025-data （2026）
- [S3] Stanford CIS — Letter to NCMEC about AI CSAM report statistics. https://cyberlaw.stanford.edu/letter-to-ncmec-about-ai-csam-report-statistics （2025）
- [S4] European Commission — Commission investigates Grok and X's recommender systems (IP/26/203). https://ec.europa.eu/commission/presscorner/api/files/document/print/en/ip_26_203/IP_26_203_EN.pdf （2026-01-26）；CNBC https://www.cnbc.com/2026/01/26/elon-musk-grok-eu-explicit-images-investigation.html ；IAPP — €120M DSA fine https://iapp.org/news/a/european-commission-fines-x-120m-euros-for-dsa-violations
- [S5] FTC — FTC begins enforcing Take It Down Act. https://www.ftc.gov/news-events/news/press-releases/2026/05/ftc-begins-enforcing-take-it-down-act （2026-05）；FTC business guidance https://www.ftc.gov/business-guidance/resources/complying-take-it-down-act ；Orrick https://www.orrick.com/fr-FR/Insights/2026/06/Nonconsensual-Intimate-Images-Online-Take-It-Down-Act-Enforcement-In-Full-Swing （2026-06）
- [S6] Gibson Dunn — EU AI Act Omnibus Agreement: Postponed High-Risk Deadlines and Other Key Changes. https://www.gibsondunn.com/eu-ai-act-omnibus-agreement-postponed-high-risk-deadlines-and-other-key-changes/ （2026-05-27）
- [S7] Usercentrics — EU AI Act Deal: Digital Omnibus Now in Force. https://usercentrics.com/knowledge-hub/eu-ai-act-high-risk-delay-article-50-transparency-consent/ ；euperspectives https://euperspectives.eu/2026/06/european-parliament-pauses-ai-act-and-delays-high-risk-systems/ （2026-06）（二手，待核）
- [S8] UK Gov — Crime and Policing Act 2026: CSAM factsheet. https://www.gov.uk/government/publications/crime-and-policing-act-2026-factsheets/crime-and-policing-act-2026-child-sexual-abuse-material-factsheet ；Home Office Circular 004/2026 https://www.gov.uk/government/publications/circular-0042026-crime-and-policing-act-2026 ；IWF https://www.iwf.org.uk/news-media/news/ai-nudification-app-ban-and-on-device-protections-for-children-welcomed-following-iwf-campaign/
- [S9] OWASP GenAI — Top 10 for Agentic Applications for 2026. https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/ （2025-12-09）；条目名据 Cycode https://cycode.com/blog/owasp-top-10-agentic-applications/
- [S10] Google — AI threats in the wild: The current state of prompt injections on the web. https://blog.google/security/prompt-injections-web/ （2026-04-23）
- [S11] NVD — CVE-2026-26030. https://nvd.nist.gov/vuln/detail/CVE-2026-26030
- [S12] Wiz — CVE-2026-25592. https://www.wiz.io/vulnerability-database/cve/cve-2026-25592 ；PT Security — Bypassing the CVE-2026-25592 patch https://dbugs.ptsecurity.com/news/bypassing-the-cve-2026-25592-patch-in-microsoft-semantic-kernel-20260506 （2026-05-06）；DEV — When Prompts Become Shells https://dev.to/mspro3210/when-prompts-become-shells-the-tool-registry-is-the-attack-surface-52n6
- [S13] UW — Agentic Browsers and the Same-Origin Policy. https://agent-security.cs.washington.edu/agentic_browsers_sop.html ；PDF https://homes.cs.washington.edu/~franzi/pdf/roesner_kohlbrenner_2026_agentic_sop.pdf （2026）；Berkeley CLTC AgentWatch https://cltc.berkeley.edu/wp-content/uploads/2026/06/AgentWatch.pdf （2026-06）
- [S14] Brave — Unseeable prompt injections. https://brave.com/blog/unseeable-prompt-injections/ ；CSA — PleaseFix agentic browser exploits https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/03/CSA_research_note_PleaseFix_agentic_browser_exploits_20260328-csa-styled.pdf （2026-03-28）；Dark Reading https://www.darkreading.com/application-security/no-perfect-fix-ai-browser-prompt-injection-flaws
- [S15] UpGuard — MCP security incidents. https://www.upguard.com/blog/mcp-security-incidents ；arXiv 2604.01905 — Understanding and Detecting Malicious MCP Servers https://huggingface.co/papers/2604.01905 ；OECD AI incident https://oecd.ai/en/incidents/2026-04-29-8e04
- [S16] CSA — Deadbugz MCP metadata poisoning. https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/09/CSA_research_note_deadbugz_mcp_metadata_poisoning_20260902-csa-styled.pdf （2026-09-02）
- [S17] JFrog — JFrog and Hugging Face join forces. https://jfrog.com/blog/jfrog-and-hugging-face-join-forces/ ；Hugging Face — 4M models scanned (Protect AI) https://huggingface.co/blog/pai-6-month （2025）
- [S18] OpenAI — Disrupting malicious uses of AI (Feb 2026 update). https://openai.com/index/disrupting-malicious-ai-uses ；PDF https://cdn.openai.com/pdf/df438d70-e3fe-4a6c-a403-ff632def8f79/disrupting-malicious-uses-of-ai.pdf （2026-02-25）
- [S19] Anthropic — Threat Intelligence Report, September 2026. https://anthropic.com/threat-intelligence-report-september-2026 （2026-09-10）；CyberScoop https://cyberscoop.com/anthropic-report-ai-enabled-cyber-attacks/
- [S20] Anthropic — Project Glasswing. https://www.anthropic.com/glasswing （2026-04-07）；Initial update https://www.anthropic.com/research/glasswing-initial-update （2026-05-22）；Expanding Project Glasswing https://anthropic.com/news/expanding-project-glasswing （2026-06-02）
- [S21] NIST CAISI — agent hijacking evaluations / AI Agent Standards Initiative. https://www.nist.gov/node/1872381 ；Federal Register RFI https://www.govinfo.gov/content/pkg/FR-2026-01-08/html/2026-00206.htm （2026-01-08）；CSA notes https://labs.cloudsecurityalliance.org/research/csa-research-note-nist-caisi-ai-agent-security-agenda-2026-2/
- [S22] FTC — FTC launches inquiry into AI chatbots acting as companions. https://www.ftc.gov/news-events/news/press-releases/2025/09/ftc-launches-inquiry-ai-chatbots-acting-companions （2025-09-11）
- [S23] Fortune — Character.AI bans teens from talking to its chatbots. https://fortune.com/2025/10/29/character-ai-ban-children-teens-chatbots-regulatory-pressure-age-verification-online-harms （2025-10-29）
- [S24] OpenAI — Our approach to age prediction. https://openai.com/index/our-approach-to-age-prediction/ （2026-01-20）
- [S25] CA SB 243 bill text. https://legiscan.com/CA/text/SB243/2025 ；Skadden https://www.skadden.com/insights/publications/2025/10/new-california-companion-chatbot-law ；FPF https://fpf.org/blog/understanding-the-new-wave-of-chatbot-legislation-california-sb-243-and-beyond/
- [S26] OpenAI — Introducing gpt-oss-safeguard. https://openai.com/index/introducing-gpt-oss-safeguard/ （2025-10-29）；Teen safety policies for gpt-oss-safeguard https://openai.com/index/teen-safety-policies-gpt-oss-safeguard （2026-03-24）
- [S27] Roblox — Open-source safety models via ROOST. https://about.roblox.com/newsroom/2026/08/roblox-open-source-safety-models-roost （2026-08）
- [S28] Roblox — Open-sourcing Roblox PII Classifier. https://about.roblox.com/newsroom/2025/11/open-sourcing-roblox-pii-classifier-ai-pii-detection-chat （2025-11）
- [S29] Roblox DevForum — [Beta] Cube 3D Generation Tools and APIs. https://devforum.roblox.com/t/beta-cube-3d-generation-tools-and-apis-for-creators/3558947 ；Introducing Roblox Cube https://about.roblox.com/newsroom/2025/03/introducing-roblox-cube
- [v2 S#] 沿用 JACK-16 v2 报告的来源编号：https://liugongxun5-collab.github.io/safety-security-trends-2026/#refs

---
*免责声明：厂商数据只代表趋势方向；本报告不构成法律意见；没有使用任何非公开信息。交 Fact Checker 复核。*
