---
title: Overview of Power Platform and Copilot Studio reference architectures
description: Discover how Power Platform and Copilot Studio reference architectures can help you build scalable, reliable solutions tailored to your business needs.
#customer intent: As a business decision maker, I want to understand the architectures of Power Platform so that I can build scalable and reliable solutions.
author: manuelap-msft
ms.subservice: architecture-center
ms.topic: overview
ms.date: 11/30/2026
ms.author: mapichle
ms.reviewer: jhaskett-msft
contributors: 
  - manuelap-msft
search.audienceType: 
  - admin
  - flowmaker
---

# Overview of Power Platform and Copilot Studio reference architectures

Reference architectures are essential frameworks that guide the design and implementation of solutions using Power Platform. By evaluating reference architectures, organizations can build powerful, reliable, and scalable solutions that meet their business needs and drive innovation.

Browse reference architectures categorized by common design decisions. Each reference architecture includes an architecture diagram, a step-by-step workflow, key components, and design considerations.

> [!TIP]
> Reference architectures are listed by product under the "Power Platform products" node in the table of contents.

## Apply AI and agent patterns

| Title | Description |
| --- | --- |
| **[Automate procurement order acknowledgment matching with Copilot Studio and SAP](order-acknowledgment-validation.md)** | Use a multi-agent architecture to compare supplier order acknowledgments with purchase orders in SAP, automatically confirm matches, and escalate exceptions for review. |
| **[Automate vendor invoice processing with Power Automate and AI Builder](vendor-invoice-integration.md)** | Automate vendor invoice ingestion by extracting and validating XML invoice data using Power Automate and AI Builder. |
| **[Build a domain-specific language (DSL) rule engine with Copilot Studio and Power Platform](domain-specific-language-rule-engine.md)** | Use Copilot Studio to draft business rules, independently test and approve versioned releases, and evaluate policies deterministically with custom Dataverse and Azure Functions components. |
| **[Build a multilingual IT self-service agent with Copilot Studio](multilingual-it-self-service-agent.md)** | Help employees get IT answers, find service catalog items, and manage support tickets in Microsoft Teams with a multilingual agent that preserves employee identity across ITSM integrations and supports hand-off to a service desk analyst. |
| **[Extract and analyze agent conversation transcripts](analyze-agent-conversation-transcripts.md)** | Extract and analyze agent conversation transcripts with AI to uncover key insights, improve accuracy, and enhance decision-making. |
| **[Migrate legacy meetings to Microsoft Teams with a conversational agent](migrate-legacy-meetings.md)** | Use a conversational agent built with Copilot Studio to help employees migrate their meetings from a legacy platform to Microsoft Teams. |
| **[Modernize employee HR support with a multi-agent solution](modernize-hr-support.md)** | Modernize employee HR support with a multi-agent architecture that connects Copilot Studio agents to HR systems of record. |
| **[Perform predictive data analysis with Dataverse, Fabric, and Azure AI services](ai-predictive-data-analysis.md)** | Perform predictive data analysis using Dataverse, Microsoft Fabric, and Azure AI and learn best practices for data ingestion, model training, and visualization, enabling you to build robust predictive models and actionable insights. |
| **[Use Copilot Studio agents in model-driven apps](contextual-ai-model-driven-app.md)** | Integrate Microsoft Copilot Studio with Power Apps using Agent APIs in PCF controls to provide users with intelligent, contextual recommendations. |

## Manage data with Dataverse

| Title | Description |
| --- | --- |
| **[Analyze and automate business data with Dataverse SDK for Python](dataverse-sdk-for-python.md)** | Empower developers and data scientists to analyze, automate, and innovate with enterprise-grade data using the Dataverse SDK for Python. |
| **[Build a student recruitment solution with Power Platform](student-recruitment-solution.md)** | Build a student recruitment solution for higher education that centralizes data, automates engagement, and connects recruitment to enrollment outcomes. |
| **[Synchronize data across Dataverse environments using Power Platform](sync-dataverse-data.md)** | Manage master data across two Dataverse environments using Power Automate cloud flows and Power Platform dataflows. |
| **[Integrate Dataverse with enterprise data in Microsoft Fabric using a medallion architecture](enterprise-data-fabric-dataverse.md)** | Integrate Dataverse with enterprise data in Microsoft Fabric to build a governed analytics platform using a bronze, silver, gold medallion approach. |
| **[Use complex relationships with Microsoft Dataverse](complex-relationships-dataverse.md)** | Model complex data relationships in Microsoft Dataverse to design effective business applications. |
| **[Use Dataverse background operations](dataverse-background-operations.md)** | Use custom APIs to define custom messages and implement business logic through plug-ins, allowing for background processing that eliminates the need for a persistent connection during execution. |

## Integrate with external systems

| Title | Description |
| --- | --- |
| **[Integrate finance and operations data with Dataverse](finance-and-operations-dataverse.md)** | Integrate Dynamics 365 finance and operations apps with Power Platform and Azure services to support engineer-to-order estimation, customer-specific pricing, quoting, and production planning. |
| **[Integrate legacy data with Power Automate and SharePoint](../reference-architectures/app-legacy-data-integration.md)** | Streamline the process of integrating legacy data with modern platforms. |
| **[​Integrate Microsoft Fabric Lakehouse data using Dataverse virtual tables](app-integrate-lakehouse.md)** | Gather data from multiple internal systems into a Microsoft Fabric Lakehouse, and consume the data in Power Platform apps and automations using Dataverse virtual tables. |
| **[Integrate Power Platform with SAP](arch-pattern-sap.md)** | Learn about the architecture, workflows, and connectivity methods available to integrate Power Platform with SAP to ensure a smooth integration process. |
| **[Integrate Outlook and SAP with Power Apps](outlook-canvas-app.md)** | Extend Outlook using a Power Apps canvas app to interact with SAP CRM and SAP S/4HANA data directly from Outlook. |
| **[Implement the Transactional Outbox pattern with Dataverse](transactional-outbox-pattern.md)** | Learn how to implement the Transactional Outbox pattern with Dataverse and Azure Service Bus to ensure reliable message delivery and maintain consistency across integrated systems. |

