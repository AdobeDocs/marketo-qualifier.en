---
title: Prospects in [!DNL Adobe Marketo Qualifier]
description: Learn how to build your prospect list from CRM, imported, and manually added sources, filter prospects, and review prospect details in [!DNL Adobe Marketo Qualifier].
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/zf2H5rq1JlIT26LqLPMrm2Mq3tSIrLOiTEw6BXb1w2U'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: da87d43a-78d4-4b1e-bb4a-743cbd343472
    internal-label: Prospects
subfeature_v2:
  - id: 6aa13f53-6e49-5228-b98a-64c9ebe5af74
    internal-label: Contacts
  - id: 4143255e-1853-5eb6-a189-dece7126669f
    internal-label: Leads
  - id: 78e1f6f5-7122-5e4d-81c3-d3a90e954414
    internal-label: People lists
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
---

# Prospects

To view the leads and contacts that you can access, select **[!UICONTROL Prospects]** in the left navigation. Use the list to review each prospect's status and latest activity.

CRM fields that link to another record, such as Owner, Created By, Campaign, or Parent Account, show the linked record's name in prospect lists and on the prospect's page.

![Prospects table displaying lead status and last activity for prospect management](./assets/prospects.png){width="800" zoomable="yes"}

* **[!UICONTROL Leads]** Leads assigned to you in the connected CRM, with details from each lead's linked contact when available.
* **[!UICONTROL Contacts]** Contacts assigned to you in the connected CRM, with their associated account. Contact details also include the owner's name. These details are available for Salesforce and Microsoft Dynamics 365.
* **[!UICONTROL Marketing Highlights]** Prospects sent from Marketo Engage trigger or batch Smart Campaigns, including engagement such as email opens or clicks.
* **[!UICONTROL People list]** Prospects that you import or add manually.

## Show contact details in the Leads list

The **[!UICONTROL Leads]** list can show details from each lead's linked contact alongside lead fields. These details include the contact's name, email, job title, phone, owner, created and updated dates, and fields that your administrator has mapped.

1. On the **[!UICONTROL Leads]** list, open **[!UICONTROL View settings]**.
1. Show and reorder the contact columns you need.
1. To tint contact columns so that they are easy to distinguish from lead columns, select **[!UICONTROL Highlight columns from Contacts]**.

Contact columns that share a name with a lead column are labeled with their source, such as **[!UICONTROL Job Title (Contact)]**.

Linked contact details are available for Salesforce and Microsoft Dynamics 365. In Salesforce, contact details are available for leads that have been converted to a contact.

## Review prospect context and export the list

The prospect list summarizes whether additional context is available for personalized outreach. A summary above the list shows the number of prospects in each state, and the context column displays the state for each prospect:

* **[!UICONTROL Applied]** The available context was applied to the prospect.
* **[!UICONTROL Partial]** Only some of the available context was applied.
* **[!UICONTROL Missing]** No additional context is available.

To download the current prospect list as a CSV file, select **[!UICONTROL Export CSV]**.

## Build your prospect list

The prospect list combines people from more than one source:

* **CRM prospects**—[!DNL Adobe Marketo Qualifier] automatically imports leads and contacts assigned to the connected user. See [Integrations](integrations.md).
* **Imported prospects**—Prospects imported from a CSV file.
* **Manually added prospects**—Individual prospects added in Marketo Qualifier.

To add prospects that do not come from your CRM:

1. On the **[!UICONTROL Prospects]** page, select **[!UICONTROL People list]**.

   ![People list](assets/prospects-people-list.png){width="800" zoomable="yes"}

