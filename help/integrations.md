---
title: Manage integrations
description: Learn how to connect Outlook, manage CRM connections, map inbound fields, sync activities, and configure global email opt-out in Adobe Marketo Qualifier.
feature: Agentic AI, Sales Insights, Account Journeys
role: User, Admin
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: da701e37-3227-4187-b68a-914277252a79
    internal-label: Integrations
  - id: f8f8b877-7295-5853-989f-e21f73bc94c4
    internal-label: Administration
subfeature_v2:
  - id: d2fe5f36-5653-5902-937c-9d3026104284
    internal-label: CRM integrations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: df401a2a-327d-468c-a5e4-b7b7ccd071a0
    internal-label: Data integration
---

# Integrations

Connect Outlook to send emails, recognize prospect replies, and schedule meetings. To make leads, contacts, accounts, opportunities, activities, and owners available to the Account Qualification Agent (AQA) and Outbound Workflows, you can also connect Adobe Marketo Qualifier to Salesforce or Microsoft Dynamics 365. Marketo Qualifier reads CRM data, can write outreach activities and opt-out status back to the CRM, and can synchronize outreach activities to Marketo. It does not otherwise modify CRM records.

This article explains how to connect Outlook, manage a CRM connection, map fields, sync activities, and configure email opt-out. To connect a CRM for the first time, see [Get started](getting-started.md#connect-your-crm).

To make Marketo Qualifier insights and actions available inside Salesforce or Microsoft Dynamics 365, see [Set up the CRM plugin](crm-plugin-setup.md).

>[!IMPORTANT]
>
>The Outlook connection is per representative. The CRM and compliance settings described later in this article apply to the entire organization. To access those organization-wide settings, you must belong to the `Marketo Qualifier` and `Marketo Qualifier Admins` user groups. Standard users can use the configured CRM data and filters but cannot change the settings.

## Connect Outlook

Each representative connects their own Outlook account:

1. Select **[!UICONTROL Connect Outlook]**.
1. Sign in with your Microsoft account.
1. Review and approve the requested access.

The connection lets Marketo Qualifier send from your mailbox, recognize when a prospect replies, and schedule meetings on your calendar.

When you connect, you approve access that allows Marketo Qualifier to:

* Recognize replies from prospects.
* Create and send email on your behalf.
* Use your calendar to schedule meetings.
* Read your mailbox time zone and working hours for scheduling.
* Remain signed in automatically so that these features continue to work without requiring you to sign in again.

### Outlook approvals (if required)

By default, no administrator action is required. Each representative approves access for themselves when they connect Outlook.

If your organization has turned off user consent to third-party apps in Microsoft 365 or Microsoft Entra, a Microsoft 365 or Entra administrator must approve Marketo Qualifier once for the entire organization. The administrator completes this approval before representatives connect their Outlook accounts. After the organization-wide approval, each representative can connect their account.

### How Marketo Qualifier handles your mailbox data

Marketo Qualifier reads only replies to emails that it sent, not the rest of your inbox. It does not store incoming attachments or emails outside an active engagement. Stored sign-in credentials are encrypted.

## Open CRM settings

In the left navigation, expand **[!UICONTROL Administration]** and select **[!UICONTROL Admin Settings]**. The settings are organized into two groups:

| Group | Items |
| --- | --- |
| **[!UICONTROL Integrations]** | **[!UICONTROL CRM connections]**, **[!UICONTROL Knowledge Center]** |
| **[!UICONTROL Compliance]** | **[!UICONTROL Email settings]** |

For the Knowledge Center, see [Build a Knowledge Center playbook](admin-settings.md#knowledge-center).

## Manage CRM connections

Select **[!UICONTROL CRM connections]**. The page contains cards for **[!UICONTROL Salesforce]** and **[!UICONTROL Microsoft]** (Microsoft Dynamics 365). Each card shows one of these statuses:

| Status | Meaning |
| --- | --- |
| **[!UICONTROL Connected]** | The connection is active and authenticated. |
| **[!UICONTROL Not active]** | No connection is configured for this CRM. |
| **[!UICONTROL Permissions required]** | The connection is authenticated, but required scopes are missing. The card lists the missing scopes. |

>[!NOTE]
>
>Only one CRM can be active at a time. When one CRM is connected, the other card is disabled. Disconnect the active CRM before you connect a different one.

An unconfigured card shows **[!UICONTROL Connect]**. A configured card shows **[!UICONTROL Manage]** and a **[!UICONTROL More]** menu with **[!UICONTROL Edit configuration]** and **[!UICONTROL Disconnect]**.

### Connect or edit a connection

1. To create a connection, select **[!UICONTROL Connect]** on the CRM card. To update an existing connection, select **[!UICONTROL More]** > **[!UICONTROL Edit configuration]**.
1. Enter the credentials from your CRM administrator.

   >[!BEGINTABS]

   >[!TAB Salesforce]

   Enter the **[!UICONTROL Client ID (Consumer Key)]**, **[!UICONTROL Instance URL]**, and **[!UICONTROL Client Secret]**. Use the canonical instance URL form `https://{{mydomain}}.my.salesforce.com`.

   ![Salesforce credentials](assets/crm-salesforce-config.png){width="800" zoomable="yes"}

   >[!TAB Microsoft Dynamics]

   Enter the **[!UICONTROL Client ID (Consumer Key)]**, **[!UICONTROL Tenant ID]**, **[!UICONTROL Microsoft Dynamics Instance URL]**, and **[!UICONTROL Client Secret]**. Use the canonical instance URL form `https://{{mydomain}}.crm.dynamics.com`.

   >[!ENDTABS]

1. Select **[!UICONTROL Connect]** (or **[!UICONTROL Save]** when editing).

If Marketo Qualifier rejects the credentials, it identifies the cause, such as invalid or expired credentials, missing permissions, or an unrecognized Dynamics tenant. Correct the value and try again.

>[!IMPORTANT]
>
>Do not send client secrets by email. Use your organization's approved secure channel to share credentials with whoever enters them in Marketo Qualifier.

### Disconnect a connection

1. On the connected CRM card, select **[!UICONTROL More]** > **[!UICONTROL Disconnect]**.
1. Review the warning. To confirm, select **[!UICONTROL Disconnect]**.

>[!WARNING]
>
>When you disconnect a CRM, Outbound Workflows pause for all prospects in your organization, and no new prospects sync from your CRM until you reconnect.

## Map CRM fields (inbound mapping) {#map-crm-fields-inbound-mapping}

Inbound mapping controls which CRM fields Marketo Qualifier imports and where they appear. Fields are grouped into sections, and each section belongs to an entity type.

![Inbound mapping](assets/crm-conn-salesforce.png){width="800" zoomable="yes"}

1. On the connected CRM card, select **[!UICONTROL Manage]**.
1. On the **[!UICONTROL Inbound mapping]** tab, select **[!UICONTROL Add section]**.

   ![Add section](assets/crm-add-section.png){width="800" zoomable="yes"}

1. On the **Select section** step, choose the entity type, then select **[!UICONTROL Next]**:

   | Entity | Where its fields appear |
   | --- | --- |
   | **[!UICONTROL Prospects]** | The **[!UICONTROL Person]** tab of a prospect. |
   | **[!UICONTROL Contacts]** | The contact record. Mapped contact fields can also be shown as columns in the **[!UICONTROL Leads]** list. |
   | **[!UICONTROL Accounts]** | The **[!UICONTROL Account]** tab. See [Accounts](accounts.md). |
   | **[!UICONTROL Opportunities]** | The account's opportunity details. |

1. Enter a **[!UICONTROL Section name]** and an optional **[!UICONTROL Description]**. Then, select **[!UICONTROL Next]**.
1. On the **[!UICONTROL Add field]** step, to import CRM fields, search for and select them. Then, to continue, select **[!UICONTROL Next]**. Each field shows its **[!UICONTROL Display name]**, **[!UICONTROL Field name]**, and **[!UICONTROL Data type]**.
1. For **[!UICONTROL Prospects]**, **[!UICONTROL Contacts]**, **[!UICONTROL Accounts]**, and **[!UICONTROL Opportunities]** sections, turn on **[!UICONTROL Filterable]** for each field that representatives need on the [Prospects](prospects.md#filter-and-find-prospects) list or in [Outbound Workflow targeting](outbound-workflows.md#step-2-configure-targeting-filters).

   Supported types include fields that link to another CRM record, such as Owner, Created By, Campaign, or Parent Account, and number fields, such as No. of Employees. A field cannot be made filterable if its data type does not support filtering or if it is already used in another section.

   Filterable account fields let representatives filter contacts by their associated account's attributes, such as industry, region, or account type. They can combine account, contact, and opportunity filters to define which contacts are eligible for an Outbound Workflow. Account-field filtering is available for Salesforce and Microsoft Dynamics 365.

   Filterable contact and account fields are also available on the **[!UICONTROL Leads]** list. Representatives can combine these fields with lead filters to find leads by details from their linked contact and account. The same field mappings support both the Leads and Contacts lists.

   In **[!UICONTROL My Opportunity Contacts]**, filterable opportunity fields appear as separate columns with labels such as **[!UICONTROL Stage (Opportunity)]**. The suffix distinguishes opportunity attributes from fields on the associated contact.

1. On the **[!UICONTROL Preview]** step, confirm your selection and select **[!UICONTROL Add]**.

Fields that link to another CRM record show the linked record's name in prospect lists, on prospect pages, and in CRM personalization tokens in emails.

To change a section later, select **[!UICONTROL Edit]** on the section card. To remove a section, select **[!UICONTROL Remove]** on the section card. To remove an individual field, select the delete action in the field row. Confirm each removal.

## Configure activity sync (outbound mapping) {#configure-activity-sync-outbound-mapping}

Activity sync writes Marketo Qualifier outreach activities to your CRM and [!DNL Marketo Engage]. Email sent, opened, clicked, and replied activities include the Outbound Workflow name. Meetings booked, LinkedIn InMails, and phone calls from Outbound Workflows are also recorded on the matching person's **[!UICONTROL Activity Log]** in Marketo Engage:

| Activity | When it is recorded |
| --- | --- |
| **[!UICONTROL Sales Meeting Booked]** | A prospect books a meeting through a representative's booking link. |
| **[!UICONTROL Sales LinkedIn Activity]** | A representative marks a LinkedIn InMail task complete. |
| **[!UICONTROL Sales Phone Call]** | A representative marks a phone call task complete. |

These sales activities include the Outbound Workflow name, representative, and details such as the meeting time, InMail content, or call notes. They are recorded automatically in the background, with no extra action for representatives, and are available in all production regions: North America, EMEA, and Australia.

Marketers can use the activities in Smart List triggers and filters, campaigns, scoring, and reports. For example, use the **[!UICONTROL Booked Sales Meeting]** filter to find people who booked a sales meeting from a specific Outbound Workflow in the past 30 days. Meeting activities also have a **[!UICONTROL Books Sales Meeting]** trigger and a **[!UICONTROL Not Booked Sales Meeting]** filter.

To configure activity sync:

1. On the connected CRM card, select **[!UICONTROL Manage]**.
1. Open the **[!UICONTROL Outbound mapping]** tab.
1. Turn on **[!UICONTROL Activity sync]**. The setting saves immediately.

When activity sync is off, Marketo Qualifier continues to use inbound CRM data but does not synchronize outreach activities to the CRM or Marketo.

>[!NOTE]
>
>Activity sync requires write access in your CRM. If the required permission is missing, the switch is disabled and Marketo Qualifier prompts you to contact your administrator. To grant activity write access, work with your CRM administrator.

## Set up Marketing Highlights {#turn-on-marketo-engagement-filtering}

Marketing Highlights lets representatives find and prioritize prospects by their live [!DNL Marketo] engagement, such as email opens and clicks. See [Filter by Marketing Highlights](prospects.md#filter-by-marketing-highlights).

Add the **[!UICONTROL Send to Marketo Qualifier]** flow step to a trigger or batch Smart Campaign in [!DNL Marketo Engage] to send qualifying leads, with no webhook or API credentials to configure. See [Set up Marketing Highlights](marketing-highlights-setup.md) for prerequisites and steps.

Marketing Highlights is available in all production regions: North America, EMEA, and Australia.

## Configure global email opt-out {#configure-global-email-opt-out}

The opt-out setting appends an unsubscribe footer to every outbound email. Standard users cannot turn it off for an individual email.

1. In the left navigation, expand **[!UICONTROL Administration]** and select **[!UICONTROL Admin Settings]**.
1. Select **[!UICONTROL Email settings]** under **[!UICONTROL Compliance]**.
1. Turn on **[!UICONTROL Include opt-out link in every email]**.
1. In **[!UICONTROL Opt-out message template]**, enter the footer text. Include the `{opt_out_link}` token where the clickable unsubscribe link should appear.

   For example: `If you'd prefer not to receive these emails, you can {opt_out_link}.`

The setting and template save automatically.

When a prospect selects the link, Marketo Qualifier stops sending emails to that prospect and syncs the opt-out status to the connected CRM. Marketo Qualifier also recognizes clear opt-out requests in a prospect's email reply, such as "please stop emailing me" or "unsubscribe," and marks the prospect as opted out automatically. The same **[!UICONTROL Opted out]** status and badge apply, and no further touchpoints are sent. No additional setup is needed. Replies that do not clearly ask to stop, such as "not right now," are not treated as opt-outs. See [Opt-out requests in replies](outbound-workflows.md#opt-out-requests-in-replies).

## CRM access scope

Marketo Qualifier reads the CRM entities it needs and writes back only a defined set of data:

* **Read**—Users, contacts, owner mappings, leads, accounts, opportunities, and activities.
* **Write**—Logged outreach activities (when [activity sync](#configure-activity-sync-outbound-mapping) is on) and opt-out status.

Your CRM administrator prepares API access in Salesforce or Dynamics. A Marketo Qualifier administrator then connects the CRM, maps inbound fields, and chooses whether to synchronize activities. The initial connection requires read-only access. Activity synchronization and opt-out write-back require the corresponding write access.

>[!MORELIKETHIS]
>
>* [Get started](getting-started.md)
>* [Accounts](accounts.md)
