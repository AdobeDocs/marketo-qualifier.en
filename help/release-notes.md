---
title: "[!DNL Adobe Marketo Qualifier] release notes"
description: Learn what is new in [!DNL Adobe Marketo Qualifier].
feature: Agentic AI, Sales Insights, Account Journeys
role: User
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# [!DNL Adobe Marketo Qualifier] release notes

## Upcoming release

The publication date for these updates is to be determined.

* Write touchpoint emails in the new editor using fixed copy, AI-written sections, or both. Personalize subjects and bodies with CRM and Marketo tokens and fallback text, insert your booking link, and preview the email for a prospect before adding prospects. [Learn more](outbound-workflows.md#step-3-generate-and-review-touchpoints).
* Review drafts on the redesigned Review touchpoints page. See which prospects passed all checks, were flagged for review, or could not be generated, and compare scores across five quality checks. Use specific feedback to fix drafts, skip review when a draft is suitable as written, or rewrite drafts for selected prospects. [Learn more](outbound-workflows.md#review-and-refine-generated-emails).
* The Overview tabs in Outbound Workflows and Outbound performance open on your own results and show the same Active prospects and Meetings booked numbers for the same filter and time period. Clear the filter to see your whole organization. Sort the Campaigns table in Outbound performance by any column. [Learn more](performance.md#overview-tab).

## Nov 2026 release

* Show details from each lead's linked contact in the Leads list, filter leads by contact and account fields, and personalize emails to leads with contact and account tokens. [Learn more](prospects.md#show-contact-details-in-the-leads-list).
* Select prospects in bulk when you add them to an Outbound Workflow or approve their emails. Use Shift-click to select a range when adding prospects. [Learn more](outbound-workflows.md#step-5-add-prospects-and-start-email-generation).
* Meetings booked, LinkedIn InMails, and phone calls from Outbound Workflows now appear as activities in [!DNL Marketo Engage], so marketers can use them in Smart Lists, triggers, and reports. [Learn more](integrations.md#configure-activity-sync-outbound-mapping).
* Describe Smart audience (Beta) accounts with your own CRM account fields, including custom fields and your organization's picklist values such as Industry. [Learn more](smart-audience.md#describe-and-preview-accounts).
* Search for team members in the Emails tab of Outbound performance to find a representative's email results quickly. [Learn more](performance.md#emails-tab).
* Prospects now book meetings on your own booking page in [!DNL Adobe Marketo Qualifier], with open times from your Outlook or Google calendar shown in their time zone. Your booking link is added to outreach emails for you, every booking is counted, including bookings from forwarded emails, and booked meetings are listed in one place. [Learn more](outbound-workflows.md#meeting-booking).
* CRM fields that link to another record, such as Owner, Created By, Campaign, and Parent Account, now show the record's name in prospect lists, on prospect pages, and in email personalization. Administrators can make linked fields and number fields filterable, so representatives can filter prospects by name, filter contacts by their account's linked records, and filter by numbers such as No. of Employees. [Learn more](prospects.md#filter-and-find-prospects).
* Send leads from [!DNL Marketo Engage] to [!DNL Marketo Qualifier] by adding the **[!UICONTROL Send to Marketo Qualifier]** flow step to any trigger or batch Smart Campaign, with no webhook or API credentials to set up. Leads that match an Outbound Workflow are recommended to their owner for review. [Learn more](marketing-highlights-setup.md).
* Describe who you want to reach in plain language and turn it into CRM lead and contact filters, use every Leads and Contacts filter in Outbound Workflow targeting, and preview matching prospects before you save. [Learn more](outbound-workflows.md#step-2-configure-targeting-filters).
* Filter prospects by several values at once in text fields such as Job title and Email, with up to five values per filter. [Learn more](prospects.md#filter-and-find-prospects).
* Review, edit, and send AI draft replies to prospect replies directly from an Outbound Workflow, or reject drafts that do not fit. [Learn more](outbound-workflows.md#review-and-send-ai-draft-replies).
* Install [!DNL Adobe Marketo Qualifier] in Salesforce or Microsoft Dynamics 365, and add prospects to Outbound Workflows or Marketo campaigns from Salesforce list views and record pages. [Learn more](crm-plugin-setup.md).
* Get started faster with Smart audience (Beta): a guided walkthrough, quick-add options when you create an audience, and clearer lists with record counts, an Account column that stays in view, and color-coded scores. [Learn more](smart-audience.md).
* Find and prioritize the right accounts and leads with Smart audience (Beta). Describe the accounts you want in plain language, add CRM data and growth signals, review scored leads, and add them to an Outbound Workflow. [Learn more](smart-audience.md).
* Filter contacts by account fields, alongside contact and opportunity fields, to find the right contacts and target Outbound Workflows more precisely. [Learn more](prospects.md#filter-and-find-prospects).
* Contacts show their associated account and owner name, and a prospect's page now shows 90 days of marketing activity, up from 30. [Learn more](prospects.md#review-prospect-details).

## 10-08-2026

This release includes:

* Reuse an Outbound Workflow or change the touchpoints of a running workflow, duplicate it and edit the copy. The copy starts as a private draft with no prospects, and the original workflow is unchanged. [Learn more](outbound-workflows.md#duplicate-an-outbound-workflow).
* Configure Outbound Workflows in a compact layout with navigation between the goal, targeting, touchpoints, and settings. [Learn more](outbound-workflows.md#create-an-outbound-workflow).
* Clear opt-out requests in email replies are recognized automatically. The prospect is marked as opted out, and no further touchpoints are sent. [Learn more](outbound-workflows.md#opt-out-requests-in-replies).
* Prepare for meetings with a single brief that combines web research and product-specific customer case studies, with talking points ranked by relevance and sources identified. [Learn more](prospects.md#generate-meeting-prep).
* Generated emails are checked against quality guidelines and rewritten when needed before you review them. You still review, edit, and approve every email before it is sent. [Learn more](outbound-workflows.md#review-and-refine-generated-emails).

## 09-22-2026

This release includes:

* View [!DNL Marketo Sales Insights] and agentic data in the embedded CRM plugin, and add prospects to [!DNL Marketo Qualifier]. [Learn more](admin-settings.md#crm-mcp-and-the-embedded-plugin).
* Prioritize CRM leads with Best Bets, My Watch List, web activity, email engagement, and webinar activity. [Learn more](admin-settings.md#prioritize-leads-in-the-crm-plugin).
* Get recommendations for prospects whose [!DNL Marketo] activity matches an Outbound Workflow's targeting criteria. The owning representative reviews and approves prospects before enrollment and outreach. [Learn more](outbound-workflows.md#automatically-enroll-prospects-from-marketing-highlights).
* Review prospect context and export the prospect list, and view AI person summaries on [!DNL Marketo Optimizer] Prime and Ultimate instances. [Learn more](prospects.md#review-prospect-context-and-export-the-list).
* Review and approve generated prospect emails from the task queue, and reply with agent suggestions during an Outbound Workflow. [Learn more](tasks.md).

## 09-08-2026

This release includes:

* Set your own email drafting style once in Profile settings, and every generated email follows it. [Learn more](profile-settings.md#email-drafting-context).
* Generate goal-based or custom meeting prep from a prospect's page, in a new Meeting research tab. [Learn more](prospects.md#generate-meeting-prep).
* Admins can assign an Outbound Workflow to a teammate and reset workflow settings to their defaults. [Learn more](outbound-workflows.md#create-an-outbound-workflow).
* Map custom fields when importing prospects from a CSV, and use those values in generated emails. [Learn more](prospects.md#build-your-prospect-list).
* Generated emails use any additional prospect data you import and can be written natively in the prospect's language. [Learn more](outbound-workflows.md#step-5-add-prospects-and-start-email-generation).
* Outbound Performance shows open rate and click rate by default, with a toggle for raw counts, and total prospects at the organization level. [Learn more](performance.md).
* CRM Sync Rules automatically update CRM status as a prospect moves through an Outbound Workflow. [Learn more](admin-settings.md#configure-crm-sync-rules).
* Ask AI Chat questions across your [!DNL Marketo Qualifier], CRM, [!DNL Marketo], and [!DNL Marketo Optimizer] data. [Learn more](ai-assistant.md#ask-ai-chat-across-your-connected-data).

## 08-17-2026

[!DNL Marketo Qualifier] is now available as a stand-alone app. It supports [!DNL Marketo Engage] and [!DNL Marketo Optimizer].

This release includes:

* Prospect and account prioritization with AI-generated activity summaries and signal-based scoring. [Learn more](prospects.md#review-prospect-details) about prospects or [accounts](accounts.md#account-insights).
* Goal-driven Outbound Workflows with AI-proposed cadences and drafted emails. [Learn more](outbound-workflows.md).
* A unified task queue for phone calls, LinkedIn InMails, and email reviews. [Learn more](tasks.md).
* Automatic meeting booking through calendar integration. [Learn more](outbound-workflows.md#meeting-booking).
* A Knowledge Center for grounding AI outreach in your own playbook materials. [Learn more](admin-settings.md#knowledge-center).
* AI Chat for natural-language questions based on your CRM, engagement, and Knowledge Center data. [Learn more](ai-assistant.md).
* Email and meeting-booking performance reports. [Learn more](performance.md).
* Browser and email plugins for access within your CRM or Outlook. [Learn more](admin-settings.md#crm-mcp-and-the-embedded-plugin).
* Support for Salesforce and Microsoft Dynamics 365 integrations. [Learn more](integrations.md).
