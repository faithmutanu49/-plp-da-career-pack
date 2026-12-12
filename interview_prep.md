# Interview Preparation

Prepared for Junior Data Analyst interviews. Part 1 has five technical answers. Part 2 has two STAR stories.

---

## Part 1: Technical questions

### 1. What is a LEFT JOIN, and when would you use it?

A LEFT JOIN returns **every row from the left table** plus the matching rows from the right table. Where there is no match, the right-hand columns are `NULL`.

I use it when I must keep all records from the main table even if related data is missing. For example, to list every customer and their orders, including customers who have never ordered:

```sql
SELECT c.customer_id, c.name, o.order_id
FROM customers AS c
LEFT JOIN orders AS o
  ON o.customer_id = c.customer_id;
```

To find only customers with **no** orders, I add `WHERE o.order_id IS NULL`.

**Pitfall:** a filter on the right table in the `WHERE` clause removes the `NULL` rows and turns the query into an INNER JOIN. Conditions on the right table belong in the `ON` clause.

### 2. How do you handle missing data?

I never fill gaps blindly. My steps are:

1. **Measure it.** In pandas I run `df.isna().mean()` to see the share missing per column.
2. **Ask why it is missing.** Is it random, related to other columns, or related to the missing value itself? The cause decides the fix.
3. **Choose a method:**
   - Drop rows when very few are missing and the loss is random.
   - Drop a column when most of its values are missing and it adds little.
   - Impute with the **median** for skewed numbers, the **mode** for categories, or a group-level value (for example, the median per region).
   - Add a "was missing" flag column when the missingness itself may carry information.
4. **Document it.** I record what I did and how many rows it affected, and I check that the result does not change if I use a different method.

### 3. Mean versus median: when do you use each?

- The **mean** is the arithmetic average. It uses every value, so it is **pulled by outliers**.
- The **median** is the middle value. It is **robust to outliers** and skew.

Example with five monthly incomes (KES): 20,000, 25,000, 30,000, 35,000 and 400,000.
The mean is 102,000, which describes none of them well. The median is 30,000, which reflects a typical person.

I use the **median for skewed data** such as incomes, transaction amounts and waiting times. I use the **mean for roughly symmetric data**, or when totals matter. When the two differ a lot, I report both and say why.

### 4. What does a p-value mean?

A p-value is the probability of seeing a result **at least as extreme as the one observed, assuming the null hypothesis is true**.

- A small p-value (commonly below 0.05) means the data would be unusual if there were no real effect, so we reject the null hypothesis.
- It is **not** the probability that the null hypothesis is true.
- It does **not** measure the size or importance of an effect.

In an A/B test I therefore report the p-value together with the **effect size and a confidence interval**. A tiny p-value on a trivial difference can be statistically significant but practically useless.

### 5. Sales dropped suddenly. How would you investigate?

I work from "is it real?" towards "why?":

1. **Check the data first.** Look for pipeline failures, missing days, duplicates or a changed definition. Many "drops" are data problems.
2. **Size and date the drop.** Compare with the previous period and the same period last year, so seasonality is not mistaken for a problem.
3. **Break sales into parts:** sales = visitors × conversion rate × average order value. Find which part moved.
4. **Segment the drop** by product, region, channel, device and customer type. A drop concentrated in one segment points to a cause.
5. **List possible causes:** a price change, stock-outs, a website or app release, a payment outage (for example M-Pesa), a campaign ending, a competitor, or an external event.
6. **Test each hypothesis** against the data and rule causes in or out.
7. **Report** the cause, the size of the impact, and a recommended action, with the evidence.

A starting query for the weekly trend (SQLite):

```sql
WITH weekly AS (
  SELECT strftime('%Y-%W', order_date) AS week,
         SUM(amount)                    AS revenue
  FROM orders
  GROUP BY week
)
SELECT week,
       revenue,
       LAG(revenue) OVER (ORDER BY week) AS prev_week,
       ROUND(100.0 * (revenue - LAG(revenue) OVER (ORDER BY week))
             / LAG(revenue) OVER (ORDER BY week), 1) AS pct_change
FROM weekly;
```

---

## Part 2: Behavioural questions (STAR)

> **Before the interview:** these stories are drafted from the facts I have. Edit every detail in square brackets so it matches what actually happened. Interviewers probe for specifics, so use real names, numbers and dates.

### Story 1: Resolving a team disagreement over money at a hackathon

*Question: Tell me about a time you handled a conflict in a team.*

- **Situation:** During a hackathon, my team of [number] was building [a health app for postpartum haemorrhage awareness]. Near the deadline, members disagreed on how the money [prize / budget, confirm which] should be shared. The argument was taking time away from finishing the project.
- **Task:** I wanted to settle the disagreement quickly and fairly so the team could return to the work and submit on time.
- **Action:** I [asked each person to explain their view without interruption, so everyone felt heard]. I then [suggested that we agree on a clear, fair basis for the split, such as each person's contribution and role] and [wrote down what we agreed so nobody had to rely on memory]. I also [suggested we pause the money discussion until after submission, if that is what happened].
- **Result:** The team [agreed on the split] and [returned to the project and submitted on time]. [Add any real outcome: placement, feedback from judges, or how the team worked together afterwards.] I learned that agreeing on a fair process early prevents conflict over outcomes later.

### Story 2: Finding a critical data-quality issue in my capstone

*Question: Tell me about a time you found a problem and took ownership of fixing it.*

- **Situation:** In my PLP capstone, I was preparing a dataset for analysis and an A/B test. Before running any test, I checked the data and found a critical data-quality issue [describe it: for example duplicated records, missing values or inconsistent entries].
- **Task:** I had to find out how big the problem was and fix it, because any result built on bad data would be misleading.
- **Action:** I [quantified the issue: [X]% of [N] records affected]. I documented it, cleaned the data in Python, and loaded the clean data into a **SQLite database**. I then wrote SQL queries, including a CTE, a window function and joins, to check the results, and ran the A/B test on the cleaned data.
- **Result:** The analysis rested on reliable data and the A/B test was interpreted correctly. I documented the steps in the README, so anyone can regenerate the data and rerun the notebook. [Add the real number: how the cleaning changed the result.] I now always check data quality before analysis.
