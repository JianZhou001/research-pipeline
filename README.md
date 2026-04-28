# Research Pipeline

面向科研智能体的全流程能力套件，覆盖从选题规划、文献综述、假设生成、实验设计、实验执行、论文写作到同行评审式反馈的完整科研闭环，并内置知识库管理与知识库问答能力。

这个仓库不是单一工具脚本，而是一组可组合的 Agent Skills。它把科研过程拆成可执行、可审计、可沉淀的工作流：研究任务被规划为阶段化产物，文献与实验结论被写入结构化知识库，后续写作与推理再从知识库中检索、引用和回流，形成持续演进的科研操作系统。

## 核心定位

Research Pipeline 旨在成为科研 Agent 的能力底座：

- **全流程科研编排**：从研究问题到论文草稿，贯穿规划、调研、假设、实验、写作和评审。
- **知识库驱动研究**：以 Obsidian 风格的本地知识库为长期记忆，沉淀论文、笔记、概念、引用与研究资产。
- **可追溯证据链**：查询、写作和结论生成均强调来源引用、反向链接和上下文扩展。
- **模块化 Skill 设计**：科研流程、知识库维护、知识库查询彼此独立，又可以通过 `kb_ops` 组合成完整闭环。
- **面向 Agent 协作**：适合嵌入 EasyClaw、Codex、OpenClaw 或其它支持 skill/workflow 的 Agent Runtime。

## Skill 组成

| Skill | 类型 | 职责 |
| --- | --- | --- |
| `research-pipeline` | workflow | 执行科研全流程：研究规划、文献综述、假设生成、实验设计、实验执行、论文写作与评审迭代 |
| `kb-manage` | workflow | 管理知识库：内容摄取、笔记结构化、MOC 构建、健康检查、矛盾检测与 Git 同步 |
| `kb-query` | analysis | 查询知识库：PageIndex RAG、全文搜索、标签搜索、反向链接、知识图谱遍历与引用式回答 |

## 能力全景

```mermaid
flowchart LR
    A["研究主题 / 科研问题"] --> B["Research Planning"]
    B --> C["Literature Survey"]
    C --> D["Hypothesis Generation"]
    D --> E["Experiment Design"]
    E --> F["Experiment Execution"]
    F --> G["Paper Writing"]
    G --> H["Review & Revision"]
    H --> G

    C <--> KB["Knowledge Base"]
    F --> KB
    G <--> KB
    KB --> Q["Grounded KB Query"]
```

## 科研全流程

`research-pipeline` 将科研任务拆解为七个阶段：

1. **Planning**：定义研究目标、约束、问题边界和阶段产物。
2. **Literature Survey**：检索与整理相关研究，形成可复用的文献综述材料。
3. **Hypothesis Generation**：基于已有文献和知识库生成可验证的研究假设。
4. **Experiment Design**：将假设转化为实验方案、指标、数据需求和对照设置。
5. **Experiment Execution**：执行或记录实验过程，输出结构化实验结果。
6. **Paper Writing**：生成论文大纲、章节草稿、引用与可选 LaTeX 产物。
7. **Review & Revision**：以评审视角发现缺陷，并推动多轮修订。

## 知识库系统

知识库能力由 `kb-manage` 与 `kb-query` 共同提供：

- **内容摄取**：支持文本、文件、URL、论文材料和批量导入。
- **结构化沉淀**：将原始资料整理为 source notes、atomic notes、summaries 和 MOCs。
- **知识图谱**：通过 wikilinks、backlinks、PageRank、聚类与路径分析组织研究上下文。
- **质量治理**：检查 frontmatter、标签格式、断链、孤立笔记、标题一致性、空章节和日期格式。
- **矛盾检测**：识别知识库中潜在冲突事实，辅助人工裁决。
- **引用式问答**：使用 PageIndex RAG 与全文搜索返回带来源的回答，而不是无依据的泛化输出。

## 推荐目录结构

```text
research-pipeline/
├── README.md
├── research-pipeline/
│   └── SKILL.md
├── kb-manage/
│   └── SKILL.md
└── kb-query/
    └── SKILL.md
```

运行时默认依赖以下本地能力目录：

```text
/root/agent/research-workflow/    # 科研流程核心代码
/root/agent/knowledge-base/       # Obsidian 风格知识库与检索系统
```

## 使用方式

将三个 skill 目录安装或复制到你的 Agent Runtime 的 skills 目录中，例如：

```bash
cp -r research-pipeline kb-manage kb-query /path/to/agent/skills/
```

随后在 Agent 对话中按任务触发：

- 需要完成从选题到论文的完整科研流程时，使用 `research-pipeline`。
- 需要导入论文、整理笔记、维护知识库健康度时，使用 `kb-manage`。
- 需要从已有知识库中进行检索、问答、溯源和图谱探索时，使用 `kb-query`。

## 设计哲学

优秀的科研 Agent 不应只是“生成一段答案”，而应能持续组织研究资产、维护证据链、推动实验闭环，并把每一次调研、写作和评审都沉淀为下一次研究可复用的知识。

Research Pipeline 的目标正是把科研工作从一次性对话升级为长期演进的系统：让研究问题被清晰规划，让文献证据被结构化保存，让实验结论可复查，让论文写作有上下文支撑，让知识库成为 Agent 的长期科研记忆。

## 适用场景

- AI 辅助科研工作台
- 论文调研与综述生成
- 多轮假设生成与实验设计
- 本地学术知识库建设
- 研究项目资料治理
- Agent 长期记忆与引用式问答
- 科研团队知识沉淀与复用

## License

请在使用前根据你的项目需求补充许可证文件。
