---
title: Power Platform inventory sample queries
description: Sample Kusto Query Language (KQL) queries you can run against Power Platform inventory data in Azure Resource Graph, including queries for resource counts, field discovery, resource lookups, and connector usage.
author: mikferland-msft
ms.author: miferlan
ms.reviewer: ellenwehrle
ms.date: 11/06/2026
ms.topic: concept-article
ai-usage: ai-assisted
ms.subservice: admin
---

# Power Platform inventory sample queries

The following sample queries run against the **PowerPlatformResources** table in [Azure Resource Graph](/azure/governance/resource-graph/overview). They cover resource counting and distribution, field discovery, resource lookups, and connector usage analysis. For an overview of Power Platform inventory, see [Power Platform inventory](power-platform-inventory.md). For the schema and field reference, see [Power Platform inventory schema reference](inventory-schema.md).

## How to run these queries

You can run any of these queries from the Azure Resource Graph interfaces. For step-by-step instructions, see the following quickstart guides:

- [Run Resource Graph query using Azure portal](/azure/governance/resource-graph/first-query-portal)
- [Run Resource Graph query using Azure CLI](/azure/governance/resource-graph/first-query-azurecli)
- [Run Resource Graph query using Azure PowerShell](/azure/governance/resource-graph/first-query-powershell)
- [Run Azure Resource Graph query using REST API](/azure/governance/resource-graph/first-query-rest-api?tabs=powershell)

## Counts and distribution

### Total count of all resources

```Kusto
PowerPlatformResources
| count
```

### Total counts by resource type

```Kusto
PowerPlatformResources
| summarize resourceCount = count() by type
| order by resourceCount
```

### Counts by environment

```Kusto
PowerPlatformResources
| extend properties = parse_json(properties)
| extend environmentId = tostring(properties.environmentId)
| summarize resourceCount = count() by environmentId
| order by resourceCount desc
```

### Counts by region

```Kusto
PowerPlatformResources
| summarize resourceCount = count() by location
| order by resourceCount desc
```

### Top owners by item count

```Kusto
PowerPlatformResources
| extend properties = parse_json(properties)
| extend ownerId = tostring(properties.ownerId)
| summarize resourceCount = count() by ownerId
| order by resourceCount desc
```

## Resource lookups

### Find a single agent in the tenant

```Kusto
PowerPlatformResources
| where type == "microsoft.copilotstudio/agents"
| where name == "[Enter the agent's ID]"
```

> [!TIP]
> You can find the agent's ID in the Copilot Studio URL when viewing the agent, or in the **Name** column of the inventory table.

### Count agents by harness

Shows a breakdown of agents created with the Microsoft Copilot harness, Copilot Chat harness, or Standard harness.

You can see an agent's harness in the **Harness** column in the Power Platform admin center, under **Manage** > **Copilot Studio**. That column is a user interface column only. Harness isn't yet returned as agent metadata, so this query derives it from the fields the inventory returns: `properties.isCLIAgent`, `properties.model`, and `properties.createdIn`. When the `properties.harness` field becomes available, you can query it directly instead. For the field definitions, see [Microsoft Copilot Studio Agent inventory schema](/microsoft-copilot-studio/admin-agent-inventory).

```Kusto
PowerPlatformResources
| where type == "microsoft.copilotstudio/agents"
| extend properties = parse_json(properties)
| extend
    isCLIAgent = tobool(properties.isCLIAgent),
    model = tostring(properties.model),
    createdIn = tostring(properties.createdIn)
| extend harness = case(
    isCLIAgent == true, "GitHub Copilot",
    model =~ "Microsoft 365 Copilot" or createdIn =~ "Microsoft 365 Copilot Agent Builder", "Copilot Chat",
    "Standard")
| summarize agentCount = count() by harness
| order by agentCount desc
```

### List agents with their harness

Returns one row per agent with its harness, so you can find and act on individual agents rather than only counting them. Uncomment the `where` line to return only the agents built with the Microsoft Copilot harness.

```Kusto
PowerPlatformResources
| where type == "microsoft.copilotstudio/agents"
| extend properties = parse_json(properties)
| extend
    isCLIAgent = tobool(properties.isCLIAgent),
    model = tostring(properties.model),
    createdIn = tostring(properties.createdIn)
| extend harness = case(
    isCLIAgent == true, "GitHub Copilot",
    model =~ "Microsoft 365 Copilot" or createdIn =~ "Microsoft 365 Copilot Agent Builder", "Copilot Chat",
    "Standard")
//| where harness == "GitHub Copilot"
| project agentName = tostring(properties.displayName),
          agentId = name,
          harness,
          environmentId = tostring(properties.environmentId),
          ownerId = tostring(properties.ownerId),
          createdAt = todatetime(properties.createdAt)
| order by harness asc, createdAt desc
```

