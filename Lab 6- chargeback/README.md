# Lab 6 — Allocate Cowork cost with the Chargeback web app

> **Day 2 · Lab 6 of 6** · [← Lab 5](../lab-05-cost-management/README.md) · [All labs](../README.md)

| Day | Level | Persona | Duration | Tool |
|-----|-------|---------|----------|------|
| 2 | 200 | FinOps / finance business partner | 30 minutes | Cowork Chargeback web app (Copilot Analytics Hub) |

**Objective.** Load an Entra user export and a Copilot credit export into the Cowork Chargeback app, allocate Cowork cost by department and by person, find the highest-cost unit, and compare pay-as-you-go, prepaid and hybrid billing.

**Why it matters.** Finance gets a bill, not an explanation. Chargeback ties every credit to the unit and person that used it, so cost ownership and budget decisions can be discussed with real numbers.

> [!NOTE]
> The app runs entirely in your browser. Files are parsed locally: nothing is uploaded, and there's no server or telemetry. The lab files are synthetic, so the figures aren't real.

## Before you start

- [ ] Download the two files shared in the session chat:
  - `Lab6-Entra-users-SYNTHETIC.csv` — 500 users with department, cost center, business unit, job title, country and manager
  - `Lab6-Copilot-credits-SYNTHETIC.csv` — one row per user with monthly credit limit, monthly credits used, Copilot licence, last activity date and session count
