# rentproof-skills

rentproof-skills 是面向租房用户的 paperwork assistant，帮助理解 lease、记录搬入搬出证据、写 landlord 邮件、准备维修请求和押金争议材料。它不是法律工具，而是实用文件助手。 欢迎大家 star 这个仓库，也欢迎 fork、提 issue 或提交 PR 一起完善。

rentproof-skills helps renters organize lease obligations, move-in and move-out evidence, landlord communication, repair requests, rent-increase questions, and security-deposit dispute packets. It is a practical renter paperwork assistant, not legal advice. If this repository helps you, please star it, follow the maintainer on GitHub, and open issues for workflows you want to see next.

---

## Installation

`rentproof-skills` is a repository of reusable instruction bundles centred on `SKILL.md`.
Each `skills/<topic>` directory is one installable unit. Copy the whole folder, not
only `SKILL.md`, because future versions may include `references/`, assets, scripts,
or README context.

### 1. Codex

Codex can use these folders directly as local skills. This is the simplest installation path.

**Clone the repo**

```bash
git clone https://github.com/wdzhwsh4067/rentproof-skills.git
cd rentproof-skills
```

**Install one skill**

```bash
mkdir -p ~/.codex/skills
cp -R skills/landlord-email-writer ~/.codex/skills/
```

**Install all current skills**

```bash
mkdir -p ~/.codex/skills
for d in skills/*; do
  cp -R "$d" ~/.codex/skills/
done
```

**Update after pulling new changes**

```bash
git pull
for d in skills/*; do
  cp -R "$d" ~/.codex/skills/
done
```

**Finish**

- Restart Codex so newly added skills are picked up.
- Then ask naturally, for example: `Summarize this lease and flag questions before I sign.` or `Build a security deposit dispute packet from these photos and emails.`

If you prefer not to use the terminal, copying the `skills/<topic>` folder(s) into
`~/.codex/skills/` manually works as well.

### 2. Claude Code

**Primary method: Plugin marketplace installation**

After this repository is published as a Claude Code plugin marketplace, installation can be done with:

```bash
# Add the marketplace (one-time)
/plugin marketplace add https://github.com/wdzhwsh4067/rentproof-skills

# Install the plugin
/plugin install rentproof-skills

# Reload to apply
/reload-plugins
```

All skills in this pack are available automatically after reload.

**Alternative: subagent wrapper**

If you prefer manual control over individual skills, create a user-level subagent:

```bash
mkdir -p ~/.claude/agents
cp skills/landlord-email-writer/SKILL.md ~/.claude/agents/landlord-email-writer.md
```

Then open `~/.claude/agents/landlord-email-writer.md` and make sure the frontmatter is valid
for Claude Code subagents:

```yaml
---
name: landlord-email-writer
description: Draft calm, documented emails to landlords or property managers for notices, questions, lease clarifications, deposit follow-up, access scheduling, noise issues, and written confirmations.
---
```

After that, start a new Claude Code session or open `/agents`, and invoke it naturally or explicitly:

```text
Use the landlord-email-writer subagent to help with my workflow.
```

If you prefer commands instead of subagents, create a project or user command under
`.claude/commands/` or `~/.claude/commands/` and paste or adapt the corresponding
`SKILL.md` content there.

Official Claude Code docs:

