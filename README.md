> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# dsh-bot

**A resident AI teammate inside DSH: it remembers, it holds the line, and it can undo.**

Hand off repetitive work like "check the service every 4 hours" or "summarize Git commits every morning" to an AI teammate that has **memory, a budget, and rollback**. It runs on its own cadence, rehearses every action first, and only takes real effect once you approve — and if something goes wrong, one click returns you to the state before the run.

[![CI](https://github.com/HAN102300/dsh-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/HAN102300/dsh-bot/actions/workflows/ci.yml)
[![npm version](https://img.shields.io/npm/v/@zifeng1023/dsh-bot.svg)](https://www.npmjs.com/package/@zifeng1023/dsh-bot)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
[![DSH](https://img.shields.io/badge/DSH-%E2%89%A5%200.2.0-6f42c1)](https://deepseek-harness.github.io/)

![dsh-bot overview](https://raw.githubusercontent.com/HAN102300/dsh-bot/main/assets/screenshot-v040-1.png)

---

## What it can do for you

- **Scheduled duty**: runs automatically every N hours / daily / weekly, reports results, and keeps a full run record.
- **Always watching**: a standing goal doesn't vanish when a round ends — it remembers progress and keeps an eye on things.
- **Reversible execution**: dry-run by default; a snapshot is taken automatically before real execution, and the whole job can be rolled back afterward.
- **Controllable cost**: set daily / monthly RMB budgets per Bot, with tokens and estimated cost shown for every round.

All you have to say is:

> "Report my service status every 4 hours"
> "Summarize Git commits every morning at 9"
> "Keep watching this directory and archive any new files"

---

## Up and running in three minutes

1. **Install the plugin**: see "Install" below, then restart DeepSeek Harness.
2. **State your need**: include a cadence phrase like "every N hours / every day / keep watching" in the chat box.
3. **Confirm the handover**: the Bot restates the goal, cadence and budget; once you confirm, it first runs a **dry-run** (no real side effects).
4. **Approve the real run**: if the dry-run looks fine, say "go ahead and really run it" — after that it runs automatically on schedule.
5. **Check the results**: open **dsh-bot → Run history** in the sidebar for each round's status, cost, tool calls and full report.

---

## Why you can trust it: three pillars

### 🧠 It remembers

A named identity, its own workspace, and memory across sessions. It knows where it left off last time, what format you like, and which round the goal has reached.

### 🎯 It holds the line

Goal-driven (one-off tasks / standing watch), running automatically on schedule. The Bot can only report progress or flag that it's stuck — **"done" is always your call**.

### 🔄 It can undo

| Common risk | What dsh-bot does |
|---|---|
| The "dry run" actually executed | **dry-run by default, tools intercepted before execution** |
| Stop ≠ undo completed actions | **snapshots before and after, one-click rollback of the whole job** |
| Runaway cost | **RMB budget circuit breaker + per-round cost transparency** |
| Audit trail only keeps the last few entries | **full run history, every tool call traceable** |

---

## Core capabilities

| Capability | Description |
|---|---|
| **Bot management** | Create, edit, delete; dedicated workspace, role, model, budget and goals |
| **Goals and cadence** | One-off / standing watch; every N hours, daily, weekly or custom cron |
| **Memory** | Episodic memory + semantic facts / preferences; manual add, edit and search supported |
| **Dry-run and rollback** | dry-run rehearsal, impact diff, pre-execution snapshot, post-run rollback |
| **Run history** | Pagination, filter by Bot, per-round cost; export a single run as Markdown |
| **Daily briefing** | Summarizes yesterday's runs, cost and open items, archived to a local `reports/` |
| **Recipe packs** | Export / import Bot config as a single `.botpack.yaml` file — shareable and easy to back up |
| **Notifications** | Run complete / failed notifications; exceptions only, quiet hours, daily briefing toggle |
| **Diagnostics** | Four-layer self-check — host registration, client, model, crash — with one-click copy of the diagnostic text |

The full list of 25 built-in tools is in [docs/TOOLS.md](./docs/TOOLS.md).

---

## New in v0.4.1

### 🖱️ Computer control (experimental, manual only)

The Bot detail page has a new "Computer control" card: enable authorization, start it manually, check status, stop at any time. The plugin acts through a managed session visible to the host; the host prompts for app and system input authorization, and it touches the desktop only after you allow it.

- A dedicated restricted preset `dsh-bot-cua-v1`, exposing only `cua_run_code`;
- A local desktop lock spanning Bots / DSH instances;
- Run history stores only redacted summaries — no screenshots, keystrokes or passwords;
- **Workspace snapshots cannot roll back real desktop actions**.

> **Boundary**: this is currently an experimental manual capability, supported only when a user is present to start it; it is not wired to scheduled / unattended / multi-Bot parallel operation. One read-only operation has been verified on real hardware; the key/mouse write, rejection, timeout and stop four-state matrix is still being validated on real hardware.

### 🔁 Model fallback mid-run

You can give a Bot an optional fallback model, `modelFallback`. Only when the primary model reports `INTERNAL` / `EMPTY_OUTPUT` during a run and a retry with the same model fails does it try once more with the fallback model; primary and fallback are billed at their own model rates, and leaving it unconfigured keeps the old behavior exactly.

### 🛡️ A sturdier client

Fixed 4 cases of client POST 403s caused by missing CSRF headers; fixed the fallback-model selector not showing the selection after a provider was picked.

Full details are in the [v0.4.1 release notes](./docs/releases/v0.4.1.md).

---

## Install

```bash
# From the plugin marketplace (recommended): DSH Settings → Plugin Marketplace, search dsh-bot
# From npm
dsh plugin add dsh-bot
# Local development
dsh plugin add link:D:/path/to/dsh-bot
```

> **Host requirements**: DSH ≥ 0.2.0. Basic loading has been verified on `0.2.1-rc.x`, `0.2.2-rc.x` and `0.3.0-rc.3`; v0.4.1 computer control has been verified on real hardware on `0.3.0-rc.4` (one successful read-only run). Older DSH versions will show computer control as unavailable.

---

## Recommended model channels

| Channel | Status | Notes |
|---|---|---|
| **deepseek-official / deepseek-account** | ✅ Recommended | Most thoroughly verified: native tools, two-round feeding and stream stability have all been refined |
| deepseek-web | ✅ Available | Free web channel |
| Other channels (our-free-model / zcode / qoder / trae…) | ⚠️ Improving over time | May produce empty replies or stream interruptions; release notes state which channel was improved |

> Seeing "the model returned empty content"? Nine times out of ten it's a channel compatibility issue — try a DeepSeek-family channel first.

---

## Honest boundaries

- **Dry runs are billed too**: dry-run intercepts tool execution, but model calls are still billed for real.
- **Desktop sleep**: when DSH is closed / asleep the scheduler stops, and missed rounds only catch up with the last one.
- **Single-instance assumption**: two DSH instances sharing the same `~/.dsh/bot` will interfere with each other.
- **Notifications depend on the GUI**: system notifications are driven by polling from the Web GUI page, so they won't fire when the page is fully closed.
- **Unknown cost models**: models not covered by the price table show "no price" rather than ¥0.
- **Computer control cannot be rolled back**: workspace snapshots cover files only, not real desktop actions.
---

## 遇到问题？

1. **打开诊断**：DSH 设置 → Bot → 诊断，点「复制诊断」。
2. **贴到 issue**：把诊断文本贴到 [GitHub Issues](https://github.com/HAN102300/dsh-bot/issues)，附上你想做什么、面板有没有出现。
3. **桌面端起不来**：用崩溃对话框的第三个按钮「禁用第三方插件、备份 profile patch 并重启」，进来后按诊断里的「下一步」处理。

常见结论对照：「client 版本 ≠ 当前版本」→ 重装插件；「registeredCount < 期望」→ 看 `registerErrors`；「llmReady=false」→ 检查模型渠道配置。

---

## 文档

- [工具清单](./docs/TOOLS.md)（自动生成）
- [宿主契约](./docs/HOST-CONTRACT.md) — 宿主实际怎么工作，以及踩过的坑
- [技术设计](./docs/DESIGN.md)
- [立意与竞品](./docs/POSITIONING.md)
- [经验教训](./docs/LESSONS.md)
- [v0.4.1 更新说明](./docs/releases/v0.4.1.md) · [v0.4.0 更新说明](./docs/releases/v0.4.0.md)
- [发布历史与下载](https://github.com/HAN102300/dsh-bot/releases) · [问题反馈](https://github.com/HAN102300/dsh-bot/issues)

---

## License

MIT

---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
