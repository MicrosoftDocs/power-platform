---
title: Hybrid Modern Authentication for Exchange on-premises
description: Learn how to connect Dynamics 365 to on-premises Exchange Server mailboxes by using hybrid modern authentication.
ms.component: pa-admin
ms.topic: concept-article
ms.date: 12/11/2026
author: DanaMartens
ms.author: dmartens
ms.reviewer: ellenwehrle
search.audienceType: 
  - admin
ms.subservice: admin
ai-usage: ai-assisted
---

# Hybrid Modern Authentication for Exchange on-premises

Dynamics 365 can connect to on-premises Exchange Server mailboxes by using hybrid modern authentication (HMA). Server-side synchronization uses a certificate that you provide and store securely in Azure Key Vault to authenticate with Microsoft Entra ID.

To configure this connection, you create two app registrations:

- A Key Vault app registration secured by a client secret, which allows Dynamics 365 to retrieve the certificate from Key Vault.
- An HMA app registration that uses the certificate to authenticate and access on-premises Exchange Server resources.

## Supported Exchange versions

HMA is available starting with Exchange Server 2013 Cumulative Update 19 (CU19) and Exchange Server 2016 CU8. For more information, see the blog post [Announcing Hybrid Modern Authentication for Exchange On-Premises](https://techcommunity.microsoft.com/t5/exchange-team-blog/announcing-hybrid-modern-authentication-for-exchange-on-premises/ba-p/607476).

## Prerequisites

Before you configure HMA for Dynamics 365, make sure you have the following:

- HMA enabled on Exchange Server by using Microsoft Entra ID pass-through authentication. For more information, see these resources:

  - [Exchange Server hybrid deployments](/exchange/exchange-hybrid).
  - [Hybrid Configuration wizard](/exchange/hybrid-configuration-wizard).
  - [What is Microsoft Entra Connect?](/azure/active-directory/hybrid/whatis-azure-ad-connect).
  - [Microsoft Entra ID Pass-through Authentication: Quickstart](/azure/active-directory/hybrid/how-to-connect-pta-quick-start).
  - [How to configure Exchange Server on-premises to use Hybrid Modern Authentication](/microsoft-365/enterprise/configure-exchange-server-for-hybrid-modern-authentication).

- A valid certificate for server-side synchronization. Generate the certificate directly in Azure Key Vault, or use your organization's process to generate a certificate and upload it to Key Vault.

- An Azure key vault to store the certificate securely. You also need an app registration with an application ID and a client secret so that Dynamics 365 can retrieve the certificate. For more information, see [Azure Key Vault](https://azure.microsoft.com/services/key-vault/).

## Configuration

Use the following procedures to store your certificate in Key Vault and configure the two app registrations.

### Make a certificate available in Key Vault

1. In the [Azure portal](https://portal.azure.com/), open your key vault and select **Certificates**.

2. Select **Generate/Import**.

3. Choose whether to generate or import a certificate, enter a certificate name, and then select **Create**.

You use the certificate name later in the configuration. The examples in this article use `HMA-Cert`.

### Create an app registration for Key Vault access

In the Azure portal, create an app registration in the tenant that contains your key vault. The examples in this article use `KV-App` as the app name. For instructions, see [Quickstart: Register an application with the Microsoft identity platform](/azure/active-directory/develop/quickstart-register-app).

### Add a client secret for KV-App

Add a client secret to `KV-App`. Dynamics 365 uses this secret to authenticate as `KV-App` and retrieve the certificate from Key Vault. For instructions, see [Add a client secret](/azure/active-directory/develop/quickstart-register-app#add-a-client-secret).

### Add KV-App to the Key Vault access policies

1. In the [Azure portal](https://portal.azure.com/), open your key vault and select **Access policies**.

2. Select **Add Access Policy**.

3. For **Select principal**, select `KV-App`.

4. Under both **Secret permissions** and **Certificate permissions**, select the **Get** permission. `KV-App` needs both permissions to access the certificate.

5. Select **Add**.

### Create an app registration for HMA access

In the Azure portal, create an app registration in the tenant configured for your Exchange hybrid deployment.

The examples in this article use `HMA-App` as the app name. Dynamics 365 uses this app to access on-premises Exchange Server resources. For instructions, see [Quickstart: Register an application with the Microsoft identity platform](/azure/active-directory/develop/quickstart-register-app).

### Add the certificate to HMA-App

HMA supports only certificate-based app authentication. Dynamics 365 uses the certificate to authenticate as `HMA-App`.

Add the `HMA-Cert` certificate that you created or imported into Key Vault to `HMA-App`. For instructions, see [Add a certificate](/azure/active-directory/develop/quickstart-register-app#add-a-certificate).

### Add API permissions

Grant `HMA-App` the following **Office 365 Exchange Online** API permission so that it can access on-premises Exchange Server.

1. In the [Azure portal](https://portal.azure.com/), open **App registrations** and select `HMA-App`.

2. Select **API permissions** > **Add a permission**.

3. Select **APIs my organization uses**.

4. Search for `Office 365 Exchange Online`, and select **Office 365 Exchange Online**.

5. Select **Application permissions**.

6. Select the **full_access_as_app** checkbox to give the app full access to all mailboxes, and then select **Add permissions**.

   :::image type="content" source="media/azure-key-vault-api-permissions-full-access[1].png" alt-text="Screenshot of the API permissions page with the full_access_as_app permission selected.":::

   > [!NOTE]
   > If your business requirements don't allow full access to all mailboxes, your Exchange Server admin can limit which mailboxes the app can access by configuring the `ApplicationImpersonation` role in Exchange Server. For instructions, see [Configure impersonation](/exchange/client-developer/exchange-web-services/how-to-configure-impersonation).

7. Select **Grant admin consent**.

## Create an email server profile

Before you [create an email server profile](connect-exchange-server-on-premises.md) in Dynamics 365 with the **Exchange Hybrid Modern Auth (HMA)** authentication type, collect the following values from your Exchange configuration and the Azure portal:

- **EWS URL**: The Exchange Web Services (EWS) endpoint URL for your on-premises Exchange Server. The endpoint must be publicly accessible from Dynamics 365.
- **Microsoft Entra resource Id**: The Azure resource ID that the HMA app requests access to. This value is usually the host portion of the EWS endpoint URL.
- **TenantId**: The ID of the tenant where your on-premises Exchange Server is configured with Microsoft Entra ID pass-through authentication.
- **HMA Application Id**: The application ID of `HMA-App`. Find this value on the app registration's overview page.
- **Key Vault Uri**: The URI of the key vault that stores the certificate.
- **Key Vault KeyName**: The certificate name in Key Vault. In this example, the name is `HMA-Cert`.
- **KeyVault Application Id**: The application ID of `KV-App`, which Dynamics 365 uses to retrieve the certificate from Key Vault.
- **KeyVault Client Secret**: The client secret for `KV-App`.
