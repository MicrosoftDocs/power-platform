---
title: Environment groups
description: Learn how to organize your managed environments into groups and govern them in bulk.
ms.component: pa-admin
ms.topic: concept-article
ms.date: 12/11/2026
ai-usage: ai-generated
author: mikferland-msft
ms.author: miferlan
ms.reviewer: ellenwehrle
ms.subservice: admin
ms.custom: NewPPAC
search.audienceType: 
  - admin
contributors:
  - JesseParsons
  - arjunmayur
  - ASheehi1
---

# Environment groups

Managing the Power Platform on a large scale across numerous environments, ranging from hundreds to tens of thousands, poses a significant challenge for both startup and enterprise IT teams. To address these complexities, environment groups offer a premium governance solution designed to streamline management tasks by organizing environments into logical collections and enforcing uniform policies and configurations.

Think of an environment group as a "folder" for your environments. Administrators can cluster a flat list of environments into structured groups based on criteria such as business unit, project, geographic region, or purpose. By creating these logical collections, IT teams gain the ability to manage multiple environments simultaneously and efficiently implement security, governance, and compliance policies on a large scale through centrally managed rules. This centralized approach eliminates the need to configure each environment one-by-one, ensures consistency, significantly reduces administrative overhead, and prevents issues such as configuration drift and chaotic management practices common in extensive deployments.

> [!NOTE]
>
> - Environment groups can only contain managed environments.
> - Each environment can belong to only one group, and groups can't overlap or be nested.
> - Environments in a group can span different regions and types as long as each is managed.
> - Environments can be transferred between groups by removing them from one and adding them to another.

## Rules

A key advantage of environment groups is their ability to enforce governance at scale through _rules_. Environment groups let administrators define rules that automatically apply standardized settings or policies across all member environments. These rules span critical areas of environment management, such as security and sharing, AI feature enablement, data retention policies, and application lifecycle management (ALM).

