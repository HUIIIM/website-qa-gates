---
name: CI 失败摘要
on:
  workflow_run:
    workflows: ["qa-gates-dogfood", "Secret scan (gitleaks)", "Scorecard"]
    types: [completed]
    conclusion: failure
    # branches 受 gh-aw strict 模式 CTR-021 约束（仅正向具名分支/带前缀模式，禁纯通配）。
    # 试点期覆盖 main 上的 run（push 触发＋gitleaks/scorecard 定时跑均在 main）；
    # PR 分支 run 的失败仍由 PR checks 与舰队 merge-watch 承接。
    branches: [main]
engine: copilot
permissions:
  contents: read
  actions: read
  issues: read
  copilot-requests: none
timeout-minutes: 15
tools:
  github:
    toolsets: [actions, issues, search]
safe-outputs:
  create-issue:
    title-prefix: "[CI失败] "
    labels: [ci-failure]
    max: 1
    deduplicate-by-title: true
  add-comment: {}
  add-labels:
    allowed: [ci-failure]
---

# CI 失败摘要（gh-aw 试点）

本仓的一个 CI workflow 刚刚以失败结论结束。你的唯一任务是把这次失败整理成一条结构化摘要，落到 issue 追踪面。失败 run 的上下文：

- Run ID：${{ github.event.workflow_run.id }}
- Run 链接：${{ github.event.workflow_run.html_url }}
- Commit：${{ github.event.workflow_run.head_sha }}
- 触发事件：${{ github.event.workflow_run.event }}

（workflow 名与分支不在上列：用 actions 工具按 run id 读取 run 详情取得。）

## 步骤

1. **定位失败点。** 先用 actions 工具按 run id 读取 run 详情（workflow 名、分支、结论）；再读取该 run 的 jobs，找出 conclusion 为 failure 的 job 与其中失败的 step；读取失败 job 的日志，摘录真正的报错原文（保留原始错误行及紧邻上下文，最多约 30 行，不要摘录纯进度输出）。
2. **定失败签名。** 签名 = `<workflow 名> / <失败 job 名> / <失败 step 名>`，检索与标题都以签名为准。
3. **先查同题 issue（必须先查，不许跳过）。** 用 issues / search 工具在本仓 open issues 中检索带 `ci-failure` 标签、且标题包含同一 workflow 名与失败 job 名的 issue。
   - **找到同题 issue** → 用 add-comment 在该 issue 下追加一条更新评论（格式见下，注明本次 run 链接与发生时间，标注「复发」），并用 add-labels 确认 `ci-failure` 标签在位。**不要新建 issue。**
   - **没有同题 issue** → 用 create-issue 新建：标题填 `<workflow 名>: <失败 job 名>`（系统会自动加 `[CI失败] ` 前缀），正文按下面格式，标注「首次」。
4. **只做这一件事。** 完成上述一条写操作后结束。不要修复代码，不要开 PR，不要评论其他 issue 或 PR。

## 摘要格式（issue 正文与评论正文共用）

- **失败 workflow**：<名>（附 run 链接）
- **分支 / commit**：<branch> @ <sha 前 7 位>
- **失败 job / step**：<job> / <step>
- **错误原文摘录**：（代码块，日志原文）
- **疑似面**：<一句话，从日志归纳所属面：依赖安装 / 测试用例 / 构建 / 环境与 runner / 外部服务 / 权限配置等；只归纳，不臆断根因>
- **首次或复发**：<首次｜复发，附同题 issue 链接>

## 红线

- 只写日志能证明的事实；根因不确定就写「根因未定」，不许编造。
- 日志摘录里若出现疑似密钥、令牌或个人数据，一律替换为 `[REDACTED]` 再写入。
- 不给修复方案、不贴修复代码；本工作流只负责把失败说清楚。
