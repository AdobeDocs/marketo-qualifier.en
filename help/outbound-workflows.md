---
title: Create and manage Outbound Workflows
description: Learn how to create Outbound Workflows, write and preview personalized touchpoint emails, and review outreach in [!DNL Adobe Marketo Qualifier].
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/n3FbuiM2zF9QSqaKx1bhBSdbsf-w7vEsEGjCQTBo3g4'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: abf46024-b86e-4240-96ee-3f23636dfc27
    internal-label: Outbound Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
---

# Outbound Workflows

An Outbound Workflow is a goal-driven outreach cadence. You define the goal and targeting criteria. AI then proposes a multitouch cadence. Write the email content yourself, use AI-written sections, or combine both. Before you activate the cadence, review and approve each email.

To browse your workflows, select **[!UICONTROL Outbound workflows]** in the left navigation.

![Outbound workflows landing page with the Browse tab and workflow table](assets/outbound-workflows-default.png){width="800" zoomable="yes"}

An Outbound Workflow connects four elements:

* **Goal**—The outcome you want from the outreach, such as booking a discovery call or increasing event registration.
* **Targeting filters**—Conditions that determine which prospects are eligible.
* **Touchpoint cadence**—The ordered sequence of email, phone call, and LinkedIn InMail steps.
* **Personalized email content**—Fixed copy, personalization tokens, data questions, and AI-written sections that resolve for each prospect.

The AI uses the goal to suggest targeting filters, design the cadence, draft touchpoint prompts, and personalize every generated email.

## Key concepts

| Concept | Description |
| --- | --- |
| **Outbound Workflow** | A reusable outbound activity defined by a goal, targeting filters, cadence, and settings. |
| **Goal** | What the outreach should accomplish. |
| **Touchpoint** | One step in the cadence (email, phone call, or LinkedIn InMail), scheduled relative to enrollment. |
| **Touchpoint content** | The subject and body you configure for an email step, including fixed text, personalization tokens, data questions, and AI instructions. |
| **Personalization token** | A placeholder for a CRM or Marketo field, with optional default text when the prospect has no value. |
| **Data question** | A question whose answer is retrieved from the prospect's Marketo data and inserted into the email. |
| **AI instruction** | Instructions for a specific section that AI writes for each prospect, while text outside the instruction stays as written. |
| **Preview** | A sample email generated for a selected prospect so that you can check the touchpoint before adding prospects. Previewing does not send an email or enroll the prospect. |
| **Cadence** | The full sequence of touchpoints: how many, in what order, and on which days. |
| **Targeting filter** | A condition that limits the Outbound Workflow to a subset of prospects. |
| **Draft** | A generated email that is not yet approved. Each draft shows whether it passed all quality checks or needs edits. |
| **Quality checks** | Checks that score generated drafts against instructions, writing quality, and formatting before approval. |
| **Reasoning** | The AI's explanation of how it wrote a given email, including the signals and data sources it used. |
| **Enrollment** | Approving a prospect's drafts, which activates the cadence and queues emails to send during the Outbound Workflow's send window. |

The following sections explain how to create an Outbound Workflow, review generated emails, approve prospects, and manage Outbound Workflows.

## Create an Outbound Workflow

The compact configuration experience organizes workflow setup around the goal, targeting, touchpoints, and settings. Use the section navigation to move between them. To generate emails, save the workflow and add prospects.

1. In the left navigation, select **[!UICONTROL Outbound Workflows]**.
1. On the **[!UICONTROL Browse]** tab, select **[!UICONTROL + Create Outbound Workflow]** in the upper-right corner.

Administrators can assign the Outbound Workflow to a teammate instead of the administrator. Before launching the workflow, select **[!UICONTROL Assign User]** from the dropdown and choose the assigned user.

### Define your goal {#step-1-define-your-goal}

The goal defines the intended outcome and guides targeting, cadence, and email generation.

1. To write your own goal, select **[!UICONTROL Start from scratch]**, or to use a saved template, select **[!UICONTROL Start from template]**.

1. Select one of the **[!UICONTROL Recommended goals]** matched to your company. Each recommendation includes a short explanation of why it fits. To fill in the goal, select a recommendation. To browse the full set of recommendations, select **[!UICONTROL View all]**, or enter your own goal. You can also choose from the **[!UICONTROL Popular goals]** list.
1. Continue to targeting.

State a specific outcome in the goal. For example, enter `Book a 15-minute discovery call with marketing leaders evaluating campaign automation` instead of `Promote campaign automation`.

