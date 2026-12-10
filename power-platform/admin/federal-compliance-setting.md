---
title: Manage the FedRAMP High compliance setting for Power Platform integrations
description: Learn how tenant administrators review and manage the FedRAMP High boundary setting for applicable Power Platform and Dynamics 365 integrations in Commercial Cloud.
author: mamer
ms.component: pa-admin
ms.topic: how-to
ms.date: 12/09/2026
ms.subservice: admin
ms.author: mamer
ms.reviewer: ellenwehrle
ai-usage: ai-assisted
search.audienceType:
  - admin
---

# Manage the FedRAMP High compliance setting for Power Platform integrations

Use the Federal Risk and Authorization Management Program (FedRAMP) compliance setting to specify whether applicable Microsoft Power Platform and Dynamics integrations can connect to other Microsoft services outside the applicable FedRAMP authorization boundary.

This tenant-level setting doesn't determine your organization's overall FedRAMP compliance status, certify an integration, or grant an Authority to Operate (ATO). Your organization is responsible for evaluating its requirements and the complete data flow for each integration.

> [!NOTE]
> Microsoft announces the availability of this setting and any required action deadline in the [Microsoft 365 Message center](/microsoft-365/admin/manage/message-center).

## Setting and cloud scope

The setting is available in Commercial/Public Cloud.

| Setting  | Scope  |
|----------|--------|
| Power Platform Commercial/Public Cloud | Applies to all applicable Commercial environments in the tenant. Per-environment overrides aren't supported. |

The setting doesn't apply to isolated clouds such as Government Community Cloud (GCC), Government Community Cloud High (GCC High), Department of Defense (DoD), or other sovereign clouds. Requirements for those isolated clouds are managed separately.

## Before you begin

