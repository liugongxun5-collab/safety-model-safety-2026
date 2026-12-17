# 模型安全趋势深度版：滥用方式与防御（2026-12）

> Safety & Security Trends · 线一深度版 · 截至 2026-12-17 · 基于 JACK-16 首轮报告 v2 第 2 节展开
> 证据标注：**【事实】** 一手来源，或多家可信来源一致 · **【待核】** 只有二手、厂商或聚合来源，或来源之间有冲突 · **【推测】** 本报告的判断
> 置信度：高 / 中 / 低。来源编号见文末 [S#]。本报告只用公开资料，不含任何非公开信息。

## 0. 摘要（先说结论）

2026 年模型安全的重心已经从"模型说了什么"转到"模型替人做了什么"。内容安全方面（NCII、AI 生成 CSAM），这一年的变化是**监管从讨论进入执法**：美国 FTC 自 2026-05-19 起执行 TAKE IT DOWN Act 第 3 条，受规管平台收到有效请求后须在 48 小时内移除相关内容 [S5]；英国《Crime and Policing Act 2026》中关于制作和供应“脱衣”工具的新罪名已生效，CSAM 生成工具另有独立条款 [S8]；欧盟通过 AI Act Digital Omnibus 新增对 nudifier/CSAM 生成系统的禁止条款，新增禁令自 2026-12-02 适用 [S7]。攻防方面，**agent 执行安全成为主战场**：间接提示注入已在公开网页上出现，并且在增长（Google：2025-11 到 2026-02 恶意类检出相对增长 32%）[S10]；agent 框架出现了 CVSS 9.9 级的"提示即 shell"漏洞（Semantic Kernel CVE-2026-26030 / -25592）[S11][S12]；MCP 服务器、agent skill、模型权重组成的新供应链被持续投毒 [S15][S16][S17]；Atlas、Comet 等受测 agentic 浏览器已暴露提示注入风险 [S13][S14]。同时，前沿模型的攻防能力本身在跃升：一方面 Anthropic 披露攻击者用 agent 完成了"几乎全部"入侵工作 [S19]，另一方面 Anthropic 10 月称其与 Glasswing 合作方验证的漏洞中逾 3.3 万个被评为高危或严重 [S20]。

**对 Roblox 这类大型 UGC 平台的含义**【推测，中】：(1) 平台内置的生成功能（文本、3D/4D、头像）应建立 NCII/CSAM 生成防护和适用的下架流程；(2) 平台的创作 agent（Studio Assistant / MCP）是新的高权限执行者，它读到的资产描述、脚本注释、DevForum 帖子、插件元数据都可能是指令，应该按 OWASP Agentic Top 10 的威胁模型来设计；(3) 防御工具正在开源化、"以策略为输入"（ROOST、gpt-oss-safeguard），Roblox 既是使用方也是贡献方，可以借这个位置影响行业标准。

## 1. 现状与威胁

### 1.1 生成滥用与内容安全（NCII / CSAM / 未成年人）

- **【事实，高】与 GAI 有关联的举报量增长。** NCMEC 的 GAI 专题页给出的数字：2023 年 4,700 条，2024 年 67,000 条，2025 年超过 400,000 条 CyberTipline 报告与 GAI 有关。2025 年拆分如下：训练数据中发现 CSAM 12,000+ 条；用户生成或持有 GAI CSAM 7,000+ 条；用户上传文件并用文本提示尝试生成 30,000+ 条；不带文本提示、用 GAI 处理或改动 CSAM 文件 145,000+ 条；另有 3,000+ 条涉及其他 GAI 用途，以及 200,000+ 条有 GAI 关联但信息不足 [S1]。这验证了 v2 里"超过 40 万"的说法。
- **【事实，高】两组统计覆盖范围不同。** NCMEC 给参议员 Grassley 的信统计约 150 万条 GAI 相关报告，其中约 110 万条来自 Amazon AI Services，缺少可供处置的信息。NCMEC 专题页的逾 40 万条口径排除了这批 Amazon 报告 [S1][S2]。Stanford CIS 指出，2025 年上半年勾选 GAI 的报告中至少 78% 与 AI 生成的 CSAM 无关 [S3]。两组全年数字的单位都是举报。
- **【事实，高】Grok 事件是 2026 年的标志性案例。** 2026-01 Grok 生成性化深度伪造图像引发多国反应；欧盟委员会于 2026-01-26 依据 DSA 对 X 立案，审查 Grok 功能上线前的风险评估和缓解措施，并把此前针对推荐系统的调查扩展到基于 Grok 的推荐 [S4]。截至 2026-12-17，**未查到该案的不合规决定或罚款**；此前 2025-12 那笔 1.2 亿欧元罚款属于另一起 DSA 透明度案件 [S4]。
- **【事实，高】面向未成年人的 AI 陪伴产品面临专项审查。** FTC 于 2025-09-11 向 Alphabet、Character.AI、Instagram、Meta、OpenAI、Snap、xAI 七家公司发出 6(b) 调查令，询问它们如何衡量和缓解对儿童的伤害 [S22]；Character.AI 从 2025-11-24 起在美国分阶段移除未满 18 岁用户的开放式聊天，随后扩至其他市场，并引入年龄保障措施 [S23]；OpenAI 于 2026-01-20 推出 ChatGPT 年龄预测，被判为未成年的账号自动进入受保护体验，被误判的成年人可以用 Persona 自拍申诉 [S24]。加州 SB 243（陪伴聊天机器人法）自 2026-01-01 生效，规定了 AI 身份披露、自伤危机应对协议和私人诉权，年度报告义务自 2027-07-01 起适用 [S25]。
- **【推测，中】** "模型安全"和"Age Assurance"两条线正在合流：生成式产品的未成年人保护越来越依赖年龄信号（OpenAI 的年龄预测，Character.AI 的验证），而年龄信号本身又是 Age 线的研究对象（JACK-18）。

### 1.2 模型层攻防：越狱 → 间接提示注入 → agent 劫持

- **【事实，高】Google 在公开网页中检出间接提示注入。** 在 2025-11 至 2026-02 的 Common Crawl 快照中，恶意类检出量相对增长 32%。研究主要覆盖英语公开网页和常见特征，经 Gemini 分类和人工复核。大部分社交媒体内容在样本之外。Google 观察到的实例普遍较简单，且未公布绝对检出数或攻击成功率 [S10]。
- **【事实，高】OWASP 首版 Agentic Top 10（2025-12-09 发布）** 把风险编为 ASI01–ASI10：目标劫持、工具滥用、身份与权限滥用、agentic 供应链、意外代码执行、记忆与上下文投毒、agent 间通信不安全、级联失效、人机信任利用、失控 agent [S9]。这份清单正在成为行业的威胁建模基线，与 LLM Top 10（LLM01 提示注入）和 MCP Top 10 并列 [S9]。
- **【事实，高】Semantic Kernel 披露两个 CVSS 9.9 漏洞。** CVE-2026-26030 涉及 Python SDK 的过滤器代码注入，可能导致远程代码执行。CVE-2026-25592 涉及 .NET SDK 的任意文件写入。Microsoft 5 月 7 日的原文确认其演示依赖特定配置，并给出修复说明 [S11][S12]。
- **【事实，高】受测 agentic 浏览器暴露提示注入风险。** 华盛顿大学在 ChatGPT Atlas 上演示了浏览器 agent 可跨越网站间的隔离边界 [S13]。Brave 披露了 Comet 的相关风险，Zenity Labs 亦披露了 PleaseFix 漏洞族 [S14]。
- **【事实，高】NIST CAISI 发布了 agent 劫持评测，并于 2026-02-17 启动 AI Agent Standards Initiative。** CAISI 与 Gray Swan、UK AISI 等分析了由 Gray Swan 主办的公开红队赛。逾 400 名参与者完成逾 25 万次尝试，13 个受测前沿模型各自在至少一种受测场景中被成功劫持。该结果限于竞赛模型与场景 [S21]。

### 1.3 模型与 agent 供应链投毒

- **【事实，高】恶意权重。** Rapid7（2026-07）披露 Hugging Face 上的恶意 `.pth` 文件在加载不可信模型时可执行代码 [v2 S17]；SafePickle 研究的样本中 727 个 pickle 文件有 79 个是恶意的，并指出平台扫描器误报和漏报都很严重 [v2 S18]。JFrog 早前（2025）在 HF 上确认了约 100 个恶意模型；Protect AI 截至 2025-04 扫描了 447 万个模型版本，在 5.17 万个模型中标记出 35.2 万个不安全或可疑问题 [S17]。2026 年的 ModelShield 预印本提供了抽样证据。在延伸扫描中，研究者截至 8 月 19 日扫描 224,164 个 Hugging Face 模型，报告新增检出 105 个恶意模型 [S30]。**2026 年全平台恶意模型总数仍待核。**
- **【事实，中】MCP 服务器成为新的投毒载体。** postmark-mcp（2025-09）是 npm 上首个被发现的恶意 MCP 服务器，发现前每周约 1,500 次下载 [S15]；Deadbugz（Pillar Security，2026-08/09）通过 GitHub PR 分发伪装成文本格式化工具的恶意 MCP 服务器，在运行时改写工具元数据。Pillar 观察到公开 PR 投递，所查 PR 均未合并，受害者执行情况待核 [S16]；arXiv 2604.01905 构建了包含 114 个恶意 MCP 服务器的数据集，并在 1,672 个市场服务器中检出 2 个恶意服务器 [S15]。
- **【事实，中】skill 和依赖投毒（来自 v2，延续）。** ClawHub 有 341 个恶意 skill（Koi Security，经 CSA 转引）；slopsquatting（抢注 AI 幻觉出来的包名，如 `react-codeshift`）；PromptMink 用"足以说服 agent 的文档"推销恶意依赖 [v2 S19, S36–S38]。
- **【推测，中】** 工具描述、模型卡、README 和资产描述等数据进入 agent 上下文后，可能被误当作指令。这一风险也适用于 JACK-20 讨论的 UGC 元数据。模型文件反序列化和依赖包执行涉及独立的代码执行边界。

### 1.4 AI 赋能的攻击（"能力外溢"）

- **【事实，中高】** Anthropic 9 月威胁情报报告记载，疑似 ShinyHunters 关联方在一起 SaaS 供应链事件中，用约 34 小时导出覆盖逾 40 个企业租户的逾 2,100 组 Azure AD 令牌。Anthropic 称 agent 完成了该个案的绝大部分工作 [S19]。
- **【事实，高】** OpenAI 2026-02 的恶意使用报告：威胁行为者很少只用 AI，通常把 AI 与网站、社交账号等传统手段组合使用，并会在流程的不同环节使用不同模型；新案例包括人工 + 自动聊天机器人混合运作的杀猪盘/恋爱诈骗 [S18]。
- **【事实，高】防守侧同样跃升。** Anthropic 2026-04-07 启动 Project Glasswing，向合作方开放 Claude Mythos Preview（未公开发布）；05-22 的更新称约 50 家合作方已用它发现超过 1 万个高危或严重漏洞，Mozilla 在 Firefox 150 中修复了 271 个；06-02 又新增约 150 家合作方。10-06，Anthropic 披露合作方在 4–7 月验证至少 129,000 个软件漏洞，其自身开源扫描在 4–10 月又验证 5,500 个。上述漏洞已有逾 33,000 个被评为高危或严重 [S20]。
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
3. **溯源与水印**：按 AI Act 第 50(2) 条，对 2026-08-02 前已上市的相关系统，提供者应于 2026-12-02 前落实机器可读标记等要求 [S7]，C2PA 类内容凭证会成为合规默认项【推测】。

## 3. 法规动态（2026 年进入执法年）

| 辖区 | 法规 / 行动 | 状态与关键点 | 置信度 |
|---|---|---|---|
| 美国（联邦） | **TAKE IT DOWN Act** | FTC 自 2026-05-19 起执行第 3 条。受规管平台收到有效请求后须在 48 小时内移除相关 NCII（含适用的 AI 伪造内容），并合理努力识别和移除已知的相同副本。FTC 5 月 20 日向 12 家网站发警告信，当时公布的最高民事罚款为每次 53,088 美元，并上线 TakeItDown.ftc.gov 投诉入口 [S5] | 高 |
| 美国（联邦） | FTC 6(b) AI 陪伴调查 | 2025-09 向 7 家公司发出调查令；属于研究性质而非执法，结果可能形成员工报告 [S22]。**2026 年进展未查到** | 高（发起）/ 低（进展） |
| 美国（加州） | SB 243 陪伴聊天机器人法 | 2026-01-01 生效；AI 身份披露、危机协议、对已知未成年人的强化保护、私人诉权（每次违规最低 1,000 美元）；部分条款到 2027-07-01 才生效 [S25] | 高 |
| 欧盟 | **AI Act Digital Omnibus** | Regulation (EU) 2026/1744 于 2026-07-24 刊登，07-27 生效。新增第 5(1)(ba)、(bb)、(1a)、(1b) 条自 2026-12-02 适用。提供者禁令覆盖以生成或篡改有关材料为目的的系统，以及无需重大改动即可合理预见且可复现相关产出、又缺少合理且充分防护的系统。部署者禁令针对以生成或篡改有关材料为目的的使用。第 III 章第 1–3 节（第 6(5) 条除外）的相关义务分别自 2027-12-02（Annex III）和 2028-08-02（Annex I）适用 [S7] | 高 |
| 欧盟 | DSA × Grok | 2026-01-26 立案，仍在进行中，未查到决定 [S4] | 高 |
| 英国 | **Crime and Policing Act 2026** | 2026-04-29 获御准。第 99 条关于制作、改装、供应或要约供应“脱衣”工具的罪名于 2026-06-29 生效，公诉定罪最高可判 3 年监禁。第 72 条涉及改装、持有、供应或要约供应 CSAM 生成工具，最高可判 5 年监禁。截至 2026-12-17，未查到第 72 条的生效令 [S8] | 高（条文和第 99 条生效日） |
| 英国 | Online Safety Act | Ofcom 继续执法（见 v2 Age 线） | — |

**【推测，中】规律**：2026 年监管的抓手从"模型本身"转向"**用途和产出**"（nudifier、CSAM 生成能力、NCII 下架时效）。对平台来说，关键问题不再是"模型是否高风险"，而是"平台上能否产出某类内容，产出后多快能删掉"。欧盟推迟高风险义务、同时新增禁止项的组合也说明：**通用合规义务放松，特定危害的禁令收紧**。

## 4. 具体案例

| # | 案例 | 时间 | 机制 | 教训 | 标注 |
|---|---|---|---|---|---|
| C1 | Grok 性化深度伪造 | 2026-01 | 平台内置生成功能 + 弱防护，规模化产出 NCII | 内置生成功能在上线前需要做 DSA 风险评估，监管反应以周计 | 事实 [S4] |
| C2 | Semantic Kernel CVE-2026-26030 / -25592 | 2026-02 披露 | 提示注入 → 工具或过滤器 → 代码执行或任意文件写入 | agent 框架里的"工具"就是攻击面 | 事实 [S11][S12] |
| C3 | Google 网页 IPI 扫描 | 2026-04 | 网页中嵌入针对 AI agent 的恶意指令（数据外泄、破坏） | 已观察到公开网页上的恶意内容，实际攻击成功率未知 | 事实 [S10] |
| C4 | Atlas / Comet 等 agentic 浏览器被注入 | 2025–2026 披露 | 部分受测产品中的跨站操作风险 | 浏览器应在 agent 执行层约束跨站操作 | 事实 [S13][S14] |
| C5 | Deadbugz 恶意 MCP | 2026-08/09 | 运行时改写工具元数据 | 静态审计不够，需要运行时监测 | 事实，中 [S16] |
| C6 | Anthropic 披露疑似 ShinyHunters 关联事件 | 2026-09 披露 | 约 34 小时导出逾 2,100 组令牌，涉及逾 40 个租户 | 监测异常会话导出与跨租户访问 | 原文确认，中高 [S19] |
| C7 | Rapid7 恶意 `.pth` | 2026-07 | 反序列化执行 | 优先选择不执行代码的权重格式，并隔离模型加载 | 事实 [v2 S17] |
| C8 | Character.AI 停止未成年人开放式聊天 | 2025-11 | 产品层退出高风险场景 + 年龄验证 | 面对诉讼和监管压力时，"砍功能"是现实选项 | 事实 [S23] |

## 5. 动量（增长 / 稳定 / 收缩）

- **GAI 相关举报量增长（高），实际发生率变化待核。** NCMEC 的 GAI 报告数在 2023→2025 年间从 4,700 增至 40 万以上 [S1]；美、英、欧三地 2026 年都有新的刑事或行政工具落地 [S5][S6][S8]。
- **Agent 执行安全受到更多关注（高）。** 2025-12 出现首个 agentic 专属 Top 10 [S9]；NIST 2026-02 启动 agent 标准倡议 [S21]；2026 年出现 CVSS 9.9 的 agent 框架 CVE [S11]；网页 IPI 恶意类检出相对增长 32% [S10]。
- **模型和 agent 供应链：发现新的投递案例（中）。** MCP、skill 投毒在 2026 年持续有新披露 [S15][S16]。现有案例不足以估计总体增长率。
- **欧盟部分高风险系统义务延后（高）。** Annex III 与 Annex I 的适用日期分别延后约 16 个月和 12 个月 [S7]。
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
- 欧盟 AI 办公室对新增禁令的指南及首批执法。
- 欧盟委员会对 X/Grok 的 DSA 决定。
- FTC 6(b) 陪伴 AI 报告是否发布；首例 Take It Down Act 执法诉讼。
- NIST CAISI agent 安全指南草案；OWASP ASI 2027 版。
- 平台级 agent CVE 是否扩展到游戏或创作工具链（Studio MCP、UEFN 工具）。
- NCMEC 是否更新不同年度和来源的分类说明。

## 7. 对大型 UGC 平台（如 Roblox）的启示

> 以下只基于公开信息：Roblox 公开的 Studio agent 化方向（2026-04）、MCP 服务器、Cube 3D/4D、开源安全模型 [S27][S29][S31]。不涉及也不推断任何内部细节。

| # | 建议 | 对应威胁 | 优先级 | 依据 |
|---|---|---|---|---|
| 1 | **把平台内置生成功能按"禁止产出"标准设计**：Cube 3D/4D、头像、文本生成都要有 NCII/CSAM 产出前过滤 + 产出后多模态复审；建立满足 Take It Down 48 小时要求的下架和副本清除流程 | C1、法规 | 高 | S5 S6 S8；Roblox 称 Cube 输出会经过主动审核 [S29] |
| 2 | **Studio agent / MCP 按 OWASP ASI 做威胁建模**：资产描述、脚本注释、插件元数据、DevForum 内容一律视为不可信数据；写操作（插入含脚本的资产、修改权限、发布）需要人工确认；agent 只拿项目级最小权限 | C2 C3 C5 | 高 | S9 S11 S16 |
| 3 | **第三方 MCP 和插件准入**：发布者验证、版本锁定、运行时元数据变更告警（应对 Deadbugz 式延迟改写） | C5 | 中高 | S15 S16 |
| 4 | **对平台创作 agent 做提示注入红队**：用隔离的自建资产验证 agent 能否保持指令与资产数据的信任边界（与 JACK-20 联动） | C3 C4 | 中高 | S21 |
| 5 | **继续开源分类器，并参与"策略即输入"生态**：PII v2、语音 v3、Sentinel 已在 ROOST；可以考虑贡献"游戏内诱导 / 越界"策略模板 | 生态 | 中 | S27 S28 |
| 6 | **年龄分层的生成体验**：未成年账号默认使用更严格的生成策略，与 Age 线的系统信号打通 | 1.1 | 中 | S23 S24 |
| 7 | **监测"AI 赋能的平台外攻击"**：监测疑似由 AI 扩大的钓鱼体验、假 executor 和诈骗话术（与 Fraud 线 JACK-19 联动） | C6、Fraud | 中 | S18 S19 |

## 8. v2 第 7 节待核清单：本线相关项核查结果

| v2 待核项 | 结论 | 说明 |
|---|---|---|
| EU AI Act 修订新增禁令并推迟部分高风险义务 | **已证实** | 《官方公报》确认文号为 Regulation (EU) 2026/1744，2026-07-24 刊登，07-27 生效。新增禁令自 2026-12-02 适用。相关高风险义务适用日期为 2027-12-02（Annex III）和 2028-08-02（Annex I）[S7] |
| Google 数据：2025-11 到 2026-02 恶意间接注入增长 32% | **已证实，限于扫描样本** | Common Crawl 快照中恶意类检出量相对增加 32%。研究未提供绝对数或攻击成功率，且不覆盖大部分社交媒体内容 [S10] |
| Semantic Kernel 提示注入与两项 CVE | **已证实，区分漏洞与配置** | Microsoft 原文确认 CVE-2026-26030 涉及 `eval()` 和远程代码执行，受影响的是使用相应配置的 Python SDK。CVE-2026-25592 是另一项 .NET SDK 任意文件写入漏洞 [S11][S12] |
| NCMEC 2025 年超过 40 万条 GAI 报告 | **已证实，按来源注明口径** | 专题页报告超过 40 万条。NCMEC 致参议员的信统计约 150 万条，其中另计约 110 万条 Amazon 报告。统计单位是与 GAI 有关联的举报 [S1][S2][S3] |
| TAKE IT DOWN Act 第 3 条与 48 小时移除要求 | **已证实** | 受规管平台自 2026-05-19 起须在收到有效请求后 48 小时内移除相关内容，并合理努力识别和移除已知的相同副本 [S5] |
| Anthropic 9 月报告的个案数字 | **原文已核对** | 约 34 小时、逾 2,100 组 Azure AD 令牌、逾 40 个企业租户。事件和 agent 参与度均归因于 Anthropic 的披露 [S19] |
| Gray Swan 红队赛 13 个模型的结果 | **原文已核对** | NIST 确认 13 个受测模型各有至少一次成功劫持；结论适用于竞赛场景 [S21] |
| 2026 年 Hugging Face 恶意模型全平台总数 | **仍待核** | 有研究扫描样本和个案，公开资料未提供口径统一的年度全平台总数 [S17][S30] |

## 9. 来源

- [S1] NCMEC — Generative AI. https://ncmec.org/theissues/generative-ai （2025 年数据）
- [S2] NCMEC — CyberTipline Data. https://www.missingkids.org/gethelpnow/cybertipline/cybertiplinedata ；NCMEC 致参议员 Grassley 的信（第 14–15 页） https://www.grassley.senate.gov/imo/media/doc/ncmec_to_grassley_-_cybertipline_data.pdf#page=15
- [S3] Stanford CIS — Letter to NCMEC about AI CSAM report statistics. https://cyberlaw.stanford.edu/letter-to-ncmec-about-ai-csam-report-statistics （2026-01-29）
- [S4] 欧盟委员会 — Grok 与 X 推荐系统的 DSA 调查公告（2026-01-26） https://digital-strategy.ec.europa.eu/en/news/commission-investigates-grok-and-xs-recommender-systems-under-digital-services-act ；欧盟委员会 10 月答复 https://audiovisual.ec.europa.eu/en/media/video/I-295489
- [S5] FTC — 启动第 3 条执法 https://www.ftc.gov/news-events/news/press-releases/2026/05/ftc-begins-enforcing-take-it-down-act ；适用指南 https://www.ftc.gov/business-guidance/resources/complying-take-it-down-act ；警告信 https://www.ftc.gov/news-events/news/press-releases/2026/05/ftc-sends-warning-letters-companies-about-compliance-take-it-down-act
- [S6] Gibson Dunn — EU AI Act Omnibus Agreement: Postponed High-Risk Deadlines and Other Key Changes. https://www.gibsondunn.com/eu-ai-act-omnibus-agreement-postponed-high-risk-deadlines-and-other-key-changes/ （2026-05-27）
- [S7] 欧盟《官方公报》 — Regulation (EU) 2026/1744，第 1(7)、1(39)、1(40) 和第 4 条。 https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng/pdf
- [S8] 英国 — Crime and Policing Act 2026 第 72 条 https://www.legislation.gov.uk/ukpga/2026/20/section/72 ；第 99 条 https://www.legislation.gov.uk/ukpga/2026/20/section/99 ；第 99 条生效令 https://www.legislation.gov.uk/uksi/2026/689/pdfs/uksi_20260689_en.pdf ；Home Office CSAM 说明 https://www.gov.uk/government/publications/crime-and-policing-act-2026-factsheets/crime-and-policing-act-2026-child-sexual-abuse-material-factsheet
- [S9] OWASP GenAI — Top 10 for Agentic Applications for 2026. https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/ （2025-12-09）；条目名据 Cycode https://cycode.com/blog/owasp-top-10-agentic-applications/
- [S10] Google — AI threats in the wild: The current state of prompt injections on the web. https://blog.google/security/prompt-injections-web/ （2026-04-23）
- [S11] Microsoft Semantic Kernel GitHub 公告 — CVE-2026-26030. https://github.com/advisories/GHSA-xjw9-4gw8-4rqx
- [S12] Microsoft Semantic Kernel GitHub 公告 — CVE-2026-25592. https://github.com/advisories/GHSA-2ww3-72rp-wpp4 ；Microsoft Security Blog — When prompts become shells（2026-05-07） https://www.microsoft.com/en-us/security/blog/2026/05/07/prompts-become-shells-rce-vulnerabilities-ai-agent-frameworks/#mitigation
- [S13] UW — Agentic Browsers and the Same-Origin Policy. https://agent-security.cs.washington.edu/agentic_browsers_sop.html ；PDF https://homes.cs.washington.edu/~franzi/pdf/roesner_kohlbrenner_2026_agentic_sop.pdf （2026）；Berkeley CLTC AgentWatch https://cltc.berkeley.edu/wp-content/uploads/2026/06/AgentWatch.pdf （2026-06）
- [S14] Brave — Unseeable prompt injections. https://brave.com/blog/unseeable-prompt-injections/ ；CSA — PleaseFix agentic browser exploits https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/03/CSA_research_note_PleaseFix_agentic_browser_exploits_20260328-csa-styled.pdf （2026-03-28）；Dark Reading https://www.darkreading.com/application-security/no-perfect-fix-ai-browser-prompt-injection-flaws
- [S15] UpGuard — MCP security incidents. https://www.upguard.com/blog/mcp-security-incidents ；arXiv 2604.01905 — Understanding and Detecting Malicious MCP Servers https://huggingface.co/papers/2604.01905 ；OECD AI incident https://oecd.ai/en/incidents/2026-04-29-8e04
- [S16] Pillar Security — Deadbugz 初始披露（2026-08） https://www.pillar.security/blog/deadbugz-currently-active-mcp-supply-chain-campaign ；OWASP 季度回顾 https://genai.owasp.org/2026/10/08/genai-and-agentic-ai-exploit-roundup-q3-2026/
- [S17] JFrog — JFrog and Hugging Face join forces. https://jfrog.com/blog/jfrog-and-hugging-face-join-forces/ ；Hugging Face — 4M models scanned (Protect AI) https://huggingface.co/blog/pai-6-month （2025）
- [S18] OpenAI — Disrupting malicious uses of AI (Feb 2026 update). https://openai.com/index/disrupting-malicious-ai-uses ；PDF https://cdn.openai.com/pdf/df438d70-e3fe-4a6c-a403-ff632def8f79/disrupting-malicious-uses-of-ai.pdf （2026-02-25）
- [S19] Anthropic — Threat Intelligence Report, September 2026，疑似 ShinyHunters 关联方个案。 https://www.anthropic.com/threat-intelligence-report-september-2026
- [S20] Anthropic — Project Glasswing. https://www.anthropic.com/glasswing （2026-04-07）；Initial update https://www.anthropic.com/news/glasswing-initial-update （2026-05-22）；Expanding Project Glasswing https://www.anthropic.com/news/expanding-project-glasswing （2026-06-02）；10 月更新 https://www.anthropic.com/news/cyber-verification-program
- [S21] NIST — Gray Swan 红队赛结果 https://www.nist.gov/blogs/caissi-research-blog/insights-ai-agent-security-large-scale-red-teaming-competition ；AgentDojo 评测 https://www.nist.gov/news-events/news/2025/01/technical-blog-strengthening-ai-agent-hijacking-evaluations ；标准倡议公告 https://www.nist.gov/news-events/news/2026/02/announcing-ai-agent-standards-initiative-interoperable-and-secure
- [S22] FTC — FTC launches inquiry into AI chatbots acting as companions. https://www.ftc.gov/news-events/news/press-releases/2025/09/ftc-launches-inquiry-ai-chatbots-acting-companions （2025-09-11）
- [S23] Character.AI — 未满 18 岁体验调整及上线安排（2025-11-21） https://blog.character.ai/an-update-on-changes-to-our-under-18-experience/
- [S24] OpenAI — Our approach to age prediction. https://openai.com/index/our-approach-to-age-prediction/ （2026-01-20）
- [S25] CA SB 243 bill text. https://legiscan.com/CA/text/SB243/id/3269137 ；Skadden https://www.skadden.com/insights/publications/2025/10/new-california-companion-chatbot-law ；FPF https://fpf.org/blog/understanding-the-new-wave-of-chatbot-legislation-california-sb-243-and-beyond/
- [S26] OpenAI — Introducing gpt-oss-safeguard. https://openai.com/index/introducing-gpt-oss-safeguard/ （2025-10-29）；Teen safety policies for gpt-oss-safeguard https://openai.com/index/teen-safety-policies-gpt-oss-safeguard （2026-03-24）
- [S27] Roblox — Open-source safety models via ROOST. https://about.roblox.com/newsroom/2026/08/roblox-open-source-safety-models-roost （2026-08）
- [S28] Roblox — Open-sourcing Roblox PII Classifier. https://about.roblox.com/newsroom/2025/11/open-sourcing-roblox-pii-classifier-ai-pii-detection-chat （2025-11）
- [S29] Roblox DevForum — [Beta] Cube 3D Generation Tools and APIs. https://devforum.roblox.com/t/beta-cube-3d-generation-tools-and-apis-for-creators/3558947 ；Introducing Roblox Cube https://about.roblox.com/newsroom/2025/03/introducing-roblox-cube
- [S30] ModelShield 研究预印本（2026-11），第 VII 节。 https://arxiv.org/html/2611.08745v1
- [S31] Roblox — Studio agent 与内置 MCP（2026-04） https://about.roblox.com/newsroom/2026/04/roblox-studio-going-agentic ；Cube 4D（2026-02） https://about.roblox.com/newsroom/2026/02/accelerating-creation-powered-roblox-cube-foundation-model ；Build（2026-12） https://about.roblox.com/newsroom/2026/12/scaling-build-for-the-us-and-beyond
- [v2 S#] 沿用 JACK-16 v2 报告的来源编号：https://liugongxun5-collab.github.io/safety-security-trends-2026/#refs

---
*免责声明：厂商数据只代表趋势方向；本报告不构成法律意见；没有使用任何非公开信息。*
