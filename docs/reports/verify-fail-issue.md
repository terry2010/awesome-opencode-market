机械装测测量结果日报（2026-12-26 更新）——逐条 issue 已停用，全表见 https://github.com/terry2010/awesome-opencode-market/blob/main/docs/reports/verify-fail.md

Mechanical install-test measurement report (updated 2026-12-26) — per-entry issues are retired; the full table lives at https://github.com/terry2010/awesome-opencode-market/blob/main/docs/reports/verify-fail.md

**当前 11 个装测失败条目 / entries failing install-test** · **load** 8 · **interactive** 3
**1 个 AI 判过但装不上 / AI-passed but uninstallable**（判词有效、字节装不上——不再逐条开单，翻案靠重测/上游修复 / verdict valid but the bytes don't install — no more per-entry issues; overturning comes from re-verification or upstream fixes）

这些条目是 verify 实测"装不上/加载失败"的测量回声，不是安全判定：重测翻 verified 或人工 verdict 后自动离开日报。历史 issue 见 label:concern:verify（已关闭）。

These entries are measurement echoes of verify's install/load failures, not safety verdicts: they leave the report automatically once re-measured verified or human-verdicted. Historical issues live under label:concern:verify (closed).

### 全表 / full table
- `@madsoftwaredev/opencode-goal`@0.1.0 — interactive: tmux session exited during startup
- `@opencode-cockpit/status`@0.11.2 — interactive: tmux session exited during startup
- `@ullgren/opencode-berget-usage`@0.1.2 — interactive: tmux session exited during startup
- `@madsoftwaredev/opencode-chat-title`@0.1.2 — load: "},"features":{"server":true},"state":{"status":"active"}},{"id":"opencode.confi
- `@madsoftwaredev/opencode-sidebar-resize`@0.1.2 — load: "},"features":{"server":true},"state":{"status":"active"}},{"id":"opencode.confi
- `@madsoftwaredev/opencode-stats`@0.1.2 — load: "},"features":{"server":true},"state":{"status":"active"}},{"id":"opencode.confi
- `@madsoftwaredev/opencode-subagent-sidebar`@0.1.2 — load: "},"features":{"server":true},"state":{"status":"active"}},{"id":"opencode.confi
- `@madsoftwaredev/opencode-usage`@0.1.1 — load: "},"features":{"server":true},"state":{"status":"active"}},{"id":"opencode.confi
- `@mholtzscher/opencode-tab-shortcuts`@1.1.1 — load: "},"features":{"server":true},"state":{"status":"active"}},{"id":"opencode.confi
- `@opencoop/opencode-plugin`@1.16.0 — load: " path=/tmp/verify-tLUD4Y error="UnknownError: An error occurred in Effect.try (
- `copilot-second-opinion`@0.6.1 — load: ures":{"server":true},"state":{"status":"active"}},{"id":"opencode.browser","sou
