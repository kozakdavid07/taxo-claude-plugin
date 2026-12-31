---
name: calculate-tax
description: Estimate or compare taxes for a sole proprietor in Hungary (egyéni vállalkozó). Use when the user asks how much átalányadó, KATA, TB, SZJA or szocho they would pay, or whether KATA or átalányadó is better for them.
---

Estimate the tax with the Taxo tools. Do not calculate it from memory: rates and limits change every year.

1. Collect what the calculation needs. Use what the user already said and ask for the rest in one short message:
   - expected monthly revenue in forints
   - main job, side job (at least 36 hours of employment a week), full-time student or pensioner
   - what they do, because the expense ratio (költséghányad: 45%, 80% or 90%) depends on it
   - for KATA: whether the clients are individuals or companies, and whether at least half of the revenue comes from one company or from a current or recent employer
2. If the expense ratio is not clear, look it up with `search_tax_knowledge`, or ask. Do not assume 80%.
3. Choose the tool:
   - which one is better: `compare_taxation`
   - flat-rate tax only, with local business tax or a mid-year start: `calculate_flat_rate_tax`
   - KATA only: `calculate_kata`
4. Answer with the result first, then the main reason, then the assumptions that you used. If a tool returns a warning, such as a revenue limit, VAT or the single-client rule, include it.
5. Say that the result is an estimate and not tax advice. `compare_taxation` leaves out local business tax, so do not add its result to one from `calculate_flat_rate_tax`.

Benefits differ too: KATA in a side job gives no social security entitlement. Mention this when the user is choosing.

Reply in the user's language. In Hungarian, use the informal form (tegezés).
