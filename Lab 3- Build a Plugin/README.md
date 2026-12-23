# Lab 3 — Build a Learning Management plugin

> **Day 1 · Lab 3 of 6** · [← Lab 2](../lab-02-build-a-skill/README.md) · [All labs](../README.md) · [Lab 4 →](../lab-04-credit-estimator/README.md)

| Day | Level | Persona | Duration | Tool |
|-----|-------|---------|----------|------|
| 1 | 300 | Delivery consultant / maker | 30 minutes | Cowork → **Plugins**, Microsoft Learn MCP server, OneDrive |

**Objective.** Have Cowork build an installable Learning Management plugin with two custom skills (quizzes, and learning plans with presentations) and a connector to the Microsoft Learn MCP server. Then inspect the package, install it privately and test it end to end.

**Why it matters.** Skills carry the method; connectors give the agent access to systems. A plugin bundles both into one governed install, like hiring a specialist whose certification is the skill and whose badge is the connector.

> [!NOTE]
> In the current Cowork interface, plugins live on the **Plugins** page (left menu **Plugins**, or **+ → Plugins** in the message box), on the **Cowork** tab. Older screenshots and docs call this page **Customize → Plugins**. Both names refer to the same place.

## Before you start

- [ ] Cowork opens with your lab account, and the **Plugins** page shows **Add** in the top right. If it doesn't, custom plugin upload is turned off for your tenant; tell the facilitator.
- [ ] The facilitator has confirmed that the Microsoft Learn MCP server (`https://learn.microsoft.com/api/mcp`) is allowed. It's public, needs no sign-in and costs nothing to call.

| Exercise | What you do | Minutes |
|----------|-------------|---------|
| 1 | Explore the Plugins page | 4 |
| 2 | Have Cowork build the plugin package | 10 |
| 3 | Inspect the package before you install it | 4 |
| 4 | Install the plugin privately | 4 |
| 5 | Test both skills and the connector | 8 |

---

## Exercise 1 — Explore the Plugins page (4 min)

1. In Copilot, select **Plugins** in the left menu, then make sure the **Cowork** tab is selected.
2. Look at the sections: **Added** lists the plugins and skills already available to you, and **Discover** lists role and industry plugins you could add. **Add** (top right) is how a maker uploads a `.zip` package.

   ![The Plugins page: Plugins in the left menu, the Cowork tab, the Added section and the Add button](images/lab03-01.png)

> [!IMPORTANT]
> A plugin's manifest `id` is unique across the tenant. If two people upload a package with the same `id`, the second upload is refused with "This manifest ID already belongs to a plugin someone else owns." That's why every participant's package needs its own new GUID and a distinct short name.

---

## Exercise 2 — Have Cowork build the package (10 min)

### Step 2.1 — Send the plugin prompt

1. Select **New**, and make sure **Cowork** is selected in the message box. Leave the model on **Auto**.
2. Replace `<INITIALS>` with your initials, then paste the prompt and select **Send**. The first paragraph is the lablet prompt from the session; the requirements make the package match the Cowork plugin format.

   ```text
   Create a custom "Learning Management" Plugin that would use the Microsoft Learn MCP server and custom skills for doing quizzes to learn a topic and building custom learning plans and presentations on a tech topic. Package this all up in an installable package (zip) so I can install as a plugin.

   Requirements:
   - Use the Microsoft 365 app package format for Copilot Cowork plugins: manifest.json (manifestVersion 1.28) at the root of the zip, with color.png (192x192) and outline.png (32x32) icons, an agentSkills array and an agentConnectors array. Include only schema-defined fields.
   - id: a brand-new random GUID. name.short: "Learning Mgmt <INITIALS>". Fill developer name, websiteUrl, privacyUrl and termsOfUseUrl with https://learn.microsoft.com links.
   - Two skills, each in skills/<name>/SKILL.md, where <name> is kebab-case and matches the folder name exactly:
     1. learn-quiz - runs an interactive quiz on a technical topic: asks one multiple-choice question at a time, waits for my answer, explains the correct answer with a Microsoft Learn link, and gives a score at the end. Ground every question in Microsoft Learn content fetched through the connector.
     2. learn-plan-builder - builds a personalized learning plan (weeks, modules, Microsoft Learn links, checkpoints) for a technical topic or certification, and on request turns it into a short PowerPoint presentation.
     Each description must state when to use the skill, include trigger phrases, and stay under 1,024 characters.
   - One connector: id microsoft-learn, displayName "Microsoft Learn", remoteMcpServer mcpServerUrl https://learn.microsoft.com/api/mcp, authorization type None. Add mcpToolDescription pointing to tools/microsoft-learn-tools.json and include that file, describing the tools microsoft_docs_search, microsoft_docs_fetch and microsoft_code_sample_search.
   - Put every file at the root of the zip (no extra parent folder). Name it learning-management-<INITIALS>.zip and save it to the output folder.
   - When done, show me the manifest.json and list every file in the zip.
   ```

   ![The plugin prompt in the Cowork message box, and the Send button](images/lab03-02.png)

