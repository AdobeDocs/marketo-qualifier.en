---
title: Create and manage Outbound Workflows
description: Learn how to create, share, review, and manage AI-generated Outbound Workflows in [!DNL Adobe Marketo Qualifier] to run goal-driven outreach cadences.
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

An Outbound Workflow is a goal-driven outreach cadence. You define the goal and targeting criteria. AI then proposes a multitouch cadence and writes personalized email content for each prospect. Before you activate the cadence, review and approve each email.

An Outbound Workflow connects four elements:

* **Goal**—The outcome you want from the outreach, such as booking a discovery call or increasing event registration.
* **Targeting filters**—Conditions that determine which prospects are eligible.
* **Touchpoint cadence**—The ordered sequence of email, phone call, and LinkedIn InMail steps.
* **Personalized email content**—AI-generated content based on the prospect profile, account context, engagement history, and recent news.

The AI uses the goal to suggest targeting filters, design the cadence, draft touchpoint prompts, and personalize every generated email.

## Key concepts

| Concept | Description |
| --- | --- |
| **Outbound Workflow** | A reusable outbound activity defined by a goal, targeting filters, cadence, and settings. |
| **Goal** | What the outreach should accomplish. |
| **Touchpoint** | One step in the cadence (email, phone call, or LinkedIn InMail), scheduled relative to enrollment. |
| **Touchpoint prompt** | Instructions the AI follows when generating an email subject line and body for a prospect, including tone, length, focus, and call to action. |
| **Cadence** | The full sequence of touchpoints: how many, in what order, and on which days. |
| **Targeting filter** | A condition that limits the Outbound Workflow to a subset of prospects. |
| **Draft** | A generated email that is ready for review but not yet approved. |
| **Reasoning** | The AI's explanation of how it wrote a given email, including the signals and data sources it used. |
| **Enrollment** | Approving a prospect's drafts, which activates the cadence and queues emails to send during the Outbound Workflow's send window. |

The following sections explain how to create an Outbound Workflow, review generated emails, approve prospects, and manage Outbound Workflows.

## Create an Outbound Workflow

The compact configuration experience organizes workflow setup around the goal, targeting, touchpoints, and settings. Use the section navigation to move between them. After you save the workflow, add prospects to generate their emails.

1. In the left navigation, select **[!UICONTROL Outbound Workflows]**.
1. On the **[!UICONTROL Browse]** tab, select **[!UICONTROL + Create Outbound Workflow]** in the upper-right corner.

Administrators can assign the Outbound Workflow to a teammate instead of themselves. Before launching the workflow, select **[!UICONTROL Assign User]** from the dropdown and choose the teammate.

### Define your goal {#step-1-define-your-goal}

The goal defines the intended outcome and guides targeting, cadence, and email generation.

1. To write your own goal, select **[!UICONTROL Start from scratch]**, or to use a saved template, select **[!UICONTROL Start from template]**.

1. Select one of the **[!UICONTROL Recommended goals]** matched to your company. Each recommendation includes a short explanation of why it fits. To fill in the goal, select a recommendation. To browse the full set of recommendations, select **[!UICONTROL View all]**, or enter your own goal. You can also choose from the **[!UICONTROL Popular goals]** list.
1. Continue to targeting.

State a specific outcome in the goal. For example, enter `Book a 15-minute discovery call with marketing leaders evaluating campaign automation` instead of `Promote campaign automation`.

The AI preserves requirements in the goal exactly in the generated touchpoints. Include exact sentences, required opening or closing lines, named sessions and dates, or a specific structure when the generated content must preserve them.

### Configure targeting filters {#step-2-configure-targeting-filters}

Targeting filters define which prospects are eligible. When you add prospects later, only those prospects who match these filters appear in the selection list.

Describe the CRM leads or contacts you want to reach in plain language. For example, enter `Contacts with open opportunities closing in the next 30 days`, or use a built-in example prompt to get started. [!DNL Adobe Marketo Qualifier] converts the description into filters that you can review and edit before saving. If part of the description cannot be converted into a filter, it is flagged so that you can review the condition rather than unknowingly leave it out.