### Items created in the past 24 hours

```Kusto
PowerPlatformResources
| extend properties = parse_json(properties)
| extend createdAt = todatetime(properties.createdAt)
| where createdAt >= ago(24h)
```

## Power Pages queries (preview)

Power Pages queries use the `microsoft.powerpages/sites` resource type. Power Pages inventory is available only to Global administrators, Power Platform administrators, and Dynamics 365 administrators.

### List Power Pages sites

This query returns a tenant-wide inventory of Power Pages sites with their environment, owner, and creation and modification dates.

```kusto
PowerPlatformResources
| where type =~ "microsoft.powerpages/sites"
| extend properties = parse_json(properties)
| project siteName = tostring(properties.displayName),
    siteId = name,
    environmentId = tostring(properties.environmentId),
    ownerId = tostring(properties.ownerId),
    createdOn = todatetime(properties.createdAt),
    lastModifiedOn = todatetime(properties.lastModifiedAt)
| order by siteName asc
```

### Count Power Pages sites by environment

This query shows which environments contain the most Power Pages sites.

```kusto
PowerPlatformResources
| where type =~ "microsoft.powerpages/sites"
| extend properties = parse_json(properties)
| extend environmentId = tostring(properties.environmentId)
| summarize siteCount = count() by environmentId
| order by siteCount desc
```

### Count Power Pages sites by owner

This query shows owners associated with the largest number of Power Pages sites to support ownership reviews and business continuity planning.

```kusto
PowerPlatformResources
| where type =~ "microsoft.powerpages/sites"
| extend properties = parse_json(properties)
| extend ownerId = tostring(properties.ownerId)
| summarize siteCount = count() by ownerId
| order by siteCount desc
```

### Power Pages sites with anonymous access enabled

This query finds sites whose inventory metadata indicates that anonymous access is allowed.

```kusto
PowerPlatformResources
| where type =~ "microsoft.powerpages/sites"
| extend properties = parse_json(properties)
| extend anonymousAccessEnabled = tobool(properties.anonymousAccessAllowed)
| where anonymousAccessEnabled == true
| project siteName = tostring(properties.displayName),
    siteId = name,
    environmentId = tostring(properties.environmentId),
    websiteUrl = tostring(properties.siteUrl)
| order by siteName asc
```

### Recently created Power Pages sites

This query returns sites created during the past 30 days. Adjust the interval as needed.

```kusto
PowerPlatformResources
| where type =~ "microsoft.powerpages/sites"
| extend properties = parse_json(properties)
| extend createdOn = todatetime(properties.createdAt)
| where createdOn >= ago(30d)
| project siteName = tostring(properties.displayName),
    siteId = name,
    environmentId = tostring(properties.environmentId),
    ownerId = tostring(properties.ownerId),
    createdOn
| order by createdOn desc
```

### Power Pages sites using custom domains

This query returns sites whose inventory metadata includes a custom site URL.

```kusto
PowerPlatformResources
| where type =~ "microsoft.powerpages/sites"
| extend properties = parse_json(properties)
| extend customDomain = tostring(properties.customSiteUrl)
| where isnotempty(customDomain)
| project siteName = tostring(properties.displayName),
    siteId = name,
    environmentId = tostring(properties.environmentId),
    websiteUrl = tostring(properties.siteUrl),
    customDomain
| order by siteName asc
```

### Power Pages with other Power Platform resources

This query summarizes resource counts by type and environment across Power Platform, including Power Pages sites. Records without an environment ID are excluded.

```kusto
PowerPlatformResources
| extend properties = parse_json(properties)
| extend environmentId = tostring(properties.environmentId)
| where isnotempty(environmentId)
| summarize resourceCount = count() by environmentId, type
| order by environmentId asc, resourceCount desc
```

## Connector queries

