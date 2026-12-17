# 调研方法、来源与复核口径

## 调研时间与范围

- 调研日期：2026-11-13。
- 范围：中国专利撰写、检索、技术交底、权利要求、审查意见及相关专利工作流。
- 重点：能否被 Codex 使用，以及安装、调用、依赖和实际适用边界。
- 星数：GitHub 页面在调研时显示的约数。星数随时间变化，只用来观察项目关注度，不作为质量、正确性或法律可信度评分。

## 如何判断 Codex 兼容性

| 标签 | 判定依据 |
|---|---|
| 明确支持 Codex | README、安装指南或配置文件明示 Codex |
| Codex 作者已验证 | 作者说明主要在 Codex 中运行或测试 |
| 可移植，待验证 | 使用通用 Agent Skills 文件结构，但作者没有明确声明 Codex 支持 |
| 未确认 | 安装指南主要面向其他工具，或实际 Skill 入口、依赖路径尚未确认 |
| 不是独立 Skill | 需要安装和启动完整桌面应用、后端或知识库服务 |

本次调研读取了各项目的公开 README、可访问的 `SKILL.md` 和安装说明；没有逐个在干净环境中安装、运行或比较生成质量。因此，目录中的兼容性表示“公开说明的证据”，不是“本地验收通过”。

## 星数与筛选说明

GitHub 页面显示的星数具有时效性，而且页面可能对高星项目使用约数。本目录记录的近似快照如下：

- 中国专利.skill：约 13.4k
- Paper2Patent：733
- CN Patent Drafting：8
- Patent Skills：0
- Evidence-First Patent Skill：0
- Patent Compose Skill：约 20
- Sati：约 3
- Patent Assistant 2026：约 15

查看最新星数请打开下方每个项目的 GitHub 页面。不要用星数替代以下判断：Skill 是否能被当前 Codex 版本发现、外部检索是否可信、法律依据是否更新、输出是否有材料支持。

## 项目来源

### 中国专利.skill