The filter builder uses the same experience as [Marketing Highlights filters](prospects.md#filter-by-marketing-highlights) on the Prospects page. Use it to add, edit, or clear conditions.

1. Review the filters generated from your description, or select a filter to add a condition manually.
1. Choose the operator and enter or select the values for each condition.
1. Add, edit, or clear conditions to refine the audience.
1. Select **[!UICONTROL Preview leads]** or **[!UICONTROL Preview contacts]** to see which prospects match.
1. Review the preview and adjust the filters if needed before continuing to touchpoints.

Targeting can use activity type, score, rating, and other available attributes. Combine criteria with [!DNL AND] or [!DNL OR], and use operators such as equals, contains, greater than, less than, and between.

Every filter from the **[!UICONTROL Leads]** and **[!UICONTROL Contacts]** lists can be used in targeting, including account fields, opportunity fields, linked-record and number fields, Outbound Workflow status, and contact categories such as **[!UICONTROL My Opportunity Contacts]**. Administrators choose which CRM fields are filterable in [inbound mapping](integrations.md#map-crm-fields-inbound-mapping).

All targeting filters are saved with the workflow and applied automatically when you add prospects. [Agent suggestions](tasks.md#agent-suggestions) use the same full set of filters, so recommended prospects match your targeting criteria.

### Get recommendations from Marketing Highlights {#automatically-enroll-prospects-from-marketing-highlights}

An Outbound Workflow can evaluate leads and activity from Marketing Highlights against its targeting criteria. Send leads from a trigger or batch Smart Campaign with the **[!UICONTROL Send to Marketo Qualifier]** flow step in [!DNL Marketo Engage]. See [Set up Marketing Highlights](marketing-highlights-setup.md).

When the criteria match, [!DNL Marketo Qualifier] resolves the lead's owner from Salesforce or Microsoft Dynamics 365 and recommends the lead only to that representative. Leads are not enrolled automatically.

Recommendations follow this sequence:

1. A representative defines the workflow's targeting criteria.
1. A lead arrives in Marketing Highlights from a Marketo Engage Smart Campaign.
1. Marketo Qualifier matches the lead to its CRM owner and evaluates the lead and activity against the owner's eligible workflows.
1. When the criteria match, the owner receives a recommendation in **[!UICONTROL Tasks]** > **[!UICONTROL Agent suggestions]**.
1. The owner reviews the recommended prospect and generated emails, then [approves and enrolls the prospect](#approve-and-enroll-prospects) before outreach begins.

If another representative is already contacting the prospect, [!DNL Marketo Qualifier] displays a warning before duplicate outreach starts.

### Configure touchpoints {#step-3-generate-and-review-touchpoints}

After you configure targeting, AI analyzes the goal and targeting criteria, defines the cadence, and writes a prompt for each touchpoint. The cadence can include email, phone call, and LinkedIn InMail steps.

The touchpoints use a sequence layout that makes the order of steps easy to scan.

![Touchpoints](assets/create-workflow-touchpoints.png){width="800" zoomable="yes"}

To read its prompt, expand an email touchpoint. The prompt guides the AI as it writes each prospect's email, including tone, length, focus, and call to action.

To insert a field in the email subject or body, select **[!UICONTROL Personalize]** in the email editor. CRM and Marketo tokens fill in each prospect's values, with optional fallback text when a value is missing.

For leads, contact and account tokens use the lead's linked records. For example, use a contact job title token to personalize a lead's email with the linked contact's role. The token picker identifies the source object so that you can distinguish lead, contact, and account fields with the same name.

CRM tokens for fields that link to another record insert that record's name, such as the campaign name, rather than its ID.

To insert your booking link, select **[!UICONTROL Meeting booking]** and enter the link text. Leave the text empty to show **[!UICONTROL Book a meeting]**. See [Meeting booking](#meeting-booking).

#### Regenerate the cadence

If the cadence is not what you want, select **[!UICONTROL Regenerate]** and enter a refinement instruction. For example:

* `Use three touchpoints across two weeks`
* `Lead with an executive briefing offer in the first email`
* `Add a nurture touch focused on a relevant case study`

AI rewrites the full cadence based on your instruction. To adjust one email touchpoint, edit its prompt instead of regenerating the entire cadence.

Set a touchpoint delay in days, hours, and minutes. Set the days, hours, and minutes to `0` to send the touchpoint with no wait after enrollment or completion of the preceding touchpoint. Use a longer delay to space later touchpoints within the cadence.

#### Use the Knowledge Center in prompts

If your organization has built a [Knowledge Center](admin-settings.md#knowledge-center) playbook, refer to it in the prompt. Name the document and describe the context to use. For example, enter `Use the ABC positioning guide from the Knowledge Center and focus on the security value proposition`.

When the cadence and prompts are ready, continue to settings.

Refine the touchpoint prompts before generating prospect emails. AI uses these prompts for every selected prospect.

### Configure Outbound Workflow settings {#step-4-configure-outbound-workflow-settings}

The **[!UICONTROL Settings]** section controls how the Outbound Workflow runs.

![Settings panel](assets/create-workflow-settings.png){width="800" zoomable="yes"}

1. Review the **[!UICONTROL Outbound Workflow name]** and change it if needed.
1. In **[!UICONTROL Max prospects per Outbound Workflow]**, confirm the maximum number of prospects that the Outbound Workflow can manage at once.
1. Set the **[!UICONTROL Send window]** for the hours when outbound emails are allowed to send.
1. Select the days of the week when emails can send. To avoid weekend sends, select only the weekdays instead of using a separate **[!UICONTROL Skip Weekends]** setting.
1. Choose whether to send during each prospect's most active hours.
1. To stop follow-up touchpoints automatically once a prospect books a meeting, turn on **[!UICONTROL Meeting Booking Pause]**.
1. Choose whether to use each prospect's time zone or the Outbound Workflow **[!UICONTROL Timezone]** for send timing. If you use the Outbound Workflow time zone, confirm that it matches your audience.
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

AI generates a personalized email for each selected prospect and email touchpoint. Phone and LinkedIn InMail touchpoints remain scheduled steps. To continue working during generation, select **[!UICONTROL Notify when ready]**.

For each prospect, the AI combines the touchpoint prompt with person and account data, engagement history, and recent news to produce a subject line and body.

Generated emails use any additional data saved against a prospect, including [custom fields imported with the prospect](prospects.md#build-your-prospect-list), so drafts are more relevant. There is no fixed list of supported fields, and new or custom fields work without extra setup. The AI uses this data when it is relevant; if a prospect has no extra data, email generation works as before.

Emails can also be generated in the prospect's language, with correct greetings, natural phrasing, and appropriate business tone. Supported languages include French, German, Spanish, and more.

## Review and refine generated emails

When generation finishes, the Outbound Workflow detail view prompts you to review the drafts. [!DNL Marketo Qualifier] does not send email until you approve it.

Before a draft appears for review, [!DNL Marketo Qualifier] checks it against quality guidelines. If it falls short, the draft is rewritten using specific feedback and checked again. The same guidelines inform the first draft, so most emails meet them on the first pass. The checks ensure that:

* The email body contains only the message for the prospect, without internal notes, reasoning, or source references.
* A meeting request appears only when your calendar is connected in [Profile settings](profile-settings.md#calendar-configuration) and the touchpoint prompt asks for a meeting request.
* Bulleted lists are formatted correctly.
* The email avoids common AI-sounding patterns, including em dashes, lists of three used for rhythm, "not just X, but Y" phrasing, and overused cliches.

You still review, edit, and approve every email before it is sent. Reasoning, direct edits, and **[!UICONTROL Generate with AI]** work as before.

1. In the Outbound Workflow detail view, select **[!UICONTROL Review drafts]** in the banner.
1. The **[!UICONTROL Review touchpoints]** step has two tabs:
   * **[!UICONTROL Ready for Review]**—Emails that have finished generating.
   * **[!UICONTROL Generating]**—Emails that are still being written.
1. To load a prospect's touchpoints on the right, select the prospect's name in the list on the left.
1. To expand a touchpoint and read the full subject line and body, use its chevron (**>**).

### Read the AI reasoning

For each generated email, **[!UICONTROL Reasoning]** explains how the AI crafted that message, including signals, attributes, and sources that shaped the content and call to action. Review this information and validate personalization before you approve.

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

1. In **[!UICONTROL Review touchpoints]**, select the prospects whose emails you have reviewed and are ready to send.

   Use individual checkboxes or the select-all checkbox. Check the selected count, deselect any prospects you are not ready to approve, or clear the selection and start again.

1. Select **[!UICONTROL Approve and enroll prospects]** in the lower-right corner.

Selecting prospects does not approve their emails or send outreach. Approval and eligibility requirements apply to bulk selections as they do to individual prospects.

Approved emails are sent according to the Outbound Workflow's selected days, send window, active-hours option, and time-zone setting. A touchpoint with zero delay sends immediately; every other touchpoint follows its configured delay. Unapproved prospects remain in **[!UICONTROL Ready for Review]**.

## Share an Outbound Workflow

Each Outbound Workflow has a **[!UICONTROL Permissions]** setting. Outbound Workflows are **[!UICONTROL Private]** by default. To make an Outbound Workflow available to the team, the owner can select **[!UICONTROL Shared with everyone]**.

>[!CAUTION]
>
>Sharing is permanent. After an Outbound Workflow is set to **[!UICONTROL Shared with everyone]**, it cannot be changed back to **[!UICONTROL Private]**.

On a shared Outbound Workflow, teammates can enroll their own prospects. Each person can manage or pause only the prospects that they enrolled, including when using bulk actions. The Outbound Workflow owner alone can edit plan-level settings, such as the send window and time zone. These settings are read-only for teammates. To change touchpoints on a running Outbound Workflow, duplicate it and edit the copy.

When you enroll prospects in a shared Outbound Workflow, choose whether email is sent as the workflow owner or as each lead's assigned representative.

Use these filters to keep shared Outbound Workflows and results focused:

* On **[!UICONTROL Engaged Prospects]** and **[!UICONTROL Performance]**, use **[!UICONTROL Enrolled by]** to filter prospects by the person who enrolled them. The filter defaults to prospects that you enrolled.
* On the **[!UICONTROL Browse]** tab, use the sharing filter to select **[!UICONTROL Shared by me]**, **[!UICONTROL Shared with me]**, **[!UICONTROL Private]**, or **[!UICONTROL All]**.

## Review and send AI draft replies

When a prospect replies to an Outbound Workflow email, you can review, edit, and send an AI draft reply directly from the workflow's **[!UICONTROL Engaged Prospects]** view without switching to Tasks. For how the draft uses conversation context and which messages need a personal response, see [Reply to a prospect with an agent suggestion](tasks.md#reply-to-a-prospect-with-an-agent-suggestion).

1. Open the Outbound Workflow and select **[!UICONTROL Engaged Prospects]**.
1. Select the **[!UICONTROL AI draft reply to review]** tag next to a prospect.

   The tag's info icon explains that the prospect replied and a draft is ready. You can also find the draft below the email it answers in the prospect's touchpoints, labeled **[!UICONTROL Reply to this email]**.

1. Read the prospect's message, which appears above the suggested response.
1. Edit the draft as needed.
1. Select **[!UICONTROL Approve and send]** to send the reply, or **[!UICONTROL Reject reply]** to discard it.

   A confirmation appears after either action.

To open the full email conversation, select **[!UICONTROL View thread]**.

Each draft shows its status: **[!UICONTROL Pending review]**, **[!UICONTROL Sent]**, **[!UICONTROL Rejected]**, or **[!UICONTROL Cancelled]**. Only the prospect's owner can approve or reject a draft. If a draft cannot be acted on, the buttons are unavailable and a message explains why.

## Out-of-office reply handling

When a prospect replies with an out-of-office message, the Outbound Workflow handles it automatically.

* **Automatic resume**: On by default. If the out-of-office reply includes a return date, the Outbound Workflow resumes the cadence on that date. If no return date is given, the Outbound Workflow resumes after a resume-after buffer that your team can configure.
* **Manual options**: A rep can still select **[!UICONTROL Resume now]** or schedule a specific resume date. See [Manage existing Outbound Workflows](#manage-existing-outbound-workflows).

### Opt-out requests in replies

When a prospect replies with a clear request to stop receiving email, such as "please stop emailing me," "unsubscribe," "remove me from this list," or "take me off your list," [!DNL Marketo Qualifier] automatically marks the prospect as opted out. This is the same **[!UICONTROL Opted out]** status and badge as selecting the opt-out link, and no further touchpoints are sent. Any configured CRM status update works as it does for an opt-out link.

Only clear requests count. For example, "I'm not the right person" or "not right now" is handled like any other reply, not as an opt-out. No setup is needed; reply opt-outs work alongside the opt-out link configured in [Admin Settings](admin-settings.md#configure-global-email-opt-out).

## Duplicate an Outbound Workflow

You can duplicate an Outbound Workflow that you created or that is shared with you. Duplicate it from the **[!UICONTROL Browse]** tab's Outbound Workflows list or from the workflow's detail view.

The copy includes the original goal, targeting, touchpoints, and settings, but not its prospects. The copy starts as a **[!UICONTROL Draft]** with **[!UICONTROL Private]** permissions, so you can review and edit it before adding prospects or sharing it. The original workflow and its prospects are not affected.

To change the touchpoints of a running Outbound Workflow, duplicate it and edit the copy. Add prospects to the copy; prospects already enrolled in the original continue on its cadence without interruption. Each workflow has its own results in [Outbound performance](performance.md).

## Manage existing Outbound Workflows

On the **[!UICONTROL Outbound Workflows]** page, the **[!UICONTROL Browse]** tab lists every Outbound Workflow available to you. Each card shows the goal, configured touchpoints, and performance metrics. Use this view to monitor Outbound Workflows, review drafts, add prospects, or duplicate a workflow.

## Email outbox

The [Email Outbox](email-outbox.md) lists the automated emails sent on your behalf and any replies.

## Meeting booking

Your personal booking page in [!DNL Adobe Marketo Qualifier] lets prospects schedule time with you using open times from your connected Outlook or Google calendar. Times appear in the prospect's own time zone.

* **Booking links**—Connect your calendar and set your availability in [Profile settings](profile-settings.md#calendar-configuration). Marketo Qualifier creates your booking link and adds it to Outbound Workflow emails. You do not need to create, paste, or maintain a scheduling URL.
* **Cadence placement**—Marketo Qualifier inserts your booking link at relevant points in a cadence. To place it yourself, select **[!UICONTROL Meeting booking]** in the email editor and enter your link text, or leave it empty to show **[!UICONTROL Book a meeting]**.
* **Booking pause**—When a prospect books a meeting, **[!UICONTROL Meeting Booking Pause]** stops further follow-ups. See [Step 4: Configure Outbound Workflow settings](#step-4-configure-outbound-workflow-settings).

Prospects enter their details in a short booking form and choose an available time. The form details are saved to the prospect in Marketo Qualifier and sent to [!DNL Marketo Engage]. After booking, the prospect receives the confirmation email configured in your profile. You can include a Microsoft Teams meeting link in the confirmation.

Your booking link works wherever it is shared. If a prospect forwards your email and a colleague books through the link, the meeting is booked with you and counted for you.

Each booking is recorded and linked to the Outbound Workflow and representative behind it. The booked-meetings list brings together the prospect, meeting date and time, and representative. Track **[!UICONTROL Meetings booked]** on the [Outbound performance](performance.md#meetings-booked) page.

Booked meetings are also recorded on the matching person in Marketo Engage through [activity sync](integrations.md#configure-activity-sync-outbound-mapping).

## Outbound Workflow best practices

* **Define a specific goal.** Targeting, cadence, and emails all derive from the goal. State the outcome that you want the Outbound Workflow to achieve.
* **Finalize touchpoint prompts before per-prospect generation.** After bulk generation, changes are typically made one prospect at a time.
* **Use Reasoning as a quality check.** If the wrong signal is emphasized or a relevant signal is missing, edit the email or revise the touchpoint prompt and regenerate the cadence.
* **Match the editing tool to the change.** Use direct edits for wording and tone. Use **[!UICONTROL Generate with AI]** for restructuring or reframing.
* **Approve only what you have reviewed.** Expand touchpoints, read the content, and refine where needed before enrollment.

>[!MORELIKETHIS]
>
>* [Tasks](tasks.md)
>* [Knowledge Center](admin-settings.md#knowledge-center)
>* [Outbound performance](performance.md)
