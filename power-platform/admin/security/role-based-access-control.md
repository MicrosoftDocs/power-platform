---
title: Role-based access control for Power Platform admin center (preview)
description: Learn more about role-based access control in the Power Platform admin center. Learn how to use role assignments to control access to Power Platform resources.
author: laneswenka
manager: zoraz
ms.subervice: admin
ms.topic: overview
ms.date: 12/11/2026
ms.author: laswenka
ms.reviewer: ellenwehrle

ms.subservice: admin
---

# Role-based access control for Power Platform admin center (preview)

[!INCLUDE [file-name](~/../shared-content/shared/preview-includes/preview-banner.md)]

Role-based access control (RBAC) in the Microsoft Power Platform admin center is a security model designed to help organizations manage _who can do what_ across their Power Platform resources with confidence and flexibility. Power Platform RBAC provides a modern approach to access management, making it easier to assign and enforce permissions for users, groups, and software automation.

[!INCLUDE [file-name](~/../shared-content/shared/preview-includes/preview-note-pp.md)]

With Power Platform RBAC, administrators can:

- Specify who has access to specific resources.
- Decide which actions users can perform such as create, manage, or view.
- Assign permissions at various levels: organization (tenant), environment groups, and individual environments.

RBAC operates at the Power Platform API layer, representing administrative control over resources, while Dataverse continues to provide its own foundational RBAC for business data within environments.

For the current list of Power Platform API endpoints that support RBAC, see [Known limitations in the programmability and extensibility overview](../programmability-extensibility-overview.md#known-limitations).

These endpoints include the operations to manage environment groups and configure their rules. A user, group, or service principal with the right role assignment can manage environment groups without a Microsoft Entra admin role. Learn more in [Permissions to manage environment groups](../environment-groups.md#permissions-to-manage-environment-groups).

> [!NOTE]
> Currently, RBAC is focused on broadening service principal and managed identity support across Power Platform API and the various management SDKs. Read-only as well as read and write permissions assigned at scopes lower than the whole tenant for the Power Platform admin center user experience are on the roadmap but aren't yet finished.

## Benefits of Power Platform RBAC

- **Granular access**: Assign roles at the tenant, environment group, or environment levels for precise control.
- **Built-in roles**: Use default roles (such as Environment Admin and Maker) to align with your organization’s access policies.
- **Flexible scoping**: Roles can be applied at broad or narrow levels to match operational needs.
- **Inheritance**: Assignments at a higher scope—for example, tenant—are inherited by lower scopes like environment groups and environments.

## Key Concepts

### Security principals

A security principal is an entity in Microsoft Entra ID that can be granted access via RBAC role assignments. Supported security principals include:

- **User principals**: Human users in Microsoft Entra ID, using their email address.
- **Groups**: Security-enabled groups in Microsoft Entra ID, using their group ID.
- **Service principals/managed identities**: App registrations in Microsoft Entra ID, as well as both system and user-defined managed identities. Assigned using their respective Enterprise object IDs.

### Scope

This is the level of the hierarchy at which an assignment is made.  

- **Tenant**: Broad permissions across all environment groups and environments.
- **Environment group**: A logical grouping of environments for collective management. Permissions apply to all environments in the group.  
- **Environment**: Individual workspace for apps, agents, data, and automations. Permissions apply to all resources in this particular environment.

Assignments at broader scope levels provide inherited permissions at lower levels unless specifically overridden.

### Role assignment

Role assignments are links between a security principal, a built-in role definition, and a scope. Example assignments include delegating management of an entire environment group to another person or managed identity, freeing up time for central IT to manage the rest of the tenant.

## Managing RBAC in Power Platform

RBAC assignments can be managed through Power Platform APIs and SDKs. These APIs and SDKs provide programmatic options for managing roles, suitable for automation and integration in larger organizations. For a step-by-step walkthrough, see [Tutorial: Assign roles to service principals](../programmability-tutorial-rbac-role-assignment.md).

## Data storage and reliability

Role definitions and assignments are stored securely and centrally for your tenant and synchronized regionally to ensure reliable enforcement and global access.

## Role definitions

Role definitions are collections of permissions that describe what actions are allowed. Assignable scopes are determined by each built-in role. Roles can't be customized or modified by customers.

## Built-in Power Platform roles

The following built-in roles are available to assign to users, groups, and service principals in Power Platform RBAC:

| Role name                                         | Role ID                                   | Assignable scope                             | Permissions                              |
|---------------------------------|-------------------------------------------|----------------------------------------------|-----------------------------------------------------|
| Power Platform role-based access control administrator | 95e94555-018c-447b-8691-bdac8e12211e      | /tenants/{0}                                 | All permissions that end with .Read, Authorization.RoleAssignments.Write, Authorization.RoleAssignments.Delete |
| Power Platform reader                             | c886ad2e-27f7-4874-8381-5849b8d8a090      | /tenants/{0}                                 | All permissions that end with .Read                                                        |
| Power Platform contributor                        | ff954d61-a89a-4fbe-ace9-01c367b89f87      | /tenants/{0}                                 | Can manage and read all resources, but can't make or change role assignments                                                           |
| Power Platform owner                              | 0cb07c69-1631-4725-ab35-e59e001c51ea      | /tenants/{0}                                 | All permissions                                                          |

> [!NOTE]
> If you call the Power Platform Authorization API to list role definitions, you might notice more granular role definitions beyond the four built-in roles described here. For example, a role scoped narrowly to a single capability such as environment backups. Power Platform RBAC is designed so that each service area can eventually offer its own finely scoped role for more precise, least-privilege access as RBAC coverage expands. These additional role definitions are reserved for future use. They're not yet supported for assignment, and they're intentionally not shown in the Power Platform admin center. To manage access today, assign only the built-in roles listed in this article.

For detailed reference on permissions, roles, and integration, see [Power Platform API reference](/rest/api/power-platform/). To learn how to assign these roles programmatically, see [Tutorial: Assign roles to service principals](../programmability-tutorial-rbac-role-assignment.md).
