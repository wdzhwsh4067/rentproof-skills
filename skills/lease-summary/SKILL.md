---
name: lease-summary
description: Summarize residential leases in plain English, extracting rent, term, deposits, fees, utilities, notice periods, maintenance duties, guest rules, pet rules, renewal, termination, and renter questions. Not legal advice.
version: 0.1.0
---

# Lease Summary

Use this skill to help renters understand paperwork before signing or acting.

## Workflow

1. Extract parties, property, lease term, rent, deposit, fees, utilities, and due
   dates.
2. Summarize obligations: renter, landlord, maintenance, notice, guests, pets,
   parking, sublease, early termination, renewal, late fees.
3. Flag practical questions, unclear clauses, and deadlines.
4. Avoid legal conclusions. Suggest questions for local tenant resources or a
   licensed attorney when stakes are high.

## Output format

Return `Plain-English summary`, `Money and deadlines`, `Renter obligations`,
`Landlord obligations`, `Questions before signing`, and `High-risk clauses`.