The following queries analyze connector usage across the resource types covered by [Connector inventory](inventory-schema.md#connector-inventory). Each query operates on the `properties.powerPlatformConnectors` array emitted by canvas apps, model-driven apps, apps built in Copilot managed runtime, cloud flows, agent flows, workflow agent flows, Copilot Studio agents on the Standard harness or Microsoft Copilot harness, and agents created in Microsoft 365 Copilot Agent Builder. Apps built in Copilot managed runtime use the `microsoft.powerapps/apps` type with the `microsoftApp` subtype. The queries exclude App Builder apps, which use the same type but don't emit connector data.

### Top connectors used across Power Platform resources

Lists the connectors used by the most distinct resources. Useful for understanding which connectors dominate adoption across the tenant.

```Kusto
PowerPlatformResources
| where type in (
    "microsoft.powerapps/canvasapps",
    "microsoft.powerapps/modeldrivenapps",
    "microsoft.powerapps/apps",
    "microsoft.powerautomate/cloudflows",
    "microsoft.powerautomate/agentflows",
    "microsoft.powerautomate/m365agentflows",
    "microsoft.copilotstudio/agents")
| extend properties = parse_json(properties)
| where type != "microsoft.powerapps/apps" or tostring(properties.subType) == "microsoftApp"
| mv-expand connector = properties.powerPlatformConnectors
| extend connectorId = tostring(connector.connectorId)
| where isnotempty(connectorId)
| summarize ResourceCount = dcount(name) by connectorId
| order by ResourceCount desc
| take 10
```

### Distribution of connector count per resource

Shows how many resources use 0, 1, 2, or more connectors. Useful for spotting complexity outliers.

```Kusto
PowerPlatformResources
| where type in (
    "microsoft.powerapps/canvasapps",
    "microsoft.powerapps/modeldrivenapps",
    "microsoft.powerapps/apps",
    "microsoft.powerautomate/cloudflows",
    "microsoft.powerautomate/agentflows",
    "microsoft.powerautomate/m365agentflows",
    "microsoft.copilotstudio/agents")
| extend properties = parse_json(properties)
| where type != "microsoft.powerapps/apps" or tostring(properties.subType) == "microsoftApp"
| extend connectorCount = array_length(properties.powerPlatformConnectors)
| summarize ResourceCount = count() by toint(connectorCount)
| order by connectorCount asc
```

### Find all resources that use a specific connector

Replace `shared_sharepointonline` with the connector you want to search for. This query is useful for impact analysis when a connector has a known issue, is being deprecated, or requires new licensing.

```Kusto
PowerPlatformResources
| where type in (
    "microsoft.powerapps/canvasapps",
    "microsoft.powerapps/modeldrivenapps",
    "microsoft.powerapps/apps",
    "microsoft.powerautomate/cloudflows",
    "microsoft.powerautomate/agentflows",
    "microsoft.powerautomate/m365agentflows",
    "microsoft.copilotstudio/agents")
| extend properties = parse_json(properties)
| where type != "microsoft.powerapps/apps" or tostring(properties.subType) == "microsoftApp"
| mv-expand connector = properties.powerPlatformConnectors
| where tostring(connector.connectorId) == "shared_sharepointonline"
| project resourceName = tostring(properties.displayName),
          resourceId = name,
          resourceType = type,
          environmentId = tostring(properties.environmentId),
          operationsUsed = connector.operations
```

### Connector usage by environment

Lists every connector used in every environment, with the count of distinct resources that use it. This list is useful for understanding adoption patterns and informing DLP policy decisions.

```Kusto
PowerPlatformResources
| where type in (
    "microsoft.powerapps/canvasapps",
    "microsoft.powerapps/modeldrivenapps",
    "microsoft.powerapps/apps",
    "microsoft.powerautomate/cloudflows",
    "microsoft.powerautomate/agentflows",
    "microsoft.powerautomate/m365agentflows",
    "microsoft.copilotstudio/agents")
| extend properties = parse_json(properties)
| where type != "microsoft.powerapps/apps" or tostring(properties.subType) == "microsoftApp"
| mv-expand connector = properties.powerPlatformConnectors
| extend connectorId = tostring(connector.connectorId)
| where isnotempty(connectorId)
| extend environmentId = tostring(properties.environmentId)
| summarize ResourceCount = dcount(name) by environmentId, connectorId
| order by environmentId asc, ResourceCount desc
```

## Related content

- [Power Platform inventory](power-platform-inventory.md)
- [Power Platform inventory schema reference](inventory-schema.md)
- [Power Platform inventory API](inventory-api.md)
- [Azure Resource Graph overview](/azure/governance/resource-graph/overview)
- [Kusto Query Language (KQL) overview](/azure/data-explorer/kusto/query/)