3. Watch the run. Cowork reads the 1.28 manifest schema, drafts the two `SKILL.md` files, writes `manifest.json` and the tools file, generates the icons, validates the package and zips it. Approve file operations if asked.

   ![Cowork working through the steps](images/lab03-03.png)

### Step 2.2 — Download the package

1. When the run finishes, Cowork summarizes what it checked and shows the package as an **Archive** card in its reply. The same file is listed under **Output** in the **Workspace** panel.

   ![The finished package: the Archive card in the reply and the zip under Output](images/lab03-04.png)

2. On the archive card, select **Open in OneDrive**.

   ![Open in OneDrive on the archive card](images/lab03-05.png)

3. OneDrive previews the zip and lists its contents. Select **Download** (the arrow in the top-left corner) to save `learning-management-<INITIALS>.zip` to your machine.

   ![The zip preview in OneDrive and the Download button](images/lab03-06.png)

> [!TIP]
> Cowork saves task outputs to your OneDrive. If you close the preview, go to **OneDrive → My files → Tasks**, open the folder for this task, then the **output** folder, and select the zip.
>
> ![The task folder in OneDrive → Tasks](images/lab03-07.png)
>
> ![The output folder inside the task folder](images/lab03-08.png)
>
> ![The zip inside the output folder](images/lab03-09.png)

---

## Exercise 3 — Inspect before you install (4 min)

Preview `manifest.json` in Cowork, or open it from the zip, and check each item. Treat a generated package like untrusted code: review it first.

![The zip contents: manifest.json, color.png, outline.png, skills and tools](images/lab03-10.png)

Open `manifest.json` and check:

- [ ] `manifestVersion` is `1.28`, and `id` is a GUID you haven't seen elsewhere.
- [ ] `name.short` includes your initials.
- [ ] `icons` point to `color.png` and `outline.png`, and both files are in the zip.
- [ ] `agentSkills` has two entries, `./skills/learn-quiz` and `./skills/learn-plan-builder`, and those folders exist with a `SKILL.md` each.
- [ ] In each `SKILL.md`, `name:` matches its folder name.
- [ ] `agentConnectors` has one entry with `mcpServerUrl` `https://learn.microsoft.com/api/mcp`.
- [ ] `tools/microsoft-learn-tools.json` exists.
- [ ] There are no extra fields such as `packageName`. The schema rejects unknown fields.

If anything differs, ask Cowork in the same task to fix that item and re-zip. To compare, the manifest should look roughly like this:

