---
title: Outbound performance in Adobe Marketo Qualifier
description: Learn how to review Organization Performance and Campaign Performance reports in Adobe Marketo Qualifier to track outbound activity and results.
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/ofBw7JHKkkQaPOeUZ6rreLDAhAfineLveBeVYK-CerQ'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: 9c53860b-cccc-5459-8aaa-1ce63e824212
    internal-label: Reporting
subfeature_v2:
  - id: 273c6647-b67a-5ded-864b-43b39292aeeb
    internal-label: Outbound performance
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
---

# Outbound performance in Adobe Marketo Qualifier

To track outbound activity and results across your team, select **[!UICONTROL Outbound performance]** in the left navigation. The dashboard has two views: **[!UICONTROL Organization Performance]** and **[!UICONTROL Campaign Performance]**.

![Outbound performance landing page showing the Overview tab filtered to the current user's results](assets/outbound-performance-default.png){width="800" zoomable="yes"}

## Filter and time period

These controls apply across both views and all tabs:

* **[!UICONTROL Filters]**: To narrow the dashboard by team member and campaign, select **[!UICONTROL Filters]**.
* **[!UICONTROL Time period]**: Select a reporting window of 7, 15, 30, 60, 90, 180, or 365 days.

The **[!UICONTROL Organization Performance]** > **[!UICONTROL Overview]** tab opens on your own results, with **[!UICONTROL Filter by team member]** set to you. This default applies to every user, including administrators. To see results for the whole organization, open the team member filter and select **[!UICONTROL Clear all]**.

## Organization performance

**[!UICONTROL Organization Performance]** Reports on outbound activity and results across the team. It has three tabs: **[!UICONTROL Overview]**, **[!UICONTROL Emails]**, and **[!UICONTROL Tasks]**.

### Overview tab

The **[!UICONTROL Overview]** tab summarizes outbound results. Click on any of the boxes to display the chart with that information.

Every tile and the **[!UICONTROL Performance trend]** chart follow the team member filter and selected time period. For the same filter and period, **[!UICONTROL Active prospects]** and **[!UICONTROL Meetings booked]** match the [Overview tab on the Outbound Workflows page](outbound-workflows.md#review-the-outbound-workflows-overview). Meetings booked counts bookings made during the selected period.

To see active prospects and meetings booked together, select **[!UICONTROL Pipeline]**.

![Overview with Pipeline selected, showing active prospects, meetings booked, and the performance trend](assets/outbound-performance-overview-pipeline.png){width="800" zoomable="yes"}

* **Tiles**: Pipeline, email engagement, and manual activity, each with a trend change against the previous period.
* **Performance trend chart**: Outbound performance over the selected time period.
* **[!UICONTROL Team Activity]** table: Activity categorized by representative.
* **Total prospects**: The total number of prospects, not only active ones, so total outbound volume is not undercounted.

### Emails tab

The **[!UICONTROL Emails]** tab reports on email volume and effectiveness:

* **Tiles**: Open rate and click rate, shown by default so that performance is comparable across campaigns of different volume. To view raw counts of emails sent, opened, clicked, and replied to instead, select the toggle.
* **Weekly email trend chart**: Email activity by week.
* Per-representative email performance table. Search the table for a team member to find their email results without scrolling through the full list.

Marketo Qualifier assigns separate statuses to out-of-office replies and bounces so that you can distinguish them from prospect engagement.

### Tasks tab

The **[!UICONTROL Tasks]** tab reports on manual outreach:

* **Tiles**: Phone call and LinkedIn message completion, including completion rate.
* **Task trend chart**: Task completion over the selected time period.
* Per-representative task table.

## Campaign performance

**[!UICONTROL Campaign Performance]** reports on outbound results by Outbound Workflow campaign:

* **KPI tiles**: Active prospects, open rate, click rate, reply rate, and meetings booked. The system shows open and click rate by default so that performance is comparable across campaigns of different volume. To view raw counts instead, select the toggle.
* **Campaign metrics trend chart**: Campaign KPIs over the selected time period.
* **[!UICONTROL Campaigns]** table: Email, meeting, call, and LinkedIn message activity for each campaign. To sort all campaigns in ascending or descending order, select any column header. Sorting covers all campaigns, not only those currently in view. To see representative-level detail for a campaign, expand its row. Expanded representative rows stay grouped under their campaign when you sort.

## Meetings booked

**[!UICONTROL Meetings booked]** counts bookings made on representatives' personal booking pages, including bookings through forwarded links. Each booking is linked to the Outbound Workflow and representative behind it. If a prospect forwards a representative's email and a colleague books through the link, the booking is counted for that representative.

See [Meeting booking](outbound-workflows.md#meeting-booking) for the booking experience and the list of booked meetings.

>[!MORELIKETHIS]
>
>* [Outbound Workflows](outbound-workflows.md)
>* [Tasks](tasks.md)
