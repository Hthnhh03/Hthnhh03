[← Back to Hà’s profile](https://github.com/Hthnhh03)

# Second Gift

**Data analytics** · Team project

Our team studied donor retention. **Which first-time donors are likely to give again within twelve months?** We compared predictive models and examined how much they relied on the year of the first gift.

## Defining the outcome

Consider two fictional donors. Each has made one gift. Neither has made a second gift by the date we extract the data.

![Donor A has 14 months of follow-up and no return within a year. Donor B has only two months of follow-up and ten months left.](../assets/observation-window.svg)

For **A**, the twelve-month window has closed. For **B**, ten months remain. Treating both outcomes as negative would make recent donors appear less likely to return simply because we observed them for less time.

<details>
<summary><strong>Try the classification in SQL</strong> · SQLite example</summary>

This example counts a second gift on the first anniversary as a return. The cut-off date is 1 May 2026. Gifts made after that date do not affect the classification. The dates are illustrative.

```sql
WITH sample(donor, first_gift, second_gift) AS (
    VALUES ('A', '2025-03-01', NULL),
           ('B', '2026-03-01', NULL),
           ('C', '2025-05-01', '2026-05-01')
),
snapshot AS (
    SELECT donor, second_gift,
           date(first_gift, '+1 year') AS anniversary,
           '2026-05-01' AS as_of
    FROM sample
)
SELECT donor,
       CASE
           WHEN second_gift <= as_of AND second_gift <= anniversary
               THEN 'Returned'
           WHEN as_of >= anniversary THEN 'No return'
           ELSE 'Pending'
       END AS outcome
FROM snapshot
ORDER BY donor;
```

| Donor | Expected outcome | Why |
| --- | --- | --- |
| A | No return | The full year has passed. |
| B | Pending | Only two months have passed. |
| C | Returned | The second gift was made on the anniversary. |

</details>

## What I’d check before using the predictions

1. Make sure every negative example has a full twelve months of follow-up.
2. Compare models with and without the year of the first gift. A year can capture changes in campaigns or in how data was collected.
3. Test on a later group of donors whose outcome window has closed.

A useful follow-up would be to test an outreach strategy with a comparison group. Predicting who is likely to give again and measuring who responds to outreach are two different questions.

<sub>The chart and SQL use fictional records. No client data or model results are shared here.</sub>
