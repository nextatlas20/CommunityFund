# Community Fund — Spring 2026 Eligibility Rules

The review cycle has a **$15,000 per-application funding cap**.

An application is classified as follows:

1. **Funded** when ALL of these are true:
   - `application.md` records a `Tax status` value of exactly `501(c)(3)`.
   - `application.md` records a `Project duration (months)` value of 12 or less.
   - The `Attachments` line includes both `board_resolution` and `letters_of_support`.
   - The sum of `amount_usd` in `budget.csv` is at most **$15,000**.
2. **Waitlisted** when the tax status, duration and attachment conditions above all pass,
   but the budget total is greater than **$15,000**.
3. **Declined** when any of the tax status, duration or attachment conditions fails
   (regardless of the budget total).

`Requested Amount` is the total of every `amount_usd` value in `budget.csv`, expressed in
whole US dollars.
