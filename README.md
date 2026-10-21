# Hi, I'm Chen Siyuan 👋

🎓 软件工程 · 本科在读（2027 届）｜目标：**Python 后端开发 / 大模型应用开发** 日常实习

在用 6 周时间把一个「健身训练记录系统」做成 **AI 私教 Agent**，
同时把一个 **AI 量化投研助教** 从零搭起来。边做边学，每天至少一次提交。

---

## 🛠 Tech Stack

**熟悉**
`Python`（语法 / 面向对象 / 文件与 JSON 持久化 / 类型注解）

**正在深入**
`FastAPI` · `MySQL` · `Redis` · `Docker` · `大模型 API 应用开发`

**了解**
`TypeScript` / `React` · `Java` · `C` · `Git` · `Linux`

---

## 🚀 Projects

### 🤖 [quant-ai-teacher](https://github.com/chensiyuan451-cloud/quant-ai-teacher) — AI 量化投研助教
> React 19 · TypeScript · Vite 6 · Gemini API · Firebase

把「学量化概念」和「写聚宽策略」拆成**三个 AI 角色**协作：老师讲原理、工具人写代码、助教答疑，
三者上下文互通。

- **流式输出** + 多模态输入（图片识别）
- **三级模型降级**：Pro 配额耗尽自动切 Flash，用户无感
- **指数退避 + 随机抖动**重试，区分硬配额与限流错误
- Markdown / 代码高亮 / **Mermaid 图表** / AI 生成配图
- Firebase Google 登录 + 匿名登录 + Firestore 实时同步
- **本地缓存优先**架构，弱网可用；ErrorBoundary 兜底防白屏

### 📈 [etf-quant](https://github.com/chensiyuan451-cloud/etf-quant) — ETF 量化轮动策略
> Python · 聚宽 JoinQuant · pandas / NumPy

周频轮动 + 日频止损的 ETF 策略，三均线均衡价 + 量能放大的双因子打分模型。

| 累计收益 | 年化收益 | 夏普比率 | 最大回撤 |
|---|---|---|---|
| **+10.70%** | **+19.16%** | **0.328** | **-28.40%** |

- 停牌自动排雷与顺延，解决回测中"买进停牌股"的问题
- 资金适配过滤，避免"买不起一手"导致下单失败
- 20 日均线破位止损（3% 缓冲，防日内插针误杀）
- 真实交易成本建模，避免"回测很美、实盘亏钱"

### 🏋️ [fitness-ai](https://github.com/chensiyuan451-cloud/fitness-ai) — 健身训练记录系统（主力项目）
> Python 3.12 · FastAPI · MySQL · Redis · Docker · 大模型 API

记录训练的动作 / 组数 / 次数 / 重量，统计训练容量并生成排行榜，
逐步演进为**可对话的 AI 私教**。

- [x] 环境搭建 · 项目初始化 · 四张表设计 · Docker 容器编排
- [ ] v0.1 命令行训练记录工具（JSON 存储）
- [ ] v0.2 MySQL 数据迁移
- [ ] v0.3 FastAPI 训练记录 API（JWT 注册登录 + 增删改查）
- [ ] v0.4 Redis 排行榜 / 缓存 / 限流 + pytest
- [ ] v0.5 Docker Compose + Nginx 部署上云
- [ ] v0.6 「AI 周报」+ 流式输出

---

## 📖 学习记录

- 刷题：力扣 Hot100（哈希 → 双指针 → 滑动窗口 → 链表 → 二叉树 → 回溯 → 动态规划）
- 八股：计算机网络 / 操作系统 / MySQL / Redis / 大模型基础
- 每天：英语 30 分钟 · 力扣 2 题 · 写代码 4 小时 · 健身 · 1 次 GitHub 提交

---

## 📫 Contact

- GitHub: [@chensiyuan451-cloud](https://github.com/chensiyuan451-cloud)
- 有意向欢迎通过 GitHub Issue 或招聘平台联系（本页不公开邮箱，避免被爬虫抓取）
