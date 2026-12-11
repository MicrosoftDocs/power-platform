---
title: Control guest access to Microsoft Power Platform environments
description: Learn how to allow or restrict Microsoft Entra B2B guest access to Dataverse in Power Platform environments, what the setting covers, and which other controls to combine with it.
author: Greggbarker-MS
ms.author: grbarker
ms.reviewer: ellenwehrle
ms.date: 12/02/2026
ms.topic: how-to
ai-usage: ai-assisted
ms.subservice: admin
---

# Control guest access in Microsoft Power Platform environments

As an admin, you can allow or block Microsoft Entra business-to-business (B2B) guest users from using Microsoft Dataverse in each Power Platform environment. The guest access setting, `restrictGuestUserAccess` in Dataverse, lets you keep guests out of Dataverse in environments that hold sensitive data while you collaborate with partners, contractors, or clients in environments set up for that purpose.

> [!IMPORTANT]
> The guest access setting controls access to Dataverse. It isn't an environment-wide block. Apps, flows, and connections that use other data sources, such as SharePoint, can keep working for guests when guest access is restricted. Protect those resources with their own controls, such as data source permissions, sharing, data policies, and Conditional Access.

## Prerequisites

- One of these roles: Power Platform administrator or Dynamics 365 administrator (tenant roles), or the System Administrator security role in the environment.
- An environment that has Dataverse. The setting isn't available in environments without Dataverse.
- For CLI configuration:
    - Power Platform Command Line Interface (CLI) installed, through the Visual Studio Code extension or as a .NET global tool.
    - Authentication with appropriate credentials by using `pac auth create`.

## Terminology

The admin center, the CLI, and Dataverse describe the same setting in different words. This article uses *Restricted* and *Allowed*.

| Admin center | State in this article | `restrictGuestUserAccess` | `pac env list-settings` | Effect on guests |
|---|---|---|---|---|
| **On** | Restricted | `true` | Yes | Guests can't use Dataverse in the environment. |
| **Off** | Allowed | `false` | No | Guests can use Dataverse when they have a license, a security role, and access to the data. |

When you test guest access, record the `restrictGuestUserAccess` value with each result so the state is unambiguous.

## Control guest access

Use the guest access setting to:

- Prevent external guest users from accessing sensitive Dataverse data in specific environments while allowing access in others.
- Enable controlled collaboration with partners, contractors, or clients by allowing guest access in a development or testing environment but restricting it in production.

### Scope and defaults

- The setting applies to Microsoft Entra B2B guest users: people from other organizations who were invited to your tenant and sign in with their own credentials.
- It's available only in environments that have Dataverse.
- New environments with Dataverse start with guest access restricted. Existing environments keep their current state, so review them and restrict any that guests don't need.
- You configure it for each environment individually. To change many environments, script the change with the Power Platform CLI.
- It doesn't override tenant-level guest access policies set in Microsoft Entra ID or through Conditional Access. Those policies still apply.
- In a restricted environment, guests are blocked from Dataverse whether their license comes from your tenant or from their home tenant.

> [!NOTE]
> The guest access setting is one of several controls that apply to a guest, including Microsoft Entra settings, Conditional Access, licenses, security roles, sharing, and data source permissions. A guest action fails if any one of them denies it, so changing this setting alone doesn't always change the result.

### Guest access behavior when restricted

When the setting is **On** (Restricted):

- **No data access:** Guests can't connect to Dataverse in the environment, and they can't query or modify Dataverse data.
- **No app usage:** Guests can't run canvas or model-driven apps that rely on Dataverse.
- **No maker actions:** Guests can't create or edit apps that use Dataverse in the environment.
- **New connections and API calls blocked:** Guests can't create new Dataverse connections or call the Dataverse API in the environment.
- **Existing guest connections disabled:** Dataverse connections that guests already own are disabled, but not deleted.

### What restricting guest access doesn't block

