---
title: Configure channel publishing and connected agent access (preview)
description: Control Copilot Studio channel publishing for environment groups or environments, and manage connected agent access in the Power Platform admin center.
ms.subservice: admin
ms.topic: how-to
ms.collection: bap-ai-copilot
author: mikerapid
ms.author: mobajemu
ms.reviewer: ellenwehrle
ms.date: 11/30/2026
ai-usage: ai-assisted
---

# Configure channel publishing and connected agent access (preview)

[!INCLUDE [file-name](~/../shared-content/shared/preview-includes/preview-banner.md)]

Use channel publishing and connected agent access controls to govern Copilot Studio agents. [Channel access controls](#configure-agent-channel-access-in-the-power-platform-admin-center) determine which channels users can publish to and can be configured for an environment group or individual environment. [Connected agent settings](#configure-connected-agents-for-an-environment) determine whether users can connect to other Copilot Studio agents in the same environment.

This article explains how to configure each setting and how to verify that restrictions are enforced for users.

[!INCLUDE [file-name](~/../shared-content/shared/preview-includes/preview-note-pp.md)]

## Configure agent channel access in the Power Platform admin center

Channel admin controls let administrators specify which [channels](/microsoft-copilot-studio/publication-fundamentals-publish-channels#configure-channels) are available for agents created in Copilot Studio. This feature helps enforce organizational publishing policies. You can't add channels through alternative methods, such as code editing, which helps ensure policies are consistently enforced.

Channel access controls work alongside [data policies for Copilot Studio agents](/microsoft-copilot-studio/admin-data-loss-prevention). When both controls apply, a channel must be allowed by both the channel access setting and the applicable data policies. A block in either prevents access, even if the other allows it.

To publish an agent, makers must configure at least one channel that your organization's policies allow. If no channels are allowed or no allowed channel is configured, the agent can't be published.

To configure channel access:

1. Sign in to the [Power Platform admin center](https://admin.powerplatform.microsoft.com/).

2. On the navigation bar, select **Security**.

3. In the **Security** pane, select **Identity and access**. The **Identity and access management** page is displayed.

4. Select **Agent access channels** to open the **Agent access channels** pane.

5. Select the environment group or environment for which you want to configure channel access rights. Then select **Set up** at the bottom of the pane.

6. Select or clear the channel checkbox to grant or limit access to that channel.

7. Select **Save** to apply the changes.

> [!NOTE]
> If an environment inherits its channel access settings from an environment group policy, you can't edit those settings at the environment level. Change the setting for the environment group instead. For more information, see [Agent access channels](identity-access-management.md#agent-access-channels-preview).

When users in your organization try to authorize an agent for a restricted channel, they receive an [on-screen notification about the policy restriction](/microsoft-copilot-studio/authoring-agent-status#agent-issues). If a policy change affects a channel where an agent is already published, users see an error message in the channel area that explains the channel is now blocked. Attempts to use that channel then fail at runtime.

:::image type="content" source="./media/blocked-channel.png" alt-text="Screenshot of blocked Microsoft 365 and Teams channel showing tooltip explaining the channel is disabled by policy.":::

To confirm:

1. In Copilot Studio, open an agent in an environment where channel access is restricted.

2. Open the **Channels** page and find a restricted channel. If the channel access setting is enforced, the channel is unavailable and you can't publish to it.

3. Review the channel's information icon to see why it's unavailable. Data policies and the agent's authentication configuration can also restrict channels, so check the explanation before changing a setting.

If publishing is blocked by a data policy violation, download the violation details from the error message and share them with your administrator. For more information, see [Troubleshoot data policy enforcement for Copilot Studio](/microsoft-copilot-studio/admin-dlp-troubleshooting).

## Configure connected agents for an environment

By using [connected agents](/microsoft-copilot-studio/add-agent-copilot-studio-agent), a Copilot Studio agent can connect to another Copilot Studio agent in the same environment. Use this setting to control whether agents in an environment can establish these connections.

Before you verify this setting, ensure the agent you want to connect to:

- Is in the same environment as the agent you're configuring.
- Is published.
- Has **Let other agents connect to and use this one** turned on in its **Settings** page.
- Is owned by or shared with the maker who creates the connection.

Depending on the authentication configuration, the connected agent might also need to be shared with end users of the main agent. Turning on the environment setting doesn't replace these prerequisites.

To configure connected agent access:

1. Sign in to the [Power Platform admin center](https://admin.powerplatform.microsoft.com/).

2. On the sidebar, select **Copilot**, select **Settings**, and then locate the **Connected Agents Copilot Studio** setting for Copilot Studio. The **Connected Agents Copilot Studio** panel opens with a list of environments where you can apply your connected agent policy.

3. Select the target environments you want to configure, and then select **Edit settings** at the bottom of the panel.

4. A new panel appears with a radio button to toggle **Connected Agents** on or off. Select **Save**.

5. After you save the setting, refresh the Copilot Studio environment where you set the policy, and confirm that the settings apply.

When you disable connected agents for an environment, users can't add or connect another agent. Existing connected agents remain visible but can't be invoked, and users receive an administrator error.

:::image type="content" source="./media/blocked-connected-agent.png" alt-text="Screenshot displaying blocked connected agent warning in Copilot Studio panel.":::

To confirm, open an agent in an environment where connected agents are disabled:

1. Sign in to [Copilot Studio](https://copilotstudio.microsoft.com).

2. Select **Agents** to go to the Agents page and select an agent to test.

3. On the selected agent's overview page, select **Agents** to check whether you can add an otherwise eligible, published Copilot Studio agent in the same environment. If connected agent access is disabled, selection is unavailable and a warning explains the restriction. An unpublished agent can also be unavailable, so don't use an unpublished agent to verify this policy.
