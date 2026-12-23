---
title: "Fixing Reconciliation Bugs in NeuroSpend's Expense Analytics"
date: "2026-09-13"
description: "Debugging why NeuroSpend's category chart added up to more than total spending in Go and PostgreSQL: multi-category joins, transfer exclusions, sign conventions, and separating cash balance from net worth."
author: "Pranav Nedungadi"
tags: ["Go", "PostgreSQL", "Finance", "Data Modeling"]
---

# Fixing Reconciliation Bugs in NeuroSpend's Expense Analytics

[NeuroSpend](https://neurospend.vercel.app) is my personal expense manager, written in Go (Gin + pgx) on PostgreSQL. It parses Axis, SBI, and HDFC statements, categorizes transactions, and renders a household spending dashboard.

After using it on real statements for a few months, I noticed the category breakdown added up to more money than the total spending card for the exact same date range. In a finance app, two widgets showing the same period have to match to the rupee, otherwise you stop trusting all the numbers.

Tracing the mismatch turned up four separate bugs spread across SQL queries, repository filters, and a statement parser:

1. Joining transactions to categories multiplied amounts whenever a transaction had more than one category.
2. Summary, monthly, and category queries each had slightly different filters for transfers and investment accounts.
3. Debit/credit signs were inverted in different places, and one custom parser had them backwards at ingestion.
4. An endpoint labeled "net worth" was actually computing a running cash balance.

## Multi-category joins were double-counting amounts

A transaction in NeuroSpend can have multiple categories. If a single ₹1,000 debit is tagged with both `Groceries` and `Household supplies`, the join table holds two rows:

| Transaction | Category | Transaction amount |
| --- | --- | ---: |
| T1 | Groceries | ₹1,000 |
| T1 | Household supplies | ₹1,000 |

Summing `t.amount` directly after joining `transaction_categories` gives ₹2,000. `SELECT DISTINCT` across the joined rows does nothing because the category IDs differ, and `SUM(DISTINCT t.amount)` breaks as soon as two separate transactions happen to cost the same amount.

The problem is that the row grain changed from one row per transaction to one row per `(transaction, category)` pair. Before summing by category, each transaction's amount has to be split across its categories so the parts add back up to the original total:

```text
sum(category allocations) + unallocated remainder = transaction amount
```

Until NeuroSpend supports user-specified split amounts, an equal split across assigned categories satisfies that rule:

```sql
WITH allocated AS (
    SELECT
        t.id,
        tc.category_id,
        t.amount::numeric
            / COUNT(*) OVER (PARTITION BY t.id) AS category_amount
    FROM eligible_transactions t
    JOIN transaction_categories tc ON tc.transaction_id = t.id
)
SELECT category_id, SUM(category_amount)
FROM allocated
GROUP BY category_id;
```

Two details matter in practice. First, transactions with no categories need an explicit `Uncategorized` bucket via a `LEFT JOIN` if they are included in the total spending summary, otherwise the category sum falls short by whatever is untagged. Second, rounding has to happen in minor units (paise) with a single rule instead of rounding each split independently.

```mermaid
flowchart TD
    T[Household transactions] --> S[Shared eligibility filter]
    S --> A[Split amount across assigned categories]
    A --> C[Category breakdown]
    S --> M[Spending summary + monthly totals]
    C --> R[Totals match for the same period]
    M --> R
```

## One household scope for every analytics query

Even after fixing the join grain, the summary card and category chart still disagreed on months with internal transfers or investment activity. Each endpoint had grown its own `WHERE` clause over time.

Moving ₹10,000 from a savings account to a checking account creates a debit in one statement and a credit in the other. Neither leg is household spending or income. Investment-account activity also does not belong in household expense totals.

I moved household eligibility into a single query builder in the analytics repository and reused it across summary, monthly trend, and category endpoints. It filters out soft-deleted rows, investment accounts, and any transaction carrying a transfer category.

For excluding transfer-tagged transactions, `NOT EXISTS` against `transaction_categories` worked cleanly: it checks membership without duplicating rows the way a `LEFT JOIN` would.

## Standardizing sign conventions

In PostgreSQL, bank and credit-card debits are stored as positive numbers and inflows/refunds as negative numbers. The UI, however, displays spending and income as positive numbers with `net_flow = income - spending`.

I kept storage debit-positive and confined the sign flip to the API boundary. The summary endpoint converts spending and income to positive figures, while category totals stay signed and additive so refunds reduce a category's net spend instead of disappearing or getting forced positive. Spending-only charts read from an expense-filtered view built on top of that contract.

While checking mismatched months, I also found reversed signs in one of the custom credit/debit statement parsers. Fixing the query layer cannot repair rows that were ingested with the wrong direction, so fixing the parser and re-checking the ingested rows had to happen first.

## Separating cash balance from net worth

NeuroSpend also had an endpoint called net worth that summed historical cash movements from an opening balance. That produces a historical cash balance, not net worth, because investment holdings change with market valuation rather than just cash inflows.

I renamed the endpoint to cash balance and excluded investment ledgers from that series. Investment orders needed similar separation: switching between two mutual funds creates a redemption and a purchase in the fund order log, neither of which moves cash into or out of a bank account. Treating internal switches as external cash flows distorts return calculations.

## Regression tests

The test cases that caught these bugs were all small:

- one ₹1,000 transaction tagged with two categories
- two separate transactions on the same day with identical amounts
- an internal account transfer
- an uncategorized debit
- a partial refund in an existing expense category

Keeping those five cases in the repository test suite verifies that summary, monthly, and category endpoints keep agreeing whenever a new filter or chart gets added.
