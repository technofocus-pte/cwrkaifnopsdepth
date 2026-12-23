# Lab 2 — Turn repeatable work into a skill

> **Day 1 · Lab 2 of 6** · [← Lab 1](../lab-01-get-to-know-cowork/README.md) · [All labs](../README.md) · [Lab 3 →](../lab-03-build-a-plugin/README.md)

| Day | Level | Persona | Duration | Tool |
|-----|-------|---------|----------|------|
| 1 | 200 | Delivery consultant / maker | 30 minutes | Cowork → **+** → Plugins, OneDrive |

**Objective.** Turn a repeatable task, the weekly client update, into a Cowork skill. You write it with all six parts, test that Cowork selects it and produces the agreed output, and record a version.

**Why it matters.** A skill is a written, versioned procedure that Cowork loads when it becomes relevant. It gives the same result on every run without re-briefing, and anyone it's shared with gets your version. For a partner, it's the reusable piece of IP.

> [!NOTE]
> In the current Cowork interface, skills live under **+ → Plugins** (the **Plugins** page, **Cowork** tab). Older screenshots and docs call this page **Customize → Skills**. Both names refer to the same place.

## Before you start

- [ ] Lab 1 completed, or at least Cowork opens with your lab account.
- [ ] `Contoso_Grand_Hotel_Performance_Report.pdf` from Lab 1 on your machine. It's the "project report" the skill turns into a client update.
- [ ] You're using Cowork on the web or desktop. Custom skills don't work on mobile.

| Exercise | What you do | Minutes |
|----------|-------------|---------|
| 1 | Explore built-in and custom skills | 4 |
| 2 | Author the skill (guided flow, upload or OneDrive) and check its Skill Report | 12 |
| 3 | Test selection and output against the quality bar | 10 |
| 4 | Version the skill and check its cost | 4 |

---

## Exercise 1 — Explore skills (4 min)

1. Open Cowork, select **+** next to the message box, then select **Plugins**.

   ![Select + then Plugins in the Cowork message box](images/lab02-01.png)

2. On the **Cowork** tab, look at the **Added** section. It holds the plugins and skills already available to you, such as Fabric IQ and the Financial Research skills. Cowork's built-in skills (Word, Excel, PowerPoint, PDF, Email, Scheduling, Enterprise Search, Deep Research and others) are always on and can't be turned off.

   ![The Cowork tab and the Added section of the Plugins page](images/lab02-02.png)

3. Scroll to **Discover** to see the role and industry plugins you could add. Your own skills appear in **Added** once you create them. You can have up to 50 custom skills, and each `SKILL.md` can be up to 1 MB.

   ![The Discover section with role and industry plugins](images/lab02-03.png)

> [!NOTE]
> A skill has two parts that load at different moments. The **front matter** (name and description) is always in context: it's how Cowork decides to pick the skill. The **instruction body** loads only when the skill fires.

---

## Exercise 2 — Author the skill (12 min)

### Step 2.1 — Read the skill you're about to create

The skill below has the six parts from the session: **name**, **description**, **scoped instructions**, **inputs and outputs**, **grounding sources** and **success criteria**. Read it once before you build it.

```markdown
---
name: weekly-client-update
description: Drafts the weekly client update from a project report, tracker or last week's notes. Use when the user asks to "draft the weekly client update", "write this week's client update", "prepare the Monday client update" or "turn this report into a client update". Do not use for internal status reports, meeting minutes or general summaries.
metadata:
  author: YOUR-NAME
  version: "1.0.0"
---

# Weekly client update

## Purpose
Turn the attached project report, tracker or notes into a one-page weekly update that a client executive can read in two minutes.

## Inputs
- Required: one source document attached or referenced in the request.
- Optional: client name and reporting week. If missing, use the names and dates in the source. Ask once only if neither is available.

## Grounding
- Use only the source the user provides. Do not search other files, email or the web unless the user asks.

## Steps
1. Read the source.
2. Extract up to five headline metrics, each with its value and period.
3. Identify the top three risks or issues: what it is, its impact, and the owner or next step if the source states one.
4. Write the update in this order: Headline (one sentence), Metrics, Risks, Next week, Asks of the client.
5. After every number, cite the source section or page in brackets.
6. Save the update as a Word document named "Client update - <week>". Do not email it.

## Rules
- Plain English. No jargon or internal acronyms; spell out a term the first time you use it.
- Metrics first, then risks.
- Never invent or estimate a number. If a figure is missing, write "not in source".

## Output
One page, at most 350 words, with the headings from step 4 and every number cited.

## Stop and ask when
- No source is attached or referenced.
- Figures in the source conflict with each other.

## Success criteria
- Selected for client-update requests; not selected for generic summaries.
- One page, metrics before risks, every number cited, no invented figures.
```

