# 01 - Problem Statement

## The FlowDesk Q3 2023 Incident

FlowDesk is a B2B SaaS platform serving 420 active accounts across the UK market. In Q3 2023, 47 accounts cancelled their subscriptions in a single month; the worst churn event in the company's history.

Post-cancellation interviews with 19 of the churned accounts revealed a consistent pattern:

| Signal | Accounts showing it | Weeks before cancellation |
|--------|--------------------|-----------------------------|
| 3+ support tickets submitted | 14 of 19 | 4–8 weeks prior |
| Seat count reduced by 20%+ | 11 of 19 | 3–6 weeks prior |
| Full data export downloaded | 9 of 19 | 2–4 weeks prior |
| Login frequency dropped >50% | 16 of 19 | 6–10 weeks prior |

**The signals were present in the data, but there was no system watching them.**

Account managers were managing 40–60 accounts each. Without a systematic risk signal, they prioritised based on relationship intuition which meant high-value long-tenure accounts got attention while newer at-risk accounts went unnoticed until it was too late.

---

## The Business Case

Reducing monthly churn by 1 percentage point on a £2M ARR portfolio retains approximately £20,000/month in revenue. The cost of a weekly ML scoring run on AWS EKS is approximately £3–5.

**The ROI case is not close.**

Beyond revenue retention, the Q3 2023 incident had a secondary cost: the post-mortem revealed that account managers felt blindsided. They had no early warning system. Providing a weekly ranked risk list gives account managers a systematic starting point for their Monday morning outreach calls changing the conversation from reactive ("we're sorry you're leaving") to proactive ("we noticed some changes in your usage and wanted to check in").

---

## What the System Needed to Do

1. **Score all accounts weekly** : ranked by churn probability
2. **Explain each score** : account managers need to know *why* an account is flagged
3. **Use prediction language, not certainty language** : a score is a signal, not a verdict
4. **Be auditable** : every model version, every deployment, every prediction is traceable
5. **Not take automated action** : the system ranks and explains; humans decide and act

---

## What It Should NOT Do

This system is explicitly **not** designed to:
- Automatically send discount emails to flagged accounts
- Automatically cancel or modify subscriptions
- Make binding decisions about account relationships
- Replace account manager judgment about individual accounts

An account manager who knows a high-risk account just signed a new 3-year deal should override the model score. The model does not have that context.