```json
{
  "$schema": "https://developer.microsoft.com/json-schemas/teams/v1.28/MicrosoftTeams.schema.json",
  "manifestVersion": "1.28",
  "version": "1.0.0",
  "id": "<NEW-GUID>",
  "developer": {
    "name": "Boot camp participant <INITIALS>",
    "websiteUrl": "https://learn.microsoft.com",
    "privacyUrl": "https://learn.microsoft.com",
    "termsOfUseUrl": "https://learn.microsoft.com"
  },
  "name": { "short": "Learning Mgmt <INITIALS>", "full": "Learning Management plugin for Copilot Cowork" },
  "description": {
    "short": "Quizzes and learning plans grounded in Microsoft Learn",
    "full": "Runs quizzes and builds learning plans and presentations on technical topics, grounded in Microsoft Learn through its MCP server."
  },
  "icons": { "color": "color.png", "outline": "outline.png" },
  "accentColor": "#2B579A",
  "agentSkills": [
    { "folder": "./skills/learn-quiz" },
    { "folder": "./skills/learn-plan-builder" }
  ],
  "agentConnectors": [
    {
      "id": "microsoft-learn",
      "displayName": "Microsoft Learn",
      "description": "Search and fetch official Microsoft documentation and code samples",
      "toolSource": {
        "remoteMcpServer": {
          "mcpServerUrl": "https://learn.microsoft.com/api/mcp",
          "mcpToolDescription": { "file": "./tools/microsoft-learn-tools.json" },
          "authorization": { "type": "None" }
        }
      }
    }
  ]
}
```

> [!NOTE]
> Plugins carry skills and MCP connectors. Agents, commands and hooks from Claude Code or Cursor plugins aren't converted into the Copilot manifest yet.

---

## Exercise 4 — Install privately (4 min)

1. Go back to the **Plugins** page (**Cowork** tab). Select **Add**, then **Upload**.

   ![Add, then Upload, on the Plugins page](images/lab03-11.png)

2. In **Upload a skill or plugin**, select **choose a file** (or drag the zip onto the box). The box accepts `.md`, `.zip` and `.skill` files.

   ![The Upload a skill or plugin dialog](images/lab03-12.png)

3. Select `learning-management-<INITIALS>.zip` from your **Downloads** folder, then select **Open**.

   ![Selecting the zip and selecting Open](images/lab03-13.png)

4. In **Publish "learning-management-<INITIALS>"**, select **Only you**, then **Publish**. This keeps the plugin private while you test.

   ![Only you selected, then Publish](images/lab03-14.png)

5. Check that **Learning Mgmt <INITIALS>** now appears first in **Added**. Select it to open its detail page.

   ![The new plugin in the Added section](images/lab03-15.png)

6. On the detail page, check that:
   - [ ] **Connections** lists **Microsoft Learn**
   - [ ] **Skills** lists **learn-quiz** and **learn-plan-builder**
   - [ ] the plugin's toggle (top right) is on

   ![The plugin detail page: the Microsoft Learn connection, both skills and the toggle](images/lab03-16.png)

