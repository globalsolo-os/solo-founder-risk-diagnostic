# Solo Founder Risk Diagnostic

A free Claude Code skill that runs a 7-question structural risk scan for cross-border solo founders running US LLCs (or other entities) from outside the US.

Built and open-sourced by **[Global Solo](https://www.globalsolo.global)** — the vendor-neutral hub for cross-border solo founders.

---

## What It Does

Ask Claude any of:

- "Run a META risk scan on my structure."
- "I run a US LLC from outside the US — what's my structural risk?"
- "Scan my setup."

The skill walks through 7 questions (residence, citizenship, entity, income source, revenue, payment methods, days abroad), then returns a deterministic per-axis risk score across the **META framework**:

| Axis | What it scans |
|------|---------------|
| **M**oney | Payment rail concentration, entity/income mismatch, revenue complexity |
| **E**ntity | Presence/absence of entity, entity-residence match, entity-income jurisdiction match |
| **T**ax | Citizenship/residence mismatch, US-citizen-abroad exposure, PE risk, multi-jurisdiction income |
| **A**ccountability | Documentation framework, revenue-vs-structure gap, FBAR likelihood, narrative consistency |

Output: 0-5 per axis, 0-20 total, mapped to Low / Moderate / High / Critical risk level, with flagged patterns and plain-English descriptions.

The scoring is **deterministic** — same inputs always produce the same scores. No LLM judgment in the scoring layer.

---

## Free vs Paid

This skill is the **free tier**. It mirrors what's available at [globalsolo.global/tools/risk-check](https://www.globalsolo.global/tools/risk-check) — but packaged as a Claude Code skill so it runs natively inside your terminal / Claude desktop.

What's in the free skill:

- ✅ 7-question chat-style intake
- ✅ Per-axis 0-5 risk score
- ✅ Overall risk level (Low / Moderate / High / Critical)
- ✅ Flagged risk patterns with descriptions
- ✅ Articles to read for each pattern (linked to globalsolo.global)

What's in the paid [META Diagnostic ($99)](https://www.globalsolo.global/diagnostic):

- 💰 Cross-axis interaction narratives (e.g., "your high T + medium E combination means...")
- 💰 Vendor-routed remediation cards (specific banks, formation, EOR, tax services matched to your pattern)
- 💰 Downloadable branded PDF report
- 💰 7-day email follow-up sequence
- 💰 90 / 180-day re-check
- 💰 Richer 45-signal model (vs the 7-input free version)

No subscription. One-time $99.

---

## Install

### Option A — Project-level (preferred for one-off use)

```bash
# In your project's .claude/skills/ directory
mkdir -p .claude/skills/solo-founder-risk-diagnostic
curl -L https://github.com/globalsolo-os/solo-founder-risk-diagnostic/archive/main.tar.gz | \
  tar -xz --strip-components=1 -C .claude/skills/solo-founder-risk-diagnostic
```

### Option B — Global user-level

```bash
mkdir -p ~/.claude/skills/solo-founder-risk-diagnostic
curl -L https://github.com/globalsolo-os/solo-founder-risk-diagnostic/archive/main.tar.gz | \
  tar -xz --strip-components=1 -C ~/.claude/skills/solo-founder-risk-diagnostic
```

Then ask Claude: "Run a META risk scan on my setup."

---

## Example Output

```
# Structural Risk Scan — META Framework

**Overall Risk Level**: High
**Total Score**: 11

## Money (M) — Score: 3/5

**Entity-Income Country Mismatch**
Income flows from countries where the entity is not registered. This pattern
can create withholding tax obligations and transfer pricing questions.

**Revenue Complexity Threshold**
Revenue above $100K increases structural scrutiny from banks and tax
authorities. Documentation requirements scale with revenue.

## Entity (E) — Score: 1/5

**Entity-Residence Mismatch**
The entity is registered in a different country than where the founder lives.
This creates questions about effective management, permanent-establishment risk,
and which jurisdiction's tax rules apply.

## Tax (T) — Score: 4/5

**Permanent Establishment Risk** (critical)
Spending 183+ days in a country other than residence can trigger permanent
establishment or tax residency claims in that country.

**Multi-Jurisdiction Income Exposure**
Income from 3 countries creates withholding tax, treaty eligibility, and
reporting complexity across multiple tax authorities.

## Accountability (A) — Score: 3/5

**Potential Narrative Inconsistency**
Income from multiple countries through a single entity can create different
stories for different authorities — the bank, the CPA, and the tax authority
may each see a different picture.

---

This is a free, open-source risk pattern scan. It is not legal, tax, or
financial advice. [...]

For a personalized diagnostic with cross-axis interaction analysis, vendor-
routed remediation, and a downloadable report, see
https://www.globalsolo.global/diagnostic ($99, no subscription).
```

---

## What This Skill Will NOT Do

- ❌ Name specific banks, formation providers, EOR services, or tax software
- ❌ Give legal or tax advice
- ❌ Help fill out filing forms
- ❌ Tell you "you should do X" — every output is observational, not prescriptive

If you want any of that, see the [paid diagnostic](https://www.globalsolo.global/diagnostic) or speak with a licensed professional in the relevant jurisdiction.

---

## Boundary Integrity

This skill enforces the same boundary-integrity layer as Global Solo's production app: a fixed list of words (`should`, `must`, `recommend`, `consider`, `ensure`, `guarantee`, `will prevent`, `will avoid`, `will solve`, `is illegal`, `is compliant`, `is fraud`, `most people`, `typically`, `best practice`) is forbidden in output.

If you see the skill produce any of those words, please [open an issue](https://github.com/globalsolo-os/solo-founder-risk-diagnostic/issues) — that's a bug.

---

## Why Open Source

Global Solo's thesis: the *framework* (META) is most useful when it spreads freely. The *application* (personalized diagnosis with vendor routing and a branded report) is what we charge for.

Open-sourcing the deterministic scoring layer:

1. Lets any cross-border solo founder run a baseline scan without paying or signing up
2. Lets the framework get validated and improved by people running it on their own situations
3. Gives the Claude Code / AI agent ecosystem a structured risk-mapping primitive for the cross-border solo founder vertical
4. Forces us to keep the paid product genuinely additive — if open-source gets you to "I see my risks", the paid version has to get you to "I know exactly what to do about them"

---

## License

[CC-BY-NC-4.0](LICENSE) — free for non-commercial use, attribution required.

Commercial use (including bundling this skill into a paid product, or using it to generate affiliate revenue for someone other than Global Solo) requires a separate commercial license. Contact: jett@globalsolo.global.

---

## Contributing

The scoring rules are intentionally **frozen at v1** to maintain backward-compatibility. We accept:

- ✅ Bug reports on output (e.g., banned words slipping through, score miscalculations)
- ✅ Documentation improvements
- ✅ Translation contributions (the framework is English-first but country-neutral)

We do **not** accept:

- ❌ New scoring rules or thresholds (those go through the paid diagnostic's richer signal model first, then back-port if validated)
- ❌ Vendor-specific additions
- ❌ Forks that add affiliate links pointing elsewhere (this violates the license)

---

## Built By

[Global Solo](https://www.globalsolo.global) · Jett Fu · A US LLC operated from Hong Kong since 2019 · Vendor-neutral cross-border services hub for solo founders.

Other Global Solo tools:

- [Free Risk Check (web)](https://www.globalsolo.global/tools/risk-check)
- [Service comparisons](https://www.globalsolo.global/tools/compare) (banks, formation, EOR, tax)
- [Country-specific stack guides](https://www.globalsolo.global/for) (8 countries)
- [META Diagnostic ($99)](https://www.globalsolo.global/diagnostic)
