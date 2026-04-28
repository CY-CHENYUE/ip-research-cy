# ip-research-cy

IP 调研一站式工作流编排器。把 4 个调研 skill 按市场调研 SOP 五阶段自动串联起来，输出可交付的 IP 引入决策报告。

不亲自调研——只编排、监督、整合。

## 安装

```bash
cd ~/.claude/skills
git clone https://github.com/CY-CHENYUE/ip-research-cy.git
```

需要先安装本编排器调度的 4 个工人 skill：

- [deep-research](https://github.com/CY-CHENYUE/deep-research)
- [market-researcher-cy](https://github.com/CY-CHENYUE/market-researcher-cy)
- [competitive-analyst-cy](https://github.com/CY-CHENYUE/competitive-analyst-cy)
- [fact-check-cy](https://github.com/CY-CHENYUE/fact-check-cy)

## 触发词

- 做一份 IP 调研、完整调研某 IP、评估 IP 引入价值
- IP 一站式调研、完整 IP 决策报告、IP 调研全套
- 评估 IP 联名机会、全套调研流程

**主动场景**：用户给具体 IP 名（如 Loopy / 奶龙 / Sanrio / Pop Mart 旗下 IP）+ 想要完整决策依据时。

## 五阶段工作流

```
ip-research-cy（编排器）
   │
   ├── Phase 1 · 立项     5 问澄清 → 01-brief.md
   │
   ├── Phase 2 · 搜集     并行调度 3 个 skill
   │     ├── market-researcher-cy   → 02-market.md
   │     ├── competitive-analyst-cy → 03-competitor.md
   │     └── deep-research          → 04-deep-{topic}.md
   │
   ├── Phase 3 · 分析     框架填充 + So What → 05-synthesis.md
   │
   ├── Phase 4 · 验证     强制 fact-check-cy → 06-fact-check.md
   │     （综合可信度 < 80 不允许进 Phase 5）
   │
   └── Phase 5 · 交付     07-final.md（按名创报告语言风格出稿）
```

## 双档模式

| 项 | light（默认） | deep |
|---|---|---|
| 总耗时 | 2-4 小时 | 1-2 天 |
| Phase 2 deep-research 主题数 | 1 | 3+ |
| Phase 4 fact-check 模式 | light | deep |
| 信源数 | 10-20 | 30+ |
| 适用 | 内部初步判断、月度提案 | 战略决策、正式 IP 立项 |

## 工作目录

每次调用创建独立目录：

```
ip-research-{YYYY-MM-DD}-{IP_NAME}/
├── 01-brief.md       立项卡片
├── 02-market.md      市场全景
├── 03-competitor.md  竞品深挖
├── 04-deep-*.md      深度议题（可多份）
├── 05-synthesis.md   分析综合
├── 06-fact-check.md  事实核查
└── 07-final.md       最终交付报告
```

## 工具依赖

```yaml
allowed-tools:
  - Read, Write, Grep, Glob, Bash
  - WebFetch, WebSearch
  - Task            # 并行调度子 skill
  - AskUserQuestion # 立项 5 问
```

## 触发示例

- "帮我做一份完整的 Loopy IP 引入评估"
- "评估奶龙在中国市场做联名爆品的可行性"
- "全套调研 Sanrio 的 Cinnamoroll 适不适合名创"
- "IP 调研深档：Hello Kitty 50 周年的引入机会"
- "完整 IP 决策报告：泡泡玛特 LABUBU 的竞品分析与机会评估"

## 设计原则

- **不重复方法论**：编排逻辑跟工人 skill 解耦——升级 fact-check-cy 不影响本编排器
- **每阶段产物落盘**：方便回溯、审阅、共享给团队
- **Phase 4 强制把关**：调研报告交付前必须过事实核查，不允许跳过
- **失败立即停步**：某 skill 出错就停下并告诉用户卡在哪
- **跨场景可复用**：同样的 5 阶段适用于任何品牌/产品调研，不只 IP