- [ ] Open the app: [Cowork Chargeback web app](https://microsoft.github.io/Analytics-Hub/cowork-billing/cowork-chargeback/app/index.html). The deck's link (`.../coworkchargeback/...`, without the hyphen) doesn't load; use this one.

> [!NOTE]
> With a real customer, the same two files come from **Entra admin center → Identity → Users → All users → Download users**, and **Microsoft 365 admin center → Copilot → Cost management → Consumption → Export** ([Lab 5, Exercise 4](../lab-05-cost-management/README.md#exercise-4--review-consumption-and-export-it-7-min)).

| Exercise | What you do | Minutes |
|----------|-------------|---------|
| 1 | Load the data and generate the chargeback | 5 |
| 2 | Change report controls and read the journal | 8 |
| 3 | Find the highest-cost unit and drill into its people | 6 |
| 4 | Compare PAYGO, prepaid and hybrid | 7 |
| 5 | Export and debrief | 4 |

---

## Exercise 1 — Load the data (5 min)

1. Under **Load your data**, drop `Lab6-Entra-users-SYNTHETIC.csv` onto **Entra user exports (CSV)**, or select the box to browse.
2. Drop `Lab6-Copilot-credits-SYNTHETIC.csv` onto **Copilot credit / Cost Management export (CSV)**.
3. Leave **Fallback credit limit** as it is. The credits file already has a per-user limit.
4. Select **Generate chargeback — USD ($)**. If you're invoiced in euros, select **Generate chargeback — EUR (€)** instead.

   ![The two drop boxes, Generate chargeback — USD and View Demo](images/lab06-01.png)

> [!TIP]
> No files? Select **View Demo** to load the same built-in synthetic data. A **DEMO DATA ACTIVE** banner then appears.
>
> ![The report header and the DEMO DATA ACTIVE banner](images/lab06-02.png)

---

## Exercise 2 — Set the report controls (8 min)

1. In the left rail under **Report controls**, set:
   - **Cut by (GL key):** `department`. This can be any column from the user file (cost center, business unit, country…). Users who can't be matched go to **Unallocated**.
   - **Billing period:** **September 2026 onward**. From 1 September 2026, usage is a cumulative per-user total across the period; before that, it reset to 0 on each policy move.
   - **Contracted rate ($/credit):** `0.01`, the standard pay-as-you-go rate.
   - **Days in period:** `30`.
2. Read the **Per-unit chargeback journal**: one row per department with users, credits, overage credits, and the charge under **PAYGO**, **Prepaid** and **Hybrid**. The PAYGO column reconciles to the Microsoft invoice.

   ![Cut by, Billing period and the Per-unit chargeback journal](images/lab06-03.png)

3. Switch **Values** from **Total (period)** to **Daily average**.

   ![The Total (period) and Daily average buttons](images/lab06-04.png)

4. The columns change to **Credits/day** and **PAYGO $/day**. With the lab files, Claims Processing uses about 45,084 credits a day ($450.84). Switch back to **Total (period)**.

   ![The journal in Daily average](images/lab06-05.png)

5. Change **Cut by** to `costCenter` and look at how the journal regroups by cost center. Then set it back to `department`.

   ![The journal cut by costCenter](images/lab06-06.png)

6. Scroll to the **TOTAL** row. With the lab files at $0.01, you should see **500** users, about **5.20 million** credits and about **$51,954** PAYGO in total.

   ![The TOTAL row of the journal](images/lab06-07.png)

---

## Exercise 3 — Find the highest-cost unit and drill in (6 min)

1. Sort the journal by **PAYGO $** (select the column header).
2. Identify the highest-cost unit. With the lab files it's **Claims Processing**: 88 users, about 1.35 million credits, about **$13,525**, roughly a quarter of the total.

   ![The journal sorted by PAYGO $, with Claims Processing at the top](images/lab06-08.png)

3. Select the unit name to expand the people who make up its charge.

   ![Claims Processing expanded to its people](images/lab06-09.png)

4. In **Line items**, select **Over-allowance** to list users who used more than their monthly limit. With the lab files, about **129** users are over their limit. Then select **All** to reset it.

   ![Over-allowance, and the count of matching users](images/lab06-10.png)

5. In **Find people**, type `Emerson Johnson`. The **Per-person line items** table shows that one user. Then clear the search.

   ![Find people and the matching line item](images/lab06-11.png)

6. Use **Filter to values (view as)** to scope the whole report to one unit, as a department head would see it: in the list, tick **Claims P…** (Claims Processing). Scroll up to the journal. It shows only Claims Processing, with **88** users and **$13,525**.

   ![Claims Processing ticked, and the filtered journal](images/lab06-12.png)

7. Select **Clear filter**. The journal returns to all 500 users.

   ![Clear filter, and the full TOTAL row](images/lab06-13.png)

> [!NOTE]
> Read the overage notice at the top of the report. When a user goes over their per-user limit, the running task completes, but Microsoft says the excess may not be billed and doesn't appear as consumed credits in Cost management. The policy-level limit is the real hard cap. Overage figures in this app are planning estimates.

---

## Exercise 4 — Compare billing models (7 min)

1. In the left rail, enter illustrative prepaid settings. These are lab values, not Microsoft prices:
   - **Prepaid rate ($/credit):** `0.008`
   - **Prepaid credits purchased:** `4000000`
   - **Prepaid allocation model:** **Prorated based on credits used**
   - **Headroom % (forecast):** `15`

   **Prepay sizing vs Pay-as-you-go** shows four totals. With the lab files: pay-as-you-go **$51,953.68**, prepay full allowance **$45,760.00**, prepay right-sized **$41,562.94**, and prepay + 15% headroom **$47,799.22**.

   ![The prepaid settings and the Prepay sizing vs Pay-as-you-go cards](images/lab06-14.png)

2. Scroll to **Prepaid pool allocation by department**. Compare how much the pool covers, the PAYGO gap above it, and the total under this model. With the lab files: covered by prepaid **$32,000.00**, not covered (PAYGO) **$11,953.68**, total **$43,953.68**, and **77.0%** of usage covered by the pool.

   ![The pool allocation cards and the total under this model](images/lab06-15.png)

3. Change **Prepaid allocation model** to **Prorated based on employee count**. The total rises to **$44,881.67** and the pool covers **68.1%** of usage. Note which departments now spill over into PAYGO sooner: large, light teams get more of the pool; small, heavy teams run out faster.

   ![The employee-count allocation model and its totals](images/lab06-16.png)

4. *Optional:* enter a **Microsoft invoice total** and turn on **Allocate my invoice across units**, so the split ties exactly to the bill.

---

## Exercise 5 — Export and debrief (4 min)

1. Under **Exports**, select **Journal (CSV)**: one row per department with all three model totals and a **TOTAL** row.

   ![Journal (CSV) under Exports](images/lab06-17.png)

2. Check the downloaded file, `cowork-chargeback-journal-<date>.csv`, in your browser's **Downloads**.

   ![Journal (CSV) and the downloaded file](images/lab06-18.png)

3. *Optional:* select **Workbook (XLSX)** for an interactive Excel file with **Summary**, **Allocation**, **Users** and **Model comparison** tabs.

   ![Workbook (XLSX) under Exports](images/lab06-19.png)

4. Open the journal CSV. Check the **TOTAL** row and the prepay comparison lines below it (pay-as-you-go cost, prepay full allowance, right-sized, with headroom, and the pool over/under figures).

   ![The journal CSV: the TOTAL row and the prepay comparison](images/lab06-20.png)

5. Discuss with your table:
   - Which questions did the tool answer? (Who owns the cost? Which unit drives it? What would prepaid save?)
   - What advisory work could this report support? (Budget ownership, spending-policy limits per department, P3 sizing, monthly value reviews.)

> [!NOTE]
> **Takeaway.** Claims Processing drives the most cost: $13,525, or 26% of the total. A 4 million credit prepaid pool would cost about $43,954 instead of $51,954 on PAYGO, a saving of about $8,000 (15%) at the lab's sample rates. 129 of 500 users are over their monthly limit, so the next step is to review per-user limits, starting with the heaviest users. These figures use synthetic demo data.

---

## Checkpoint

- [ ] A chargeback was generated from the two synthetic files (or the demo data), in USD or EUR.
- [ ] The journal is cut by department at $0.01 per credit, with a total of about $51,954.
- [ ] You identified Claims Processing as the highest-cost unit and expanded its people.
- [ ] You filtered line items to **Over-allowance** users.
- [ ] You compared PAYGO, Prepaid and Hybrid under both prepaid allocation models.
- [ ] You exported the journal CSV.

## If you get stuck

| Problem | What to do |
|---------|------------|
| Users show as **Unallocated** | Check that **Cut by** is set to a column that exists in the user file, such as `department`. The app matches users by user principal name. |
| The totals differ from the figures above | Check that **Contracted rate** is `0.01` and that no **Filter to values** scope is active. |
| The app won't load | Use a current version of Edge or Chrome, and check that the Spectra machine can reach `microsoft.github.io`. |
| Prepaid and Hybrid are the same as PAYGO | Enter a **Prepaid rate** and **Prepaid credits purchased**. |

## Sources

- Boot camp Day 2 deck (Cowork value reporting: hands-on activity)
- Cowork Chargeback app source and synthetic demo data — [microsoft/Analytics-Hub](https://github.com/microsoft/Analytics-Hub) (MIT licence)
- Expected figures were calculated from the two lab files.
