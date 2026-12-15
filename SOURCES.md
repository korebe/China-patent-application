# 参考项目

本技能根据下列 GitHub 项目公开展示的流程和能力设计。我们借鉴的是工作流思路，没有复制其代码或整段提示词。

星数记录于 2026-11-13，只表示项目在 GitHub 上受到关注，不代表法律准确性或输出质量。其中 [patent-disclosure-skill](https://github.com/handsomestWei/patent-disclosure-skill) 的能力描述于 2026-12-13 对照提交 [`ee5e778c`](https://github.com/handsomestWei/patent-disclosure-skill/commit/ee5e778c0d08217e70ed3fdbebb61f7e73c7c203) 复核，其间 2026-12-08 对照过 [`f5ed3c20`](https://github.com/handsomestWei/patent-disclosure-skill/commit/f5ed3c200cb042d49962ca6da23abd3e1e41b73f)、2026-12-10 对照过 [`35af18de`](https://github.com/handsomestWei/patent-disclosure-skill/commit/35af18deb96df8400281e161bdda060fa7b0da20)，上一针是 2026-12-03 的 [`37c865f7`](https://github.com/handsomestWei/patent-disclosure-skill/commit/37c865f769f05c2bddfc8080679d54a9adbbe068)，再早是 2026-11-28 的 [`b72cb4ac`](https://github.com/handsomestWei/patent-disclosure-skill/commit/b72cb4ac335b6a2cb67daf793d072252e5993444)（更早是 2026-11-26 的 [`735711ea`](https://github.com/handsomestWei/patent-disclosure-skill/commit/735711ea989cfd0272bb230bd5c0b591339bb8f1)）。[sati](https://github.com/xujian519/sati) 于 2026-11-29 对照提交 [`10c3cd68`](https://github.com/xujian519/sati/commit/10c3cd689a470c1a535e6531550bdae78be3c8b3) 复核，比较起点是 [`e58ad9b3`](https://github.com/xujian519/sati/commit/e58ad9b34e9f9522713471c25491c29dd6bb8c7c)。星数没有重计。

## 主要参考

| 项目 | 借鉴的做法 |
|---|---|
| [handsomestWei/patent-disclosure-skill](https://github.com/handsomestWei/patent-disclosure-skill)（约 13.4k 星） | 将交底、申请文件、检索、案卷和审查答复拆成不同任务入口。2026-11-26 另增须点名的专利蒸馏：用本地申请文件归纳同一类型的写法，并按案件对照交底和权利要求，把看得见的取舍与推测分开。2026-11-28 增加参考写作：用户要求参照某些专利或已有蒸馏档时，蒸馏可以接到交底和申请。已有蒸馏档直接使用；否则仍要本地交底、申请文件或公开全文。只有公开号，或只有本案技术材料，则不蒸馏。写作只读文风或权要取舍：交底读权要取舍，申请读文风和权要取舍，各自经 distill_ref 读取。蒸馏结果不当技术事实。与本案或写作包规则不合的条目跳过，并在交付时说明。2026-12-03 对照 [`37c865f7`](https://github.com/handsomestWei/patent-disclosure-skill/commit/37c865f769f05c2bddfc8080679d54a9adbbe068)：根技能版本改为 5.5.0；权利要求对照表主交付由 Excel 改为单文件 HTML（默认只填独权行，从权行需用户点名才加）；审查答复里的对照表同样改为 HTML；公布站翻页以页面请求/结果区变化为准，需要翻页时先切到每页 10 条，并新增 `repeated_page`、`count_mismatch` 等未完成原因，不得写成完整清单。同范围还保留 PPT 转 Markdown 的表格结构，并修了公布站深翻页与浏览器拦截。安装路径未改。2026-12-08 对照 [`f5ed3c20`](https://github.com/handsomestWei/patent-disclosure-skill/commit/f5ed3c200cb042d49962ca6da23abd3e1e41b73f)：根技能版本改为 5.6.0，能力自述由 10 项改为 11 项；保护型 1+N 专利布局从交底包旁路拆成独立子技能 `skills/patent-layout/`，须点名「专利布局 / 专利围栏 / 族树」才进入，按分解、突围、功效矩阵、立项推进，给人看的主交付是单文件 `专利布局-{时间戳}.html`，用户确认后才写 `briefs/` 分件简报并交给交底包，产物仍在 `outputs/{案件}/fence/`；除根目录 PyYAML 外不另装依赖，查新与交底包一样用 Playwright。蒸馏给人看的主交付改为单文件 `专利蒸馏-{档案}-{时间戳}.html`，写作包仍读 Markdown / YAML；政策简报主交付改为 `POLICY-*.html`，另保留 JSON 底稿和供沉淀的 Markdown。`INSTALL.md` 增加可选「专利布局」一节，分步指令目录改为列出 `skills/patent-layout/prompts/`，不再列交底包旁路，克隆安装目录未改。其间 2026-12-09 的 README 只改赞助位、徽章、效果图和表格排版，不当能力变化。2026-12-10 对照 [`35af18de`](https://github.com/handsomestWei/patent-disclosure-skill/commit/35af18deb96df8400281e161bdda060fa7b0da20)：发明分案写完 `分案核对稿.md` 后，另出给人看的单文件 `分案核对-*.html`；写作仍读 Markdown 核对稿，四件套和问题清单不出 HTML。之后到 [`ee5e778c`](https://github.com/handsomestWei/patent-disclosure-skill/commit/ee5e778c0d08217e70ed3fdbebb61f7e73c7c203) 的提交只让蒸馏分类可用命令行参数回答补问，并更正审查答复里一处内部模板路径，不改安装路径，也不改上面记下的流程。本仓库只记录这些能力变化，不收录其脚本、提示词、HTML 模板或示例全文。 |
| [7toCR/paper2patent](https://github.com/7toCR/paper2patent)（约 733 星） | 论文转申请文件时保留来源、生成附图，并检查 Word/PDF 产物。项目说明主要在 Codex 中验证。 |
| [HuangXinzhe/cn-patent-drafting](https://github.com/HuangXinzhe/cn-patent-drafting)（约 8 星） | 准备申请材料包、请求书信息表、提交清单和权利要求支持检查。 |
| [soarsky1991/evidence-first-patent-skill](https://github.com/soarsky1991/evidence-first-patent-skill) | 记录每项技术事实的来源，区分实测、记载、推断和设想。 |
| [yjmm10/patent-skills](https://github.com/yjmm10/patent-skills) | 组织交底书、申请文件、规范核对和版本迭代。 |
| [yizchu/patent-compose-skill](https://github.com/yizchu/patent-compose-skill) | 规划申请组合和权利要求层次，预演审查意见。 |
| [xujian519/sati](https://github.com/xujian519/sati) | 记录案卷阶段、期限、费用和人工确认点。它是桌面应用，不是单独的 SKILL.md。2026-11-29 对照 [`10c3cd68`](https://github.com/xujian519/sati/commit/10c3cd689a470c1a535e6531550bdae78be3c8b3)：桌面端 0.5.1（Beta），阶段目标改为把专利域能力对齐上游 deepseek-harness，并收紧网络请求与定时任务（Cron）的项目存储。专利侧新增权威性三态核验、案卷缺口分类、带取代关系的修订摘要、由 7 段扩到 14 段的审查答复、写法样例、权要错误分类和检索评测基线。扩展案卷字段和 `query_writing_patterns` 默认不在工具注册表中。CI 的 actions/checkout 升到 v7。本仓库只记这些变化，不收录其代码。 |
| [Mrliubai/patent-assistant-skill-2026](https://github.com/Mrliubai/patent-assistant-skill-2026) | 将检索、申请文件、审查预测和答复拆成多个阶段。 |

## 本技能的组合方式

- 用分阶段入口控制流程，避免一次生成整套申请而跳过事实确认。
- 用证据台账把技术材料连到权利要求和附图。
- 用官方来源核对现行规则、通知和费用，不依赖旧模板中的固定数字。
- 把提交、审查答复和授权后维护放入案卷流程。
- 需要第三方代码、模板或原文时，先单独核对该项目当前许可证和署名要求。
