# 专利相关 Codex Skill 项目目录

调研日期：2026-11-13。GitHub 星数为当日显示的近似快照；项目代码、依赖、许可和安装方式可能随时间变化。这里记录作者公开材料中的功能，不代表我们已对每个项目做安装验收。2026-11-26 只复核了中国专利.skill 从 `662bcab` 到 `735711ea` 的公开差异，其他项目没有在当日重查。2026-11-28 复核该项目从 `735711ea` 到 `b72cb4ac` 的公开差异；2026-11-29 复核 Sati 从 `e58ad9b3` 到 `10c3cd68` 的公开差异；2026-12-03 复核中国专利.skill 从 `b72cb4ac` 到 `37c865f7` 的公开差异。其余项目没有在这些日期重查。

## 快速比较

| 项目 | GitHub 星数快照 | Codex 情况 | 更适合的任务 | 主要注意点 |
|---|---:|---|---|---|
| [中国专利.skill](https://github.com/handsomestWei/patent-disclosure-skill) | 约 13.4k | 通用 Agent Skills；作者安装说明未明确列 Codex，需试装 | 交底、申请文件、检索、解读、OA 辅助；须点名才进入的专利蒸馏；点名后可把蒸馏档接到交底或申请；2026-12-03 起对照表主交付为单文件 HTML | 依赖较多；蒸馏要本地全文且不代下载；蒸馏结果不当技术事实；高星不等于适用于 Codex |
| [Paper2Patent](https://github.com/7toCR/paper2patent) | 733 | 明确支持；作者称主要在 Codex 验证 | 论文转中国发明专利申请草稿、附图和 DOCX/PDF | 重点是“论文转专利”；不能代替查新与代理师判断 |
| [CN Patent Drafting](https://github.com/HuangXinzhe/cn-patent-drafting) | 8 | 明确支持 Codex | 研发材料到交底书、权利要求、说明书与文档包 | 星数低但 Codex 入口和材料交付路径清楚 |
| [Patent Skills](https://github.com/yjmm10/patent-skills) | 0 | README 明确支持 Codex | 评估、转写、查新、交底、迭代、DOCX、完整申请草稿 | 查新和 DOCX 有可选依赖；注意规则检索与版本核验 |
| [Evidence-First Patent Skill](https://github.com/soarsky1991/evidence-first-patent-skill) | 0 | README 给出 Codex 安装方式 | 证据清点、保密筛查、权利要求逐项溯源 | 强项是证据治理和披露准备，不主打最终申请文件 |
| [Patent Compose Skill](https://github.com/yizchu/patent-compose-skill) | 约 20 | 通用 Skill 目录；未明确验证 Codex | 项目分析、检索、专利布局、撰写与审查预演 | Python 3.10+ 和 Playwright；运行结果需核验 |
| [Sati](https://github.com/xujian519/sati) | 约 3 | 完整桌面专利代理系统，不是单个 Skill | 检索、文书、OA、期限费用等一体化工作台；2026-11-29 桌面 0.5.1 另有权威核验和 14 段审查答复 | 安装体量大，Node 与本地服务配置较复杂 |
| [Patent Assistant 2026](https://github.com/Mrliubai/patent-assistant-skill-2026) | 约 15 | README 给出 Claude Code 安装；Codex 未验证 | 六阶段流程的参考思路：解析、检索、撰写、审查预测、答复 | 先核对仓库中的实际 Skill 文件和可执行入口 |

## 1. Paper2Patent

**项目地址：** [7toCR/paper2patent](https://github.com/7toCR/paper2patent)  
**定位：** 把论文、学位论文或技术材料整理成中国发明专利申请草稿，附带附图、检查器和撰写说明。项目 README 明确写明 Codex 支持，并称作者主要在 Codex 中验证。

**适合什么时候用**

- 输入主体是一篇论文或科研成果，目标是形成一份可交代理师审核的发明专利初稿。
- 需要把论文事实、权利要求、说明书、附图和待补信息分开管理。
- 需要自动检查摘要长度、权利要求引用、附图标记等形式问题。

**安装与调用**

1. 克隆项目。
2. 将仓库中的 `skills/paper2patent` 整个目录复制到当前项目的 `.agents/skills/paper2patent/`，或用户目录的 `~/.agents/skills/paper2patent/`。
3. 新开 Codex 会话，检查技能是否出现。
4. 调用示例：`$paper2patent 请基于这篇论文先梳理发明点和权利要求布局，标出公开风险和待补材料；等我确认后再生成申请文件草稿。`

项目 README 写有 Python 3.9+；绘图需要 Pillow 和中文字体，导出 PDF 需要 LibreOffice。其安装说明使用旧版 `~/.codex/skills` 示例，Codex 新版路径按本目录首页的官方路径提示处理。

**优点**

- README 和 Skill 文件都把“论文依据”“不得补造内容”“公开状态核查”写得具体。
- 生成申请文件、撰写说明、支持关系和附图的流程完整。
- 作者明确报告在 Codex 里验证，兼容性证据较强。

**限制**

- 以论文转专利为中心；非论文型工程项目可考虑 CN Patent Drafting 或 Evidence-First。
- 论文已经公开时，是否仍可申请高度依赖公开时间、公开方式和适用法律，不应让模型单独给结论。
- 自动检查只能发现部分形式问题，不能证明新颖性、创造性、充分公开或权利稳定性。

## 2. CN Patent Drafting

**项目地址：** [HuangXinzhe/cn-patent-drafting](https://github.com/HuangXinzhe/cn-patent-drafting)  
**定位：** 明确面向 Codex 的中国发明专利撰写 Skill。README 提供 Codex Desktop 插件市场、Skill Installer 和手动安装说明。

**适合什么时候用**

- 输入包含代码、设计文件、实验记录或零散研发说明，而不是一篇完整论文。
- 需要从技术点一直做到权利要求书、说明书、摘要和申请文档包。
- 需要在已有草稿上合并材料、修正并保留版本记录。

**安装与调用**

1. 优先按仓库 README 将其插件市场加入 Codex Desktop，或把仓库根目录 Skill 安装到 `.agents/skills/cn-patent-drafting/`。
2. 保留整个目录，尤其是 `references/`、`scripts/` 和 `SKILL.md`。
3. 新开会话后调用：`$cn-patent-drafting 请先从这些研发材料提取候选发明点，逐项列出证据位置和缺失信息，先不要写最终权利要求。`

核心功能据 README 不需要额外依赖；仓库脚本使用 Python 标准库。

**优点**

- Codex 支持说明明确，Windows 插件安装也有专门说明。
- 支持材料盘点、交底、检索辅助、申请文件和支持性检查。
- 可以把它作为非论文型案件的主 Skill。

**限制**

- 星数较低，公开项目的受众和使用量有限，星数不能替代本地试用。
- 仍需逐项检查其法律规范版本、检索来源和输出模板是否适合具体申请人或代理机构。

## 3. Patent Skills

**项目地址：** [yjmm10/patent-skills](https://github.com/yjmm10/patent-skills)  
**定位：** README 明确列出 Codex，并提供根目录 Skill。按模式组织：可专利性初评、论文或技术说明转专利、查新、交底撰写与迭代、A4 导出和申请书草稿。

**安装与调用**

1. 将仓库根目录整体安装到 `.agents/skills/patent-skills/`，不能只复制 `SKILL.md`，因为模式指令、参考文件和工具都在子目录中。
2. 重新打开 Codex 会话。
3. 调用示例：`$patent-skills 先做规范核验和技术材料盘点，再查新、形成差异点表；每一步先给我确认，暂不生成最终申请书。`

可选依赖包括 DOCX 导出依赖，以及用于国知局检索的 Playwright/Chromium。README 表示没有这些依赖时会降级，但要确认实际检索来源和结果是否可用。

**优点**

- 把全流程拆成可单独调用的模式，不必每次从头跑完整流程。
- 对迭代留痕、模板选择和规范查询有明确路由。
- Codex 配置文件和目录结构都在仓库中。

**限制**

- 星数尚未形成社区验证信号。
- 联网核验的输出仍需记录官方来源、访问日期和适用版本；不能只接受生成的结论。

## 4. Evidence-First Patent Skill

**项目地址：** [soarsky1991/evidence-first-patent-skill](https://github.com/soarsky1991/evidence-first-patent-skill)  
**定位：** 将会议纪要、图纸、实验记录和公开资料整理成有来源、有状态的证据账本，再为交底书和权利要求框架提供依据。README 给出 Codex 安装命令。

**安装与调用**

1. 将 `skill/draft-patents-evidence-first` 子目录复制到 `.agents/skills/draft-patents-evidence-first/`。
2. 按 Skill 中的流程初始化案件目录，再做敏感信息扫描。
3. 调用示例：`$draft-patents-evidence-first 先做材料清单和保密扫描，把每项内容标成实测、已有记载、推断或拟议设计；未经我确认，不要联网检索或开始实质撰写。`

项目要求 Python 3.11 或兼容版本。README 说明初始化、校验和敏感信息扫描不需要安装依赖；是否使用外部检索取决于明确的保密模式和人工批准。

**优点**

- 把“已有事实、推断、拟议设计、待验证目标”分开，降低模型把目标写成已实现效果的风险。
- 权利要求的每项限定都要能回溯到来源，适合多人研发团队和敏感项目。
- 有明确的人工作为选题、披露和外部检索闸门。

**限制**

- 重点是证据治理和交底准备，不是自动完成正式提交。
- 工作流较严谨，启动和维护案件数据结构需要时间。
- 不应把它的证据标签直接写成对外申请文件的法律结论。

## 5. 中国专利.skill

**项目地址：** [handsomestWei/patent-disclosure-skill](https://github.com/handsomestWei/patent-disclosure-skill)  
**定位：** 本次调研中星数最高的专利相关项目。README 展示多个子 Skill：交底、申请文件、交底到申请编排、专利解读、专利地图、审查意见辅助、著录检索和政策简报。2026-11-26 对照 [`662bcab`…`735711ea`](https://github.com/handsomestWei/patent-disclosure-skill/compare/662bcab78df6fe94a04b39a9e4e87cfa91807f47...735711ea989cfd0272bb230bd5c0b591339bb8f1) 后，根技能版本为 5.4.0，能力自述由 9 项改为 10 项，新增须点名的专利蒸馏。2026-11-28 对照 [`735711ea`…`b72cb4ac`](https://github.com/handsomestWei/patent-disclosure-skill/compare/735711ea989cfd0272bb230bd5c0b591339bb8f1...b72cb4ac335b6a2cb67daf793d072252e5993444) 后，版本仍是 5.4.0，能力自述仍是 10 项；用户点名参照专利或已有蒸馏档时，蒸馏可以接到交底和申请写作。2026-12-03 对照 [`b72cb4ac`…`37c865f7`](https://github.com/handsomestWei/patent-disclosure-skill/compare/b72cb4ac335b6a2cb67daf793d072252e5993444...37c865f769f05c2bddfc8080679d54a9adbbe068) 后，根技能版本改为 5.5.0，能力自述仍是 10 项。2026-12-08 对照 [`37c865f7`…`f5ed3c20`](https://github.com/handsomestWei/patent-disclosure-skill/compare/37c865f769f05c2bddfc8080679d54a9adbbe068...f5ed3c200cb042d49962ca6da23abd3e1e41b73f) 后，根技能版本改为 5.6.0，能力自述改为 11 项，新增须点名的专利布局子技能。2026-12-16 对照 [`ee5e778c`…`48c73906`](https://github.com/handsomestWei/patent-disclosure-skill/compare/ee5e778c0d08217e70ed3fdbebb61f7e73c7c203...48c739066bcf62954881de8c79876c47a46299c4) 后，根技能版本改为 5.7.0，新增可选的专利 MCP 薄适配。

**2026-11-26 复核：专利蒸馏**

新增子目录是 `skills/patent-distill/`。根技能在用户点名「专利蒸馏」「蒸文风」「蒸思路」，或 `/专利蒸馏`、`/patent-distill` 后才进入；子技能文件写明 `user-invocable: false`。它只处理工作区里已经有的交底、申请文件或公开全文。只有公开号、没有文件时停止，也不替用户下载全文。

- **文风**：同一专利类型的多份申请文件合成一份写法记录。多份共有的章节口气保留；只在一份里出现的特征单独标出，不写成稳定文风。
- **思路**：按案件把交底要点和最终权利要求对照，记下某一点进入独立权利要求、从属权利要求、只留在说明书，还是没有写入申请。文本里能直接看到的切分进入机读 playbook；动机和未申请原因留在观察稿的推测部分，不能当成可直接套用的策略。

产物在当前工作区的 `outputs/patent-distill/` 下按批次存放：批次说明、有申请文件时的合并文风，以及各案件自己的思路档案。文风样本超过 4 份时，只在交付摘要里提示参考上限，读入阶段仍合并全部输入。分类脚本使用仓库里已有的 PyYAML。上游说明可读 Markdown、纯文本和 docx；PDF 需要本机已有 pypdf。实现里若没有 pypdf，还会尝试 PyPDF2。这次差异没有新增依赖清单。

示例在 [`skills/patent-distill/examples/README.md`](https://github.com/handsomestWei/patent-disclosure-skill/blob/b72cb4ac335b6a2cb67daf793d072252e5993444/skills/patent-distill/examples/README.md)，不是专利全文。上游示例索引第二十六届中国专利金奖（2026）的 30 项，给出专利号、授权公告号，并引用国家知识产权局 2026-08-28 的授奖决定。按该示例的说明，授权公告号不在决定正文中，而是用名单里的专利号于 2026-11-26 在 Google Patents 检索后记下的中国发明授权文献号；名称和专利权人以其所引国知局名单为准。使用前要自己把全文下载到本地。该示例建议先试名单序号 1、9、13、25 四件授权公告：按案件各写一份思路观察，不把这四份并成文风。本目录不转载该名单。2026-11-28 的差异只改了这段说明的措辞，名单事实没有变。

**2026-11-28 复核：蒸馏接到写作**

根路由新增「参考写作」。用户写交底或申请，并说明要参考、按照或仿照某些专利或蒸馏档的写法时，才走这条路。没有说参考，就不主动去找蒸馏档。

- 已经是蒸馏档时，直接交给写作。本地申请文件或公开全文，先过写作入口的门禁，再蒸馏。只有公开号，或手头只有本案技术材料，则不蒸馏。交底请求里分不清是在学写法还是把该专利当现有技术时，先问一句。
- 交底写作和申请写作各自用 distill_ref 读取蒸馏档。交底读取思路里的权要取舍；申请读取文风和这份取舍。读取结果只辅助写法。
- 蒸馏结果不能当作技术事实。某一条与本案或该写作包自己的规则不合时，跳过该条，并在交付时说明。
- 案卷交接可以带上用户点名的蒸馏档路径，交给交底和申请。
- 这次比较没有修改 `INSTALL.md`，也没有新增依赖清单。distill_ref 读取档案时用的仍是仓库里已有的 PyYAML。根技能版本仍是 5.4.0。

**2026-12-03 复核：对照表 HTML 与检索翻页**

对照 [`b72cb4ac`…`37c865f7`](https://github.com/handsomestWei/patent-disclosure-skill/compare/b72cb4ac335b6a2cb67daf793d072252e5993444...37c865f769f05c2bddfc8080679d54a9adbbe068)（2026-12-03，7 个提交）。根 `SKILL.md` 版本改为 5.5.0。`INSTALL.md` 不在这次差异中。

- **对照表主交付**：由 Excel/xlsx 改为单文件 HTML，文件名形如 `对照表-{场景}-{时间戳}.html`，双击即可打开，不再出 Excel。默认填格只写入独立权利要求行；从属权利要求仍会拆进 `claim_features.json`，用户点名连从权时才加行。审查答复包（patent-oa）里有对比文件时的对照表同样改为 HTML（`对照表-审查答复-*.html`）。上游树中 xlsx 最小实现被 HTML 模板替换。本目录只记交付格式变化，不收录对照表工具、提示词、测试、示例或 HTML 模板，也不把本包写成对照表使用手册。
- **公布站检索翻页**：翻页是否成功以翻页请求 / 结果区内容变化为准，同一页重复返回不计为新页。需要翻页时，脚本先切到站点「每页 10 条」。未完成停止原因新增 `repeated_page`（翻页后又拿回已有记录）和 `count_mismatch`（翻到末页但条数与「共 N 页」对不上）等，均不得写成完整清单。
- **同范围其他能力**：PPT 转 Markdown 保留表格结构；公布站深翻页与浏览器拦截有修复。这些脚本和页面本目录没有实际跑过。

**2026-12-08 复核：专利布局子技能与蒸馏、政策简报 HTML**

对照 [`37c865f7`…`f5ed3c20`](https://github.com/handsomestWei/patent-disclosure-skill/compare/37c865f769f05c2bddfc8080679d54a9adbbe068...f5ed3c200cb042d49962ca6da23abd3e1e41b73f)（2026-12-08，5 个提交）。根 `SKILL.md` 版本改为 5.6.0，能力自述由 10 项改为 11 项。

- **专利布局**：保护型 1+N 原来是交底包的旁路，这次拆成独立子技能 `skills/patent-layout/`。用户点名「专利布局 / 专利围栏 / 族树」才进入；写交底、读专利或做对照表都不会自动进入，交底首篇定稿后只在交付末块提示这个口令。起点可以是定稿交底、草稿加材料、申请文件，或已公开、已授权的核心专利。流程是分解 → 突围 → 功效矩阵 → 立项。给人看的主交付是单文件 `专利布局-{时间戳}.html`。用户确认后才写 `briefs/` 分件简报，再交给交底包分件写交底；布局包自己不写交底正文。产物仍在 `outputs/{案件}/fence/`。除根目录已有的 PyYAML 外不另装依赖；查新用的 Playwright 与交底包相同。
- **蒸馏**：给人看的主交付改为单文件 `专利蒸馏-{档案}-{时间戳}.html`。交底和申请的写作包仍读 Markdown / YAML，Agent 不读、不回写 HTML。蒸馏须点名、要本地全文或已有蒸馏档、蒸馏结果不当技术事实，这些口径没有变。
- **政策简报**：主交付改为单文件 `POLICY-*.html`，另保留 JSON 底稿（唯一事实源）和供沉淀的 Markdown。
- **安装说明**：`INSTALL.md` 增加可选「专利布局」一节，分步指令目录改为列出 `skills/patent-layout/prompts/`，不再列交底包旁路 `fence/`。克隆安装的目录没有变：Claude Code `.claude/skills/patent-disclosure-skill`，Cursor `~/.cursor/skills/patent-disclosure-skill/` 或 `.cursor/skills/patent-disclosure-skill/`。
- **同范围其他变化**：专利地图界面有优化。2026-12-09 的下一次提交只改 README 的赞助位、徽章、效果图和表格排版，不当能力变化。

**2026-12-10 复核：分案核对页**

对照 [`14587632`…`35af18de`](https://github.com/handsomestWei/patent-disclosure-skill/compare/145876324b7e4647405f4dd943f770c89c82303a...35af18deb96df8400281e161bdda060fa7b0da20)（2026-12-10，1 个提交）。申请文件包在发明分案写完 `分案核对稿.md` 后，另出一份给人看的单文件 `分案核对-*.html`。写作仍读 Markdown 核对稿；申请文件四件套和问题清单不出 HTML；Agent 不读、不回写这份 HTML。根技能版本仍是 5.6.0。

之后到 2026-12-13 的 [`ee5e778c`](https://github.com/handsomestWei/patent-disclosure-skill/commit/ee5e778c0d08217e70ed3fdbebb61f7e73c7c203)，蒸馏分类脚本可用 `--role` / `--patent-type` 回答补问，审查答复里一处内部模板路径有更正。这些低于目录级，不改安装路径，也不改上面记下的流程。

**2026-12-16 复核：专利 MCP 薄适配**

对照 [`ee5e778c`…`48c73906`](https://github.com/handsomestWei/patent-disclosure-skill/compare/ee5e778c0d08217e70ed3fdbebb61f7e73c7c203...48c739066bcf62954881de8c79876c47a46299c4)（2026-12-16，1 个提交）。根 `SKILL.md` 版本改为 5.7.0，只改了版本号。

- **入口**：新增交底包内的 `prompts/patent_mcp.md`，说明一个可选的薄适配，不预设厂商。用户点名某专利库或某 MCP，或会话里已有专利 MCP（工具名或描述涉及专利的检索、著录、全文、法律状态、同族、引证等）时使用。
- **交底查新**：有专利 MCP 时，第 5 步走 A0，按这份说明检索并跳过公布站；没有时仍按原来的 3～4 个手段短语检索公布站。A0 失败时转入原来的降级路径，不先跑公布站脚本。
- **解读取全文**：只有公开号、没有本地全文时优先经专利 MCP 取，把返回的摘要、权利要求书和说明书落成文本，再走原来的提取流程。取不到或该件未收录时回退 `fetch_patent_pdf.py`。外观件仍走 `fetch_design_views.py`。海外件默认仍走 `fetch_gp_fulltext.py`，只有这条路被限流或连不上、且 MCP 收录该件时才用 MCP。
- **对照表**：缺全文时先经 MCP 取；允许补对照文件、又没有现成检索列表时，可由 MCP 补搜候选。MCP 返回的法律状态和价值评分只作提示，按数据源原话写进备注，不改格子强度，也不替代人审。
- **专利布局**：功效矩阵查密度时，有专利 MCP 就用它，否则用本包的公布站副本。`hits` 仍记本次取回的一页条数，不是总量。调用失败先用公布站副本查一次，仍失败标 `unchecked`。
- **安装说明**：`INSTALL.md` 和 README 不在这次差异中，克隆安装目录未改。

**Codex 兼容状态**

仓库按 Agent Skills 常见格式组织，根目录有 `SKILL.md`，所以结构上有可移植性；但作者的安装文档明确写的是 Claude Code 和 Cursor，没有明确承诺 Codex。应标为“可移植，待验证”，先在隔离测试项目中检查技能发现、依赖运行和输出。2026-11-26 的差异没有修改 `INSTALL.md`，README 差异也没有改安装路径。2026-11-28 从 `735711ea` 到 `b72cb4ac` 同样没有修改 `INSTALL.md`；README 差异只改了交底和申请两处能力说明，没有改安装路径，也没有出现 Codex。2026-12-03 从 `b72cb4ac` 到 `37c865f7` 仍未修改 `INSTALL.md`，安装路径约定不变，也没有出现 Codex。2026-12-08 从 `37c865f7` 到 `f5ed3c20` 修改了 `INSTALL.md`，但只增加可选「专利布局」一节并调整分步指令目录列表；克隆安装目录没有变，也没有出现 Codex。之后到 `48c73906` 也没有再改 `INSTALL.md`。该标签仍是「可移植，待验证」。

**安装与调用**

1. 若试用 Codex，把完整仓库复制到 `.agents/skills/patent-disclosure-skill/`，保留根级 Skill 以及 `skills/` 子目录。专利蒸馏在 `skills/patent-distill/`，专利布局在 `skills/patent-layout/`，都没有单独的安装根目录。
2. 先检查根级 Skill 如何路由到子 Skill，并按该仓库的 `INSTALL.md` 安装 Python、浏览器和其他依赖。作者文档中的安装位置仍是 Claude Code 的 `.claude/skills/patent-disclosure-skill`，以及 Cursor 的 `~/.cursor/skills/patent-disclosure-skill/` 或项目内 `.cursor/skills/patent-disclosure-skill/`。脚本路径相对技能仓库根。2026-11-26、2026-11-28 和 2026-12-03 三次比较都没有改这条约定，2026-12-08 到 2026-12-16 的后续比较也没有改。
3. 试用提示：`请先阅读 patent-disclosure-skill 的入口规则。基于我提供的技术资料，只完成发明交底书的信息盘点和缺口问题清单，告诉我需要哪些依赖和会生成哪些文件，暂不提交或公开任何材料。`
4. 若试蒸馏，在对话里点名该入口，并给出本地交底、申请文件或已下载全文。不要只给公开号，也不要把推测写成可直接套用的策略。若要按蒸馏结果写交底或申请，点名已有蒸馏档，或给出本地参照全文。蒸馏笔记只辅助写法，不能当成技术事实。

默认交底流程依赖 Python 3.9+，包含 Playwright / Chrome 或 Edge 等环境；检索、图表、图像和其他子 Skill 可能还需要额外组件。README 上的 Python 3.9+ 标记在 2026-11-26、2026-11-28 和 2026-12-03 三次差异里都没有改。逐个功能验收，不能因为仓库被发现就假定全部子功能可运行。

**优点**

- 星数和模块覆盖度突出，适合作为流程设计和能力覆盖的参考。
- 覆盖发明、实用新型、外观设计及后续解读、检索和答复辅助。
- 专利蒸馏把“怎么写”和“这一案怎么取舍”分开，并要求推测留在观察稿里。
- 有多类输入、多个产物和迭代场景的说明。

**限制**

- 高星反映关注度，不代表 Codex 兼容性、法律正确性或输出质量。
- 模块和依赖很多，初次安装与排障成本高。
- OA 答复及政策分析需要按官方案卷、法律条文和审查指南逐项核对。
- 专利蒸馏的金奖材料只是索引，不含全文。观察稿保持草稿，不能写成可直接套用的撰写策略或法律意见。授权公告号是上游检索记录，使用前应自己核对公开文本。
- 2026-11-28 的参考写作仍要本地全文或已有蒸馏档。蒸馏笔记只辅助写法；与本案或写作包规则不合的条目要跳过，并在交付时说明。
- 2026-12-03 起对照表主交付是 HTML，不是 Excel。本目录不收录上游对照表工具或模板。检索翻页的 `repeated_page`、`count_mismatch` 等停止原因不得写成完整清单。HTML 对照表、检索翻页和 PPT 转换均未在本机跑过。
- 2026-12-08 起专利布局须点名，确认前不分件写交底；布局页、蒸馏页、政策简报页和分案核对页都只给人看。本目录不收录这些页面工具或模板，也没有在本机跑过。
- 2026-12-16 的专利 MCP 适配要会话里确实接了专利 MCP 才有用；MCP 返回的法律状态和价值评分只是提示，不是结论。本目录没有接任何专利 MCP 试过这些路径。

## 6. Patent Compose Skill

**项目地址：** [yizchu/patent-compose-skill](https://github.com/yizchu/patent-compose-skill)  
**定位：** 以项目文件分析、查新、交底书、权利要求和后续审查预演构成工作流。README 允许支持 Skill 的编码助手使用，但没有明确说明已在 Codex 中测试。

**安装与调用**

1. 先在临时项目试用；如需安装，保留完整 Skill、提示词、脚本和依赖目录，放入 `.agents/skills/patent-compose-skill/`。
2. 按 README 安装 Python 3.10+ 及 `requirements.txt` 中的依赖；部分检索能力需要 Playwright/Chromium。
3. 调用示例：`请使用 patent-compose-skill 分析当前项目，先列出技术模块和候选专利点，再生成检索计划；每个阶段结束时停下来让我审核。`

**优点**

- 把项目扫描、专利布局、查新和撰写连在一起。
- 输出结构和中间材料较丰富，适合借鉴阶段拆分和权利要求树的组织方式。

**限制**

- Codex 支持未由项目明确验证，应测试文件读取边界、命令权限和生成路径。
- 外部检索、浏览器和较多 Python 依赖增加运行故障面。
- 多阶段自动化不能替代人工确认每个发明点是否真实、可披露。

## 7. Sati

**项目地址：** [xujian519/sati](https://github.com/xujian519/sati)  
**定位：** 面向专利从业者的桌面端专利智能体，包含 Skill、检索和工作流工具、知识库与本地服务。它是完整应用，不是可以通过复制一个 `SKILL.md` 就安装的 Codex Skill。

**2026-11-29 复核：** 对照 [`e58ad9b3`…`10c3cd68`](https://github.com/xujian519/sati/compare/e58ad9b34e9f9522713471c25491c29dd6bb8c7c...10c3cd689a470c1a535e6531550bdae78be3c8b3)。比较起点 `e58ad9b3` 是 docs(patent) #868。制图工具 #866，以及文档 #867、#868，都不在这次新增范围内。

桌面端发布 0.5.1。`README.md` 与 `README.zh.md` 写明当前版本 0.5.1（Beta）。阶段目标从 0.5.0 的「让专利制图达到生产可用」，改为把专利域能力对齐上游 deepseek-harness，并收紧网络请求和定时任务（Cron）存储的稳定性。README 这句话也提到附图、撰写和审查按批补齐；附图能力本身不在本比较的新增提交里。README 的安装步骤不在这次差异中。根 `package.json` 的 Node 要求仍是 `>=22.13.0`。本目录没有重装验收。

这一针里与专利能力直接相关的是 P0/P1 对齐（#880），只记目录层：

- 权威性闸门核验法条引用、法律时效和清单审批，结果分已核验、发现问题、未完成核验三态。
- 案卷缺口按类型分诊。修订要有摘要，并标明这一轮取代哪一轮。
- 审查意见答复从 7 段变为 14 段，中间加入对抗预判和复核。
- 另有写法样例、权要错误分类（18 个子类，其中 16 个可机器检查，另外 2 个标明须人工判断）和检索评测基线。
- 扩展后的案卷字段，以及 `query_writing_patterns`，要在网关里单独打开。默认工具注册表不含它们。

同范围还有网络响应体的超时与取消、Cron 按项目身份隔离存储，以及 CI 的 actions/checkout 升到 v7。依赖有小版本升级。本目录不收录上游代码或架构说明。Codex 仍不是它的安装目标。

**适合什么时候用**

- 需要单独评估一个专利专用工作台，涉及检索、文书、OA、权利要求对照、案件期限或费用。
- 有条件按项目要求配置 Node、依赖、数据库或本地服务，并做独立安全评估。

**试用方式**

从其 README 的 Windows 或 macOS/Linux 安装说明开始，按官方步骤安装并启动本地服务；先使用公开样例，确认模型配置、检索来源、数据落盘位置和外部联网行为，再考虑真实案件。不要把完整应用安装说明简化成“把 Sati 当 Skill 复制进 Codex”。

**优点**

- 专利业务覆盖和工程化程度较广，适合研究专业工作流如何拆分工具、检查点和人工审批。
- 可以为本仓库未来设计检索、期限、费用、OA 等模块提供参考。

**限制**

- 安装和运行成本明显高于单一 Skill。
- README 中的工具数量和知识库规模是项目自述，随版本变化，不能当成独立质量验证。
- 本目录没有验证其服务与 Codex 的直接集成。
- 桌面 0.5.1 的扩展案卷字段和写法查询不是默认工具集。看到工具清单时要确认网关是否打开。这次没有重装，也没有核对其余安装步骤是否相对更早版本有变；README 差异只改了版本说明。

## 8. Patent Assistant 2026

**项目地址：** [Mrliubai/patent-assistant-skill-2026](https://github.com/Mrliubai/patent-assistant-skill-2026)  
**定位：** README 描述六阶段流程：技术解析、查新、可专利性分析、申请文件、审查预测和答复。

**Codex 兼容状态**

README 的安装示例是复制到 Claude Code 的 `~/.claude/skills/`，没有明确给出 Codex 安装方式。将其作为流程参考；只有确认仓库存在有效的 Skill 入口、依赖路径可用并在 Codex 实测后，才标记为可安装。

**使用分析**

可以从 README 了解它如何拆解任务，例如：先解析技术方案，再检索和比对，然后撰写申请草稿，最后模拟审查意见。不要按“全流程代理、从查新到授权”这类宣传文案推断它可以正式递交申请或保证授权。

**优点**

- 六个阶段划分直观，适合作为工作流检查清单的参考。
- 申请前后流程都有提及。

**限制**

- Codex 支持未确认；目前更适合作为阶段设计参考，而不是 Codex 主 Skill。
- 星数低，且星数无法验证其检索覆盖、法律结论或答复质量。
