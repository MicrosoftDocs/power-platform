---
title: Metrics for Power Pages (preview)
description: Learn more about the metrics for Power Pages.
ms.subservice: admin
ms.component: pa-admin
ms.topic: concept-article
ms.date: 12/01/2026
ms.custom: NewPPAC
author: arjunmayur
ms.author: arjunmayur
ms.reviewer: ellenwehrle
search.audienceType: 
  - admin
contributors:
  - ritwikganni
---

# Metrics for Power Pages (preview)

[!INCLUDE [cc-preview-features-top-note](../../includes/cc-preview-features-top-note.md)]

Power Pages operational health metrics are available in the new Power Platform admin center.

[!INCLUDE [cc-preview-features-standard-important-note](../../includes/cc-preview-features-standard-important-note.md)]

## View Power Pages metrics

 1. Sign in to the [Power Platform admin center](https://admin.powerplatform.microsoft.com/).
 1. In the navigation pane, select **Monitor**.
 1. In the **Monitor** pane, under **Products**, select **Power Pages**.

The **Power Pages** page displays the metrics.

## Power Pages metrics 

### Metric definitions

| Type | Metric | Definition | Support |
|---|---|---|---|
| Sites | Sessions | The number of visits to the site. A visit starts when a visitor opens a page and ends after 30 minutes with no activity. If the same visitor returns after that, a new session starts.| Public Preview |
| Sites | Average session duration | The average length of a session, in seconds. Session length is the time between a visitor's first and last request in that session. Sessions with only one request have no measurable length, so they aren't included in the average. | Public Preview |
| Sites | Page load time (P75) | The time, in seconds, that the server takes to respond to a request for a page, at the 75th percentile. 75% of page requests were this fast or faster. | Public Preview |

### How the metrics are calculated 

- **Time period:** Metrics are calculated once a day, for each calendar day in Coordinated Universal Time (UTC). A session that's still active at midnight UTC ends, and a new one starts. The site list shows values for the last 30 days, and the charts in the details pane show one value for each day.
- **Visitors:** A visitor is identified by the site's browser cookie, so each browser or device counts as a separate visitor. Visits from browsers that block cookies aren't counted.
- **Automated traffic:** Requests from known bots, search engine crawlers, and monitoring tools aren't included in any metric.
- **Server-side measurement:** Page load time is measured on the server. It doesn't include network time or the time a visitor's browser takes to download and display the page, so the load time that visitors experience is longer.
- **Requests that don't count:**
  - Sessions start only when a visitor opens a page. Requests for files, such as images, scripts, and style sheets, don't start a session.
  - Session duration includes all of the visitor's activity, including files and data that pages load in the background.
  - Page load time includes only successful page requests. It excludes files, and requests to the Web API and other internal site endpoints.
 
### Interpret the metrics
- Sessions: Shows how much traffic the site gets. A sudden drop might point to a sign-in, access, or availability problem, or a change in how visitors find the site.
- Average session duration: Shows how long visitors stay active on the site. A longer average can mean visitors are engaging with your content. Sessions with only one request, such as a visitor who views one page and leaves, aren't included. A low average therefore doesn't show how many visitors leave after one page.
- Page load time (P75): Lower is better. An increase might point to a recent site change, such as a page that retrieves more data, larger lists, or more complex Liquid code.

## FAQ

### Why does a site show 0 for a metric?

Check the following:
- You have one of the roles in Prerequisites. If you're a System administrator, you see only the sites in environments where you have that role.
- Tenant-level analytics is turned on.
- The site had visitor activity during the last 30 days.

### Why are the numbers different from my own analytics tool

Tools such as Google Analytics or Application Insights measure visits with their own rules. For example, they might count visits from browsers that block cookies, use a different inactivity timeout, use your local time zone instead of UTC, or measure page load time in the browser instead of on the server. Use Monitor to compare sites and spot changes over time, rather than to match exact numbers from another tool.