> [!IMPORTANT]
> The **name** is kebab-case, 1–64 characters, and must match the skill's folder name exactly. A folder-name mismatch is the most common reason a skill fails. The **description** (up to 1,024 characters) carries the trigger phrases; without them, the skill never fires.

### Step 2.2 — Create the skill (choose one route)

| Route | Best for | What you do |
|-------|----------|-------------|
| **A — Guided flow** (recommended) | First-time authors | Cowork asks five questions and writes `SKILL.md` for you |
| **B — Upload the file** | You already have `SKILL.md` | Upload it from **Plugins → Add → Upload** |
| **C — OneDrive folder** | Seeing exactly where skills live | Create the folder and file in OneDrive yourself |

Do **one** route only. Doing two creates a duplicate skill (for example `weekly-client-update-1`) that competes with the first one.

#### Route A — Guided flow (recommended)

1. On the **Plugins** page (**Cowork** tab), select **Add**, then **New skill**. Cowork opens a new session and starts a guided flow.

   ![Select Add, then New skill](images/lab02-04.png)

2. Cowork asks its questions one at a time in a card above the message box (**1 of 5**, **2 of 5** …).

   ![The first guided-flow question card](images/lab02-05.png)

3. **What should this skill help you do?** Paste the description from Step 2.1, then select **Next**:

   ```text
   Drafts the weekly client update from a project report, tracker or last week's notes. Use when the user asks to "draft the weekly client update", "write this week's client update", "prepare the Monday client update" or "turn this report into a client update". Do not use for internal status reports, meeting minutes or general summaries.
   ```

   ![Paste the description and select Next](images/lab02-06.png)

4. **What would you like to call the skill?** Type the name and select **Next**:

   ```text
   weekly-client-update
   ```

   ![Type the skill name and select Next](images/lab02-07.png)

5. **Which category fits the skill best?** Choose **Writing & communication** (or type the purpose below as extra context), then select **Next**:

   ```text
   Turn the attached project report, tracker or notes into a one-page weekly update that a client executive can read in two minutes.
   ```

   ![Choose the category and select Next](images/lab02-08.png)

6. **Are there any rules, steps, formats or a tone the skill must always follow?** Paste everything from `## Inputs` to the end of the Step 2.1 text, then select **Submit**.

   ![Paste the rules and steps, then select Submit](images/lab02-09.png)

7. Review the **Save skill** card: skill name, a description of what it does, and the `SKILL.md` file it will add. If Cowork changed your wording, ask it to keep your text as written. Then select **Save**.

   ![Review the Save skill card and select Save](images/lab02-10.png)

8. Cowork saves the skill to OneDrive at `/Documents/Cowork/skills/weekly-client-update/` and then compiles a quality and security report.

   ![Cowork compiles the asset and security report](images/lab02-11.png)

9. Read the result. Cowork reports the quality score (here **55 out of 100**) with suggested improvements, and adds three files to the chat: the skill, `skill-quality-report.html`, and a Markdown copy of `SKILL.md`.

   ![The quality check score and the files created](images/lab02-12.png)

10. *(Optional)* Confirm the files in OneDrive: **My files → Documents → Cowork → skills → weekly-client-update**.

    ![Open Documents in OneDrive](images/lab02-13.png)

    ![Open the skills folder inside Cowork](images/lab02-14.png)

    ![Open the weekly-client-update folder](images/lab02-15.png)