- Apps, flows, and connections that use SharePoint or any other non-Dataverse data source.
- Signing in to Power Apps (<https://make.powerapps.com>) or Power Automate (<https://make.powerautomate.com>) and opening the environment. Enforcement happens when the guest uses Dataverse: tables don't load and Dataverse connections fail.
- Shared flows that use an embedded Dataverse connection. The connection uses the identity of the account that created it, so the guest's identity isn't used for that connection.
- Creating cloud flows that don't use Dataverse, when the guest has a license and a role that lets them create flows in the environment.
- Items that you create in Copilot Studio that use Microsoft Graph connectors as knowledge sources from outside Power Platform. Guests might still access this information.

### What the guest access setting covers

The table lists what a guest might try to do. The **Blocked when restricted** column answers one question: when guest access is **On** (Restricted) for an environment, does that stop the guest? *Yes* means this setting blocks the guest. *No* means this setting doesn't block the action, but other controls still apply. *Partial* means it depends on how the app or flow is set up.

| # | What the guest tries to do | Blocked when restricted | What this means |
|---|---|---|---|
| 1 | Run an app that uses Dataverse data. | Yes | Guests are blocked. When guest access is Allowed, they can use the app if they have a license, a security role, and access to the data. |
| 2 | Run a model-driven app. | Yes | Guests are blocked. Model-driven apps always use Dataverse. |
| 3 | Run an app that uses SharePoint or other non-Dataverse data. | No | The guest access setting doesn't apply. Whether a guest can see or change the data depends on their permissions to the SharePoint list or other data source. |
| 4 | Use a customized SharePoint list form. | No | The guest access setting doesn't apply. Whether a guest can view or submit the form depends on their permissions to the SharePoint list. |
| 5 | Create or edit an app. | Partial | Guests can't create or edit apps that use Dataverse in the environment. For other apps, this restriction doesn't apply. Separately, the Power Apps tenant setting `enableGuestsToMake`, which is off by default, controls whether guests can create apps. |
| 6 | Create a flow that uses Dataverse. | Yes | Guests can't create the Dataverse connection the flow needs. |
| 7 | Create a flow that uses SharePoint or other non-Dataverse connectors. | No | Guests with a license and a maker role can still create these flows. To prevent this, don't give guests the Environment Maker or System Customizer role. |
| 8 | Run a shared flow that uses Dataverse. | Partial | Blocked if the guest must provide their own connection. Not blocked if the flow uses an embedded connection. |
| 9 | Run a shared flow that uses SharePoint or other connectors. | No | This setting doesn't block the flow. |
| 10 | Create a new Dataverse connection. | Yes | Guests are blocked. |
| 11 | Use a Dataverse connection the guest created earlier. | Yes | The connection is disabled, not deleted. |
| 12 | Read or change Dataverse data directly through the API. | Yes | Guests are blocked. |
| 13 | Sign in to Power Apps or Power Automate. | No | Guests can still sign in and see the environment. They're stopped only when they try to use Dataverse. |
| 14 | Use a Copilot Studio agent that uses Microsoft Graph connector knowledge. | Partial | Guests might still reach that content. |
| 15 | Use resources in an environment that doesn't have Dataverse. | No | The setting isn't available there. Use sharing, roles, and Conditional Access instead. |

When guest access is Allowed, the setting no longer blocks the *Yes* items. Guests still need a license, the right security role, and any other required permissions.

#### What to do about the No and Partial rows

Use the controls for each resource to manage access beyond Dataverse:

- **SharePoint apps, forms, and flows:** Manage access in SharePoint. Remove the guest's permissions to the list or site, or unshare the app or flow.
- **App creation:** Keep the Power Apps tenant setting `enableGuestsToMake` turned off (the default), so guests can't create apps. This tenant control is separate from the Dataverse restriction.
- **Flow creation:** Don't give guests the Environment Maker or System Customizer role.
- **Shared flows:** When you share a flow with guests, make them provide their own connection instead of using an embedded connection.
- **Maker portal and environments without Dataverse:** Use Conditional Access, sharing, and security roles.

> [!NOTE]
> Access to SharePoint lists is controlled in SharePoint, not by the guest access setting. If a guest has permission to a SharePoint list, they can use apps and forms built on that list whether guest access is Restricted or Allowed, subject to other access controls. To keep a guest out of a SharePoint list, remove their permissions in SharePoint.

## Configure guest access in Power Platform admin center

To manage guest access for an environment:

1. Sign in to the [Power Platform admin center](https://admin.powerplatform.microsoft.com/).
2. In the navigation pane, select **Security**, and then select **Identity and access**.
3. Select **Guest access**.
4. Select the environment.
5. Turn the setting **On** (Restricted) to block guest access to Dataverse or **Off** (Allowed) to permit it, and then select **Save**.

This toggle updates the backend `restrictGuestUserAccess` flag:

- `true` when guest access is restricted.
- `false` when guest access is allowed.

## Configure guest access by using Power Platform CLI

You can also configure guest access by using the Power Platform CLI, which is useful for scripting and automating settings across multiple environments.

Check the current value. *Yes* means restricted; *No* means allowed.

```powershell
pac env list-settings --environment "<environment URL or ID>" --filter "guest"
```

Restrict guest access:

```powershell
pac env update-settings --environment "<environment URL or ID>" --name "restrictGuestUserAccess" --value true
```

Allow guest access:

```powershell
pac env update-settings --environment "<environment URL or ID>" --name "restrictGuestUserAccess" --value false
```

## Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| A guest can open the maker portal in a restricted environment. | The setting is enforced when Dataverse is used, not at sign-in. | Expected. Tables don't load and Dataverse connections fail. Remove maker roles, and use Conditional Access to control sign-in. |
| A guest still runs a SharePoint-based app after you restrict guest access. | The setting doesn't cover SharePoint. | Remove the guest's SharePoint permissions, unshare the app, add app-level Conditional Access, or quarantine the app. |
| A guest still runs a shared flow that uses Dataverse after you restrict guest access. | The flow uses an embedded Dataverse connection for run-only users. | Check the flow's **Run only users** settings. Switch the Dataverse connection to one provided by the run-only user, or unshare the flow. |
| A guest can't create a Dataverse connection although guest access is allowed. | No license with Dataverse use rights in your tenant, a missing security role, or the guest isn't in the environment security group. | Check each item, and capture the full connection error and its time. |
| Results change between test runs. | Changes that haven't taken effect yet, or different accounts, roles, licenses, or connections. | Record the account, roles, license source, setting value and when it changed, connection owner, and error details for each run. |

## Frequently asked questions

These answers explain how the guest access setting works with other controls.

### Does restricting guest access block guests from the whole environment?

No. It blocks Dataverse. Apps, flows, and connections that use other data sources can keep working for guests, so protect them with their own controls, such as data source permissions, sharing, data policies, and Conditional Access.

### Why can a guest create a flow but not an app in Power Apps?

Different controls apply. The Power Apps tenant setting `enableGuestsToMake` controls app creation, and it's off by default. It's separate from the guest access setting, which blocks guests from creating or editing apps that use Dataverse when restricted. For flows, a guest's license and environment roles decide whether they can create a flow. The guest access setting blocks Dataverse connections made with the guest's identity, but not embedded connections that use another account's identity.

## Related content

- [Support for guest users in Power Automate](/power-automate/share-guest-users).
- [Share a canvas app with guest users](/power-apps/maker/canvas-apps/share-app-guests).
- [Invite users with Microsoft Entra B2B collaboration](../invite-users-azure-active-directory-b2b-collaboration.md).
- [Manage connections for the Microsoft Dataverse connector](/power-automate/dataverse/manage-dataverse-connections).
- [Share a cloud flow](/power-automate/create-team-flows).
- [Cross-tenant inbound and outbound restrictions](../cross-tenant-restrictions.md).
- [Manage Power Apps](../admin-manage-apps.md).
- [Limit sharing in managed environments](../managed-environment-sharing-limits.md).
- [Continuous access evaluation](../continuous-access-evaluation.md).
- [Security roles and privileges](../database-security.md).
- [Configure identity and access management](../../guidance/adoption/conditional-access.md).