When a rule is published at the environment group level, it's enforced across every environment within that group. This means the corresponding setting or policy becomes locked (read-only) within individual environments, ensuring that local system administrators can't modify or override these centrally defined rules. From then on, only people or apps with write permissions on the environment group can change these rules. Power Platform administrators and Global administrators have these permissions, and you can delegate them to others through role assignments (preview) in Power Platform role-based access control (RBAC). Learn more in [Permissions to manage environment groups](#permissions-to-manage-environment-groups).

Learn more about the rules available in [Rules for environment groups](environment-groups-rules.md).

> [!NOTE]
> - Per-environment exceptions aren't currently supported.
> - When an environment is added to the group, it inherits the group's published rules.
> - When an environment is removed, it retains the last applied configuration from the group's rules but becomes unlocked, allowing a local admin to modify it going forward.

## Use cases and scenarios for environment groups

:::image type="content" source="media/environment-groups-strategy.png" alt-text="Diagram depicting one strategy for using environment groups and aligning it to your existing organizational structure.":::

Environment groups are flexible. Whether you need to enforce compliance by region, provide personal sandbox spaces for makers, roll out AI features selectively, or standardize development and testing vs. production practices, environment groups can be adapted to fit. Some common use cases and scenarios where environment groups add value include:

### Personal productivity environments

When using default environment routing, each maker can automatically get their own personal developer environment. It's best practice to place these environments into a dedicated group as they're created. For example, you may want a group named _Personal Productivity_. Within this group, apply rules that treat each environment as a safe, individual sandbox. For instance, restrict agent sharing to prevent accidental exposure of in-progress work, and include productivity aids like the [maker welcome content](welcome-content.md). This approach isolates each user's work, similar to each person having their own OneDrive, and helps keep the default environment clean and secure.

### AI feature management

Organizations exploring AI capabilities can use environment groups to roll out features in a controlled and intentional way. For example, an enterprise might create a _Copilot Pilot_ group with sandbox environments where AI features are turned on for early testing and feedback. At the same time, production or sensitive environments can remain in a separate group with a more gradual rollout timeline. This setup supports safe, phased adoption while giving teams space to experiment and build readiness. As confidence grows, admins can update the rules to expand Copilot access to more groups or move environments between them. This ensures a clear and manageable path toward broader AI use.

### Global environment strategy

Large organizations with many environments can group the environments by organizational units, such as by department, region, or subsidiary. For example, a global enterprise might have separate groups for North America, Europe, and APAC environments to enforce region-specific compliance and data residency rules. Each region’s group can have rules aligning with local regulations or business policies, like turning on certain features only where allowed. This structure brings order to a sprawling environment landscape and makes it easier to apply updates or policy changes en masse.

### Development vs. production environments

In an ALM strategy, you might separate environments by lifecycle such as development, test, and production. Using environment groups, an admin can create a _Dev/Test Group_ with relaxed policies such as one that allows some preview features or unmanaged customizations for agility, and a _Production Group_ with stricter rules such as one that forces solution checker, blocks previews or unmanaged changes, or that has a longer backup retention for safety. This approach maintains high standards in production environments while giving development teams the flexibility they need to innovate. It helps strike a strong balance between governance and productivity.

## Permissions to manage environment groups

To create and manage environment groups and their rules, you need one of the following:

- The Power Platform administrator or Global administrator role in Microsoft Entra ID. Learn more in [Use service admin roles to manage your tenant](use-service-admin-role-manage-tenant.md).
- A role assignment (preview) in [Power Platform role-based access control (RBAC)](security/role-based-access-control.md) that grants the permissions in the following table.

With RBAC, you can delegate management of an environment group to a user, group, or service principal without granting a tenant-wide admin role. The following table lists the RBAC permissions that each task requires.

| Task | Required permissions |
|------|----------------------|
| Create an environment group | `EnvironmentManagement.Groups.Write` at the tenant scope |
| Update an environment group, or configure and publish its rules | `EnvironmentManagement.Groups.Write` on the environment group |
| Add an environment to a group, or remove an environment from a group | `EnvironmentManagement.Groups.Write` on the environment group and `EnvironmentManagement.Environments.Write` on the environment |

The **Power Platform contributor** and **Power Platform owner** built-in roles include these permissions. The **Power Platform reader** and **Power Platform role-based access control administrator** roles don't.

A role assignment at a broader scope also applies to narrower scopes. For example, a role assignment at the tenant scope grants permissions on every environment group and environment. A role assignment on an environment group grants permissions on that group and the environments in it.

Because adding or removing an environment requires permissions on both resources, you can't add an environment that you don't manage to a group, and you can't add an environment to a group that you don't manage. For example, if your only role assignment is on one environment group, you can't add an environment from outside that group unless you also have a role assignment that covers that environment.

> [!NOTE]
> In the Power Platform admin center, role assignments at scopes lower than the tenant aren't supported yet. To use a role assignment on an environment group or an environment, call the [Environment Groups](/rest/api/power-platform/environmentmanagement/environment-groups) and [Rule Sets](/rest/api/power-platform/governance/rule-sets) operations in Power Platform API.

## Create an environment group

Complete the following steps to create a new environment group in the Power Platform admin center.

1. Sign in to the [Power Platform admin center](https://admin.powerplatform.microsoft.com/) with an account that has [permissions to create environment groups](#permissions-to-manage-environment-groups).
1. Select **Manage** in the navigation pane.
1. In the **Manage** pane, select **Environment groups**.
1. On the **Environment groups** page, select **New group**.
1. In the **Create group** pane that appears:
   1. Add a name for your group in the **Name** field such as **Personal Productivity**.
   1. Add a brief description of the group in the **Description** field.
   1. Select **Create**.

After a few moments, the new group appears in your Environment groups list. At this point, the group is empty (contains no environments) and none of its rules are configured. You can now add environments and configure rules, as needed.

> [!NOTE]
> If you prefer to operate outside of the Power Platform admin center, the [Power Platform for Admins V2 (Preview) connector](/connectors/powerplatformadminv2/) offers an alternative solution. It allows the creation and deletion of environment groups and the ability to add or remove environments from these environment groups, facilitating opportunities for automation.

## Configure the rules for your environment group

After you create the environment group, you can immediately add managed environments or configure the group's rules. Both approaches work, but keep in mind that only published rules are enforced across environments. 

1. Sign in to the [Power Platform admin center](https://admin.powerplatform.microsoft.com/) with an account that has [permissions to manage the environment group](#permissions-to-manage-environment-groups).
1. Select **Manage** in the navigation pane.
1. In the **Manage** pane, select **Environment groups**.
1. On the **Environment groups** page, select the group you created.
1. Select the **Rules** tab for that group. You see a list of available rules.
1. Select a rule to open its configuration panel. Adjust it as needed, then **Save** the rule.
    Repeat this step for all the rules you want to configure in this group.
1. Select the **Publish rules** button in the command bar.

The following screenshot shows an environment-level setting that is locked by an environment group rule.

:::image type="content" source="media/change-at-environment-group.png" alt-text="Admins must modify the corresponding rule in the _environment group_ that includes the environment..":::

> [!NOTE]
> - Configure only the rules relevant to your scenario.
> - Untouched rules are managed at the environment level.
> - Updated rules appear in bold with an asterisk (*) until published. Remember to republish rules to apply changes across environments.

## Route environments to your environment group

One powerful way to use environment groups is in combination with default environment routing. Instead of having new makers build in the shared Default environment, environment routing provisions a dedicated developer environment for each maker and optionally assigns it to an environment group of your choice. If you want all new developer environments to be automatically placed under a specific group&mdash;and thus immediately governed by its rules&mdash;set up environment routing to point to that group.

1. Select **Manage** in the navigation pane.
1. In the **Manage** pane, select **Environment groups**.
1. Select the **Environment Routing** button in the command bar.
1. Under the **Environment group** section, choose the group you want your new developer environments to be created in.
1. Select **Save**.

Going forward, whenever a new maker triggers the creation of a personal developer environment, the platform automatically creates their environment inside the specified group. The environment comes preconfigured as a managed environment with all the group’s rules already applied from the start. The maker doesn't need to choose an environment or set anything up. The maker is routed directly into a governed space that IT has predefined. Admins gain peace of mind knowing that even automatically created environments follow organizational policies, and makers get a ready-to-use environment without needing to worry about configuration.

> [!NOTE]
> If an environment group is selected for routing but later you decide to change it, you can update the Environment routing settings to point new environments to a different group. Existing developer environments remain in whichever group they were originally placed, unless moved manually.

## Add environments to your environment group

In addition to using routing for new environments, you can manually add existing environments to a group at any time.

1. Select **Manage** in the navigation pane.
1. In the **Manage** pane, select **Environment groups**.
1. Select the target group (the group you want to add environments into).
1. Select the **Add environments** button in the command bar.
1. Select one or more environments from the list.
1. Select **Add**.

> [!NOTE]
> - Environments without Dataverse can't be selected in the picker.
> - If you select an environment that has Dataverse, but it's not managed, you can upgrade it automatically as part of adding it to the group.

## Manually create environments in the group

When manually creating a new environment, you can choose to place it into a group at creation time.

1. Select **Manage** in the navigation pane.
1. Go to the **Environments** page.
1. Select **New** in the command bar.
1. Select a **group** for your created environment.
1. Enter the other details.
1. Select **Save**.

By selecting a group here, the environment is created as a managed environment within that group, automatically inheriting the group's rules upon creation. If no group is selected, the environment is created outside of any group. You can always add it to a group later.

## Remove an environment from your environment group

You can remove an environment from a group if it needs unique governance or if you created it by accident.

1. Select **Manage** in the navigation pane.
1. In the **Manage** pane, select **Environment groups**.
1. Select the group.
1. Select the environment you wish to remove.
1. Select **Remove from group** in the command bar.

After removal, the environment retains the configuration previously applied by the group. However, its settings and policies are now unlocked, allowing the local environment admin to manage them directly. The environment remembers the last known state from the group, but is now free to evolve independently.

## Delete an environment group

If an environment group is no longer needed, administrators can delete it to avoid clutter.

1. Select **Manage** in the navigation pane.
1. In the **Manage** pane, select **Environment groups**.
2. Select the environment group that you wish to delete.
3. Select **Delete group** in the command bar.

> [!IMPORTANT]
> When you delete a group, first remove all of its environments and ensure no developer environments are routed to it. If a group still has environments, you see a warning that prevents you from deleting the group.

## Known limitation
If you've published any of the following rules within your environment group, the corresponding settings at the environment level are overridden when added to the group: sharing limits, maker welcome content, solution checker, usage insights, backup retention, and generative AI settings. For example, if you've published sharing limits in your environment group, but already had maker welcome content and sharing limits set at the environment level, upon adding the environment to the group, the sharing limits are updated to match the group's sharing limits and the maker welcome content is reset.

## Related content

[Managed environments overview](managed-environment-overview.md) <br>
[Usage insights](managed-environment-usage-insights.md) <br>
[Limit sharing](managed-environment-sharing-limits.md) <br>
[Data policies](managed-environment-data-policies.md) <br>
[Licensing](managed-environment-licensing.md) <br>
[View license consumption (preview)](view-license-consumption-issues.md) <br>
[Tenant settings](tenant-settings.md)
