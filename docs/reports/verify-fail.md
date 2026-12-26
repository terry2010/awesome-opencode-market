# 装测失败日报 — 2026-12-26

> 机械装测测量结果，**不是安全判定**：verify 管线实测"装不上/加载失败"的条目。
> 这些条目不再逐条开 issue——翻案靠重测转 verified 或人工 verdict；条目离开本表即翻案成功。

## 汇总
- 当前装测失败条目：**11**
- 按阶段：**load** 8 · **interactive** 3
- AI 判过但装不上：**1**（判词有效、字节装不上——同样等重测/上游修复翻案，见第二表）

## 明细
| 包 | 版本 | 阶段 | 原因摘要 |
|---|---|---|---|
| @madsoftwaredev/opencode-goal | 0.1.0 | interactive | tmux session exited during startup |
| @opencode-cockpit/status | 0.11.2 | interactive | tmux session exited during startup |
| @ullgren/opencode-berget-usage | 0.1.2 | interactive | tmux session exited during startup |
| @madsoftwaredev/opencode-chat-title | 0.1.2 | load | "},"features":{"server":true},"state":{"status":"active"}},{"id":"opencode.config.reference","source":{"type":"builtin"},"features":{"server":true},"state":{"st |
| @madsoftwaredev/opencode-sidebar-resize | 0.1.2 | load | "},"features":{"server":true},"state":{"status":"active"}},{"id":"opencode.config.reference","source":{"type":"builtin"},"features":{"server":true},"state":{"st |
| @madsoftwaredev/opencode-stats | 0.1.2 | load | "},"features":{"server":true},"state":{"status":"active"}},{"id":"opencode.config.reference","source":{"type":"builtin"},"features":{"server":true},"state":{"st |
| @madsoftwaredev/opencode-subagent-sidebar | 0.1.2 | load | "},"features":{"server":true},"state":{"status":"active"}},{"id":"opencode.config.reference","source":{"type":"builtin"},"features":{"server":true},"state":{"st |
| @madsoftwaredev/opencode-usage | 0.1.1 | load | "},"features":{"server":true},"state":{"status":"active"}},{"id":"opencode.config.reference","source":{"type":"builtin"},"features":{"server":true},"state":{"st |
| @mholtzscher/opencode-tab-shortcuts | 1.1.1 | load | "},"features":{"server":true},"state":{"status":"active"}},{"id":"opencode.config.reference","source":{"type":"builtin"},"features":{"server":true},"state":{"st |
| @opencoop/opencode-plugin | 1.16.0 | load | " path=/tmp/verify-tLUD4Y error="UnknownError: An error occurred in Effect.try (cause: Error: EACCES: permission denied, watch '/tmp/verify-tLUD4Y')" http.span= |
| copilot-second-opinion | 0.6.1 | load | ures":{"server":true},"state":{"status":"active"}},{"id":"opencode.browser","source":{"type":"builtin"},"features":{"server":true},"state":{"status":"active"}}, |

## AI 判过但装不上
| 包 | 版本 |
|---|---|
| @bergabruh/system-scanner | 0.1.1 |

> 数据源：catalog 分支 index.json + ai-verdicts.jsonl（governing concern 判词 reason 以 装测失败 开头的目标；另含 ai:pass + verify:failed 目标）。
> 对应历史 issue：closed issues label:concern:verify / label:ai:pass → https://github.com/terry2010/awesome-opencode-market/issues?q=is%3Aissue+label%3Aconcern%3Averify