- [GitHub 项目页](https://github.com/handsomestWei/patent-disclosure-skill)
- [README](https://github.com/handsomestWei/patent-disclosure-skill/blob/main/README.md)
- [安装说明](https://github.com/handsomestWei/patent-disclosure-skill/blob/main/INSTALL.md)
- [2026-11-26 差异](https://github.com/handsomestWei/patent-disclosure-skill/compare/662bcab78df6fe94a04b39a9e4e87cfa91807f47...735711ea989cfd0272bb230bd5c0b591339bb8f1)（`662bcab` → `735711ea`）：新增专利蒸馏子技能，并补充中国专利金奖蒸馏示例。根技能版本改为 5.4.0。
- [2026-11-28 差异](https://github.com/handsomestWei/patent-disclosure-skill/compare/735711ea989cfd0272bb230bd5c0b591339bb8f1...b72cb4ac335b6a2cb67daf793d072252e5993444)（`735711ea989cfd0272bb230bd5c0b591339bb8f1` → `b72cb4ac335b6a2cb67daf793d072252e5993444`，2026-11-28）：用户要求参照某些专利或已有蒸馏档时，专利蒸馏可以接到交底和申请写作。根技能版本仍是 5.4.0。`INSTALL.md` 不在差异中，安装路径未改。
- [2026-12-03 差异](https://github.com/handsomestWei/patent-disclosure-skill/compare/b72cb4ac335b6a2cb67daf793d072252e5993444...37c865f769f05c2bddfc8080679d54a9adbbe068)（`b72cb4ac335b6a2cb67daf793d072252e5993444` → `37c865f769f05c2bddfc8080679d54a9adbbe068`，2026-12-03）：根技能版本改为 5.5.0。对照表主交付改为单文件 HTML；审查答复对照表同样改为 HTML；公布站翻页以结果区变化为准，需要翻页时先切到每页 10 条，并记下 `repeated_page`、`count_mismatch` 等未完成原因。同范围还有 PPT 转 Markdown 保表结构，以及公布站深翻页与浏览器拦截修复。`INSTALL.md` 不在差异中，安装路径未改。
- [2026-12-08 差异](https://github.com/handsomestWei/patent-disclosure-skill/compare/37c865f769f05c2bddfc8080679d54a9adbbe068...f5ed3c200cb042d49962ca6da23abd3e1e41b73f)（`37c865f769f05c2bddfc8080679d54a9adbbe068` → `f5ed3c200cb042d49962ca6da23abd3e1e41b73f`，2026-12-08）：根技能版本改为 5.6.0，能力自述由 10 项改为 11 项。保护型 1+N 专利布局从交底包旁路拆成独立子技能 `skills/patent-layout/`，须点名才进入，主交付是单文件 HTML。蒸馏和政策简报给人看的主交付也改为单文件 HTML，写作包仍读 Markdown / YAML。`INSTALL.md` 增加可选「专利布局」一节，分步指令目录改为列出 `skills/patent-layout/prompts/`；克隆安装目录未改。同范围还有专利地图界面优化。
- 2026-12-09 的 [`14587632`](https://github.com/handsomestWei/patent-disclosure-skill/commit/145876324b7e4647405f4dd943f770c89c82303a) 只改 README 的赞助位、徽章、效果图和表格排版，不当能力变化。
- [2026-12-10 差异](https://github.com/handsomestWei/patent-disclosure-skill/compare/145876324b7e4647405f4dd943f770c89c82303a...35af18deb96df8400281e161bdda060fa7b0da20)（`145876324b7e4647405f4dd943f770c89c82303a` → `35af18deb96df8400281e161bdda060fa7b0da20`，2026-12-10）：发明分案写完 `分案核对稿.md` 后另出给人看的单文件 `分案核对-*.html`；写作仍读 Markdown 核对稿，四件套和问题清单不出 HTML。
- 之后到 2026-12-13 的 [`ee5e778c`](https://github.com/handsomestWei/patent-disclosure-skill/commit/ee5e778c0d08217e70ed3fdbebb61f7e73c7c203)，蒸馏分类脚本可用命令行参数回答补问，审查答复里一处内部模板路径有更正。这些不改安装路径，也不改上面记下的目录级流程。
- [2026-12-16 差异](https://github.com/handsomestWei/patent-disclosure-skill/compare/ee5e778c0d08217e70ed3fdbebb61f7e73c7c203...48c739066bcf62954881de8c79876c47a46299c4)（`ee5e778c0d08217e70ed3fdbebb61f7e73c7c203` → `48c739066bcf62954881de8c79876c47a46299c4`，2026-12-16）：根技能版本改为 5.7.0。新增可选的专利 MCP 薄适配 `skills/patent-disclosure/prompts/patent_mcp.md`，不预设厂商。有专利 MCP 时，交底查新走 A0 并跳过公布站；解读取全文、对照表补全文和补搜候选、布局功效矩阵查密度也可以先用它，失败时回退原来的路径。MCP 返回的法律状态和价值评分只作提示。`INSTALL.md` 和 README 不在差异中，克隆安装目录未改。本目录的复核针记到这里。
- 阅读了 README 中的模块目录和安装说明。该安装指南主要说明 Claude Code 与 Cursor；Codex 兼容性因此标作待验证。2026-11-26、2026-11-28 与 2026-12-03 三次差异都没有修改 `INSTALL.md`，也没有改 README 里的安装路径，因此这些复核不改变该标签。

### Paper2Patent

- [GitHub 项目页](https://github.com/7toCR/paper2patent)
- [README](https://github.com/7toCR/paper2patent/blob/main/README.md)
- [主 Skill](https://github.com/7toCR/paper2patent/blob/main/skills/paper2patent/SKILL.md)
- README 明确列出 Codex，并说明作者主要在 Codex 中验证。

### CN Patent Drafting

- [GitHub 项目页](https://github.com/HuangXinzhe/cn-patent-drafting)
- [README 与安装说明](https://github.com/HuangXinzhe/cn-patent-drafting/blob/main/README.md)
- README 提供 Codex Desktop 插件、Skill Installer、手动安装和调用方式。

### Patent Skills

- [GitHub 项目页](https://github.com/yjmm10/patent-skills)
- [README](https://github.com/yjmm10/patent-skills/blob/master/README.md)
- [主 Skill](https://github.com/yjmm10/patent-skills/blob/master/SKILL.md)
- README 明确列出 Codex，目录含模式提示、参考文件和工具。

### Evidence-First Patent Skill

- [GitHub 项目页](https://github.com/soarsky1991/evidence-first-patent-skill)
- [README](https://github.com/soarsky1991/evidence-first-patent-skill/blob/main/README.md)
- [主 Skill](https://github.com/soarsky1991/evidence-first-patent-skill/blob/main/skill/draft-patents-evidence-first/SKILL.md)
- README 给出 Codex 安装路径和调用示例；主 Skill 覆盖证据标注、保密模式和阶段门。

### Patent Compose Skill

- [GitHub 项目页](https://github.com/yizchu/patent-compose-skill)
- [README](https://github.com/yizchu/patent-compose-skill/blob/main/README.md)
- README 说明 Skill 工作流和依赖；未发现 Codex 专门验证声明。

### Sati

- [GitHub 项目页](https://github.com/xujian519/sati)
- [README](https://github.com/xujian519/sati/blob/main/README.md)
- [2026-11-29 差异](https://github.com/xujian519/sati/compare/e58ad9b34e9f9522713471c25491c29dd6bb8c7c...10c3cd689a470c1a535e6531550bdae78be3c8b3)（`e58ad9b34e9f9522713471c25491c29dd6bb8c7c` → `10c3cd689a470c1a535e6531550bdae78be3c8b3`，2026-11-29）：桌面端 0.5.1（Beta）。README 的阶段目标改为把专利域能力对齐上游 deepseek-harness，并收紧网络请求与定时任务存储。这一针新增权威性三态核验、案卷缺口分类、修订摘要、14 段审查答复、写法样例、权要错误分类和检索评测基线，以及网络超时取消、Cron 项目存储隔离和 CI checkout v7。比较起点是 docs(patent) #868，不把 #866、#867、#868 重复记为新增。
- README 描述完整桌面应用、安装流程、工具和 Skill 目录，因此按应用而非单个 Codex Skill 收录。这次差异没有改写安装步骤，根 `package.json` 的 Node 要求仍是 `>=22.13.0`。

### Patent Assistant 2026

- [GitHub 项目页](https://github.com/Mrliubai/patent-assistant-skill-2026)
- [README](https://github.com/Mrliubai/patent-assistant-skill-2026/blob/main/README.md)
- README 展示六阶段流程和 Claude Code 安装示例；没有明确 Codex 安装或验证说明，所以按参考项目收录。

## Codex 安装依据

- [OpenAI 官方 CLI Skill 安装说明](https://developers.openai.com/api/reference/cli)：当前项目使用 `.agents/skills/`，用户级安装使用 `~/.agents/skills/`。
- [OpenAI Skills 概念说明](https://developers.openai.com/plugins/concepts/skills)：说明 Skill 是包含指令和资源的目录。
- 第三方项目可能还沿用 `~/.codex/skills/`。遇到路径不一致时，先查当前 Codex 官方文档和本机技能发现状态，不要同时复制多个位置后假定安装成功。

## 如何从多家项目吸收思路

本目录做的是功能与流程对照，不是代码拼接。将来改进主专利 Skill 时，可以考虑按下表吸收经验证的做法：

| 可借鉴能力 | 主要参考 | 整合时的做法 |
|---|---|---|
| 技术事实与拟议设计分级 | Evidence-First | 为每个技术事实保留来源位置和状态；缺口明示，不补造 |
| 论文事实到权利要求依据的映射 | Paper2Patent | 建立逐项依据表，验证从属关系、术语、参数与附图引用 |
| 独立任务模式和阶段路由 | Patent Skills | 把初评、检索、交底、撰写、修改和导出拆成可单独调用的任务 |
| 多类型、多子技能工作流 | 中国专利.skill | 按发明、实用新型和外观分模板；逐个验证依赖和输出。专利蒸馏只借鉴“写法与取舍分开记录、推测不进入可执行策略”，不复制脚本、提示词或金奖名单。参考写作只借鉴“点名后读取文风或权要取舍，冲突则跳过，蒸馏结果不当技术事实”。2026-12-03 只记对照表改为 HTML 交付、检索翻页口径和根版本 5.5.0，不收录对照表工具或模板。2026-12-08 起只记根版本 5.6.0、须点名的专利布局子技能，以及蒸馏、政策简报和分案核对改为给人看的 HTML 页面，不收录页面工具或模板。2026-12-16 只记根版本 5.7.0 和可选的专利 MCP 薄适配及其回退口径，不收录适配说明全文 |
| 工程材料到成套交付物 | CN Patent Drafting | 保留需求、文档包、质量清单和版本记录 |
| 项目分析和布局 | Patent Compose Skill | 参考阶段分解和中间文件，不照搬未经验证的自动检索结论 |
| 检索、OA、期限等专利工具设计 | Sati | 先验证数据来源、时效、权限和人工审批，再考虑集成。2026-11-29 的权威核验、缺口分类、修订摘要和 14 段答复只作流程对照 |
| 六阶段端到端检查单 | Patent Assistant 2026 | 只采纳可验证的流程检查点，不把项目说明当成能力证明 |

所有第三方代码都应按各自 LICENSE 使用。吸收工作流概念不代表复制代码、文字或模板；如需复用具体材料，应先检查许可并保留署名、版权和来源要求。

## 下一轮可复核项

- 在干净的 Codex 项目中逐个安装并验证能否发现 Skill。
- 记录安装后的 Codex 版本、系统平台、技能路径、依赖版本和测试用例。
- 用同一组脱敏样例比较材料提取、证据映射、权利要求结构、附图和 Word/PDF 输出。
- 检索功能单独记录数据源、查询日期、检索式和能否回到公开文本核验。
- 跟踪国家知识产权局法律、审查指南、电子申请系统及办事要求更新。
