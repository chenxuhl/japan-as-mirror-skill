# japan-as-mirror · 以日为鉴 Skill

[中文](#中文说明) | [English](#english)

---

## 中文说明

一个 **AI Agent Skill（Claude Code / pi / 兼容 Anthropic Skill 规范）**：当你面临人生抉择时，自动用日本「失去的三十年」的历史先例做镜鉴分析，输出结构化的决策参考。

**来源**：《以日为鉴：衰退时代生存指南》，分析师 Boden 著，开明出版社 2025-08。核心命题：日本是东亚第一个从「增量社会」滑入「存量社会」的经济体，40 年完整周期是一部「人生参考书」「职业错题集」。

### 适用抉择

| 抉择类型 | 典型问题 |
|---|---|
| 求学 | 考研还是工作？读博值不值？留学还是学技能？ |
| 择业 | 考公还香吗？师医公是铁饭碗吗？要不要转行？ |
| 迁移 | 留大城市还是返乡？要不要出海？ |
| 消费 | 现在买房吗？背多少负债是安全的？能不能躺平？ |

**触发词**：以日为鉴、失去的三十年、日本经验、镜鉴分析、考研、考公、师医公、出海、返乡、行业前景、衰退时代生存。

### 工作原理

六步流程（先提问再分析），八段输出，收敛到 3-5 条结论 + 可实施步骤：

```
0. 摸清处境   → 缺什么问什么（年龄家庭/经济缓冲/职业城市/备选项/求稳求博），
                grilling 式：一轮问完、编号+推荐答案、答完才分析
1. 界定抉择   → 一句话重述 + 时间尺度（>10 年才动用）+ 周期位置（增量/存量）
2. 先例映射   → 从 15 章先例库取 2-3 个，提炼「初期安全 → 转折信号 → 长期结局」三段式，
                并定位用户当前处境相当于先例哪一段
3. 规律对照   → 按抉择类型 + 求稳/求博取向索引决策规律，每条写出指向哪个选项
4. 事实闸门   → 区分「框架推断」与「书中数据（未核实）」，类比不成立处明说
5. 八段输出   → 抉择重述 / 日本先例 / 规律应用 / 对冲策略 / 最终结论 / 实施步骤 / 可信度 / 边界声明
                最终结论 3-5 条直答选项，附一行风险代价
                实施步骤：立即/30天/90天动作 + 止损信号（走进先例转折段即回滚）
                行情数据主动联网抓取，结论引用带来源，抓不到标「未能核实」不编
```

### 内置事实闸门（本 skill 的核心特色）

原书豆瓣 7.2 分、争议大，存在可核查的事实错误（「平成三大崩溃」查无实据、2024 日本高考数据误读、虚构的医疗事故等，见 [570 赞指误书评](https://book.douban.com/article/17163944/)）。因此 skill 强制区分：

- **方向性规律**（人群涌入稀释回报、延缓不等于解决、需求错配有时滞）→ 可用作思考框架
- **具体数据与事件** → 引用前独立核实，未核实的一律标注

同时内置类比边界：中日政策环境、体量、发展阶段差异显著，输出会说明哪些地方类比不成立。**本 skill 提供镜鉴视角，不提供答案，最终决定归用户。**

### 安装

```bash
# Claude Code / 兼容 agent：复制到 skills 目录
git clone https://github.com/chenxuhl/japan-as-mirror-skill.git
mkdir -p ~/.claude/skills && cp -r japan-as-mirror-skill ~/.claude/skills/japan-as-mirror
```

安装后对话中提及抉择话题自动触发，或手动调用 `/japan-as-mirror`。

### 目录结构

```
├── SKILL.md                    # 触发条件、提问收集、六步流程、事实闸门、输出格式
└── references/
    ├── precedents.md           # 15 章先例库（三段式演化路径）
    └── principles.md           # 8 条决策规律 + 10 条生存原则 + 抉择类型索引
```

### 免责声明

内容基于公开书评与二手材料整理，非全书逐章精读；分析框架仅供决策参考，不构成投资、职业或人生建议。

## English

An **AI agent skill** (Claude Code / pi, Anthropic Skill spec compatible) that helps with **life decisions** — grad school, civil-service exams, career switching, relocation, spending — by mapping your situation onto precedents from **Japan's "Lost Decades"**.

Core idea: Japan was the first East Asian economy to slide from a growth society into a stock society; its 40-year full cycle is a "life reference book". Built-in **fact-check gate** separates reusable mental models from the book's unverifiable claims (the source book has documented factual errors). Output is a structured 6-section analysis with credibility labels — a mirror, not an oracle.

Keywords: claude skill, agent skill, life decisions, career planning, Japan lost decades, 以日为鉴, 失去的三十年, decision-making, AI agent, 考研, 考公.

## License

MIT