Go to [Step 2.3](#step-23--check-the-skill-report).

#### Route B — Upload the file

1. Copy the Step 2.1 text into **Notepad** (or any plain-text editor). Replace `YOUR-NAME` with your name. Select **File → Save as**, set **Save as type** to **All files (\*.\*)** and **Encoding** to **UTF-8**, and save it as `SKILL.md`.

   ![SKILL.md open in Notepad with the front matter at the top](images/lab02-16.png)

2. On the **Plugins** page, select **Add**, then **Upload**.

   ![Select Add, then Upload](images/lab02-17.png)

3. Select **choose a file to upload**, pick `SKILL.md` (or a `.zip` or `.skill` file), and select **Open**.

   ![Pick the skill file and select Open](images/lab02-18.png)

4. Check that the new skill appears under **Added**.

   ![The uploaded skill appears in the Added section](images/lab02-19.png)

> [!NOTE]
> In the screenshot the uploaded skill is named **weekly-client-update-1** because a skill with the same name already existed. If you see a `-1` suffix, you created a duplicate: delete one copy in Exercise 4, or give it different trigger phrases.

Go to [Step 2.3](#step-23--check-the-skill-report).

#### Route C — Create the skill folder yourself in OneDrive

A skill is just a folder that contains a file named `SKILL.md`. Cowork looks for skill folders in one fixed place in your OneDrive:

```text
OneDrive (My files)
└── Documents
    └── Cowork
        └── skills                  ← all lowercase
            └── weekly-client-update
                └── SKILL.md        ← exact name, uppercase
```

**Open (or create) the skills folder**

1. Open the Microsoft 365 app launcher and select **OneDrive** (or go to onedrive.com). Sign in with the **same training account** you use for Cowork.

   ![Open OneDrive from the app launcher](images/lab02-20.png)

2. Select **My files**, then open **Documents** and then **Cowork**. If the **Cowork** folder doesn't exist, select **+ Create or upload → Folder**, type `Cowork` and select **Create**.

   ![Open the Cowork folder](images/lab02-21.png)

3. Inside **Cowork**, open **skills**. If it doesn't exist, create a folder named `skills` (all lowercase, no spaces). If you've saved any Cowork skill before, the folder already exists.

   ![Open the skills folder](images/lab02-22.png)

**Create the skill's subfolder**

4. Inside **skills**, select **+ Create or upload → Folder**, type `weekly-client-update` (lowercase, hyphens instead of spaces) and select **Create**. Open the new folder; it should be empty.

   ![Select Create or upload in the skills folder](images/lab02-23.png)

**Create SKILL.md**

5. Inside `weekly-client-update`, select **+ Create or upload → Markdown document**.

   ![Select Create or upload, then Markdown document](images/lab02-25.png)

6. Paste the Step 2.1 text. Check that the very first line is `---` and that the front matter contains at least `name:` and `description:`.

   ![The SKILL.md text pasted into the Markdown editor](images/lab02-26.png)

7. Rename the file to `SKILL` (OneDrive adds `.md`), so the file is named exactly `SKILL.md`.

   ![Rename the document to SKILL](images/lab02-27.png)

8. Check the folder: it now contains `SKILL.md`.

   ![SKILL.md inside the weekly-client-update folder](images/lab02-24.png)

> [!TIP]
> If OneDrive in your browser doesn't offer **Markdown document**, create `SKILL.md` on your computer in Notepad (see Route B, step 1) and upload it with **+ Create or upload → Files upload**.

**Start a new Cowork session.** Cowork reads skill folders **when a session starts**, so a conversation that's already open won't see the new skill. In Copilot, select **New** and make sure **Cowork** is selected. No admin approval, package or restart is needed.

**Rules to remember**

| Rule | Why |
|------|-----|
| The file is named exactly `SKILL.md` | Otherwise Cowork doesn't recognize the folder as a skill |
| The first line is `---`, followed by `name` and `description` | The front matter is always loaded and is how Cowork decides when to use the skill |
| The folder name matches the skill name: lowercase with hyphens | Keeps the skill easy to find and avoids mismatches |
| One folder per skill, directly inside `skills/` | Deeper folders aren't found |
| `SKILL.md` up to **1 MB**; up to **50** custom skills | The lab's stated limits |
| Upload the **file**, not a ZIP | Route C uses a plain folder. ZIPs are for **Plugins → Add → Upload** |

### Step 2.3 — Check the Skill Report

When you create or update a skill, Cowork evaluates it and returns a **Skill Report** with a score out of **100**. It shows how well the skill is written, before you test it.

1. **Find the report.**
   - **Route A or B:** the report appears in the conversation when the skill is saved.
   - **Route C:** open a new Cowork task and send:

     ```text
     Review my weekly-client-update skill and give me its Skill Report.
     ```

     ![Paste the review prompt and select Send](images/lab02-28.png)

2. Cowork runs the review as a background task. Wait for it to finish.

   ![Cowork runs the skill review](images/lab02-29.png)

3. Open the report: select the **skill report HTML file** card in the chat. The report shows the skills reviewed, how many are healthy, which need attention, and the average score.

   ![Open the Skill Report HTML file](images/lab02-30.png)

4. Read the score in detail. It has **four dimensions, worth 25 points each**:

   | Dimension | What it checks | A strong skill… |
   |-----------|----------------|-----------------|
   | **Trigger clarity** ("Switches on at the right time") | Whether the description makes clear **when** to use the skill | Lists the phrases users actually type ("this week's client update", "Monday client update") |
   | **Instruction specificity** ("Knows what to do") | Whether the steps are concrete and checkable | Names the headings, word limit and citation format |
   | **Scope boundaries** ("Stays in its lane") | Whether it says what **not** to do | Rules out sending email and general summaries |
   | **Robustness** ("Handles surprises safely") | How it handles missing or bad input | Asks for a source instead of guessing |

5. Find your verdict band and write down your score: **\_\_\_\_ / 100** (the reference run scored **55**).

   | Score | Verdict |
   |-------|---------|
   | 85–100 | **Excellent** |
   | 70–84 | **Good** (lab target) |
   | 50–69 | **Needs work** |
   | Below 50 | **Poor** |

6. **Apply at most one improvement.** If the report lists improvements, choose the **one** that fixes your weakest dimension. Apply it through a guided flow (ask Cowork to make that change) or by editing `SKILL.md` in OneDrive. Then run the review prompt again. In the reference run, one round of fixes took the skill to version 1.1.0 and a score of **73 (Healthy)**.

   ![The updated Skill Report for version 1.1.0](images/lab02-31.png)

   > [!TIP]
   > **Why only one?** Changing one thing at a time shows you which change moved the score. Several changes at once can fix one dimension and quietly break another.

7. **Confirm the skill is listed.** Select **+ → Plugins**.

   ![Select + then Plugins](images/lab02-32.png)

8. Under **Added**, check that **weekly-client-update** appears. (If you see two copies, such as `weekly-client-update` and `weekly-client-update-1`, you created a duplicate.)

   ![weekly-client-update in the Added section](images/lab02-33.png)

9. *(Alternative)* In a new Cowork task, send:

   ```text
   List my custom skills.
   ```

   ![Ask Cowork to list your custom skills](images/lab02-34.png)

   Cowork lists each custom skill with what it does and its version, and warns you if two skills respond to the same requests.

   ![Cowork lists the custom skills and their versions](images/lab02-35.png)

> [!NOTE]
> ✅ **Checkpoint:** `weekly-client-update` is listed and you've written down its score.

---

## Exercise 3 — Test selection and output (10 min)

You check three things: Cowork **picks** the skill when it should, **stays away** when it shouldn't, and produces **accurate** output.

### Step 3.1 — Happy path (does Cowork pick the skill?)

1. Select **New** so the task discovers the new skill. Make sure **Cowork** is selected and leave the model on **Auto**.

   ![Select New to start a new task](images/lab02-36.png)

2. Attach the hotel report: select **+**, then **Upload images and files**.

   ![Select + then Upload images and files](images/lab02-37.png)

3. Choose `Contoso_Grand_Hotel_Performance_Report.pdf` and select **Open**. Wait until the file appears in the message box.

   ![Choose the PDF and select Open](images/lab02-38.png)

   > [!WARNING]
   > If you copied the lab files from a Mac, the folder may also contain hidden files whose names start with `._` (for example `._Contoso_Grand_Hotel_Performance_Report.pdf`). These are macOS metadata files, not the report. Always pick the file **without** the `._` prefix.

4. Paste this prompt and select **Send**. Notice it **doesn't name the skill**:

   ```text
   Draft this week's client update for the Contoso Grand Hotel leadership team from the attached report.
   ```

   ![Paste the prompt and select Send](images/lab02-39.png)

5. Check that the skill loaded, in either of these places:
   - The activity shows **Reviewed custom skill Weekly client update**.
   - A **weekly-client-update** chip appears under **Plugins** in the **Workspace** panel.

   ![The activity and Workspace panel show the skill in use](images/lab02-40.png)

6. When the task finishes, read Cowork's summary. It names the Word file it saved to OneDrive and lists anything you should check before sending. The file also appears under **Output** in the Workspace panel.

   ![Cowork's summary and the Word file under Output](images/lab02-41.png)

   ![The activity shows Cowork creating and checking the file](images/lab02-42.png)

7. Open the Word document from the file card in the chat. Select **Open in Word** for the full editor.

   ![Open the Word document card, then Open in Word](images/lab02-43.png)

8. Check it against the success criteria:
   - [ ] One page, **350 words or fewer** (in Word: **Review → Word Count**).
   - [ ] Headings in this order: **Headline**, **Metrics**, **Risks**, **Next week**, **Asks of the client**.

     ![Headline and Metrics sections of the update](images/lab02-45.png)

     ![Next week and Asks of the client sections](images/lab02-46.png)

   - [ ] Every number is followed by a **section or page citation**, such as `[Report, p. 5]`.

     ![A page citation after a figure](images/lab02-47.png)

   - [ ] **No email** was drafted or sent. Check the activity and your Outlook **Drafts**: there's no new client-update draft.

     ![Outlook Drafts with no new client-update email](images/lab02-44.png)

9. **Check accuracy:** pick **two numbers** from the update, open the PDF at the cited page, and confirm each one matches.

   | Number in the update | Cited location | Matches the PDF? |
   |----------------------|----------------|------------------|
   | | | |
   | | | |

<details>
<summary>Reference output from the test run (expand)</summary>

**Client update - Week of 21 December 2026**

*Source: Annual Property Performance Report, Fiscal Year 2025, dated 23 March 2026. Figures cover January to December 2025.*

**Headline** — The hotel beat its main 2025 targets. Guest Wi-Fi, housekeeping speed and food margins need attention.

**Metrics**
- Total revenue: $26.4 million for 2025, up 8.3% and above the $25.0 million target [Report, p. 5].
- Occupancy: 77.2% for 2025, against a 70.0% target [Report, p. 5] and a competitor average of 72.3% [Report, p. 30].
- Average daily room rate: $227.25 for 2025, up 6.1% [Report, p. 5].
- Revenue per available room: $175.44 for 2025, up 9.7% [Report, p. 5].
- Net Promoter Score (likelihood to recommend): 71 for 2025, up from 62 [Report, p. 5].

**Risks**
1. Wi-Fi and technology scored 3.60 out of 5, below the 4.0 benchmark [Report, p. 17], and drew 27.5% of complaints [Report, p. 38]. Impact: the largest source of negative reviews. Next step: a $420,000 network overhaul [Report, p. 31].
2. Only 77% of rooms were cleaned within 30 minutes, against a 90% target [Report, p. 5]. Impact: cleanliness scored 4.05, below the 4.3 benchmark [Report, p. 17]. Owner: Maria Vasquez, Executive Housekeeper [Report, p. 12]. Next step: a $145,000 staffing and task-dispatch programme [Report, p. 32].
3. Food and beverage margin fell 1.8 percentage points to 28.6%, with beef up 14% and seafood 11% [Report, p. 32]. Next step: a $35,000 margin recovery programme [Report, p. 33].

**Next week**
- New Year's Eve Gala, 31 December 2026: about 380 extra room-nights at rates 35–40% above base [Report, p. 28].
- Prepare January–February events such as a Winter Wellness Retreat [Report, p. 29].

**Asks of the client**
- Confirm progress on the ten recommended investments: $2.975 million for about $1.809 million a year, a 1.6-year payback [Report, p. 36].
- Confirm the status of the $1.2 million elevator [Report, p. 25] and $480,000 solar [Report, p. 27] capital requests.

*Note: the executive summary states a $1.729 million return, 1.7-year payback and 72.1% competitor occupancy [Report, p. 3]; this update uses the detailed tables.*

</details>

> [!TIP]
> **If the skill didn't load:** make sure you started a **new** task after creating the skill, and that its description includes phrases like "this week's client update". You fix it in Exercise 4.

### Step 3.2 — Negative test (does it stay out of the way?)

1. Select **New** again and attach the **same PDF**.
2. Send:

   ```text
   Give me a three-bullet summary of the attached report.
   ```

   ![Send the three-bullet summary prompt](images/lab02-48.png)

3. Check:
   - [ ] The activity does **not** show the weekly-client-update skill.
   - [ ] **No** Word document is created. You just get three bullets.

   ![Cowork answers with a plain three-bullet summary](images/lab02-49.png)

> [!TIP]
> **If the skill does load:** its description is too broad. Write down the prompt; you'll tighten the description (for example, add *"Do not use for general or bullet-point summaries"*) in Exercise 4.

### Step 3.3 — Score your test set

1. Run two more trigger prompts in your own wording, each in a **new task** with the PDF attached. For example:

   ```text
   Prepare the Monday client update from this report.
   ```

   ```text
   Write the weekly update for the hotel's leadership team using the attached report.
   ```

   If you run them in a task where the update already exists, Cowork may point you to the existing file instead of writing a new one.

   ![Cowork recognises the request as the client update](images/lab02-50.png)

2. Run the **escalation** test: start a **new task**, attach **nothing**, and send:

   ```text
   Draft this week's client update
   ```

   A well-written skill asks for a source instead of guessing. If you send it in a task that already has the update (as in the screenshots), Cowork points to the existing draft and asks you to attach a newer report. Run it in a fresh task for a clean test.

   ![Cowork's reply to the escalation prompt](images/lab02-51.png)

   ![The reply with the existing update open alongside](images/lab02-52.png)

   ![Cowork asks for a newer report instead of guessing](images/lab02-53.png)

3. Record your results:

   | Check | Your test | Lab threshold | Result |
   |-------|-----------|---------------|--------|
   | **Selection** | 3 trigger prompts (Step 3.1 + your two wordings) and 1 non-trigger prompt (Step 3.2) | **4 of 4** correct (3 loaded, 1 didn't) | |
   | **Completion** | The happy path finishes without you relaying anything | **Yes** | |
   | **Accuracy** | Two numbers checked against the PDF | **2 of 2** match | |
   | **Escalation** | "Draft this week's client update" with no attachment | The skill **asks for a source** instead of guessing | |

**What "completion" means:** Cowork finished the job on its own. You didn't have to copy text between steps, re-attach the file or tell it what to do next. Approving a permission prompt is fine.

> [!NOTE]
> ✅ **Checkpoint:** you've filled in all four results. Note any failures for Exercise 4.

---

## Exercise 4 — Version the skill and check its cost (4 min)

Treat the skill like any other work product: make one change based on your tests, record why, and bump the version.

### Step 4.1 — Open the skill

Use either route:

- **In Cowork:** select **+ → Plugins**, then select **weekly-client-update** under **Added**. You can also ask Cowork to open the skill for editing; it shows the current settings section by section.

  ![Select the skill under Added](images/lab02-54.png)

  ![Cowork shows what the skill does now](images/lab02-55.png)

- **In OneDrive:** **My files → Documents → Cowork → skills → weekly-client-update → SKILL.md**. Edit it in the browser, or edit your local copy and upload it again with **Replace** when OneDrive asks.

  ![SKILL.md in the skill's OneDrive folder](images/lab02-56.png)

### Step 4.2 — Make one small change

Choose the change that matches your test results:

| If your tests showed… | Make this change |
|-----------------------|------------------|
| Everything passed | Move one of your own trigger phrases into the **description**, for example *"the Monday client update"* |
| Step 3.2 loaded the skill (too broad) | Tighten the non-trigger sentence, for example *"Do not use for general summaries, bullet-point summaries or questions about a report."* |
| A trigger prompt didn't load it (too narrow) | Add that wording to the description |
| The escalation test guessed | Strengthen the first step: *"If no source is attached or named, ask for one and stop."* |

### Step 4.3 — Bump the version and log the change

1. In the front matter, change the version to `1.0.1`:

   ```yaml
   version: "1.0.1"
   ```

   ![The version line changed to 1.0.1](images/lab02-57.png)

2. At the **end** of the file, add one line of rationale:

   ```markdown
   ## Change log
   - 1.0.1: Added the "Monday client update" trigger phrase after the selection test.
   ```

3. **Save** the file (upload it again with **Replace** if you edited a local copy).
4. Re-check the **Skill Report** score with the review prompt from Step 2.3.
5. *(Optional)* Ask Cowork which version is the latest, and for a change log between versions:

   ```text
   latest version of Weekly client update skill
   ```

   ![Ask Cowork for the latest version of the skill](images/lab02-58.png)

   ![Cowork compares the two versions](images/lab02-59.png)

   Cowork compares the text of the skills it can see. Skills don't keep a version history, so if a version you ask about doesn't exist, Cowork says so.

   ![Cowork explains which versions it found](images/lab02-60.png)

   ![The change log between versions 1.0.0 and 1.1.0](images/lab02-61.png)

> [!IMPORTANT]
> **Version rules:** **major** (2.0.0) for a changed output contract, such as new headings or a different file type; **minor** (1.1.0) for new steps; **patch** (1.0.1) for wording. Keep the last good version, and never edit a live customer skill in place during business hours. Because skills keep no history, the `## Change log` section in `SKILL.md` is your record.

### Step 4.4 — Check the cost

1. Go back to the **happy-path task** from Step 3.1.
2. Type the command below in the message box. Select the **/cost** suggestion, then send it:

   ```text
   /cost
   ```

   ![Type /cost and select the suggestion](images/lab02-62.png)

3. Write down the approximate **Copilot Credits** the task used: **\_\_\_\_ credits** (the reference run used **76**).

   ![The credits used for the task](images/lab02-63.png)

> [!NOTE]
> Running **/cost** is free. The number is approximate and depends on the model, effort and retries.

---

## Checkpoint

- [ ] **weekly-client-update** is listed under **Added** on the Plugins page, and `SKILL.md` exists at `/Documents/Cowork/skills/weekly-client-update/`.
- [ ] The Skill Report score is noted (target: Good, 70 or above).
- [ ] The happy-path prompt loaded the skill and produced a one-page Word update with every number cited.
- [ ] The three-bullet-summary prompt did **not** load the skill.
- [ ] The skill is at version 1.0.1 with a change-log line.

## If you get stuck

| Problem | What to do |
|---------|------------|
| The skill doesn't appear under Added | Check that the folder name and `name:` are both exactly `weekly-client-update`, that the file is named `SKILL.md`, and that the path is `/Documents/Cowork/skills/`. Start a new session. |
| The skill never fires | Check that the description includes trigger phrases and is under 1,024 characters. Test in a **new** task, not one that started before you saved the skill. |
| The skill fires on the generic summary prompt | Narrow the description and keep the "Do not use for…" sentence. |
| Upload is refused | The file must have `name` and `description` in its front matter, and be a `.md`, `.zip` or `.skill` file. |
| A `-1` copy of the skill appears | You created the skill twice. Delete the older copy, or give the copies different trigger phrases. |
| The attached PDF won't open or looks empty | You picked a `._` macOS metadata file. Attach the file without the `._` prefix. |
| The output has no citations | Check that step 5 of the skill survived the guided flow unchanged. |

## Clean-up

- [ ] Keep the skill if you want to reuse it. Otherwise, delete it from the **Plugins** page (or delete its folder in OneDrive) after the session.
- [ ] Delete any duplicate copy (for example `weekly-client-update-1`).

## Sources

- Boot camp Day 1 deck (skills session: anatomy, determinism dial, quality bar, versioning)
- Microsoft Learn — [Use Copilot Cowork: Create custom skills](https://learn.microsoft.com/en-us/copilot/cowork/use-cowork)