- A [Global Administrator](/entra/identity/role-based-access-control/permissions-reference#global-administrator) or [Compliance Administrator](/entra/identity/role-based-access-control/permissions-reference#compliance-administrator) can change the setting.
- A [Global Reader](/entra/identity/role-based-access-control/permissions-reference#global-reader) can view the setting.
- Review your organization's requirements with your compliance, legal, privacy, security, and Power Platform teams.
- Identify affected integrations and review where each participating service stores and processes data.

Microsoft 365 admin center role requirements also apply. For more information, see [About administrator roles in the Microsoft 365 admin center](/microsoft-365/admin/add-users/about-admin-roles).

## Review and confirm the setting

After Microsoft makes an applicable cloud setting available for your organization to manage, sign in as a Global Administrator or Compliance Administrator and complete the following steps.

1. Sign in to the [Microsoft 365 admin center](https://admin.microsoft.com/).
1. Go to **Settings** > **Org settings** > **Security & privacy**.
1. Open the FedRAMP compliance setting for the applicable cloud.
1. Review whether applicable integrations must remain within the FedRAMP authorization boundary or can connect to services outside that boundary.
1. Confirm your selection.

> [!IMPORTANT]
> Changing to a more restrictive setting value can disable affected integrations or features. Coordinate with your Power Platform/Dynamics administrators and your organization's compliance teams before you make a change.
>
> Microsoft doesn't overwrite a selection made by an authorized tenant administrator through a later classification or backfill process.

## How participating services apply the setting

The setting applies when data could flow from a service within an applicable FedRAMP authorization boundary to another Microsoft service outside that boundary.

- If your organization requires the data flow to remain within the boundary, you must block the flow, disable the affected feature, or use an appropriately authorized destination.
- If your organization allows integrations outside the boundary, you can enable those integrations. Allowing an integration doesn't make its destination FedRAMP authorized or confirm that the data flow meets your organization's compliance obligations.
The precise effect depends on the product and integration. Existing authentication, authorization, encryption, privacy, and product security controls remain in place.

The setting doesn't override data loss prevention (DLP) policies, connector restrictions, integration-specific controls, or other administrative policies. The most restrictive combination of applicable controls determines whether an integration is available.

## Frequently asked questions

Find answers to common questions about reviewing the setting and its effect on integrations.

### Why did Microsoft identify my tenant as potentially requiring FedRAMP High protections?

Microsoft uses available signals, such as related government-cloud usage and organizational associations, to identify tenants that might require FedRAMP High protections. Microsoft initializes the setting conservatively to help prevent data from unintentionally leaving a FedRAMP High authorization boundary.

The initial setting value isn't a determination that your organization is legally required to use FedRAMP High. Microsoft doesn't inspect your tenant data or know every contractual, regulatory, or authorization requirement that applies to your organization. An authorized administrator should review the setting with the organization's compliance team.

### Why can't I view or change the FedRAMP compliance setting for my organization?

If Microsoft designates your tenant in the commercial/public cloud as restricted, Microsoft manages the FedRAMP compliance setting for that tenant. For restricted tenants, applicable Power Platform and Dynamics integrations must remain within the FedRAMP High authorization boundary.  

### What is the effect of allowing integrations outside the boundary?

Allowing these integrations permits participating features to send data to or process data in a service outside the applicable FedRAMP boundary. It doesn't change the underlying product code, remove existing technical controls, make the destination FedRAMP authorized, or certify the integration.

### Can I disable an individual integration?

Yes, if the product provides a separate integration-specific control. Allowing integrations outside the boundary doesn't automatically enable every integration or override a more restrictive policy.

You can't use an integration-specific setting to allow data outside the boundary if the tenant setting prohibits that data flow.

### Can I administer the setting on a per-environment basis?

No. The setting isn't designed to grant or restrict access on a per-environment basis. If your organization has environments with differing levels of FedRAMP control requirements, it's important that you assess it with your compliance teams. Allowing integrations outside a boundary doesn't override integration-specific controls or more restrictive organizational data flow policies.

### What happens if I leave the setting unchanged?

Participating services continue to use the displayed value to determine whether an applicable integration can be enabled. You must still review and confirm that value by the deadline in the Microsoft 365 Message center, even if you don't change it. If you don't review the value, integrations might not reflect your organization's compliance needs.

### Can I change my selection later?

Yes. An authorized administrator can change the setting later. Changing to a more restrictive setting value can make affected integrations or features unavailable.

A setting change prevents future prohibited data flows. It might not reverse previous processing or delete data that was already transferred. Review the product-specific documentation before you change the value.

### Does the setting change my organization's compliance status?

No. The setting doesn't make your organization FedRAMP compliant, certify your tenant or an integration, or grant an ATO.

Your organization must determine its requirements and validate each service and data flow against its authorization boundary.

### Are setting changes audited?

Yes. Audit information includes the tenant, previous and new values, timestamp, and administrator acknowledgment or consent information.

### Will requiring integrations to remain within the boundary disable features?

It can. If a participating feature requires a connection outside the boundary, the service must block that data flow, use an appropriately authorized alternative, or keep the feature unavailable. The effect depends on the service.

### How do I evaluate a specific integration?

Review the documentation and compliance status of every service involved in the integration. Identify where each service stores and processes data, and check whether the complete data flow stays within your organization's authorization boundary. Consult your compliance team if you're unsure whether the integration meets your requirements.

### Does the setting automatically affect third-party services?

No. Participating Microsoft services use the setting, but the setting doesn't replace controls for third-party connectors or applications. Third-party connections remain subject to connector restrictions, DLP policies, product controls, and your organization's security and compliance requirements.

## Related content

- [Business Applications in Work IQ default settings](business-applications-work-iq/default-settings.md)
- [Power Platform and Dynamics 365 datacenter regions](new-datacenter-regions.md)
- [Power Apps US Government](powerapps-us-government.md)
- [Dynamics 365 US Government](microsoft-dynamics-365-government.md)
- [Compliance and data privacy](wp-compliance-data-privacy.md)

[!INCLUDE[footer-include](../includes/footer-banner.md)]