## Build and extend apps

| Title | Description |
| --- | --- |
| **[Build a regulatory application management solution](regulatory-application-management.md)** | Streamline regulatory application submissions, assessments, approvals, and licensing across business areas with a single solution that combines applicant self-service, AI-assisted guidance, internal application management, document handling, and reporting. |
| **[Connect Power Apps to a centralized data warehouse with Dataverse virtual tables](power-apps-virtual-tables.md)** | Connect Power Apps to a centralized data warehouse through Dataverse virtual tables, enabling business processes to use consolidated enterprise data alongside operational records stored in Dataverse. |
| **[Design scalable canvas apps with named formulas and reusable components](design-scalable-canvas-apps.md)** | Centralize canvas app validation and business logic with named formulas, and standardize the user interface with reusable components to reduce duplication and simplify maintenance. |
| **[Modernize legacy applications with React web resources and Dataverse custom APIs](modernize-legacy-applications.md)** | Learn how to modernize legacy applications with Power Platform, React web resources, and Dataverse custom APIs. |
| **[Modernize frontline applications with Power Platform](modernize-frontline-applications.md)** | Modernize frontline material requests with an offline-capable canvas app, automated approvals, centralized data in Dataverse, and SAP integration. |
| **[Optimize the performance of canvas apps that require complex business logic](optimize-performance-canvas-apps.md)** | Optimize Power Apps canvas app performance by shifting complex business logic to Dataverse using Power Fx functions or Dataverse custom APIs. |
| **[Upload files to SharePoint with metadata from model-driven apps](custom-page-file-upload.md)** | Use custom pages for metadata‑aware document uploads from model‑driven apps to SharePoint to improve user experience and governance. |
| **[Use Dataverse as a data source for canvas apps​](dataverse-canvas-app.md)** | Create a Power Apps application that uses Dataverse as a data source to enable building a more custom user experience. |
| **[Use REST APIs to extend the functionality of canvas apps](custom-connector-canvas.md)** | Shift complex algorithms or logic involving many data sources from the canvas app to a RESTful API to keep your Power Apps canvas application formulas simple while moving more complex functionality server-side. |
| **[Use SQL Server with canvas apps​](sqlserver-canvas-app.md)** | Build and publish an enterprise-grade canvas app using SQL Server as a data source. |

## Automate business processes

| Title | Description |
| --- | --- |
| **[Automate bill copy requests with Power Platform](automate-bill-copy-requests.md)** | Automate the processing of bill copy requests using Power Platform components, including Power Automate, Power Apps, Dataverse, and Power BI. |
| **[Automate service order lifecycle and SLA governance with Power Platform](service-order-process.md)** | Design a solution that automates service request lifecycles, approvals, SLA governance, and termination by using Power Platform components. |
| **[Implement a scalable notification system with Power Platform](scalable-notification-system.md)** | Implement a scalable notification system to automate SMS and email reminders and improve appointment reliability. |
| **[Reduce infrastructure challenges with hosted RPA in Power Automate​](rpa-scale-operations.md)** | Use the Hosted RPA feature to decrease the time and effort required for procuring, provisioning, operationalizing, and maintaining infrastructure to support robotic process automations. |
| **[Secure intelligent document processing with Azure Virtual Network support](secure-document-automation.md)** | Securely automate document ingestion, processing, validation, and storage by using Power Platform, Azure Document Intelligence, and Power Platform virtual network (VNet) support. |
| **[Streamline supplier onboarding with Power Platform](supplier-onboarding-architecture.md)** | Manage supplier onboarding, risk and privacy assessments, evidence collection, approvals, and reassessments through a secure, auditable lifecycle with internal and supplier collaboration. |

## Secure, govern, and manage

| Title | Description |
| --- | --- |
| **[Automate deployments with Dataverse Git integration and pipelines in Power Platform](enterprise-power-platform-alm.md)** | Streamline Power Platform development and releases by integrating Dataverse Git, pipelines in Power Platform, and AI-assisted governance. |
| **[Implement a scalable ALM approach by using Microsoft Package Deployer](implement-alm-approach.md)** | Manage Dataverse solution deployments with Microsoft Package Deployer, Git, Azure DevOps, and Power Platform CLI to support parallel development, controlled releases, and deployment traceability. |
| **[Manage SharePoint document visibility in Dataverse solutions](sharepoint-dataverse-security.md)** | Reduce the risk of oversharing SharePoint documents associated with Dataverse records while preserving native document management capabilities. |
| **[Enable secure multi-account access in Power Pages](power-pages-multi-account-access.md)** | Let external users switch between authorized accounts in Power Pages while maintaining account isolation and role-based access control. |
| **[Secure Power Pages file uploads with Microsoft Defender for Storage](secure-power-pages-file-uploads.md)** | Scan Power Pages file uploads for malware with Microsoft Defender for Storage, and use event-driven automation to process clean files and quarantine malicious files. |
| **[Secure Power Platform access to resources inside your virtual network](secure-access-azure-resources.md)** | Use Microsoft Azure Virtual Network support for Power Platform to integrate Power Platform with resources inside your virtual network without exposing them to the public internet. |
| **[Standardize access control for Dataverse with Microsoft Entra security groups](standardize-dataverse-access-control.md)** | Centralize Dataverse access management by mapping Microsoft Entra security groups to Dataverse teams and assigning security roles to teams instead of individual users. |
