# META Scoring Rules

Deterministic rules for the 4-axis scan. Apply as lookup, not judgment. Each axis is capped at 5; flags accumulate score within the axis.

All country comparisons are case-insensitive string equality on a canonical lowercase form. "US" and "United States" are treated as equivalent; same for "UK"/"United Kingdom", "HK"/"Hong Kong".

Revenue bands ordered low → high:
`under-25k` < `25k-50k` < `50k-100k` < `100k-250k` < `250k-plus`

---

## Money (M) — Cap 5

### M1. Single Payment Rail Dependency — +1

**Trigger**: `paymentMethods.length === 1`

**Flag title**: Single Payment Rail Dependency

**Severity**: warning

**Description**: All revenue flows through one payment method. If that platform freezes or restricts the account, 100% of income stops. This is a single-point-of-failure pattern.

---

### M2. Entity-Income Country Mismatch — +1

**Trigger**: `entityCountry !== "none"` AND any element of `incomeCountries` is not equal to `entityCountry` AND `annualRevenue` is at or above `50k-100k`

**Flag title**: Entity-Income Country Mismatch

**Severity**: warning

**Description**: Income flows from countries where the entity is not registered. This pattern can create withholding tax obligations and transfer pricing questions.

---

### M3. No Entity Boundary for Income — +2

**Trigger**: `entityCountry === "none"` AND `incomeCountries.length > 0`

**Flag title**: No Entity Boundary for Income

**Severity**: critical

**Description**: Income flows directly to the individual with no entity boundary. Banks, payment processors, and tax authorities all see a person, not a structure.

---

### M4. Revenue Complexity Threshold — +1

**Trigger**: `annualRevenue` is at or above `100k-250k`

**Flag title**: Revenue Complexity Threshold

**Severity**: info

**Description**: Revenue above $100K increases structural scrutiny from banks and tax authorities. Documentation requirements scale with revenue.

---

## Entity (E) — Cap 5

### E1. No Legal Entity — +3

**Trigger**: `entityCountry === "none"`

**Flag title**: No Legal Entity

**Severity**: critical

**Description**: Operating without a legal entity means no liability boundary, no operating agreement, and no EIN separate from a personal tax ID. This is the single largest structural gap.

---

### E2. Entity-Residence Mismatch — +1

**Trigger**: `entityCountry !== "none"` AND `entityCountry !== residenceCountry`

**Flag title**: Entity-Residence Mismatch

**Severity**: warning

**Description**: The entity is registered in a different country than where the founder lives. This creates questions about effective management, permanent-establishment risk, and which jurisdiction's tax rules apply.

---

### E3. Entity-Income Jurisdiction Mismatch — +1

**Trigger**: `entityCountry !== "none"` AND `incomeCountries.length > 0` AND `entityCountry` is NOT in `incomeCountries`

**Flag title**: Entity-Income Jurisdiction Mismatch

**Severity**: warning

**Description**: The entity is not registered in any of the countries where income is earned. The income path does not match the entity map.

---

## Tax (T) — Cap 5

### T1. Citizenship-Residence Mismatch — +1

**Trigger**: `citizenships.length > 0` AND no element of `citizenships` equals `residenceCountry` (case-insensitive)

**Flag title**: Citizenship-Residence Mismatch

**Severity**: warning

**Description**: The founder is a citizen of a different country than where they reside. This can create dual tax obligations depending on each country's rules.

---

### T2. US Citizen Abroad — +2

**Trigger**: `citizenships` includes "US" or "United States" (case-insensitive) AND `residenceCountry` is NOT "US" / "United States"

**Flag title**: US Citizen Abroad — Citizenship-Based Taxation

**Severity**: critical

**Description**: US citizens are taxed on worldwide income regardless of where they live. This creates FBAR/FATCA obligations, foreign tax credit complexity, and potential double taxation.

---

### T3. Permanent Establishment Risk — +1

**Trigger**: `daysAbroad` is one of `30-90`, `90-183`, or `183-plus`

**Flag title**: Permanent Establishment Risk

**Severity**: `warning` if `daysAbroad` is `30-90` or `90-183`; `critical` if `183-plus`

**Description**: Spending {daysAbroad-band} in a country other than residence can trigger permanent establishment or tax residency claims in that country.

---

### T4. Multi-Jurisdiction Income Exposure — +1

**Trigger**: `incomeCountries.length >= 3`

**Flag title**: Multi-Jurisdiction Income Exposure

**Severity**: warning

**Description**: Income from {N} countries creates withholding tax, treaty eligibility, and reporting complexity across multiple tax authorities.

---

## Accountability (A) — Cap 5

### A1. No Documentation Framework — +1

**Trigger**: `entityCountry === "none"`

**Flag title**: No Documentation Framework

**Severity**: warning

**Description**: Without an entity, there is no operating agreement, no compliance calendar, and no standard documentation framework. The evidence trail is ad hoc.

---

### A2. Significant Revenue Without Entity Structure — +2

**Trigger**: `entityCountry === "none"` AND `annualRevenue` is at or above `50k-100k`

**Flag title**: Significant Revenue Without Entity Structure

**Severity**: critical

**Description**: Revenue above $50K flowing through personal accounts without an entity creates audit risk and makes it difficult to demonstrate legitimate business operations.

---

### A3. FBAR Reporting Obligation Likely — +1

**Trigger**: `citizenships` includes "US" / "United States" AND `residenceCountry` is NOT "US" / "United States"

**Flag title**: FBAR Reporting Obligation Likely

**Severity**: warning

**Description**: US citizens living abroad often have foreign financial accounts that trigger FBAR reporting. The penalty for non-filing can exceed the account balance.

---

### A4. Potential Narrative Inconsistency — +1

**Trigger**: `entityCountry !== "none"` AND `incomeCountries.length > 1` AND not every element of `incomeCountries` equals `entityCountry`

**Flag title**: Potential Narrative Inconsistency

**Severity**: info

**Description**: Income from multiple countries through a single entity can create different stories for different authorities — the bank, the CPA, and the tax authority may each see a different picture.

---

## Risk Level Bands (from total score 0-20)

| Total Score | Risk Level |
|-------------|------------|
| 0-4 | Low |
| 5-8 | Moderate |
| 9-12 | High |
| 13-20 | Critical |

---

## Implementation Notes

- Apply rules in the order listed. Order does not affect score (rules are independent), but consistent ordering aids reproducibility.
- After computing the raw axis score, cap at 5: `axisScore = min(rawScore, 5)`.
- A single underlying signal can trigger flags on multiple axes (e.g., `entityCountry === "none"` triggers M3 + E1 + A1 + potentially A2). This is intentional — the same structural fact has different consequences on different axes.
- Do not invent additional flags or thresholds. If you observe a pattern the rules do not cover, note it observationally in the output but do not assign it a score.

---

## Source

These rules mirror the deterministic free-tier scoring from Global Solo's production `risk-check-engine.ts` (v1, frozen 2026-05-12). The full paid diagnostic at https://www.globalsolo.global/diagnostic uses a richer 45-signal model (`signal-mapper-v2.ts` + `scoring-engine.ts`) plus cross-axis narrative analysis. The 7-question / 4-axis surface here is the maximum that can be expressed deterministically from minimal input.