> [!NOTE]
> If the upload is refused, read the error. The common causes are listed under [If you get stuck](#if-you-get-stuck). Fix the package in your Exercise 2 task and upload again.

---

## Exercise 5 — Test end to end (8 min)

### Step 5.1 — Quiz skill and connector

1. Select **New**, and make sure **Cowork** is selected. A new task picks up the plugin you just installed.

   ![New, and the Cowork toggle](images/lab03-17.png)

2. Paste this prompt and select **Send**:

   ```text
   Quiz me on Azure Functions triggers and bindings. Five questions, one at a time.
   ```

   ![The quiz prompt and the Send button](images/lab03-18.png)

3. Check that:
   - [ ] the activity shows **Reviewed custom skill Learning Mgmt <INITIALS> (learn-quiz)** and **Used Learning Mgmt <INITIALS>** (the calls to the Microsoft Learn tools)
   - [ ] the **Plugins** section of the **Workspace** panel lists your plugin

   ![The learn-quiz skill and the plugin's tool calls in the activity, and the plugin in the Workspace panel](images/lab03-19.png)

4. Answer the questions by replying with **A**, **B**, **C** or **D**. Check that each explanation ends with a **Learn more** link to a `learn.microsoft.com` page, and that the running score updates.

   ![A Learn more link and the running score after question 1](images/lab03-20.png)

   ![The explanation and score after question 2](images/lab03-21.png)

   ![The explanation and score after question 3](images/lab03-22.png)

5. After two or three questions, type **Stop** and send it.

   ![Stop typed in the message box](images/lab03-23.png)

6. **You should see** your score and a table of the questions you answered, with the correct answers.

   ![The final score and the summary table](images/lab03-24.png)

### Step 5.2 — Learning-plan skill and presentation

1. Select **New**, make sure **Cowork** is selected, paste this prompt and select **Send**:

   ```text
   Build me a two-week learning plan to prepare for the AZ-104 Azure Administrator exam, about 45 minutes a day, then turn it into a six-slide presentation I can share with my manager.
   ```

   ![The learning-plan prompt, the Cowork toggle and the Send button](images/lab03-25.png)

2. Check that:
   - [ ] **learn-plan-builder** loads (look for it in the activity)
   - [ ] the plan has weeks, daily modules with Microsoft Learn links, and checkpoints, with a **Sources (Microsoft Learn)** list at the end
   - [ ] a six-slide `.pptx` opens in the side panel (**1 of 6**) and appears under **Output**

   ![The Microsoft Learn sources and the six-slide presentation, with Open in PowerPoint](images/lab03-26.png)

3. Select two of the source links. In **Open external link?**, check that the address starts with `https://learn.microsoft.com`, then select **Open link**.

   ![Open external link: check the address, then Open link](images/lab03-27.png)

4. Confirm each link opens a real Microsoft Learn page.

   ![The AZ-104 study guide on Microsoft Learn](images/lab03-28.png)

5. Back in the task, type the command below in the message box. Select the **/cost** suggestion, then send it:

   ```text
   /cost
   ```

6. Write down the approximate **Copilot Credits** the task used: **\_\_\_\_ credits** (the reference run used **253**).

   ![The /cost result for the task, and the presentation under Output](images/lab03-29.png)

> [!NOTE]
> Running **/cost** is free. The number is approximate and depends on the model, effort and retries.

---

## Checkpoint

- [ ] `learning-management-<INITIALS>.zip` downloaded, and its manifest passed your Exercise 3 checks.
- [ ] The plugin is installed with **Only you** sharing and its toggle on.
- [ ] A quiz ran with **learn-quiz** loaded and Microsoft Learn links in the explanations.
- [ ] A learning plan and a six-slide presentation were produced with **learn-plan-builder** loaded.

## If you get stuck

| Problem | What to do |
|---------|------------|
| "This manifest ID already belongs to a plugin someone else owns" | Ask Cowork to generate a new GUID for `id`, change `name.short`, and re-zip. |
| "Property '…' has not been defined and the schema does not allow additional properties" | Remove the named field from `manifest.json`. The 1.28 schema allows only defined fields. |
| Upload fails on the connector or the tools file | Check that `tools/microsoft-learn-tools.json` is in the zip at the path in `mcpToolDescription`. At manifest version 1.28 this file is required. If the error is about authorization, ask Cowork to remove the `authorization` object and re-zip. |
| A skill doesn't appear on the plugin page | Check that the folder name and the `name:` in that `SKILL.md` match exactly, in kebab-case. |
| The quiz runs but never calls Microsoft Learn | Make sure you started a new task after installing. Check that the connector is listed and the toggle is on on the plugin page, and ask the facilitator whether the MCP server needs admin approval in the tenant. |
| **Add** is missing | Custom plugin upload is turned off by policy. The facilitator can share a pre-built copy with you instead. |
| You can't find the zip after closing the preview | In OneDrive, go to **My files → Tasks**, open this task's folder, then **output**. |

## Clean-up

- [ ] After the session, turn the plugin off or remove it on the **Plugins** page, unless you want to keep using it.

## Sources

- Boot camp Day 1 deck (plugin lablet prompt, plugin structure, design checklist)
- Microsoft Learn — [Build plugins for Copilot Cowork](https://learn.microsoft.com/en-us/copilot/cowork/cowork-plugin-development)
- Microsoft Learn — [Manage plugins for Copilot Cowork](https://learn.microsoft.com/en-us/copilot/cowork/cowork-manage-plugins)
- Microsoft Learn — [Microsoft Learn MCP Server](https://learn.microsoft.com/en-us/training/support/mcp)
- Microsoft Learn — [Credit usage for Microsoft Copilot Cowork tasks](https://learn.microsoft.com/en-us/copilot/implement/usage-based-billing-copilot-credits-cost)