1. Select **[!UICONTROL + Add people]**, then select **[!UICONTROL Import CSV]** or **[!UICONTROL Add person]**.

   * For a CSV import, upload a CSV in the `firstname,email` format.
     First name and email are required. Last name is optional. The CSV template does not include the CRM lead ID column, but you can add the column and its values to the file before import. If the import fails, review the error message for the fields or values to correct, then upload the file again.
     Map any custom or additional CSV fields, not only the standard ones. Marketo Qualifier saves these values to each prospect and makes them available later, including for [email generation](outbound-workflows.md#step-5-add-prospects-and-start-email-generation).
   * To add a person manually, enter their details in the form.

1. Select **[!UICONTROL Save]**.

## Filter and find prospects

To narrow the list, select **[!UICONTROL Filter]**. You can filter by:

* Outbound Workflow status
* Created by
* Job title
* Account
* Source
* Last updated

On the **[!UICONTROL Leads]** and **[!UICONTROL Contacts]** lists, text filters such as **[!UICONTROL Job title]** and **[!UICONTROL Email]** accept up to five values with the contains operator. Type a value and press Enter, then add the next value. Results include prospects that match any of the values. For example, a job title filter that contains `manager` and `director` returns prospects whose title contains either word. This filtering is available for Salesforce and Microsoft Dynamics 365, and the same filters can be used in [Outbound Workflow targeting](outbound-workflows.md#step-2-configure-targeting-filters).

Administrators can also make mapped CRM fields available as filters. In **[!UICONTROL Admin Settings]**, turn on **[!UICONTROL Filterable]** for each field that users use to find prospects. See [Map CRM fields](integrations.md#map-crm-fields-inbound-mapping).

Supported fields include fields that link to another CRM record and number fields. Filter linked fields by the record's name, for example **[!UICONTROL Campaign]** contains `Webinar` or **[!UICONTROL Created By]** is `Jane`. Use number fields, such as **[!UICONTROL No. of Employees]**, to narrow prospects by company size or other counts. Combine these conditions with other CRM filters, or use them in [Outbound Workflow targeting](outbound-workflows.md#step-2-configure-targeting-filters).

On the **[!UICONTROL Leads]** list, you can filter by fields from a lead's linked contact and account and combine them with lead filters. Your administrator chooses which contact and account fields are filterable, using the same field mappings as the **[!UICONTROL Contacts]** list.

In **[!UICONTROL My Opportunity Contacts]**, you can also filter contacts by fields from their associated opportunities, such as stage, type, and close date. Opportunity fields have labels such as **[!UICONTROL Stage (Opportunity)]**, which distinguishes them from contact fields. Your administrator controls which opportunity fields are available as filters.

You can also filter contacts by fields from their associated account, such as industry, region, or account type. Your administrator chooses which account fields are filterable. Combine account, contact, and opportunity filters to find, for example, contacts in a specific role at accounts in a specific industry. Account-field filtering is available for Salesforce and Microsoft Dynamics 365, and the same fields can be used in [Outbound Workflow targeting](outbound-workflows.md#step-2-configure-targeting-filters).

Account fields can include linked records, such as the account's **[!UICONTROL Created By]**. Filtering contacts by their account's linked records is available in the **[!UICONTROL All]**, **[!UICONTROL My Contacts]**, and **[!UICONTROL My Opportunity Contacts]** views.

### Filter by Marketing Highlights

Review and prioritize prospects sent from [!DNL Marketo Engage], including email activity, web visits, and form fills. Trigger campaigns send engagement as it happens, and batch campaigns send qualifying leads each time they run.

To filter prospects by Marketing Highlights:

1. Select **[!UICONTROL Filter]**.
1. Add a Marketing Highlights filter and set the activity type, campaign, or other attributes to focus on the engagement that matters.

Each prospect shows their latest [!DNL Marketo] activity along with recent history. The activity can show how a lead arrived, for example **[!UICONTROL Added from Batch Campaign]**.

Marketing Highlights is available in all production regions. To send leads with the **[!UICONTROL Send to Marketo Qualifier]** flow step, see [Set up Marketing Highlights](marketing-highlights-setup.md).

## Review prospect details

To open a prospect's profile, select the prospect. Review the signals that matter before you reach out:

* **AI person summary**—An AI-written snapshot of the lead or contact and their recent engagement. Use the summary to understand the person quickly before reviewing individual activities. AI person summaries are available on instances running [!DNL Marketo Optimizer] Prime or Ultimate.
* **Activity list**—A chronological list that shows the past 90 days of marketing activity.
* **Timeline view**—A visual timeline that shows the past 90 days of marketing engagement across channels.
* **Viewed content**—Web pages and assets that the prospect viewed. To open an item, select it.

### Generate meeting prep

In addition to the standing AI person summary, you can generate meeting prep tailored to a specific upcoming call from the **[!UICONTROL Meeting research]** tab, next to **[!UICONTROL Account research]**.

Meeting prep combines web research about the prospect and their company with evidence from case studies about peer customers who use the product you are selling. Case-study talking points can include measurable customer results. The sources are combined into one brief, with talking points ranked by relevance. Each talking point identifies whether it comes from case studies, web research, or both. If no relevant case-study evidence is available, meeting prep uses web research.

* **Goal-based**—If the prospect is enrolled in a running Outbound Workflow, select it. The prep aligns to that Outbound Workflow's goal, such as booking a meeting or re-engaging the prospect.
* **Custom prompt**—Enter what you want to prepare for, for example `Focus on renewal risk` or `Prepare for a technical deep dive with their IT lead`. The prep matches your prompt. The custom prompt option is available whenever the prospect is not in a running Outbound Workflow.

The brief continues to follow the Outbound Workflow goal or custom prompt you choose. How you generate meeting prep does not change.

>[!MORELIKETHIS]
>
>* [Accounts](accounts.md)
>* [Outbound Workflows](outbound-workflows.md)
>* [AI Chat](ai-assistant.md)
