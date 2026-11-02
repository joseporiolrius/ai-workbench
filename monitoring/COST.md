# S10 cost — what your stack costs, and where to read it

Two separate numbers, from two separate places. Never add them together without saying so.

| Number | Where it lives | Who reads it | Moves with |
|---|---|---|---|
| **Your LLM spend** | the professor's central gateway, your key's row (`dbai-<your id>`) | projected by the professor | chat (`course-chat`) and embedding calls, at **notional** course prices: the gateway's provider (nan.builders) is flat-rate, so these are course accounting, not a real bill |
| **Your AWS cost** | your AWS account: Billing and Cost Management (Budgets, Cost Explorer) | **you**, in the AWS web console, then the CLI on your laptop | VM hours, disk, public IPv4 |

Your Prometheus cannot show either one: the gateway is outside your cluster, and billing is
not a metric your cluster exposes.

## 1. Your gateway spend (projected view)

The professor projects the per-key view (a sorted grid, one card per student id). Find
**your id** and write down **both** numbers in `JOURNAL.md`:

- the amount on your card, e.g. `$0.000670`;
- the **timestamp in the page header** (`generated … UTC`).

The page shows labels only, never keys. Spend appears ~6–14 s after a call, and the page
reloads every 30 s, so after the LOAD FEST give it about a minute.

## 2. A Budget: $25 a month, email at 80 % of ACTUAL

In the AWS web console:

1. **Billing and Cost Management → Budgets → Create budget**.
2. Choose **Customize (advanced)**, then **Cost budget**.
3. Period **Monthly**, budget amount **$25**.
4. Add an alert threshold: **80 %** of **Actual** cost.
5. Email recipient: **your** email address. Create the budget.

AWS sends a **verification link** to that address. Until you open it **while signed in to the
same AWS account**, the recipient shows **Pending** and no alert email is delivered. The link is
valid for 12 hours.

Screenshot the budget with its alert: `evidence/s10/04-budget.png`.

## 3. Your month-to-date AWS cost

**Web console first:** Billing and Cost Management → **Cost Explorer**, date range **this month**,
granularity **Monthly**. Note the total.

**Then the same number from the CLI**, on your **laptop** with your AWS session. Use the first day
of this month as `Start` and **tomorrow** as `End` (the end date is exclusive):

```bash
aws ce get-cost-and-usage --time-period "Start=YYYY-MM-01,End=YYYY-MM-DD" --granularity MONTHLY --metrics UnblendedCost --query 'ResultsByTime[0].Total.UnblendedCost'
```

Both should show the same number: the CLI reads the same Cost Explorer data. Write the figure
and the time you read it in `JOURNAL.md`.

## 4. An alert is not a brake

- A Budget alert **only sends an email**. It never stops, caps or deletes anything. Stopping
  spend is **your** action.
- From S8 on, **stop the VM whenever you are not working**. On your **laptop**:

```bash
aws ec2 stop-instances --instance-ids <your-instance-id>
aws ec2 wait instance-stopped --instance-ids <your-instance-id>
```

- A **stopped** VM still costs money: the EBS disk and the public IPv4 address are billed
  while stopped (AWS charges idle public IPv4 too).

### Illustrative prices (eu-west-1, AWS Price List API, 2026-09-24): refresh before teaching

| Item | Price | Month |
|---|---|---|
| `t3.large` on-demand, 24/7 | $0.0912/h | ≈ $66.6 |
| same, running ~45 h/week only | | ≈ $17.8 |
| EBS gp3 30 GB (billed while stopped) | $0.088/GB-month | ≈ $2.64 |
| public IPv4 (in use **or idle**) | $0.005/h | ≈ $3.65 |
| your gateway key | professor-capped | $5 / 30 days max |

## Appendix: create the same Budget from the CLI (optional)

On your laptop. Your account id is `aws sts get-caller-identity --query Account --output text`:

```bash
aws budgets create-budget --account-id <ACCOUNT_ID> --budget 'BudgetName=dbai-monthly,BudgetLimit={Amount=25,Unit=USD},TimeUnit=MONTHLY,BudgetType=COST' --notifications-with-subscribers '[{"Notification":{"NotificationType":"ACTUAL","ComparisonOperator":"GREATER_THAN","Threshold":80,"ThresholdType":"PERCENTAGE"},"Subscribers":[{"SubscriptionType":"EMAIL","Address":"<your email>"}]}]'
```

The same verification email applies. Instructor note, to refresh the price table:

```bash
aws pricing get-products --region us-east-1 --service-code AmazonEC2 --filters Type=TERM_MATCH,Field=instanceType,Value=t3.large Type=TERM_MATCH,Field=location,Value="EU (Ireland)" Type=TERM_MATCH,Field=operatingSystem,Value=Linux Type=TERM_MATCH,Field=tenancy,Value=Shared Type=TERM_MATCH,Field=preInstalledSw,Value=NA Type=TERM_MATCH,Field=capacitystatus,Value=Used
```
