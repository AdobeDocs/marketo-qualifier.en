---
title: Review the Email Outbox
description: Learn how to review the emails Adobe Marketo Qualifier has sent on your behalf, including replies, in the Email Outbox.
feature: Agentic AI, Sales Insights, Account Journeys
role: User
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: e6e1112f-735e-4244-9aeb-08972bded7e7
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
---

# Email Outbox

Use **[!UICONTROL Email Outbox]** to review emails sent by Outbound Workflows and any replies. You can confirm what was sent, read replies in context, and open the Outbound Workflow that sent a message.

To open the outbox, select **[!UICONTROL Activities]** > **[!UICONTROL Email outbox]** in the left navigation.

![Email outbox landing page before any emails have been sent](assets/email-outbox-default.png){width="800" zoomable="yes"}

The page has two panels: a list of emails on the left and a reading view on the right. Drag the divider between them to resize the list.

## Read the email list

The **[!UICONTROL All emails]** list contains one row for each sent email, with the most recent email first. Each row shows the recipient's name, subject, and sent date. An email without a subject shows _(No subject)_. Scroll to load older emails.

When you open the page, Adobe Marketo Qualifier selects the first email automatically so its content appears on the right.

If you have not sent any emails, the list shows _Your outbox is empty_. After you send or schedule an email through an Outbound Workflow, it appears here.

## Read an email and its replies

To open an email on the right, select it in the list. The reading view has three parts:

* **Recipient**—The recipient's name, job title, and account, when available.
* **Subject and Outbound Workflow**—The subject, the name of the [Outbound Workflow](outbound-workflows.md) that sent the email, and the Outbound Workflow status. To open the Outbound Workflow, select its name.
* **Conversation**—The sent email and any replies in a thread. Each entry identifies whether the message was sent or received and includes a timestamp.

Emails render as they were sent, including personalized content. If the body of a message is not available, Marketo Qualifier shows a short _Email content not available_ note in its place.

>[!NOTE]
>
>The Email Outbox is read-only. To follow up with a prospect who replied, open the Outbound Workflow or prospect. To review email and reply performance, see [Outbound performance](performance.md).

>[!MORELIKETHIS]
>
>* [Outbound Workflows](outbound-workflows.md)
>* [Outbound performance](performance.md)
>* [Tasks](tasks.md)
