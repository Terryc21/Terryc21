# Terry Nyberg

<a href="https://darkroastcoding.com/"><picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/dark-roast-coding-logo-dark.png">
  <img src=".github/assets/dark-roast-coding-logo-light.png" width="120" alt="Dark Roast Coding logo">
</picture></a>

I build [**Stuffolio**](https://stuffolio.app), a Universal iOS/iPadOS/macOS app, under Dark Roast Coding LLC. The open-source **Claude Code skills** below have come out of shipping it — each solving a real problem I hit taking a 600-file Swift app through App Store review. Free and open source.

---

## 🛠️ Claude Code Skills

Each skill is its own repo — install just the ones you want.

### 🔍 Find the bugs linters can't

Pattern-based linters (SwiftLint and friends) check each file against a rule catalog. These skills are **behavioral** — they read *across* files to catch bugs that live in the handoffs, where every individual file is locally correct but the loop silently breaks.

| Skill | What it does |
|-------|--------------|
| [**time-bomb**](https://github.com/Terryc21/time-bomb) `v3.0.0` | Finds Swift code that passes every test and crashes weeks later on aged data: cascade deletes, cache expiry, trial paths, scheduled side effects. Every finding cites a real `file:line`. |
| [**ui-enhancer**](https://github.com/Terryc21/ui-enhancer) `v4.0.0` | Screen-by-screen SwiftUI review across 14 domains, from a screenshot and the code behind it, with changes you approve one at a time. |
| [**workflow-audit**](https://github.com/Terryc21/workflow-audit) `v3.1.1` ⭐61 | Traces what a user *trying to accomplish a task* actually experiences, screen by screen — catching dead ends, dismiss traps, and broken flows that no single-file check can see. |
| [**bug-prospector**](https://github.com/Terryc21/bug-prospector) `v1.5.0` ⭐6 | Hunts for hidden bugs that pattern matchers miss: logic errors, broken assumptions, unhandled state transitions, and places where code quietly drifts from its intent. |
| [**bug-echo**](https://github.com/Terryc21/bug-echo) `v1.8.1` ⭐31 | After you fix a bug, finds and rates *other instances of the same pattern* — because the one you just fixed is rarely the only one. |

### ⚡ Work better with Claude Code

| Skill | What it does |
|-------|--------------|
| [**prompter**](https://github.com/Terryc21/prompter) `v1.6.0` ⭐50 | Rewrites your prompt for clarity, typos, and actionability — but only when it would actually help, and it shows you the rewrite first. Preserves your voice; holds back on prompts that are already clear. |
| [**unforget**](https://github.com/Terryc21/unforget) `v2.16.0` ⭐41 | A single source of truth for deferred work, in one `UNFORGET.md` per project. Solves the failure mode where punted work gets logged in five places and then nobody can find it at release time. |
| [**skill-reviewer**](https://github.com/Terryc21/skill-reviewer) `v0.4.0` ⭐58 | Candid, structured reviews of Claude Code skills before you publish — discoverability, safety, architecture, parseability — with `file:line` citations instead of vague praise. |
| [**tutorial-creator**](https://github.com/Terryc21/tutorial-creator) `v2.1.2` ⭐50 | Generates annotated code-reading tutorials from *your own* codebase, tracks the concepts you've learned, and turns them into shareable teaching artifacts. |
| [**crew-chief**](https://github.com/Terryc21/crew-chief) `v1.0.3` ⭐8 | Turns one Claude Code session into a coordinator that starts your other sessions, keeps a record of each, checks what they report, and brings every question and approval to you in one place. |
| [**carry-on**](https://github.com/Terryc21/carry-on) `v0.2.1` ⭐3 | Hands a coding session off without leaving work behind: measures what is still open, checks that each item is recorded somewhere durable, then writes the handoff note. Never commits, pushes or deletes. |
| [**one-star-risk**](https://github.com/Terryc21/one-star-risk) `v0.1.1` ⭐2 | Sorts your known issues by how much each could cost you an App Store rating, with a one-sentence reason for every tag so you can overrule it. |
| [**inspect-before-install**](https://github.com/Terryc21/inspect-before-install) | Audits a third-party repo before you run its install command: clones it in isolation, reads every script and agent-instruction file, and reports malicious code and dangerous-by-design behavior separately. |
| [**lexicon**](https://github.com/Terryc21/lexicon) | Catches unfamiliar terms from a session, file or web page and saves each in a subject glossary with a definition, a simple example and a use case. |
| [**shelf-life**](https://github.com/Terryc21/shelf-life) | Before you start a big plan, reviews your CLAUDE.md files, memory, ledgers, notes and hooks against it and tells you which rules will get in the way, including requirements whose only copy is about to be cleaned up. |

---

## 📦 Install

Each skill installs independently. Add its marketplace, then install:

```bash
# Example: workflow-audit
/plugin marketplace add Terryc21/workflow-audit
/plugin install workflow-audit@workflow-audit
```

Swap `workflow-audit` for any skill above (`time-bomb`, `prompter`, `unforget`, etc.). A few newer skills (such as shelf-life) install by cloning into `~/.claude/skills/`; each repo's README has its exact steps. Several are also under review for the [official community marketplace](https://github.com/anthropics/claude-plugins-community) — once approved, they'll install as `<name>@claude-community`.

---

## 🗄️ Retired

These repos are archived and no longer updated. They stay up so old links keep working.

| Repo | Status |
|------|--------|
| [radar-suite](https://github.com/Terryc21/radar-suite) | Retired December 2026. Its audits moved to [**time-bomb**](https://github.com/Terryc21/time-bomb) and [**ui-enhancer**](https://github.com/Terryc21/ui-enhancer). |
| [sitrep](https://github.com/Terryc21/sitrep) | Archived. |
| [data-model-radar](https://github.com/Terryc21/data-model-radar) | Archived. |
| [capstone-radar](https://github.com/Terryc21/capstone-radar) | Archived. |

---

## ☕ About

If a skill catches a real bug or saves you a release, [a coffee](https://buymeacoffee.com/stuffolio) is appreciated — but an issue report about what worked or didn't is worth more.

- 🌐 [stuffolio.app](https://stuffolio.app)
- 📦 All skills are Apache 2.0 or MIT licensed
