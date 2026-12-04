---
title: Metrics and recommendations for Power Automate
description: Learn more about the metrics and recommendations for Power Automate.
ms.subservice: admin
ms.component: pa-admin
ms.topic: concept-article
ms.date: 11/05/2026
ms.custom: NewPPAC
author: alaug
ms.author: alaug
ms.reviewer: ellenwehrle
search.audienceType: 
  - admin
contributors:
  - arjunmayur
  - trdehove
---

# Metrics and recommendations for Power Automate

Power Automate operational health metrics and recommendations are available in the new Power Platform admin center.

## View Power Automate metrics and recommendations

 1. Sign in to the [Power Platform admin center](https://admin.powerplatform.microsoft.com/).
 1. In the navigation pane, select **Monitor**.
 1. In the **Monitor** pane, under **Products**, select **Power Automate**.

    The **Power Automate** page displays the metrics and recommendations.

## Power Automate metrics and recommendations

### Metric definitions

| Type | Metric | Definition | Support |
|---|---|---|---|
| Flows| Success rate| A percentage that describes how often flows are able to run successfully. | Generally available |
| Flows| Run count| Count of flow runs. | Generally available |
| Flows| Duration| Average (in seconds) total execution time of flow run. | Generally available |
| Desktop flows| Time in queue| The minimum time (in seconds) that the slowest 10% of desktop flows have to wait before a machine is assigned to run them. | Generally available |
| Desktop flows| Run queue errors count| The total number of errors encountered while desktop flow runs queue, before execution starts, during the selected time period. | Generally available |


### Metric and recommendation pairings

| Metric | Secondary metric | Title of recommendation | Description of recommendation|
|---|---|---|---|
| Success rate | Not applicable  |There are one or more runs that need your attention. | Review the list of runs and open flows or run details to troubleshoot.| 
| Time in queue| Not applicable | Investigate and adjust the machine capacity and prioritization. | Your current machine capacity is preventing your desktop flows from running efficiently. Investigate and adjust the machine capacity and prioritization.  |

## Known limitations
- Only user‑authored cloud flows are managed in the **Monitor** area of the Power Platform admin center. Flows that are system‑generated, such as those created automatically when [configuring service‑level agreements](/dynamics365/customer-service/administer/define-service-level-agreements#create-sla-kpis), don't appear in the **Monitor** area.
- You need to be a system administrator on the environment that the flow is located in to see the name of the flow in the **Power Automate** page of **Monitor**
