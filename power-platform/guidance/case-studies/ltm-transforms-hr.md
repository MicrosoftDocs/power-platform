---
title: LTM transforms HR with Microsoft Copilot Studio
description: Learn how LTM uses Microsoft Copilot Studio to power its RAIma HR assistant, helping 78,000 monthly users manage leave, policies, tickets, and more.
#customer intent: As a Power Platform user, I want to learn how LTM built a modern HR assistant with Microsoft Copilot Studio so that I can create efficient and scalable HR solutions for my organization.
ms.date: 11/25/2026
ms.topic: overview
ms.subservice: case-study
author: caclaesson
ms.author: mapichle
---

# LTM transforms HR with Microsoft Copilot Studio

[LTM](https://www.ltm.com/) is a global technology consulting and digital solutions company with more than 86,000 employees across 40 countries. To modernize its human resources (HR) support experience, the company introduced RAIma (Reimagine HR), an agent built with Microsoft Copilot Studio. Deployed to Microsoft Teams and Microsoft Copilot, RAIma serves as the central conversational entry point for HR-related tasks.

Integrated with SharePoint, ServiceNow, and core enterprise systems, RAIma delivers fast, consistent, high-quality support at scale. With more than 78,000 monthly active users, it has become a core part of how employees access HR services across the organization.

This case study highlights how LTM designed and built RAIma, including its multi-agent design, integrations, knowledge sources, and telemetry-driven optimization using Azure Application Insights.

## Business challenges

Supporting a workforce of nearly 90,000 employees across 40 countries required HR assistance that was fast, reliable, and consistent. LTM’s existing virtual assistant had become difficult to update, and even small enhancements required significant engineering effort. This complexity created delays, limited improvements to accuracy, and led to a fragmented employee experience.

As HR services expanded and employee expectations increased, the limitations of the legacy solution became more apparent. LTM needed a modern, flexible foundation that could simplify operations, reduce manual work, and support rapid iteration. The company also wanted a solution that could scale across its global workforce while delivering dependable, high-quality HR support in every interaction.

## Solution

RAIma is a Copilot Studio agent that serves as an HR assistant for LTM employees, supporting the full employee lifecycle from hire to retire. It answers candidate questions during the attract and acquire phase and provides preboarding guidance. It then guides new hires through onboarding by scheduling induction activities and connecting them with the right people across the organization, such as buddies, mentors, and HR partners.

As employees progress through their careers, RAIma helps them set goals, access learning, request feedback, and manage performance. It also provides sentiment checks, well-being nudges, and policy guidance; offers career insights to support retention; and guides employees through offboarding and alumni access. Throughout the employee journey, RAIma enables employees to complete HR tasks such as policy queries, leave management, and ticket creation through a unified conversational experience in Microsoft Teams or Microsoft Copilot.

The following image shows the Microsoft Copilot experience with preconfigured prompts. Additional preconfigured prompts include options for creating and viewing ServiceNow tickets.

:::image type="content" source="media/ltm-transforms-hr/agent-preconfigured-prompts.png" alt-text="Screenshot of RAIma in Microsoft Copilot with a message box, microphone button, and prompts for Start Over, Apply Leave, and My Holidays." lightbox="media/ltm-transforms-hr/agent-preconfigured-prompts.png":::

## Key benefits

RAIma supports more than 78,000 monthly active users, improves response accuracy compared with the previous HR assistant, reduces engineering complexity and maintenance overhead, and establishes a foundation for future multi-agent HR capabilities. Key benefits include:

### Productivity and time savings

- More than 37,000 annual hours saved in onboarding
- 4,915 hours saved in offboarding case resolution
- 1,819 hours saved in talent acquisition through automated alumni resume scanning
- 809 hours saved in ticket resolution through automated responses

### Improved employee experience

- More than 463,000 employee queries resolved, with approximately 75 percent positive feedback, reducing response times from days to seconds
- 4.5/5 overall HR self-service experience
- More than 66,000 policy lookups per month, providing instant access to HR information
- 3,200 rehires supported through alumni engagement

> Using RAIma in my day-to-day work has made things easy and stress-free. I don’t have to search across different systems for policies or answers; everything is available through a simple chat. I can also apply for leave, book my seat, and raise tickets through RAIma.
>
> — *T. Sivarama Sarma, Principal, Data Sciences, LTM*

LTM also successfully filed a patent with the Indian Patent Office for its approach, titled *Method and system for providing coordinated context-aware compliant services across an employee lifecycle*.

## Architecture

RAIma uses a multi-agent architecture centered on a primary orchestrator agent that coordinates with specialized connected agents and external systems. This design supports modularity, scalability, and easier maintenance.

:::image type="content" source="media/ltm-transforms-hr/architecture.png" alt-text="Diagram of Copilot Studio architecture showing RAIma's multi-agent architecture connecting Microsoft Teams, Microsoft Copilot, connected agents, and external systems." lightbox="media/ltm-transforms-hr/architecture.png":::

### User-facing experience

- **Microsoft Teams** for employee interaction with the agent
- **Microsoft Copilot** for agent access within Microsoft 365 applications
- **Adaptive Cards** for structured, guided workflows

### Knowledge sources

- **SharePoint** sites for HR policies and guidelines
- ServiceNow through the ServiceNow Knowledge Copilot connector

### External integrations

- **Custom connectors** provide access to external systems, enabling tasks such as ticket creation and retrieval of HR and learning management data.

### Connected agents

- Quality Management System (QMS)
- Workplace Admin
- Knowledge Hub (KHub)
- Crisis Management

### Notifications and advanced analytics

- **Azure Application Insights** for usage analytics and performance monitoring
- **Power Automate** cloud flows for proactive notifications in Teams

## Key features

RAIma streamlines HR interactions by enabling employees to complete key HR processes through a conversational interface, including:

- Applying for and tracking leave
- Accessing QMS processes and guidelines
- Retrieving HR policies and knowledge articles
- Creating, viewing, and following up on ServiceNow tickets
- Checking holiday calendars
- Receiving proactive alerts and notifications
- Booking a seat at an office location
- Accessing policy details related to internal project work

Employees can ask natural-language questions such as:

- *Apply for leave for two days starting April 19.*
- *I need a replacement for my headphones.*
- *What is the process to book my seat?*
- *Change my attendance for April 16.*

For example, when a user says *Apply for leave tomorrow*, RAIma automatically presents a prefilled form with date options and leave types. The following image shows leave management in the Teams experience.

:::image type="content" source="media/ltm-transforms-hr/agent-leave-request-form.png" alt-text="Screenshot of RAIma in Microsoft Teams showing a prefilled Earned Leave form for January 21, 2026, with Full Day Leave selected and an Apply button." lightbox="media/ltm-transforms-hr/agent-leave-request-form.png":::

## Implementation approach

The implementation team identified fragmented HR systems and a growing need for personalization, speed, and simpler employee journeys. Cross-functional teams ran design-thinking workshops to uncover pain points across onboarding, performance, learning, policies, and engagement. They built and tested early prototypes to validate usability, sentiment accuracy, and workflow orchestration. Continuous feedback shaped RAIma’s persona, tone, and interaction patterns.

To ensure quality and compliance, the team combined Copilot Studio’s built-in evaluation tools with a custom testing framework that validated accuracy, safety, and policy alignment. They developed four standalone assistants as separate agents. RAIma now unifies these experiences by serving as a single entry point. Each of the four agents uses SharePoint as a knowledge source.

**Quality Management System (QMS):** Provides policies, procedures, and documentation primarily for project and product managers, enabling fast retrieval of relevant information.

**Workplace Admin:** Provides information about office facilities, housekeeping, and transportation operations.

**Knowledge Hub (KHub):** Serves as a central repository for knowledge articles, learnings, sessions, and technical architectures.

**Crisis Management:** Contains crisis plans and procedures, resources and tools for crisis management, and team details and contact information.

RAIma uses generative orchestration, allowing the LLM to interpret user intent and determine which tools, topics, and knowledge sources to invoke. The team modularized core capabilities into dedicated topics covering leave management, ServiceNow ticketing, learning management, and timesheet management.

> We’ve seen a clear step-change in answer accuracy compared to legacy RAIma!
>
> — *Chetana Patnaik, CHRO, LTM*

The agent’s general instructions define its role and purpose, outline query-routing logic, and specify citation rules, exclusion rules, and response-generation guidelines. This structure helps ensure consistent behavior across scenarios and provides a scalable foundation for adding new HR workflows over time.

:::image type="content" source="media/ltm-transforms-hr/agent-configuration-instructions.png" alt-text="Screenshot of the RAIma overview in Copilot Studio, showing parts of the agent instructions." lightbox="media/ltm-transforms-hr/agent-configuration-instructions.png":::

RAIma includes embedded personalization that adapts to role, location, skill gaps, and behavior. This personalization includes:

- Personalized learning paths based on career goals and competencies
- Policy responses based on geography and employment type
- Performance nudges aligned with goal cycles
- Sentiment-aware engagement prompts

The team improved the user experience by replacing generic errors with custom messages. They implemented consistent error handling across all topics so that users receive clear guidance whenever something goes wrong.

To monitor performance and adoption, the team uses Azure Application Insights for advanced analytics, capturing telemetry about usage patterns, agent performance, and user behavior.

:::image type="content" source="media/ltm-transforms-hr/agent-analytics.png" alt-text="Screenshot of an analytics dashboard showing Transactions Usage by top 10 categories and Connected Agents distribution in pie charts." lightbox="media/ltm-transforms-hr/agent-analytics.png":::

LTM follows a structured application lifecycle management (ALM) practice with development, test, and production environments. The team initially performed deployments manually but is now exploring Azure DevOps pipelines to streamline and automate the process.

## Takeaways

This case study demonstrates how Microsoft Copilot Studio can be used to build a scalable, enterprise-grade conversational agent for HR. Key lessons for IT teams include:

**Multi-agent design reduces complexity:** Distribute responsibilities across specialized agents to reduce engineering overhead and make the system easier to maintain and extend.

**Deep enterprise integration delivers business value:** Connect to core systems so employees can complete end-to-end tasks directly within Teams.

**Responsible AI validation is essential at scale:** Include Responsible AI and policy-response evaluations, and address gaps through targeted prompt tuning to help ensure safety and compliance before rollout.

**Monitoring agent interactions supports continuous improvement:** Use the Copilot Studio integration with Azure Application Insights to capture logs and identify intent recognition errors, routing issues, and failed backend calls in production.

## Looking ahead

LTM plans to expand RAIma with additional HR workflows, enhanced functionality, and integration with a centralized employee landing site.

RAIma shows how LTM is embedding AI across core business functions and moving toward a scalable, AI-driven innovation model that accelerates delivery and drives value for thousands of employees.

> As we scale enterprise AI, our aim is to unlock business creativity at every level. Trusted agents handle the repeatable work, and our people bring the imagination, judgment, and client context that turn ideas into outcomes. This is how we’re building an AI-centric LTM: secure by design, grounded in governance, and focused on measurable impact.
>
> — *Rajesh Kumar, Chief Information Officer, LTM*

## Related information

- [Quickstart: Create and deploy an agent](/microsoft-copilot-studio/fundamentals-get-started)
- [Using Adaptive Cards in Copilot Studio](/microsoft-copilot-studio/adaptive-cards-overview)
- [Microsoft Copilot Studio guidance documentation](/microsoft-copilot-studio/guidance/)
- [Connect and configure an agent for Teams and Microsoft 365](/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams)
- [Configure suggested prompts for Teams and Microsoft 365](/microsoft-copilot-studio/configure-starter-prompts)
- [ServiceNow Knowledge Copilot connector overview](/microsoft-365/copilot/connectors/servicenow-knowledge-overview)
- [Apply generative orchestration capabilities](/microsoft-copilot-studio/guidance/generative-orchestration)
- [Automate testing with agent evaluation](/microsoft-copilot-studio/analytics-agent-evaluation-intro)
- [Capture telemetry with Application Insights](/microsoft-copilot-studio/advanced-bot-framework-composer-capture-telemetry)
