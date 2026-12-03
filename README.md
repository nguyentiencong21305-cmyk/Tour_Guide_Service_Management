# Tour Guide Service Management (MySQL)

Midterm project for **Database System Management**, Faculty of Data Science and Artificial Intelligence, National Economics University (NEU), Hanoi. Assignment 10.

A relational database for a company that organises private guided trips: guides grouped by operating region, trip schedules, completion reports (confirmed guide fees) and the payments actually received.

**Group 12 (BA65):** Nguyễn Tiến Công, Trần Trung Kiên, Nguyễn Tuấn Sỹ, Nguyễn Thiện Toàn
**Instructor:** PhD. Tran Duc Minh

## Requirements

- MySQL 8.0.16 or later (CHECK constraints are enforced). Tested on MySQL 8.0.46 with `STRICT_TRANS_TABLES` and `ONLY_FULL_GROUP_BY`.
- MySQL Workbench or the `mysql` client. `schema.sql` contains a trigger that uses `DELIMITER`, so do not paste it into tools that do not support it.

## How to run

Run the scripts **in this order** on a fresh server. `schema.sql` drops and recreates `tour_guide_mini`, so everything can be rerun from the start.

```bash
mysql -u root -p < schema.sql
mysql -u root -p < seed.sql
mysql -u root -p < queries.sql
mysql -u root -p < views.sql
```

In MySQL Workbench: open each file with **File → Open SQL Script**, then run it with the first lightning-bolt button.

## Files

| File | Purpose |
|------|---------|
| `schema.sql` | Creates the database, six InnoDB tables, keys, constraints and a `BEFORE INSERT` trigger on `payments` |
| `seed.sql` | Loads fictional sample data and runs five integrity checks (each returns `OK` / `FAIL` with a violation count) |
| `queries.sql` | Ten independent queries (JOIN, LEFT JOIN, GROUP BY, HAVING) |
| `views.sql` | Three views: `v_detail`, `v_group_summary`, `v_debt` |
| `docs/` | Midterm report (PDF) with design, validation results and query outputs |

## Data model

```
regions 1─N guides 1─N trips N─1 customers
                         │
                         ├─ 1─0..1 trip_reports   (UNIQUE trip_id)
                         └─ 1─N    payments
```

| Table | Primary key | Other fields |
|-------|-------------|--------------|
| `regions` | `region_id` | `name` |
| `guides` | `guide_id` | `full_name`, `email`, `language`, `region_id` |
| `customers` | `customer_id` | `full_name`, `phone`, `email` |
| `trips` | `trip_id` | `customer_id`, `guide_id`, `departure_date`, `status`, `destination`, `participant_count` |
| `trip_reports` | `report_id` | `trip_id`, `finished_at`, `itinerary_summary`, `feedback`, `fee` |
| `payments` | `payment_id` | `trip_id`, `amount`, `payment_date`, `method` |

## Business rules

- Trip status is one of `Pending`, `Completed`, `Cancelled`. Only `Completed` trips have a report, and each has exactly one.
- `participant_count > 0`, `fee >= 0` (a zero fee is valid), `amount > 0`.
- Payment method is `Cash`, `BankTransfer` or `Card`. A trip can be paid in several instalments.
- A payment is accepted only for a trip with a confirmed fee, and total payments may not exceed that fee (enforced by the trigger and re-checked in `seed.sql`).
- Outstanding balance = confirmed fees − payments received.

## Design notes

- **Fee vs. payment.** A fee is what the customer owes for a completed trip; a payment is money actually received on a date. Keeping them separate supports instalments and unpaid trips.
- **No double counting.** `v_debt` sums payments per `trip_id` first, then joins to fees, so a trip with several payments never counts its fee twice.
- **Zero rows kept.** Queries and views that must show empty groups (regions with no trips, customers with no payments, guides with no trips) start from the parent table and put date filters in the `ON` clause of the `LEFT JOIN`.
- **Same-name customers.** Customers 1 and 10 are both named Nguyễn Văn An; every result includes the ID so they stay distinguishable.
- All data is fictional. Monetary amounts are in Vietnamese đồng (VND).

## Sample data

| Table | Rows |
|-------|------|
| `regions` | 5 |
| `guides` | 6 |
| `customers` | 10 |
| `trips` | 17 (13 Completed, 2 Pending, 2 Cancelled) |
| `trip_reports` | 13 |
| `payments` | 13 |

Reconciliation: confirmed fees of VND 11,600,000 minus receipts of VND 10,600,000 leave VND 1,000,000 outstanding (customer 1: 300,000 on trip 1; customer 3: 700,000 on trip 6).
