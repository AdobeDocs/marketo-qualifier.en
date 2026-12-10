---
title: Configure profile settings
description: Learn how to configure your email connection, signature, and calendar availability in Adobe Marketo Qualifier profile settings.
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/YsrBduYA7jKhgxttexqMBBpgDIq23s6wUb4Wp6y6h3g'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: f8c781b4-253f-436e-b9f1-a71172814e41
    internal-label: Profile Settings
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

# Profile settings

In the left navigation, expand **[!UICONTROL Configuration]** and select **[!UICONTROL Profile settings]**. Use these settings to manage your personal details, email connection, calendar, and chat availability.

![Profile settings landing page with email connections and signature settings](assets/profile-settings-default.png){width="800" zoomable="yes"}

## Email settings

In the **[!UICONTROL Email settings]** tab, set up your email connections.

* **[!UICONTROL Email connections]** — Select Microsoft Outlook or Google and follow the sign-in process. See [Connect Outlook](integrations.md#connect-outlook) for the access you approve and the administrator approval path, if required.
* **[!UICONTROL Email signature]** — Add or update the signature used in generated emails.

### Email drafting context

![Email context](assets/profile-email-instructions.png)

To set the email tone, structure, and style consistently, open the **[!UICONTROL Email instructions]** tab in Profile settings. You can also reach Profile settings by selecting **[!UICONTROL Customize writing style]** above an Outbound Workflow's touchpoint sequence.

Write your context in plain markdown on the **[!UICONTROL Email instructions]** area.
Use it to define:

* Tone and voice
* Structure and length
* Personalization and greeting rules
* Subject-line style
* How engagement signals are used
* How metrics, proof points, and customer stories are framed

By default, drafts use a house-style context, so your existing drafts do not change until you add your own context.

## Calendar configuration

Connecting a calendar sets up your personal booking page and booking link in [!DNL Adobe Marketo Qualifier]. Prospects see your open times in their own time zone. Marketo Qualifier adds the booking link to your outreach emails, so you do not need to create or paste a scheduling URL.

On the **[!UICONTROL Calendar configuration]** tab, connect your calendar and configure meeting preferences.

* **[!UICONTROL Calendar connection]**—Select **[!UICONTROL Connect to Outlook]** or **[!UICONTROL Connect to Google]** and follow the sign-in process.
* **[!UICONTROL Meeting confirmation email]**—Define the subject and body of the confirmation email that a prospect receives after booking a meeting. To add a Teams link to the meeting, select **[!UICONTROL Include Microsoft Teams meeting link]**.
* **[!UICONTROL Preferences]**—Set the default meeting length and the buffer between meetings.

Open times follow your [Calendar availability](#calendar-availability) settings. For the prospect booking experience and how bookings are recorded, see [Meeting booking](outbound-workflows.md#meeting-booking).

If you disconnect your calendar:

* Active booking links stop working.
* The booking page shows a temporary unavailability message.
* Your settings are preserved when you reconnect.

## Calendar availability

Your calendar availability in Adobe Marketo Qualifier is based on two inputs:

* Your connected Outlook or Google calendar
* The availability and time-slot rules in **[!UICONTROL Calendar availability]**

Marketo Qualifier reads free/busy status, not event details, from the connected calendar. It combines this status with your rules to determine the time slots that prospects can book.

You can configure:

* Working hours by day of week
* Multiple blocks per day, for example, 9:00 a.m.–noon and 1:00–5:00 p.m.
* Your time zone
* Meeting duration
* Buffer before and after meetings
* Minimum notice
* Booking window

>[!MORELIKETHIS]
>
>* [Outbound Workflows](outbound-workflows.md)
>* [Integrations](integrations.md)
>* [Tasks](tasks.md)
