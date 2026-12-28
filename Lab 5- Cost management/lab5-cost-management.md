# Lab 5: Govern spend in Cost management

**Microsoft 365 admin center** · Day 2 · FinOps Boot Camp

| Level | Persona | Duration | Tool |
|---|---|---|---|
| 300 | IT admin / FinOps practitioner | 35 minutes | Microsoft 365 admin center → Copilot → Cost management |

## Objective

Turn the Lab 4 consumption plan into a scoped Cowork spending policy, with per-user and policy limits, admin alerts and user notifications. Then edit it, review consumption, export the data that feeds chargeback, and clean up.

**Why it matters:** Cost management is the single place to turn on, limit and monitor usage-based AI services. A spending policy controls both **who can use Cowork** (its scope) and **how much they can spend** (its limits).

> [!IMPORTANT]
> Run this lab only in the Spectra lab tenant, never a customer or production tenant. Spending policies take effect for users in scope immediately.

## Before you start

- [ ] You are signed in to [admin.microsoft.com](https://admin.microsoft.com) with a **Global administrator** or **Billing administrator** role in the lab tenant. A reader role can view dashboards but can't change policies.
- [ ] The facilitator has turned on usage-based billing. **Don't select Get started yourself in a shared tenant.**
- [ ] The security group **Bootcamp-Cowork-Pilot** exists. Policies target specific users only through security groups.
- [ ] You have your Lab 4 numbers: buffered monthly budget, per-user limit and alert thresholds.

## Lab flow

| Exercise | What you do | Minutes |
|---|---|---|
| [1](#exercise-1-read-the-dashboard) | Read the Cost management dashboard | 5 |
| [2](#exercise-2-create-a-cowork-spending-policy) | Create an identity-based spending policy for Cowork | 15 |
| [3](#exercise-3-edit-the-policy) | Edit the policy | 4 |
| [4](#exercise-4-review-and-export-consumption) | Review consumption and export it | 7 |
| [5](#exercise-5-clean-up) | Clean up | 4 |

Red boxes on the screenshots mark where to look or click. Numbers show the order or match multiple areas. Names and values in the screenshots are examples.

---

## Exercise 1: Read the dashboard

1. In the Microsoft 365 admin center, open the **navigation menu**.

   ![Open navigation](images/01-open-navigation.png)

2. Go to **Copilot → Cost management**.

   ![Menu cost management](images/02-menu-cost-management.png)

<details>
<summary><b>Facilitator only:</b> turn on usage-based billing</summary>

Do this once, before participants start.

1. Select **Get started**.

   ![Get started](images/03-get-started.png)

2. Choose the billing method, set the limits, then select **Activate**.

   ![Activate default policy](images/04-activate-default-policy.png)

3. Select **Manage configuration**.

   ![Manage configuration](images/05-manage-configuration.png)

4. Check the default policy's alerts and save any changes.

   ![Default policy alerts](images/07-default-policy-alerts.png)

</details>

3. Select the **Overview** tab. It refreshes every 4 hours. Review:
   - Total Copilot Credits used for the selected period
   - Prepaid capacity pack usage (if your tenant has packs)
   - Pay-as-you-go credits used (includes P3 pre-purchase credits)
   - Number of active users of Copilot Credits
   - Policies or users approaching their limits

   The cards you see can differ from this list, depending on your tenant.

   ![Overview tab](images/09-overview-tab.png)

4. Select the **Configuration** tab and find the default spending policy.

   ![Configuration default policy](images/06-configuration-default-policy.png)

5. Open the policy and note its scope, limits and billing method.

   ![Default policy details](images/08-default-policy-details.png)

> [!NOTE]
> When several billing methods are selected, they are used in this order: prepaid capacity packs, then the Copilot Credit Pre-Purchase Plan (P3), then pay-as-you-go.

---

## Exercise 2: Create a Cowork spending policy

### Step 2.1: Start the policy

1. On the **Configuration** tab, select **+ Add spending policy**.
2. Enter the name `Bootcamp-Cowork-Pilot-<INITIALS>` and set the scope to **Identity**.

   ![Add spending policy](images/10-add-spending-policy.png)

3. Switch from **All users** to **Specific groups**, select **Bootcamp-Cowork-Pilot**, then select **Next**.

   ![Policy scope](images/11-policy-scope.png)

### Step 2.2: Select agents and services

1. Turn **Allow new Agents and services as they become available** off, so future services aren't added to this pilot without review.
2. Select **Cowork** only, then select **Next**.

   ![Select cowork](images/12-select-cowork.png)

> [!IMPORTANT]
> A policy that selects Cowork **grants Cowork access** to everyone in its scope. Control who can use Cowork with the scope, not with a low credit limit.

### Step 2.3: Set limits and alerts

The limit fields take **US dollars** and show the equivalent credits underneath. In this lab's screenshots, $1 is about 100 credits; confirm the figure shown in your tenant.

1. Select **Limit monthly spending** and enter your Lab 4 buffered budget. For example, 914,480 credits is about $9,145 (the screenshot rounds up to $9,150).

   ![Policy limit](images/13-policy-limit.png)

2. Select **Limit monthly spending per user** and enter your Lab 4 per-user limit, for example $75 (about 7,500 credits). The minimum is 2,000 credits per user per month.

   ![Per user limit](images/14-per-user-limit.png)

3. Turn on **Define alerts**. Set **Alert when monthly spending reaches** to **80%**. Your lab admin address is prefilled as the recipient.
4. Set **Alert when a user's monthly spending reaches** to **90%** (the screenshot shows 100), then select **Next**.

   ![Policy alert](images/15-policy-alert.png)

> [!NOTE]
> Users who reach their limit lose access to the policy's services until credits reset on the first of the month. They can request more credits.

### Step 2.4: Choose a model template (Cowork only)

1. Leave **Apply model selection automatically** selected.
2. *Optional:* select **Customize model selection → + Create new model template**, name it, select at least two models and save. This limits which model families Cowork can use for this group, and affects what **Auto** picks.
3. Select **Next**.

   ![Model template](images/16-model-template.png)

### Step 2.5: Review and create

1. Keep the billing method from the default policy. Don't change it unless the facilitator tells you to. (**Change** bills the policy to a different Azure subscription, for departmental billing.)
2. Check the scope, services, Auto-apply setting, limits, thresholds and billing method.
3. Select **Create spending policy**.

   ![Review and create](images/17-review-and-create.png)

4. Select **Done**. The policy appears in the list and applies to the group immediately.

   ![Policy created](images/18-policy-created.png)

---

## Exercise 3: Edit the policy

1. On the **Configuration** tab, select your policy (shown as *Bootcamp Cowork Pilot OU* in the screenshots).
2. Select the **Alerts** row. If you don't see it, select **User and group limits**.

   ![Open policy details](images/19-open-policy-details.png)

3. Scroll down past the spending limits to **Define alerts**.

   ![Edit limits](images/20-edit-limits.png)

4. Change the user threshold from 90% to **85%**, then select **Save changes**.

   ![Set 85 percent](images/21-set-85-percent.png)

5. Confirm the new value. **Save changes** is greyed out once there is nothing left to save.

   ![Changes saved](images/22-changes-saved.png)

### Knowledge check

A user is in your policy (per-user limit 7,500) and in the default policy (per-user limit 2,000). Both include Cowork. Which policy applies?

<details>
<summary>Show answer</summary>

**Yours.** Cowork assigns the policy with the highest per-user limit, then the largest policy limit, then the most recently created. The chosen policy applies in full: settings aren't combined, and a user who hits the limit doesn't fall back to another policy.

</details>

> [!NOTE]
> Moving a user between groups doesn't reset their consumption. Credits already used count against the new policy's limit.

---

## Exercise 4: Review and export consumption

1. Select the **Consumption** tab. Review usage by spending policy, user, group, service and funding source. In a new lab tenant the numbers can be small or zero.

   ![Consumption tab](images/23-consumption-tab.png)

2. Select **Users & groups**, then **Export**, to download per-user consumption (one row per user). With an Entra user export, this is the input to the chargeback app in Lab 6. If no credits have been used, the list shows 0 and the export may be empty.

   The screenshot shows the download from the **Policies** view. For Lab 6, make sure **Users & groups** is selected before you export.

   ![Export download](images/24-export-download.png)

3. Compare with the user view: in Cowork, any user can type `/cost` to see approximate credits for the open task and for the month. This is an in-product estimate, not a billing record.

---

## Exercise 5: Clean up

1. On the **Configuration** tab, find your policy, open **More actions (⋮)** and select **Delete**.

   ![More actions](images/26-more-actions.png)

2. Check the policy name in the message, then select **Delete policy**.

   ![Confirm delete](images/27-confirm-delete.png)

3. Confirm that only your policy was removed. **Don't delete the default policy or anyone else's.**

   ![Policy removed](images/28-policy-removed.png)

> [!NOTE]
> Deleting a policy doesn't remove, reset or refund credits. Spending policies are limits, not purchases, and past usage stays in the reports.

---

## Checkpoint

- [ ] You can name the Overview cards and what each shows.
- [ ] You created `Bootcamp-Cowork-Pilot-<INITIALS>`: Identity scope on the Bootcamp-Cowork-Pilot group, Cowork only, Auto-apply off, limits from Lab 4, alerts at 80% and user notifications at 90%.
- [ ] You changed the notification threshold to 85% and saved it.
- [ ] You exported a consumption CSV, or you know where to export it.
- [ ] You deleted your policy.

## Troubleshooting

| Problem | What to do |
|---|---|
| No **Cost management** node or **+ Add spending policy** button | You need the Global administrator or Billing administrator role. |
| Only **Get started** is shown | Usage-based billing isn't on. Ask the facilitator. |
| The policy won't save because of the per-user limit | Raise it to at least 2,000 credits, and set the policy limit at or above the minimum for the users it covers. |
| You can't pick individual users | Add them to a security group and select the group. |
| The **Model template** step is missing | It appears only when **Cowork** is selected. |

## References

- [Set up usage-based billing for Copilot Credits](https://learn.microsoft.com/en-us/copilot/implement/usage-based-billing-copilot-credits-setup)
- [Manage AI experiences enabled by usage-based billing](https://learn.microsoft.com/en-us/copilot/implement/usage-based-billing-manage-copilot-credits)
- [Monitor Copilot Credit spending](https://learn.microsoft.com/en-us/copilot/implement/usage-based-billing-copilot-credits-monitor-spending)
- [Pilot, decide, and operate a Copilot Cowork workflow](https://learn.microsoft.com/copilot/cowork/guidance/pilot-decide-operate)
- Boot camp Day 2 deck (FinOps II)
