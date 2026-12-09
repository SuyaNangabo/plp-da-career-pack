# Interview Preparation

**Candidate:** Brenda Suya Nangabo | **Target role:** Junior Data Analyst

This file has my answers to five common technical questions and two behavioural stories written with the STAR method (Situation, Task, Action, Result). Each answer is meant to take 60 to 90 seconds to say.

---

## Part 1: Technical questions

### 1. Explain a LEFT JOIN.
A LEFT JOIN returns **every row from the left (first) table**, plus the matching rows from the right table. When a left-table row has no match, the right-table columns are filled with NULL. An INNER JOIN, by contrast, keeps only rows that match in both tables.

**Example from my work:** in my mobile-money agent project, I joined 600 transactions to the agent register on `agent_id`. Seven transactions came from agent AG099, which was not in the register. An INNER JOIN would have silently dropped them and understated the totals. I used a LEFT JOIN, kept them with the county labelled "Unknown", and checked that the row count was the same before and after the join.

```sql
SELECT t.txn_id, t.amount, a.county
FROM transactions t
LEFT JOIN agents a ON t.agent_id = a.agent_id;
```

### 2. How do you handle missing data?
I never delete missing values automatically. I follow four steps:
1. **Measure it:** count the missing values in each column with `isnull().sum()` and work out the percentage.
2. **Understand why it is missing:** is it random, a system error, or does it mean something (for example, no transaction)?
3. **Decide, column by column:** drop the rows if very few are affected and they are not important; fill them if the column is needed (the **median** for skewed numbers, the mode or "Unknown" for categories); or keep them and flag them.
4. **Document it:** add a flag column and record each decision in a cleaning log, so the results can be checked.

**Example:** in my capstone, 312 transaction amounts were missing. Amounts were right-skewed, so I filled them with the median, flagged them in an `amount_imputed` column and recorded the step in the cleaning log.

### 3. What is the difference between the mean and the median?
The **mean** is the sum of all values divided by the number of values. The **median** is the middle value once the data is sorted. The key difference is that **the mean is pulled by extreme values (outliers) and the median is not.**

**Example:** if five people earn KES 30,000, 35,000, 40,000, 45,000 and 1,000,000, the mean is KES 230,000, which describes nobody, while the median is KES 40,000, which reflects the typical person. So I use the **median for skewed data**, such as salaries, prices and mobile-money amounts, and the **mean for roughly symmetric data**, such as exam scores.

### 4. What does a p-value mean?
A p-value is **the probability of seeing a result at least as extreme as the one observed, if the null hypothesis (no real difference) were true.** A small p-value, usually below 0.05, means the result would be unlikely if there were no real difference, so we reject the null hypothesis and call the result statistically significant.

It does **not** tell you the probability that the hypothesis is true, and it does not tell you how big or important the effect is. That is why I always report the effect size and a confidence interval as well.

**Example:** in my PesaPap A/B test, the new sign-up screen raised conversion from 10.46% to 13.81%. The chi-square test gave p = 0.0061, so the lift was unlikely to be chance, and the 95% confidence interval (+1.01 to +5.67 points) showed the likely size of the improvement.

### 5. How would you investigate a sudden drop in sales?
1. **Confirm the drop is real.** Check for data problems first: missing days, a broken data feed, duplicates or a change in definitions.
2. **Size it.** Compare with the previous period and the same period last year, to rule out normal seasonality.
3. **Break it down.** Split sales by region or branch, product, channel and customer segment to find **where** the drop is concentrated.
4. **Separate volume from value.** Did the number of orders fall, or the average order value?
5. **Look for causes.** Check the timing against events: price changes, stock-outs, a competitor promotion, a system outage or a marketing change. Talk to the teams involved.
6. **Report.** Give a clear chart, the likely cause, the business impact and a recommended action.

**Example:** in my Duka Electronics board report, total sales looked almost flat between Q1 and Q2. When I broke them down by branch, Mombasa and Nakuru had each lost about a quarter of their sales while Eldoret grew 50%. The total was hiding the problem.

---

## Part 2: Behavioural questions (STAR method)

### Story 1: "Tell me about a project you are proud of."
**Situation:** For my Power Learn Project capstone, I acted as a junior analyst for a mobile-money app. The Head of Growth needed to decide where to spend the acquisition budget for the next quarter, but nobody had analysed the data properly.

**Task:** I had to deliver the full analysis, from project brief to recommendation, using 60,968 transactions from 4,030 users, and make it reproducible so another analyst could re-create every number.

**Action:** I audited the data against six quality dimensions and wrote a reusable Python cleaning function with a cleaning log. It removed 700 duplicate transactions, filled 312 missing amounts and excluded 263 invalid records. I pseudonymised phone numbers and national IDs with salted hashing, in line with the Kenya Data Protection Act. I then wrote seven SQL queries, including JOINs and window functions, built a KPI scorecard and cohort retention table, and ran a chi-square test.

**Result:** I found that users from social-media ads churned at 56.8% against 31.6% for referrals (p < 0.001), and that referral users were worth 3.1 times more (KES 30,701 against KES 9,875 per user). I recommended moving budget toward referrals and presented it in a Looker Studio dashboard, a 10-slide deck and an executive summary. **Lesson:** a good recommendation needs clean data and a clear, quantified story, not just charts.

### Story 2: "Describe a time you worked under a tight deadline."
**Situation:** During my data analytics course, the learning management system (LMS) went down and the whole cohort could not submit assignments. By the time it was fixed, I had very little time and two pieces of work due together: a rework of my Week 3 project and the full Week 4 assignment.

**Task:** I needed to complete both to the required standard before the deadline, because learners cannot move on to the next week without submitting.

**Action:** I listed every requirement from both briefs and did the Week 3 rework first, because every fix recovered marks on work already graded. I broke Week 4 into small tasks (analysis, charts, report and dashboard) and cleared my schedule so I could work without interruptions. Before submitting, I checked each file against the assignment checklist.

**Result:** I submitted both on time with every required file in place. **Lesson:** I learned to break large work into small steps and to check against the requirements before submitting. I now do this on every project.