- [Subagents](https://docs.anthropic.com/en/docs/claude-code/sub-agents)
- [Slash commands](https://docs.anthropic.com/en/docs/claude-code/slash-commands)

### 3. Other agents or manual use

If your agent supports reusable prompt files, system prompts, or agent profiles, the minimum
portable unit is the skill directory itself:

```text
skills/<topic>/
└── SKILL.md
```

In that case:

1. Copy the whole skill directory into your prompt library or project.
2. Preserve `SKILL.md` and any future `references/`, `assets/`, or `scripts/` files together.
3. Adapt the frontmatter and body to the target agent's native format if needed.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=wdzhwsh4067/rentproof-skills&type=Date&cache_bust=2026-05-15T20)](https://star-history.com/#wdzhwsh4067/rentproof-skills&Date)


## Skill index

| Skill | Status | Purpose | Trigger keywords |
|-------|--------|---------|-----------------|
| [`landlord-email-writer`](skills/landlord-email-writer/SKILL.md) | Beta | Draft calm, documented emails to landlords or property managers for notices, questions, lease clarifications, deposit follow-up, access scheduling, noise issues, and written confirmations | "landlord-email-writer", "landlord email writer", "landlord" |
| [`lease-summary`](skills/lease-summary/SKILL.md) | Beta | Summarize residential leases in plain English, extracting rent, term, deposits, fees, utilities, notice periods, maintenance duties, guest rules, pet rules, renewal, termination, and renter questions. Not legal advice | "lease-summary", "lease summary", "lease" |
| [`move-in-checklist`](skills/move-in-checklist/SKILL.md) | Beta | Create move-in documentation checklists for renters, including photos, videos, condition notes, meter readings, keys, appliances, utilities, smoke detectors, pests, and landlord notification templates | "move-in-checklist", "move in checklist", "move" |
| [`move-out-checklist`](skills/move-out-checklist/SKILL.md) | Beta | Create move-out plans for renters, including notice, cleaning, repairs, photo evidence, key return, forwarding address, final walkthrough, utility shutdown, and deposit follow-up | "move-out-checklist", "move out checklist", "move" |
| [`rent-increase-review`](skills/rent-increase-review/SKILL.md) | Beta | Review rent increase notices as renter paperwork, extracting amount, percentage, effective date, notice period, lease renewal terms, comparison questions, negotiation options, and evidence to gather. Not legal advice | "rent-increase-review", "rent increase review", "rent" |
| [`repair-request-writer`](skills/repair-request-writer/SKILL.md) | Beta | Write maintenance and repair requests for rental housing, including issue description, severity, access windows, photo evidence, safety concerns, prior requests, and follow-up language | "repair-request-writer", "repair request writer", "repair" |
| [`security-deposit-packet`](skills/security-deposit-packet/SKILL.md) | Beta | Organize renter evidence for security deposit disputes, including lease terms, move-in/out photos, repair receipts, cleaning proof, landlord communications, itemized deductions, timeline, and a calm demand letter. Not legal advice | "security-deposit-packet", "security deposit packet", "security" |

> **Adding a new skill?** Create a new `skills/<topic>/SKILL.md`, keep the frontmatter clear, and add a row to the index above.

---

## landlord-email-writer

**What it does** — Draft calm, documented emails to landlords or property managers for notices, questions, lease clarifications, deposit follow-up, access scheduling, noise issues, and written confirmations.

**Key workflow**

- Identify purpose, facts, desired action, deadline, and attachments.
- Keep tone calm, specific, and record-friendly.
- Include dates, unit, request, evidence, and requested confirmation.
- Avoid threats unless user explicitly asks for escalation language.
- Provide short, firm, and very polite variants when helpful.

**Primary output** — Return `Email draft`, `Subject line`, `Attachment checklist`, and `Follow-up version`.

**Reference files**

```text
skills/landlord-email-writer/
└── SKILL.md
```
---

## lease-summary

**What it does** — Summarize residential leases in plain English, extracting rent, term, deposits, fees, utilities, notice periods, maintenance duties, guest rules, pet rules, renewal, termination, and renter questions. Not legal advice.

**Key workflow**

- Extract parties, property, lease term, rent, deposit, fees, utilities, and due dates.
- Summarize obligations: renter, landlord, maintenance, notice, guests, pets, parking, sublease, early termination, renewal, late fees.
- Flag practical questions, unclear clauses, and deadlines.
- Avoid legal conclusions. Suggest questions for local tenant resources or a licensed attorney when stakes are high.

**Primary output** — Return `Plain-English summary`, `Money and deadlines`, `Renter obligations`, `Landlord obligations`, `Questions before signing`, and `High-risk clauses`.

**Reference files**

```text
skills/lease-summary/
└── SKILL.md
```
---

## move-in-checklist

**What it does** — Create move-in documentation checklists for renters, including photos, videos, condition notes, meter readings, keys, appliances, utilities, smoke detectors, pests, and landlord notification templates.

**Key workflow**

- Build room-by-room photo and video checklist.
- Record condition: floors, walls, ceilings, windows, doors, locks, appliances, plumbing, HVAC, outlets, pests, smells, stains, safety devices.
- Capture timestamps, meter readings, keys/fobs, mailbox, parking, and move-in inspection forms.
- Draft a landlord email attaching the condition report.

**Primary output** — Return `Room checklist`, `Evidence naming convention`, `Condition report`, `Landlord email`, and `Follow-up reminders`.

**Reference files**

```text
skills/move-in-checklist/
└── SKILL.md
```
---

## move-out-checklist

**What it does** — Create move-out plans for renters, including notice, cleaning, repairs, photo evidence, key return, forwarding address, final walkthrough, utility shutdown, and deposit follow-up.

**Key workflow**

- Confirm move-out date, notice requirements, lease obligations, and forwarding address.
- Build cleaning and minor-repair checklist.
- Create photo/video plan matching move-in evidence.
- Prepare key return and walkthrough documentation.
- Schedule deposit follow-up based on local rules supplied by the user.

**Primary output** — Return `Timeline`, `Cleaning checklist`, `Evidence checklist`, `Landlord message`, and `Deposit follow-up plan`.

**Reference files**

```text
skills/move-out-checklist/
└── SKILL.md
```
---

## rent-increase-review

**What it does** — Review rent increase notices as renter paperwork, extracting amount, percentage, effective date, notice period, lease renewal terms, comparison questions, negotiation options, and evidence to gather. Not legal advice.

**Key workflow**

- Extract current rent, new rent, increase amount, percentage, effective date, lease term, and notice date.
- Compare with lease renewal language and market data supplied by the user.
- Prepare questions for landlord/property manager.
- Draft negotiation message: renewal term, lower increase, repairs, concessions, parking, fees, or move-out flexibility.

**Primary output** — Return `Increase summary`, `Deadline table`, `Questions`, `Negotiation options`, and `Message draft`.

**Reference files**

```text
skills/rent-increase-review/
└── SKILL.md
```
---

## repair-request-writer

**What it does** — Write maintenance and repair requests for rental housing, including issue description, severity, access windows, photo evidence, safety concerns, prior requests, and follow-up language.

**Key workflow**

- Capture issue, location, first noticed date, severity, safety risk, photos, and prior communication.
- Classify urgency: emergency, habitability/safety, important, routine.
- Draft a request with access windows and confirmation ask.
- Create follow-up language if no response.

**Primary output** — Return `Repair summary`, `Email/message`, `Evidence checklist`, `Access note`, and `Follow-up schedule`.

**Reference files**

```text
skills/repair-request-writer/
└── SKILL.md
```
---

## security-deposit-packet

**What it does** — Organize renter evidence for security deposit disputes, including lease terms, move-in/out photos, repair receipts, cleaning proof, landlord communications, itemized deductions, timeline, and a calm demand letter. Not legal advice.

**Key workflow**

- Create timeline: lease start, move-in evidence, repair requests, notice, move-out, key return, deposit statement, deduction date.
- Match each disputed deduction to evidence.
- Separate strong evidence from weak or missing evidence.
- Draft a concise demand letter requesting return of specific amount.
- Prepare a small-claims or tenant-resource packet only as paperwork organization, not legal advice.

**Primary output** — Return `Timeline`, `Deduction-by-deduction table`, `Evidence index`, `Demand letter`, and `Questions for local tenant help`.

**Reference files**

```text
skills/security-deposit-packet/
└── SKILL.md
```
---

## Shared design principles

All skills in this collection follow these rules:

1. **Output-first** — every skill should produce a message, checklist, memo, script, audit, or decision artifact the user can use immediately.
2. **Evidence-grounded** — do not invent facts, documents, claims, numbers, policies, prices, citations, or legal/financial conclusions.
3. **Workflow-specific** — each skill focuses on one concrete job instead of becoming a generic assistant.
4. **Portable by design** — every skill is self-contained in its own directory and can be copied independently.
5. **Safe boundaries** — regulated areas include clear reminders to verify with qualified professionals or primary sources.

## Adding a new skill

To add a skill to this collection:

**1. Create a directory**

```text
skills/<new-skill-name>/
```

**2. Add the required file**

| File | Required | Purpose |
|------|----------|---------|
| `SKILL.md` | Yes | Frontmatter (`name`, `description`) plus workflow rules loaded by the agent |
| `references/*.md` | Optional | Longer rule files, examples, policies, templates, or checklists |
| `scripts/*` | Optional | Deterministic tools for repeatable file or data operations |

**3. Frontmatter template**

```yaml
---
name: <new-skill-name>
description: One-sentence description of what the skill does, when to trigger it, and what it returns.
version: 0.1.0
---
```

**4. Update this README**

Add a row to the [Skill index](#skill-index) table and, if useful, add a short section describing the new skill.

**5. Status labels**

| Label | Meaning |
|-------|---------|
| `Draft` | Rules defined; not yet tested on realistic examples |
| `Beta` | Tested on examples; edge cases may remain |
| `Stable` | Validated on real workflows; rules are settled |
