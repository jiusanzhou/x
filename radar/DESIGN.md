# radar — 发现层引擎 kernel 设计

> 2026-12-19 立项。模块路径：`go.zoe.im/x/radar`。
> 一句话：**把「什么值得做」的决策自动化**——从噪声源采集信号 → 结构化 → 过滤/评分 → 产出候选清单 → 人工拍板 → 下游消费。

## 0. 为什么抽象（三个雷达一个形状）

| 雷达 | 赛道 | 状态 | 信号源 | 评分语义（domain） | 下游 |
|---|---|---|---|---|---|
| repair-radar | 美国家电维修件 | 生产（每日 cron） | Reddit / Amazon | economics（需求/利润/竞争） | fixhub FBA |
| zcraft 雷达 v0 | 虚拟商品品类 | v0.5 待启动 | Gumroad / 闲鱼 | 四层过滤（可生产/合规/经济/竞争） | zcraft 生产 + themes.txt |
| distro topic 雷达 | 内容选题/赛道 | design 完成（distro `DESIGN-ops-loop.md`） | 平台热榜 / 后台指标 | 热度 × 赛道权重（bandit） | distro 双管道 |

共同形状（repair-radar 已在生产中验证，`sourcing → llm-extract → score → state → emit → notify/拍板`）：

```
信号采集（per-platform）→ 结构化抽取（LLM 或解析）→ 规则评分/过滤 → 权重状态机
  → 候选清单 → telegram 拍板报告 → 人工拍板 → 下游消费
```

增长轴：**每个 per-platform 实例都是一个新雷达**（平台语义不可跨平台迁移——zcraft ROADMAP 已结论）。信号源会从 3 个涨到 10+，重复的是骨架，不是语义。

## 1. 抽象边界

**共享（kernel 供水，全部无聊的部分）**：

| 模块 | 内容 | 备注 |
|---|---|---|
| `source` | 采集接口 + 路由（直连 / worker 代理 / CDP session）+ 退避重试 | 反爬路由见 §4 |
| `llmextract` | 结构化抽取：输出 schema、缓存、重试 | LLM 只在此层出现 |
| `dedup` | 精确 hash + embedding 相似度 | 选题库/候选去重共用 |
| `score` | 评分管线框架：规则层执行器 | **不含语义**，语义由各雷达注入 |
| `weight` | 权重状态机：EMA / bandit / 淘汰-加仓 | 商品品类权重与内容赛道权重同构 |
| `store` | 信号/候选存储接口（pgx + sqlite 双驱动） | repair-radar 用 Neon，distro 用 sqlite |
| `notify` | telegram 拍板报告（候选清单 + 数字） | 拍板纪律见 §5 |
| `cron` | 调度骨架 + 分阶段时长告警 | repair-radar 54min 全管线是范本 |

**不共享（domain，各雷达的护城河）**：

- 评分语义（economics / 四层过滤 / 热度权重——各自的知识沉淀）
- 信号源语义（per-platform 建模，绝不互相套用）
- 下游消费方式

原则：**kernel 是无聊的部分，语义留在各仓**。凡是想在 kernel 里写「判断什么好」的代码，都是抽象越界。

## 2. 核心接口（草案）

```go
type Source interface {
    Fetch(ctx context.Context, q Query) ([]Signal, error) // 信号 = 原始结构化记录
}

type Extractor interface {   // LLM 或纯解析，产出领域记录
    Extract(ctx context.Context, s Signal) (Record, error)
}

type Scorer interface {      // domain 注入，kernel 只做执行/编排/缓存
    Score(r Record) Scored   // Scored = 记录 + 多维分数 + verdict
}

type WeightTable interface { // EMA/bandit 状态；驱动「测方向→淘汰差方向」
    Update(s Snapshot) error
    Next(orders int) []Directive // 次日选题/选品指令
}

type Emitter interface {     // 候选落库 + 拍板报告
    Emit(ctx context.Context, cands []Scored) error
    Report(ctx context.Context) error // telegram
}
```

## 3. 消费方式矩阵

| 消费方 | 语言 | 接法 |
|---|---|---|
| distro | Go | 原生 import，kernel 组件做成 Source/Producer 插件（见 distro `DESIGN-ops-loop.md`） |
| repair-radar | Go | 增量迁移：sourcing/pipeline/store 上收进 kernel，`internal/economics` 留 domain |
| zcraft 雷达 v0.5 | Go | 站上 kernel 新写（Gumroad/闲鱼 source + 四层 Scorer），产出候选表给 Python 侧 zcraft 消费（语言无关） |
| fixhub / 其他 | 任意 | 只吃候选产出表，同 zcraft |

AEO 不是 kernel 消费方——它是**发布中台与浏览器所在**，反向给雷达提供信号（`account_metrics_history` API），在 kernel 侧表现为一个 Source adapter。

## 4. 共享基建：fetch worker 升格

`zradar-fetch` worker（`zradar.wencai.app`，token 门控 fetch 代理）从 zcraft 临时件**升格为全家雷达的采集层**：

- 路由表：海外源走 worker（CF 出口）/ 国内登录态源走本地 CDP（闲鱼走 autoship 已有 session）/ 国内公开源直连
- 已踩的坑沉淀为 adapter 配置：`*.workers.dev` 国内被墙必须自定义域；Etsy DataDome 拦 CF 机房 IP（需 residential proxy）；promptbase CF 盾循环（solve-captcha 依赖 browser-act key）
- 域名改不改随缘，语义先归位：这是 radar 家族的「眼睛」

## 5. 产出契约与拍板纪律

- 所有雷达写共享 Neon 实例（per-radar database，kernel 提供迁移框架），产出统一为 `candidates` 形状：信号源 → 结构化记录 → 多维分数 → verdict（recommend/probe/reject）→ 人工拍板结果
- **人工拍板是纪律不是功能**（zcraft 分工表已确立：雷达候选 + 人工拍板）——kernel notify 推拍板报告，拍板记录回流表，供各 domain 修正 Scorer 权重
- 拍板历史本身是训练数据：长期可用于微调各雷达的评分语义

## 6. 迁移路径（反向提取，不从白纸抽象）

1. **从 repair-radar 提取骨架进 `x/radar`**——它是唯一在生产中每日全量跑的雷达（crawl→extract→score→market→profit→kits，54min 红线），接口形状以它为准最诚实
2. **distro topic 雷达作为第二消费者**验证 kernel 接口（ops-loop v1 的 platform-metrics + topic-filter + strategy 全部站在 kernel 上）
3. **zcraft 雷达 v0.5 站上 kernel**（Gumroad + 闲鱼信号源 → 候选主题自动入库，即 ROADMAP v0.5 行）

三步完成前**不新增第四个雷达**，防止抽象先于需求。

## 7. 非目标

- ❌ 统一评分语义（各雷达的语义就是各自项目的核心资产）
- ❌ 做通用爬虫框架（`x` 已有 httputil/talk/factory；radar 只管「信号 → 候选」这一段）
- ❌ 做 UI（拍板走 telegram 报告；将来要 UI 也是 distro/fixhub 各自消费侧的事）
- ❌ agent 化（发现层保持确定性管线；LLM 只在 extract 与异常诊断，见各消费方设计）
