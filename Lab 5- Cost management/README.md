# Lab 5 — Govern spend in Cost management (Microsoft 365 admin center)

> **Day 2 · Lab 5 of 6** · [← Lab 4](../lab-04-credit-estimator/README.md) · [All labs](../README.md) · [Lab 6 →](../lab-06-chargeback/README.md)

| Day | Level | Persona | Duration | Tool |
|-----|-------|---------|----------|------|
| 2 | 300 | IT admin / FinOps practitioner | 35 minutes | Microsoft 365 admin center → Copilot → Cost management |

**Objective.** Turn the Lab 4 consumption plan into a scoped Cowork spending policy, with per-user and policy limits, admin alerts and user notifications. Then edit it, review consumption, export the data that feeds chargeback, and clean up.

**Why it matters.** Cost management is the single place to turn on, limit and monitor usage-based AI services. A spending policy controls both **who** can use Cowork (its scope) and **how much** they can spend (its limits).

> [!IMPORTANT]
> Run this lab only in the Spectra lab tenant, never a customer or production tenant. Spending policies take effect for users in scope immediately.

## Before you start

- [ ] Signed in to the Microsoft 365 admin center ([admin.cloud.microsoft](https://admin.cloud.microsoft)) with a **Global administrator** or **Billing administrator** role in the lab tenant. A reader role can view dashboards but can't change policies.
- [ ] The facilitator has already turned on usage-based billing (**Copilot → Cost management → Get started**, which activates the default spending policy). Don't select **Get started** yourself in a shared tenant.
- [ ] The security group **Bootcamp-Cowork-Pilot** exists. Policies target specific users only through security groups.
- [ ] Your Lab 4 numbers: buffered monthly budget, per-user limit and alert thresholds.

| Exercise | What you do | Minutes |
|----------|-------------|---------|
| 1 | Read the Cost management dashboard | 5 |
| 2 | Create an identity-based spending policy for Cowork | 15 |
| 3 | Edit the policy | 4 |
| 4 | Review consumption and export it | 7 |
| 5 | Clean up | 4 |

---

## Exercise 1 — Read the dashboard (5 min)

### Step 1.1 — Open Cost management

1. In the Microsoft 365 admin center, select the menu icon (☰) to expand the left navigation.

   ![Expand the left navigation](images/lab05-01.png)

2. Expand **Copilot**, then select **Cost management**.

   ![Copilot, then Cost management](images/lab05-02.png)

> [!NOTE]
> **Facilitator only — how usage-based billing was turned on.** On a tenant where it's off, Cost management shows **Get started**. The facilitator selected it, chose a pay-as-you-go Azure subscription as the billing method, selected **Activate**, then **Manage configuration**. This creates the default spending policy for all users. Participants don't repeat these steps.
>
> ![Get started on the Cost management page](images/lab05-03.png)
>
> ![Activate the default spending policy: billing method and Activate](images/lab05-04.png)
>
> ![Manage configuration after activation](images/lab05-05.png)

### Step 1.2 — Read the Overview and the default policy

1. Select the **Overview** tab. It refreshes every 4 hours. Review:
   - **Total Copilot Credits used** for the selected period
   - **Prepaid Capacity pack credits usage** (if your tenant has packs)
   - **Pay-as-you-go credit used** (includes P3 pre-purchase credits)
   - **Number of Active users of Copilot Credits**
   - Policies or users approaching their limits
2. Select the **Configuration** tab. Find the default spending policy the facilitator activated (**All Users Policy**), and note **+ Add spending policy**, which you use in Exercise 2.

   ![The Configuration tab, Add spending policy and the default All Users Policy](images/lab05-06.png)

3. Select **All Users Policy** to open its details. Note its **Scope** (all users), **Agents and services**, **Spending limit**, **User and group limits** and billing method.

   ![The default policy's scope, services, spending limit and per-user limit](images/lab05-07.png)

4. Scroll to the alerts. Note the policy alert threshold and the per-user alert threshold, then close the panel without saving.

   ![The default policy's alert settings](images/lab05-08.png)

> [!NOTE]
> Billing order when several methods are selected: prepaid capacity packs first, then the Copilot Credit Pre-Purchase Plan (P3), then pay-as-you-go.

---

## Exercise 2 — Create a Cowork spending policy (15 min)

The **Add spending policy** wizard has six steps: **Policy scope**, **Agents and services**, **Limits and alerts**, **Model template**, **Billing method** and **Review and add policy**.

### Step 2.1 — Policy scope

1. On the **Configuration** tab, select **+ Add spending policy**.
2. Enter:
   - **Name:** `Bootcamp Cowork Pilot <INITIALS>`
   - **Scope:** **Identity**
   - Switch from **All users** to **Specific groups** and select **Bootcamp-Cowork-Pilot**.
3. Select **Next**.

### Step 2.2 — Agents and services

1. Select **Cowork** only.
2. Turn **Auto-apply new services** off, so future services aren't added to this pilot policy without review.
3. Select **Next**.

> [!IMPORTANT]
> A policy that selects Cowork grants Cowork access to everyone in its scope. Control **who** can use Cowork with the scope, not with a low credit limit.

### Step 2.3 — Limits and alerts

The admin center shows limits in your billing currency, with the credit equivalent under each field (US$0.01 = 1 credit).

1. Under **Set the monthly spending limit for this policy**, select **Limit monthly spending** and enter your Lab 4 buffered budget. For 914,480 credits, enter **$9,150** (≈ 915,000 credits).

   ![Limit monthly spending, the policy limit and Next](images/lab05-09.png)

2. Under **Select monthly budget limits for users**, select **Limit monthly spending per user** and enter your Lab 4 per-user limit. For 7,500 credits, enter **$75**. It must be at least the minimum of **$20** (≈ 2,000 credits) per user per month.

   ![Limit monthly spending per user and the per-user limit](images/lab05-10.png)

3. Make sure **Define alerts** is on. Your lab admin address is prefilled as the recipient. Set:
   - **Alert when monthly spending reaches:** **80** % of limit
   - **Alert when a user's monthly spending reaches:** **90** % of limit
4. Select **Next**.

   ![Define alerts, the policy alert and the user alert](images/lab05-11.png)

> [!NOTE]
> When users reach their limit, they lose access to the policy's services until credits reset on the first of the month. They can request more credits.

### Step 2.4 — Model template (Cowork only)

1. Leave **Apply model selection automatically** selected, so Microsoft picks the best available model for each request.
2. *Optional:* select **Customize model selection → + Create new model template**, name it, select at least two models, and save. This limits which model families Cowork can use for this group and also affects what Auto picks.
3. Select **Next**.

   ![Apply model selection automatically, then Next](images/lab05-12.png)

### Step 2.5 — Billing method, review and create

1. Keep the billing method from the default policy. Global or Billing administrators can select **Change** to bill this policy to a different Azure subscription (departmental billing); don't change it in the lab unless the facilitator tells you to. Select **Next**.
2. On the review page, check the scope, agents and services, spending limit, per-user limit, alerts and billing method.
3. Select **Create spending policy**, then **Done**.

   ![The review page: scope, services, limits, and Create spending policy](images/lab05-13.png)

4. **You should see** "Spending policy … successfully added", and your policy in the list with **Enabled** status, the **Bootcamp-Cowork-Pilot** scope and **Cowork**. It applies to the group immediately.

   ![The new policy in the Configuration list](images/lab05-14.png)

---

## Exercise 3 — Edit the policy (4 min)

1. On the **Configuration** tab, select your policy. The details panel opens.

   ![The policy details panel](images/lab05-15.png)

2. Select the **Alerts** row, or **User and group limits** if you don't find it there. The **Edit limits** page opens.

   ![The Edit limits page](images/lab05-16.png)

3. Scroll to **Define alerts**. Change **Alert when a user's monthly spending reaches** from **90** to **85**, then select **Save changes**.

   ![The user alert changed to 85, and Save changes](images/lab05-17.png)

4. **You should see** the new value saved and **Save changes** greyed out again.

   ![The saved user alert threshold](images/lab05-18.png)

> [!TIP]
> **Knowledge check.** A user is in your policy (per-user limit 7,500) and in the default policy (per-user limit 2,000), and both include Cowork. Which policy applies?
>
> **Answer:** yours. Cowork assigns the policy with the highest per-user limit, then the largest policy limit, then the most recently created. The chosen policy applies in full; settings aren't combined, and a user who hits the limit doesn't fall back to another policy.

> [!NOTE]
> Moving a user between groups doesn't reset their consumption. Credits already used count against the new policy's limit.

---

## Exercise 4 — Review consumption and export it (7 min)

1. Select the **Consumption** tab. Review usage by **Policies**, **Users & groups** and **Services & agents**, and by funding source. In a fresh lab tenant the numbers can be small or zero.
2. Select **Users & groups**, then **Export**, to download per-user consumption. This file has one row per user with the credits they used. Together with an Entra user export, it's the input to the chargeback app in Lab 6. If no credits have been used yet, the list shows 0 and the export may be empty.

   ![The Consumption tab, Users & groups and Export](images/lab05-19.png)

3. Check the downloaded CSV in your browser's **Downloads**. (The screenshot shows the **Policies** view's export, `spending-policies-<date>.csv`; each view exports its own file.)

   ![Export and the downloaded CSV](images/lab05-20.png)

4. Compare with the user view: in Cowork, any user can type **/cost** to see approximate credits for the open task and for the month. **/cost** is an in-product estimate, not a billing record.

---

## Exercise 5 — Clean up (4 min)

1. On the **Configuration** tab, find your policy and select its **More actions** menu (⋮), then **Delete**.

   ![More actions, then Delete](images/lab05-21.png)

2. In **Delete this spending policy?**, check the policy name in the message, then select **Delete policy**.

   ![Check the policy name, then Delete policy](images/lab05-22.png)

3. **You should see** only the default **All Users Policy** left. Don't delete the default policy or anyone else's policy.

   ![Only the default policy remains](images/lab05-23.png)

> [!NOTE]
> Deleting a policy doesn't remove, reset or refund credits. Spending policies are limits, not purchases, and past usage stays in the reports.

---

## Checkpoint

- [ ] You can name the four Overview cards and what each shows.
- [ ] **Bootcamp Cowork Pilot <INITIALS>** was created: Identity scope on the **Bootcamp-Cowork-Pilot** group, Cowork only, Auto-apply off, policy and per-user limits from Lab 4, alerts at 80% and user notifications at 90%.
- [ ] The user notification threshold was edited to 85% and saved.
- [ ] A Consumption CSV was exported, or you know where to export it.
- [ ] Your policy was deleted at the end.

## If you get stuck

| Problem | What to do |
|---------|------------|
| No **Cost management** node, or no **+ Add spending policy** | Your role can't manage policies. You need Global administrator or Billing administrator. |
| Only **Get started** is shown | Usage-based billing isn't turned on. Ask the facilitator; don't activate it yourself in a shared tenant. |
| The policy won't save because of the per-user limit | Raise it to at least $20 (≈ 2,000 credits) per user per month, and set the policy limit at or above the minimum shown for the users it covers. |
| You can't pick individual users | Add them to a security group and select the group. |
| **Model template** step is missing | It appears only when Cowork is one of the selected services. |

## Clean-up

- [ ] Your spending policy is deleted (Exercise 5).

## Sources

- Microsoft Learn — [Set up usage-based billing for Copilot Credits](https://learn.microsoft.com/en-us/copilot/implement/usage-based-billing-copilot-credits-setup)
- Microsoft Learn — [Managing AI experiences enabled by usage-based billing](https://learn.microsoft.com/en-us/copilot/implement/usage-based-billing-manage-copilot-credits)
- Microsoft Learn — [Monitor Copilot Credit spending](https://learn.microsoft.com/en-us/copilot/implement/usage-based-billing-copilot-credits-monitor-spending)
- Microsoft Learn — [Pilot, decide, and operate a Copilot Cowork workflow](https://learn.microsoft.com/copilot/cowork/guidance/pilot-decide-operate)
- Boot camp Day 2 deck (FinOps II)