The AI preserves goal requirements exactly in the generated touchpoints. Include exact sentences, required opening or closing lines, named sessions and dates, or a specific structure when the generated content must preserve them.

### Configure targeting filters {#step-2-configure-targeting-filters}

Targeting filters define which prospects are eligible. When you add prospects later, only those prospects who match these filters appear in the selection list.

Describe the CRM leads or contacts you want to reach in plain language. For example, enter `Contacts with open opportunities closing in the next 30 days`, or use a built-in example prompt. [!DNL Adobe Marketo Qualifier] converts the description into filters that you can review and edit before saving. If part of the description cannot be converted into a filter, it is flagged so that you can review the condition rather than unknowingly leave it out.

The filter builder uses the same experience as [Marketing Highlights filters](prospects.md#filter-by-marketing-highlights) on the Prospects page. Use it to add, edit, or clear conditions.

1. Review the filters generated from your description, or select a filter to add a condition manually.
1. Choose the operator and enter or select the values for each condition.
1. Add, edit, or clear conditions to refine the audience.
1. Select **[!UICONTROL Preview leads]** or **[!UICONTROL Preview contacts]** to see which prospects match.
1. Review the preview and adjust the filters if needed before continuing to touchpoints.

Targeting can use activity type, score, rating, and other available attributes. Combine criteria with [!DNL AND] or [!DNL OR], and use operators such as equals, contains, greater than, less than, and between.

Every filter from the **[!UICONTROL Leads]** and **[!UICONTROL Contacts]** lists can be used in targeting, including account, opportunity, linked-record, and number fields, workflow status, and contact categories. Administrators choose which CRM fields are filterable in [inbound mapping](integrations.md#map-crm-fields-inbound-mapping).

All targeting filters are saved with the workflow and applied automatically when you add prospects. [Agent suggestions](tasks.md#agent-suggestions) use the same full set of filters, so recommended prospects match your targeting criteria.

### Get recommendations from Marketing Highlights {#automatically-enroll-prospects-from-marketing-highlights}

An Outbound Workflow can evaluate leads and activity from Marketing Highlights against its targeting criteria. Send leads from a trigger or batch Smart Campaign with the **[!UICONTROL Send to Marketo Qualifier]** flow step in [!DNL Marketo Engage]. See [Set up Marketing Highlights](marketing-highlights-setup.md).

When the criteria match, [!DNL Marketo Qualifier] resolves the lead's owner from Salesforce or Microsoft Dynamics 365 and recommends the lead only to the assigned representative. Leads are not enrolled automatically.

Recommendations follow this sequence:

1. The representative defines the workflow's targeting criteria.
1. A lead arrives in Marketing Highlights from a Marketo Engage Smart Campaign.
1. Marketo Qualifier matches the lead to its CRM owner and evaluates the lead and activity against the owner's eligible workflows.
1. When the criteria match, the assigned owner receives a recommendation in **[!UICONTROL Tasks]** > **[!UICONTROL Agent suggestions]**.
1. The assigned owner reviews the recommended prospect and generated emails, then [approves and enrolls the prospect](#approve-and-enroll-prospects) before outreach begins.

If another representative is already contacting the prospect, [!DNL Marketo Qualifier] displays a warning before duplicate outreach starts.

### Configure touchpoints {#step-3-generate-and-review-touchpoints}

After you configure targeting, AI analyzes the goal and targeting criteria, defines the cadence, and suggests content for each touchpoint. The cadence can include email, phone call, and LinkedIn InMail steps.

To configure an email during workflow creation, open **[!UICONTROL Touchpoints]**, select its step in the sequence, and select **[!UICONTROL Edit]**. To change an existing workflow, open **[!UICONTROL Configurations]** > **[!UICONTROL Goals & touchpoints]** and select the email step.

![Touchpoint editor with a subject, fixed copy, a CRM token with default text, an AI instruction, and a booking link](assets/touchpoint-editor-content.png){width="800" zoomable="yes"}

The editor gives you control over which parts stay fixed and which parts change for each prospect:

| Content | What happens for each prospect |
| --- | --- |
| Fixed text | Your wording stays as written. |
| Personalization token | The selected CRM or Marketo field value replaces the token, or its default text is used when the value is missing. |
| Data question | The answer from the prospect's Marketo data is inserted into the email. |
| AI instruction | AI writes the marked section using your instructions and the available prospect context. |
| Booking link | Your configured booking link is inserted with the display text you choose. |

An email without AI instructions is a static email: its body keeps your wording, with personalization placeholders filled in. There is no separate static-email setting. A blank subject is handled separately: AI writes a subject line for each prospect even when you wrote the body yourself.

To see an interactive explanation of the editor without changing your content, expand **[!UICONTROL See how it works]**.

#### Write the subject and body

1. To use your own subject, enter it in **[!UICONTROL Subject]**.

   You can include personalization tokens in the subject. Leave the subject blank if you want AI to write it for each prospect.

1. Enter the body text that you want to keep unchanged.
1. Use the formatting toolbar to apply emphasis, lists, alignment, or links.
1. Add personalization tokens, data questions, or AI-written sections where the content should vary.

The email signature configured in [Profile settings](profile-settings.md#email-settings) is appended automatically. Avoid typing the same signature into every touchpoint.

#### Insert personalization tokens and fallback text

Use tokens for values that already exist in CRM or Marketo, rather than asking AI to invent a name, title, or company.

1. Place the cursor where the value should appear in the subject or body.
1. Select **[!UICONTROL Personalize]**, then choose **[!UICONTROL CRM]** or **[!UICONTROL Marketo]**.
1. Search or browse the available fields and select a token.

   CRM fields are grouped by source object, including **[!UICONTROL Lead]**, **[!UICONTROL Contact]**, and **[!UICONTROL Account]**. Check the source when several objects have fields with the same name.

1. To handle a missing field value, enter fallback text in **[!UICONTROL Default value]** and select **[!UICONTROL Add default]**.

   For example, use `there` as the default for a first-name token so that the greeting reads `Hello there,` when the name is missing.

   ![Default value editor for a CRM first-name token with there as fallback text](assets/touchpoint-token-fallback.png){width="800" zoomable="yes"}

1. To change the fallback later, select the inserted token, edit **[!UICONTROL Default value]**, and select **[!UICONTROL Update]**.

You can also type `/` in the subject or body to open token insertion.

For leads, contact and account tokens use the lead's linked records. For example, use a contact job title token to personalize a lead's email with the linked contact's role. CRM tokens for fields that link to another record insert that record's name, such as the campaign name, rather than its ID.

#### Insert a data question

Use a data question when you need an answer about the prospect's Marketo activity rather than a single stored field. For example, ask about the prospect's most recent meaningful engagement or last event attended.

1. Place the cursor where the answer should appear and select **[!UICONTROL Personalize]** > **[!UICONTROL Marketo]**.

   ![Marketo personalization menu with suggested data questions and the Write your own question option](assets/touchpoint-marketo-questions.png){width="800" zoomable="yes"}

1. Select a suggested question, such as **[!UICONTROL Recent engagement]**, or select **[!UICONTROL Write your own question]** and type the question in the inserted placeholder.
1. Preview the touchpoint for prospects with and without relevant activity before using the answer in outreach.

Keep the surrounding copy appropriate for the answer. A question inserts an answer at its position; use an AI instruction instead when you want AI to write a complete sentence or paragraph.

#### Add AI-written sections

Use AI instructions only for the parts that need to be written for each prospect. Keep approved wording outside the instruction.

1. To add a new instruction, place the cursor in the body and select **[!UICONTROL Write with AI]**.
1. Enter what AI should write in the highlighted section.

   For example, enter `Write one brief sentence about lead qualification for a software marketing leader. Use no claims about recent activity.`

1. To turn existing text into an instruction, select that text and select **[!UICONTROL Write with AI]**.
1. Preview the email to check both the AI-written section and the fixed copy around it.

The editor shows a count of personalization tokens and AI instructions below the body. Use the highlighting and counts to check that text you intend to send verbatim has not been marked as an AI instruction.

To adjust the shared writing guidance, select **[!UICONTROL Customize writing style]** above the sequence, then open **[!UICONTROL Email instructions]** in Profile settings. See [Email drafting context](profile-settings.md#email-drafting-context).

#### Insert your booking link

Configure your booking link in [Profile settings](profile-settings.md#calendar-configuration) before using it in outreach.

1. Place the cursor where you want the link and select **[!UICONTROL Insert booking link]**.
1. In **[!UICONTROL Display as]**, enter the text that the recipient should see.

   For example, enter `Explore lead qualification together`, or leave it empty to use **[!UICONTROL Book a meeting]**.

1. Select **[!UICONTROL Add label]**.

To change the text later, select the booking-link placeholder and update its label. See [Meeting booking](#meeting-booking) for booking behavior and tracking.

#### Preview an email for a prospect

Preview each email touchpoint before adding prospects. Previewing generates a sample only; it does not send an email or enroll the selected prospect.

1. In the email step, switch from **[!UICONTROL Edit]** to **[!UICONTROL Preview]**.
1. Next to **[!UICONTROL To]**, select **[!UICONTROL Choose prospect source]**.
1. Choose **[!UICONTROL Leads]**, **[!UICONTROL Contacts]**, **[!UICONTROL People list]**, or **[!UICONTROL Marketing highlights]**, then select a prospect.
1. Wait for the preview to finish, then review the resolved subject and body.

   Check the fixed wording, token values, fallback text, data answers, and AI-written sections. Also check that a configured booking link and your signature appear as intended.

   ![Completed touchpoint preview for a fictional prospect, with fallback greeting and an AI-written sentence](assets/touchpoint-preview-result.png){width="800" zoomable="yes"}

1. To refine the result, return to **[!UICONTROL Edit]**, change the content, and switch to **[!UICONTROL Preview]** again.
1. Repeat with a few prospects, including prospects with missing field values.

>[!NOTE]
>
>A preview is not the final email saved for outreach. Final emails are generated when you add prospects, and updated prospect data or context can change the content. Previewing does not replace [reviewing and approving the final emails](#review-and-refine-generated-emails).

#### Set the touchpoint delay

Under **[!UICONTROL Send]**, select **[!UICONTROL Now]** for no wait. To add a delay, select **[!UICONTROL After]**, enter an amount, and choose **[!UICONTROL Days]**, **[!UICONTROL Hours]**, or **[!UICONTROL Minutes]**. The delay is relative to enrollment for the first touchpoint or completion of the preceding touchpoint for later steps. The workflow's send window still controls when emails can be sent.

#### Regenerate the cadence

If the cadence is not what you want, select **[!UICONTROL Regenerate]** and enter a refinement instruction. For example:

* `Use three touchpoints across two weeks`
* `Lead with an executive briefing offer in the first email`
* `Add a nurture touch focused on a relevant case study`

AI rewrites the full cadence based on your instruction. To adjust one email touchpoint, edit its content instead of regenerating the entire cadence.

#### Use the Knowledge Center in prompts

If your organization has built a [Knowledge Center](admin-settings.md#knowledge-center) playbook, refer to it in an AI instruction. Name the document and describe the context to use. For example, enter `Use the ABC positioning guide from the Knowledge Center and focus on the security value proposition`.

When the cadence and content are ready, continue to settings.

Refine and preview the touchpoint content before generating prospect emails. The same template is used for every selected prospect.

### Configure Outbound Workflow settings {#step-4-configure-outbound-workflow-settings}

The **[!UICONTROL Settings]** section controls how the Outbound Workflow runs.

![Settings panel](assets/create-workflow-settings.png){width="800" zoomable="yes"}

1. Review the **[!UICONTROL Outbound Workflow name]** and change it if needed.
1. In **[!UICONTROL Max prospects per Outbound Workflow]**, confirm the maximum number of prospects that the Outbound Workflow can manage at once.
1. Set the **[!UICONTROL Send window]** for the hours when outbound emails are allowed to send.
1. Select the days of the week when emails can send. To avoid weekend sends, select only the weekdays instead of using a separate **[!UICONTROL Skip Weekends]** setting.
1. Choose whether to send during each prospect's most active hours.
1. To stop follow-up touchpoints automatically once a prospect books a meeting, turn on **[!UICONTROL Meeting Booking Pause]**.
1. Choose whether to use each prospect's time zone or the Outbound Workflow **[!UICONTROL Time zone]** for send timing. If you use the Outbound Workflow time zone, confirm that it matches your audience.
1. Under **[!UICONTROL Permissions]**, keep **[!UICONTROL Private]** (the default) or select **[!UICONTROL Shared with everyone]**. For details, see [Share an Outbound Workflow](#share-an-outbound-workflow).
1. Select **[!UICONTROL Save and add prospects]** to open the prospect selection view.

To revert the send window, time zone, days, follow-up and out-of-office rules, visibility, and suggestion cadence back to their defaults, turn on **[!UICONTROL Reset to default settings]**. The Outbound Workflow name is left unchanged.

An administrator configures the opt-out footer globally, which applies to outbound emails independently of the Outbound Workflow settings. See [Configure global email opt-out](integrations.md#configure-global-email-opt-out).

### Add prospects and start email generation {#step-5-add-prospects-and-start-email-generation}

After saving, add prospects from the selection view. The targeting filters you configured are applied.

You can also add leads to an existing Outbound Workflow from a [Smart audience (Beta) list](smart-audience.md#add-leads-to-an-outbound-workflow). Review the selected leads and workflow before confirming. Adding leads does not replace the email review and approval steps described below.

1. Review the list.

   Rows typically include prospect name, account, email, job title, engagement status, and prospect status.

1. Adjust filters here if you need to expand or narrow the list.
1. Select prospects using the checkboxes.

   Use the select-all checkbox to select prospects in bulk. To select a range, select one prospect, then hold Shift and select another to include the eligible prospects between them in the current list order.

   Check the selected count before continuing. You can deselect individual prospects or clear the selection. Your selection is kept as you scroll or page through the same list and carries over to **[!UICONTROL Review touchpoints]**. Ineligible prospects remain unavailable, with the reason shown.

1. To start per-prospect email generation, select **[!UICONTROL Next: Review touchpoints]**.

AI generates a personalized email for each selected prospect and email touchpoint. Phone and LinkedIn InMail touchpoints remain scheduled steps.

The **[!UICONTROL Review touchpoints]** page shows progress as drafts are written, checked, and scored. The **[!UICONTROL Generation summary]** shows how many prospects' drafts are ready while the rest are still being written. The chart fills in as checks finish, and the page updates automatically without a refresh. To continue working during generation, select **[!UICONTROL Notify when ready]**.

For each prospect, Marketo Qualifier resolves the touchpoint's personalization tokens and data questions and generates any AI-written sections. AI instructions can use person and account data, engagement history, and recent news. Fixed text outside those instructions stays as written.

Generated emails use any additional data saved against a prospect, including [custom fields imported with the prospect](prospects.md#build-your-prospect-list), so drafts are more relevant. There is no fixed list of supported fields, and new or custom fields work without extra setup. The AI uses this data when it is relevant; if a prospect has no extra data, email generation works as before.

Emails can also be generated in the prospect's language, with correct greetings, natural phrasing, and business tone. Supported languages include French, German, Spanish, and more.

## Review and refine generated emails

The **[!UICONTROL Review touchpoints]** page helps you find drafts that need attention before you approve outreach. [!DNL Marketo Qualifier] checks generated drafts and automatically rewrites a draft that misses a quality check, then checks it again. If it still misses a check, the prospect is flagged for review. Flagged prospects cannot be approved and their emails are not sent until you fix the drafts or [skip review](#skip-review-for-a-flagged-prospect).

1. To open **[!UICONTROL Review touchpoints]** from the Outbound Workflow detail view, select **[!UICONTROL Review drafts]** in the banner.
1. Review the **[!UICONTROL Generation summary]**. It shows the percentage and number of prospects whose drafts passed every check, with prospects grouped by readiness.

   ![Generation summary with draft-readiness groups and scores across five quality checks](assets/review-touchpoints-quality-checks.png){width="800" zoomable="yes"}

1. To focus the prospect list, select a group:

   * **[!UICONTROL Passed all checks]**: Every draft passed every quality check.
   * **[!UICONTROL Flagged for review]**: At least one draft has a check to review and fix before sending.
   * **[!UICONTROL Not generated]**: Drafts could not be written. To see why, select the prospect.

1. To load a prospect's touchpoints on the right, select their name in the list on the left. To return to the full list, select **[!UICONTROL View all prospects]**.
1. To read a touchpoint's full subject line and body, expand it.

### Review quality checks

The **[!UICONTROL Quality checks]** chart scores drafts from 0 to 100 on five checks:

* **[!UICONTROL Workflow instruction match]**: How well the draft follows its touchpoint instructions, with factual claims supported by the available information.
* **[!UICONTROL Custom instruction match]**: How well the draft follows your custom instructions for tone, wording, and writing style.
* **[!UICONTROL Copy readiness]**: Whether the subject and body contain finished copy for the recipient, with personalization resolved and internal material kept out.
* **[!UICONTROL Natural writing style]**: Whether the draft avoids canned language and formulaic phrasing.
* **[!UICONTROL Formatting correctness]**: Whether the draft avoids unrequested em dashes and broken lists, and includes correctly placed and formatted meeting links when needed.

To find where drafts need work, compare **[!UICONTROL All prospects]**, **[!UICONTROL Passed all checks]**, and **[!UICONTROL Flagged for review]**. To see what a check measures and how each group scored, point to the check.

Each touchpoint shows **[!UICONTROL Passed all checks]** or **[!UICONTROL Edits needed]**. For a flagged prospect, a banner identifies how many checks need review and links to the affected steps.

1. To open the affected touchpoint, select its step link in the banner.
1. Expand the touchpoint marked **[!UICONTROL Edits needed]**.
1. Under **[!UICONTROL Reasoning]**, review the **[!UICONTROL Quote from the draft]**, the **[!UICONTROL Issue]**, and the **[!UICONTROL Suggested fix]**.
1. Edit or rewrite the draft, then review the result before approving it.

### Skip review for a flagged prospect

Skip review only after reading the flagged drafts and deciding that they are suitable to send as written. Skipping review overrides the flagged checks and marks the prospect **[!UICONTROL Approved and ready to send]**.

1. Select the flagged prospect and read the affected touchpoints.
1. Select **[!UICONTROL Skip review]** in the banner.
1. Review the confirmation and confirm that you want to skip review.

The action is recorded in the prospect's **[!UICONTROL Activity]**. To reverse it, select **[!UICONTROL Undo]** in the confirmation message.

### Rewrite drafts for selected prospects

To change drafts for several prospects without restarting the Outbound Workflow, use **[!UICONTROL Rewrite]**.

1. In **[!UICONTROL Review touchpoints]**, select prospects using their checkboxes.
1. Select **[!UICONTROL Rewrite]**.
1. For prospects with existing drafts, choose all touchpoints or specific touchpoints. Add custom instructions if needed, such as `Focus on the prospect's recent funding round`.
1. Confirm the rewrite, then review the new drafts and quality-check results.

For prospects in **[!UICONTROL Not generated]**, Rewrite generates drafts for all touchpoints using the Outbound Workflow's touchpoint instructions. You can select these prospects together with prospects who already have drafts. Your touchpoint selection and custom instructions apply to existing drafts; the other prospects receive drafts for all touchpoints.

To rewrite a single email in the editor, use **[!UICONTROL Generate with AI]** instead.

### Read the AI reasoning

For each generated email, **[!UICONTROL Reasoning]** explains how the AI crafted that message, including signals, attributes, and sources. Review this information and validate personalization before you approve.

### Edit emails directly

For small wording or tone changes:

1. To open the editor, select the **[!UICONTROL Edit]** icon on the expanded touchpoint.
1. Edit the subject line or body.
1. Select **[!UICONTROL Save]**.

### Refine emails with AI

For structural or emphasis changes, use **[!UICONTROL Generate with AI]**. AI rewrites the email while retaining its personalization context.

1. In the email editor, select **[!UICONTROL Generate with AI]**.

1. Enter a clear instruction, for example:
   * `Make it shorter and more direct. Keep it under 100 words.`
   * `Focus more on the prospect's role and how the solution helps them specifically.`
   * `Change the call-to-action to suggest a 15-minute introductory call instead.`
1. Review the revision and edit it if needed.
1. Select **[!UICONTROL Save]**.

>[!TIP]
>
>Use direct edits for wording and tone changes. Use **[!UICONTROL Generate with AI]** to rewrite the email.

## Approve and enroll prospects

Approval activates the cadence for a prospect. The system does not send emails to a prospect until you approve and enroll them.

For a flagged prospect, fix the drafts before approval or use [Skip review](#skip-review-for-a-flagged-prospect) to override the flagged checks. Skipping review marks the prospect **[!UICONTROL Approved and ready to send]**.

1. In **[!UICONTROL Review touchpoints]**, select the prospects whose emails you have reviewed and are ready to send.

   Use individual checkboxes or the select-all checkbox. Check the selected count, deselect any prospects you are not ready to approve, or clear the selection and start again.

1. Select **[!UICONTROL Approve and enroll prospects]** in the lower-right corner.

Selecting prospects does not approve their emails or send outreach. Approval and eligibility requirements apply to bulk selections as they do to individual prospects.

Approved emails are sent according to the Outbound Workflow's selected days, send window, active-hours option, and time-zone setting. A touchpoint with zero delay sends immediately; every other touchpoint follows its configured delay. Prospects awaiting approval remain available in **[!UICONTROL Review touchpoints]**, grouped under **[!UICONTROL Passed all checks]** or **[!UICONTROL Flagged for review]**. Prospects without drafts appear under **[!UICONTROL Not generated]**.

## Share an Outbound Workflow

Each Outbound Workflow has a **[!UICONTROL Permissions]** setting. Outbound Workflows are **[!UICONTROL Private]** by default. To make an Outbound Workflow available to the team, the owner can select **[!UICONTROL Shared with everyone]**.

>[!CAUTION]
>
>Sharing is permanent. After an Outbound Workflow is set to **[!UICONTROL Shared with everyone]**, it cannot be changed back to **[!UICONTROL Private]**.

On a shared Outbound Workflow, teammates can enroll their own prospects. Each person can manage or pause only the prospects that they enrolled, including when using bulk actions. The Outbound Workflow owner alone can edit plan-level settings, such as the send window and time zone. These settings are read-only for other users. To change touchpoints on a running Outbound Workflow, duplicate it and edit the copy.

When you enroll prospects in a shared Outbound Workflow, choose whether email is sent as the workflow administrator or as each lead's assigned representative.

Use these filters to keep shared Outbound Workflows and results focused:

* On **[!UICONTROL Engaged Prospects]** and **[!UICONTROL Performance]**, use **[!UICONTROL Enrolled by]** to filter prospects by the user who enrolled them. The filter defaults to prospects that you enrolled.
* On the Outbound Workflows page's **[!UICONTROL Overview]** tab, use **[!UICONTROL Enrolled by]** to filter results. See [Review the Outbound Workflows overview](#review-the-outbound-workflows-overview).
* On the **[!UICONTROL Browse]** tab, use the sharing filter to select **[!UICONTROL Shared by me]**, **[!UICONTROL Shared with me]**, **[!UICONTROL Private]**, or **[!UICONTROL All]**.

## Review and send AI draft replies

When a prospect replies to an Outbound Workflow email, you can review, edit, and send an AI draft reply from the workflow's **[!UICONTROL Engaged Prospects]** view without switching to Tasks. For how the draft uses conversation context and which messages need a personal response, see [Reply to a prospect with an agent suggestion](tasks.md#reply-to-a-prospect-with-an-agent-suggestion).

1. Open the Outbound Workflow and select **[!UICONTROL Engaged Prospects]**.
1. Select the **[!UICONTROL AI draft reply to review]** tag next to a prospect.

   The tag's info icon explains that the prospect replied and a draft is ready. You can also find the draft below the email it answers in the prospect's touchpoints, labeled **[!UICONTROL Reply to this email]**.

1. Read the prospect's message, which appears above the suggested response.
1. Edit the draft as needed.
1. Select **[!UICONTROL Approve and send]** to send the reply, or **[!UICONTROL Reject reply]** to discard it.

   A confirmation appears after either action.

To open the full email conversation, select **[!UICONTROL View thread]**.

Each draft shows its status: **[!UICONTROL Pending review]**, **[!UICONTROL Sent]**, **[!UICONTROL Rejected]**, or **[!UICONTROL Cancelled]**. Only the prospect's assigned owner can approve or reject a draft. If a draft cannot be acted on, the buttons are unavailable and a message explains why.

## Out-of-office reply handling

When a prospect replies with an out-of-office message, the Outbound Workflow handles it automatically.

* **Automatic resume**: On by default. If the out-of-office reply includes a return date, the Outbound Workflow resumes the cadence on that date. If no return date is given, the Outbound Workflow resumes after a resume-after buffer that your team can configure.
* **Manual options**: A representative can still select **[!UICONTROL Resume now]** or schedule a specific resume date. See [Manage existing Outbound Workflows](#manage-existing-outbound-workflows).

### Opt-out requests in replies

When a prospect requests to stop receiving email, [!DNL Marketo Qualifier] automatically marks the prospect as opted out. This status is the same **[!UICONTROL Opted out]** status and badge as selecting the opt-out link, and no further touchpoints are sent. Any configured CRM status update works as it does for an opt-out link.

Only clear requests count. For example, "I'm not the right person" or "not right now" is handled like any other reply, not as an opt-out. No setup is needed; reply opt-outs work alongside the opt-out link configured in [Admin Settings](admin-settings.md#configure-global-email-opt-out).

## Duplicate an Outbound Workflow

You can duplicate an Outbound Workflow that you created or that is shared with you. Duplicate it from the **[!UICONTROL Browse]** tab's Outbound Workflows list or from the workflow's detail view.

The copy includes the original goal, targeting, touchpoints, and settings, but not its prospects. The copy starts as a **[!UICONTROL Draft]** with **[!UICONTROL Private]** permissions, so you can review and edit it before adding prospects or sharing it. The original workflow and its prospects are not affected.

To change the touchpoints of a running Outbound Workflow, duplicate it and edit the copy. Add prospects to the copy; prospects already enrolled in the original continue on its cadence without interruption. Each workflow has its own results in [Outbound performance](performance.md).

## Manage existing Outbound Workflows

On the **[!UICONTROL Outbound Workflows]** page, the **[!UICONTROL Browse]** tab lists every Outbound Workflow available to you. Each card shows the goal, configured touchpoints, and performance metrics. Use this view to monitor Outbound Workflows, review drafts, add prospects, or duplicate a workflow.

### Review the Outbound Workflows overview

To see results across Outbound Workflows, select the **[!UICONTROL Overview]** tab on the **[!UICONTROL Outbound Workflows]** page.

![Outbound Workflows Overview with the Enrolled by filter cleared to show organization-wide results](assets/outbound-workflows-overview.png){width="800" zoomable="yes"}

The **[!UICONTROL Enrolled by]** filter defaults to you for every user, including administrators. To see results for the whole organization, clear the filter. Use **[!UICONTROL Time period]** to choose the reporting window.

The overview includes these tiles:

* **[!UICONTROL Active prospects]**
* **[!UICONTROL Emails sent]**
* **[!UICONTROL Email opens]**
* **[!UICONTROL Email clicks]**
* **[!UICONTROL Email replies]**
* **[!UICONTROL Meetings booked]**

The **[!UICONTROL Activity over time]** chart shows email engagement and meetings booked over the selected period. **[!UICONTROL Prospect engagement]** shows Engaged, Active, and Completed prospects.

The tiles, chart, and Engaged and Active prospect counts follow the **[!UICONTROL Enrolled by]** filter and selected time period. **[!UICONTROL Completed prospects]** is an all-time count and does not follow these controls.

For the same filter and time period, **[!UICONTROL Active prospects]** and **[!UICONTROL Meetings booked]** match the **[!UICONTROL Overview]** tab in [Outbound performance](performance.md#overview-tab). Meetings booked counts bookings made during the selected period, rather than prospects whose current status is Meeting booked.

## Email outbox

The [Email Outbox](email-outbox.md) lists the automated emails sent on your behalf and any replies.

## Meeting booking

Your personal booking page in [!DNL Adobe Marketo Qualifier] lets prospects schedule time with you using open times from your connected Outlook or Google calendar. Times appear in the prospect's own time zone.

* **Booking links**—Connect your calendar and set your availability in [Profile settings](profile-settings.md#calendar-configuration). Marketo Qualifier creates your booking link and adds it to Outbound Workflow emails. You do not need to create, paste, or maintain a scheduling URL.
* **Cadence placement**—Marketo Qualifier inserts your booking link at relevant points in a cadence. To place it yourself, select **[!UICONTROL Insert booking link]** in the touchpoint editor and enter your own text in **[!UICONTROL Display as]**, or leave it empty to show **[!UICONTROL Book a meeting]**. See [Insert your booking link](#insert-your-booking-link).
* **Booking pause**—When a prospect books a meeting, **[!UICONTROL Meeting Booking Pause]** stops further follow-ups. See [Step 4: Configure Outbound Workflow settings](#step-4-configure-outbound-workflow-settings).

Prospects enter their details in a short booking form and choose an available time. The form details are saved to the prospect in Marketo Qualifier and sent to [!DNL Marketo Engage]. After booking, the prospect receives the confirmation email configured in your profile. You can include a Microsoft Teams meeting link in the confirmation.

Your booking link works wherever it is shared. If a prospect forwards your email and a colleague books through the link, the meeting is booked with you and counted for you.

Each booking is recorded and linked to the Outbound Workflow and representative behind it. The booked-meetings list brings together the prospect, meeting date and time, and representative. Track **[!UICONTROL Meetings booked]** on the [Outbound performance](performance.md#meetings-booked) page.

Booked meetings are also recorded on the matching person in Marketo Engage through [activity sync](integrations.md#configure-activity-sync-outbound-mapping).

## Outbound Workflow best practices

* **Define a specific goal.** Targeting, cadence, and emails all derive from the goal. State the outcome that you want the Outbound Workflow to achieve.
* **Finalize touchpoint content before per-prospect generation.** Check which parts are fixed and which are AI instructions before generating drafts. To refine existing drafts for several prospects, use **[!UICONTROL Rewrite]**.
* **Preview every email touchpoint with a few prospects.** Check tokens, fallback text, and AI-written sections before adding prospects, including cases where field values or activity are missing.
* **Use Reasoning as a quality check.** If the wrong signal is emphasized or a relevant signal is missing, edit the email or rewrite the selected drafts with clearer instructions.
* **Match the editing tool to the change.** Use direct edits for wording and tone. Use **[!UICONTROL Generate with AI]** for restructuring or reframing.
* **Approve only what you have reviewed.** Expand touchpoints, read the content, and refine where needed before enrollment.
* **Start with flagged drafts.** Select **[!UICONTROL Flagged for review]** and use each **[!UICONTROL Suggested fix]** to address issues. Skip review only after reading the drafts and deciding that they are suitable to send as written.

>[!MORELIKETHIS]
>
>* [Tasks](tasks.md)
>* [Knowledge Center](admin-settings.md#knowledge-center)
>* [Outbound performance](performance.md)
