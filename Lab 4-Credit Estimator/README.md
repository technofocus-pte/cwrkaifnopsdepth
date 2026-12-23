# Lab 4 — Forecast usage with the Copilot Credit Estimator

> **Day 2 · Lab 4 of 6** · [← Lab 3](../lab-03-build-a-plugin/README.md) · [All labs](../README.md) · [Lab 5 →](../lab-05-cost-management/README.md)

| Day | Level | Persona | Duration | Tool |
|-----|-------|---------|----------|------|
| 2 | 200 | Partner advisor / FinOps practitioner | 30 minutes | Copilot Credit Estimator, worksheet |

**Objective.** Forecast monthly Copilot Credit consumption for a Cowork pilot, check it in the Copilot Credit Estimator, and turn it into a consumption plan: budget, buffer, spending-policy limits and a value hypothesis.

**Why it matters.** Customers want ROI visibility and predictable spend before they scale. A defensible forecast is the trust layer that lets adoption grow.

## Before you start

- [ ] Open the Copilot Credit Estimator at [aka.ms/CopilotCreditsEstimator](https://aka.ms/CopilotCreditsEstimator), signed in with your work account.
- [ ] Have a calculator or a blank spreadsheet ready.

| Exercise | What you do | Minutes |
|----------|-------------|---------|
| 1 | Choose the estimation approach | 3 |
| 2 | Build the baseline by hand | 10 |
| 3 | Model it in the Copilot Credit Estimator | 10 |
| 4 | Turn the forecast into a consumption plan | 7 |

### Key facts from the session

- A task's credits come from four inputs: **model**, **context retrieval**, **tool calls** and **runtime**.
- 1 Copilot Credit = US$0.01 on pay-as-you-go.
- Cowork task types and typical credits:

| Task type | What it looks like | Credits per task | Midpoint used in this lab |
|-----------|--------------------|------------------|---------------------------|
| Light | Few sources, light reasoning, one short output (for example, a weekly status update) | 100–300 | 200 |
| Medium | Many sources, structured reasoning, two or more outputs (for example, meeting prep: brief + Excel + deck) | 300–700 | 500 |
| Heavy | Broad aggregation, deep reasoning, many outputs (for example, six months of usage analysis) | more than 700 | 1,000 (lab assumption) |

---

## Exercise 1 — Choose the estimation approach (3 min)

**Scenario.** Fabrikam has 1,200 Microsoft 365 Copilot users and wants a three-month Cowork pilot for 200 people: 120 sellers and 80 finance analysts. Nobody uses Cowork or the Work IQ API yet.

1. Answer the first question from the session: **Is the customer already using Cowork, the Work IQ API or other usage-based products?**
   - **Yes** → estimate from existing consumption trends (pay-as-you-go and P3 spend, credits used).
   - **No** → estimate from deployment scenarios, user personas and usage intensity, using the Copilot Credit Estimator.
2. For Fabrikam, the answer is **No**, so you use personas and the Estimator.

---

## Exercise 2 — Build the baseline by hand (10 min)

Use these persona assumptions, agreed with Fabrikam's business owners:

| Persona | Users | Light tasks / user / month | Medium tasks / user / month | Heavy tasks / user / month | Expected active users |
|---------|-------|----------------------------|-----------------------------|----------------------------|-----------------------|
| Seller | 120 | 8 | 6 | 1 | 70% |
| Finance analyst | 80 | 4 | 4 | 3 | 70% |

1. Work out **credits per active user per month** for each persona: (light × 200) + (medium × 500) + (heavy × 1,000).
2. Work out **active users** per persona: users × 70%.
3. Work out **monthly credits** per persona: active users × credits per active user.
4. Add the two personas for the pilot total, then convert to US$ at $0.01 per credit.
5. Add a **15% buffer** for variance. Estimates are not guarantees, and real usage includes retries and rejected work.
6. Write your answers here:

| Line | Seller | Finance analyst | Pilot total |
|------|--------|-----------------|-------------|
| Credits per active user per month | | | — |
| Active users | | | |
| Monthly credits | | | |
| Monthly cost at $0.01 (US$) | | | |
| Monthly credits with 15% buffer | — | — | |

Check your numbers against the [answer key](#answer-key-exercise-2) at the end of this lab.

---

## Exercise 3 — Model it in the Copilot Credit Estimator (10 min)

### Step 3.1 — Set up the scenario

1. Open [aka.ms/CopilotCreditsEstimator](https://aka.ms/CopilotCreditsEstimator). On the first card (Cowork, Autopilot, Copilot Harness and other products), select **Open Estimator**. The **D365 and MCS** card is for Copilot Studio; you don't need it here.

   ![Open Estimator on the Copilot Credit Estimator start page](images/lab04-01.png)

2. Under **1 Select products**, select the **Cowork** card.

   ![The Cowork card under Select products](images/lab04-02.png)

   ![Cowork selected](images/lab04-03.png)

3. Under **2 Cowork · Configure usage**, pick the two personas that match Fabrikam's groups and enter the number of users:
   - **Corporate Knowledge Workers** → the finance analysts: **80**
   - **Customer Facing Knowledge Workers** → the sellers: **120**

   Leave **Management & Senior Leaders** and **Technical Workers** cleared.

   ![Corporate Knowledge Workers with 80 users and Customer Facing Knowledge Workers with 120 users](images/lab04-04.png)

4. Under **3 Cowork · Customize**, set each persona's **Light**, **Medium** and **Heavy** percentages to its share of tasks from Exercise 2, so the Estimator uses Fabrikam's task mix instead of the standard 40 / 40 / 20 split:
   - **Corporate Knowledge Workers** (finance analysts: 4 light, 4 medium, 3 heavy out of 11): **36 / 36 / 28**
   - **Customer Facing Knowledge Workers** (sellers: 8 light, 6 medium, 1 heavy out of 15): **53 / 40 / 7**

   Each row must show **✓ sums to 100%**. The persona's **monthly credits range** updates as you type.

   ![The Light, Medium and Heavy split for each persona, and the monthly credits range](images/lab04-05.png)

### Step 3.2 — Read and compare the estimate

1. Scroll to **4 Estimate**. Note the **Monthly credit estimate** and the **Estimated monthly cost**. With all 200 users, the reference run showed **1.7M – 3.2M credits / month** and **$17.4K – $31.9K / month**.

   ![The monthly credit estimate and estimated monthly cost for all 200 users](images/lab04-06.png)

2. Your hand calculation used **active** users (70%), so make the Estimator match: go back to **Configure Cowork usage** and change **# Users** to **56** (Corporate Knowledge Workers) and **84** (Customer Facing Knowledge Workers).

   ![# Users changed to 56 and 84](images/lab04-07.png)

3. Note the new estimate. The reference run showed **1.2M – 2.2M credits / month** and **$12.2K – $22.3K / month**.

   ![The estimate at 70% active users](images/lab04-08.png)

4. Compare it with your hand calculation (795,200 credits) and write down why they differ. Typical reasons: different credits-per-task assumptions, the Estimator's per-day credit ranges over **22 working days a month**, adoption ramp, or how heavy tasks are sized.
5. Test one assumption the customer would challenge. Change active users from 70% to 50%: **# Users** **40** and **60**.

   ![# Users changed to 40 and 60](images/lab04-09.png)

6. Record how the forecast moves. The reference run showed **876K – 1.6M credits / month** and **$8.76K – $16.0K / month**. That's your sensitivity range.

   ![The estimate at 50% active users](images/lab04-10.png)

> [!NOTE]
> The Estimator gives informational estimates, not quotes or commitments. Refine it with actual usage after go-live; Lab 5 shows where actual consumption appears.

---

## Exercise 4 — Turn the forecast into a consumption plan (7 min)

1. **Monthly budget:** take your buffered pilot total (Exercise 2) or the Estimator figure, whichever the customer accepts.
2. **Per-user limit:** choose a monthly per-user limit for the spending policy. It must be at least the current minimum of 2,000 credits per user per month, and high enough for your heaviest persona. Recommended for Fabrikam: **7,500** credits.
3. **Policy limit:** set the policy's monthly limit at or slightly above the buffered pilot total.
4. **Alerts:** a policy alert at **80%** of the policy limit, and user notifications at **90%** of the per-user limit.
5. **Value hypothesis:** complete this sentence for one Fabrikam workflow, using the session's starter-kit format:

   ```text
   We believe [task] for [who] will move [measure] from [baseline] to [target] by [date], for about [credits] a month.
   ```

   *Example:* We believe customer meeting prep for Fabrikam sellers will cut prep time from 45 to 15 minutes per meeting by the end of the pilot, for about 470,000 credits a month.

6. Keep these numbers. You'll enter them as a spending policy in Lab 5.

---

## Checkpoint

- [ ] Estimation approach chosen and justified (no existing consumption → personas + Estimator).
- [ ] Hand-calculated baseline matches the answer key.
- [ ] Estimator scenario noted at 100%, 70% and 50% of users, with the difference from your hand calculation explained.
- [ ] Consumption plan written: monthly budget, per-user limit, policy limit, alert thresholds and one value hypothesis.

## Answer key (Exercise 2)

| Line | Seller | Finance analyst | Pilot total |
|------|--------|-----------------|-------------|
| Credits per active user per month | 8×200 + 6×500 + 1×1,000 = **5,600** | 4×200 + 4×500 + 3×1,000 = **5,800** | — |
| Active users | 120 × 70% = **84** | 80 × 70% = **56** | **140** |
| Monthly credits | 84 × 5,600 = **470,400** | 56 × 5,800 = **324,800** | **795,200** |
| Monthly cost at $0.01 (US$) | **$4,704** | **$3,248** | **$7,952** |
| Monthly credits with 15% buffer | — | — | 795,200 × 1.15 = **914,480** (about $9,145) |

At 50% active users the pilot total falls to **568,000** credits ($5,680) before buffer.

## If you get stuck

| Problem | What to do |
|---------|------------|
| The Estimator asks you to sign in or doesn't load | Open [aka.ms/CopilotCreditsEstimator](https://aka.ms/CopilotCreditsEstimator) in a new tab, signed in with your work account. |
| A persona row won't accept your percentages | The Light, Medium and Heavy values for each persona must add up to 100. Check for **✓ sums to 100%**. |
| Your Estimator numbers differ from the reference run | That's expected if the Estimator's rates have changed. Use your own numbers and explain the gap in Step 3.2. |

## Sources

- Boot camp Day 2 deck (FinOps I: credit inputs, task types and credit ranges, two estimation approaches, value measurement starter kit)
- [Copilot Credit Estimator](https://aka.ms/CopilotCreditsEstimator)
- Microsoft Learn — [Manage Copilot Credits](https://learn.microsoft.com/en-us/copilot/implement/usage-based-billing-manage-copilot-credits) (per-user minimum)
- Microsoft Learn — [Credit usage for Microsoft Copilot Cowork tasks](https://learn.microsoft.com/en-us/copilot/implement/usage-based-billing-copilot-credits-cost)
