# Azure Resource Management Architecture and Provider Administration

## Learning objectives

By the end of this topic, you should be able to:

- Explain Azure Resource Manager (ARM) and its role in Azure administration.
- Distinguish a Microsoft Entra ID tenant from Azure Resource Manager management scopes.
- Describe management groups, subscriptions, resource groups, and resources.
- Explain scope and inheritance at a high level.
- Distinguish control-plane operations from data-plane operations.
- Explain resource providers, provider registration, and provider API versions.
- Inspect provider details and registration status through the Azure portal.

## 1. Azure Resource Manager (ARM)

### Technical explanation

Azure Resource Manager is the management and deployment service for Azure. It provides a consistent management layer for creating, updating, deleting, and organizing Azure resources. Requests can be submitted through the Azure portal, Azure CLI, Azure PowerShell, REST APIs, and infrastructure-as-code tools.

ARM authenticates and authorizes management requests, coordinates deployments, and routes operations to the appropriate resource providers.

### Simple explanation

Imagine Azure is a large organization. ARM is like its central management office. You tell the office what you want to create or change, and it coordinates with the department responsible for that service.

**Examples**
- Creating a virtual machine is a management-plane operation.
- Creating a storage account is a management-plane operation.
- Updating a virtual network configuration is a management-plane operation.

ARM is not the virtual machine itself and is not an operating system.

## 2. Microsoft Entra ID tenant

### Technical explanation

A Microsoft Entra ID tenant is a dedicated identity directory for an organization. It contains and manages identities and directory objects such as users, groups, applications, and service principals. It provides identity and authentication capabilities.

### Simple explanation

A tenant is like a school's official register of students, teachers, and staff. It keeps track of who belongs to the organization and their sign-in identities.

**Remember:** A tenant is an identity directory. It is not the same thing as an Azure subscription.

## 3. Azure management hierarchy

The four formal Azure Resource Manager management scopes are:

1. Management group
2. Subscription
3. Resource group
4. Resource

The Microsoft Entra tenant is the identity directory associated with the Azure environment. It is related to the hierarchy but is not one of the four formal ARM scopes.

### 3.1 Management groups

**Technical:** Management groups are containers that organize multiple Azure subscriptions. Governance settings and access assignments applied at management-group scope can apply to descendant subscriptions, subject to the relevant service rules.

**Simple:** Imagine a company with several departments. A management group is like a folder that organizes separate department accounts so that common rules can be managed together.

### 3.2 Subscriptions

**Technical:** An Azure subscription is a boundary for billing, resource quotas, and resource management. Azure resources are deployed under a subscription.

**Simple:** Think of a subscription as a separate account used to organize Azure usage, costs, and resources. An organization may separate development, testing, and production into different subscriptions.

### 3.3 Resource groups

**Technical:** A resource group is a logical container for resources that are managed together. Each resource group belongs to one subscription. Its metadata is associated with a location, while the resources it contains can be deployed in different regions.

**Simple:** A resource group is like a school bag that keeps related project items together. The items are separate resources, but the bag helps organize them.

**Operational caution:** Deleting a resource group can delete the resources contained in it. Treat deletion as a destructive operation and verify dependencies before doing it.

### 3.4 Resources

**Technical:** A resource is an individual manageable instance of an Azure service.

**Simple:** These are the actual items inside the bag.

Examples:
- Virtual machine: a computer hosted in Azure.
- Storage account: an Azure Storage service resource.
- Virtual network: a private networking environment.
- Database: a managed data service.

## 4. Control plane and data plane

### Technical explanation

The **control plane** handles management operations that create, configure, update, or delete Azure resources.

The **data plane** handles access to the data or service functionality exposed by a resource.

### Simple explanation

Think about a library:

- Control plane: building the library, arranging shelves, and deciding who can enter.
- Data plane: borrowing, reading, and returning books.

| Azure example | Plane |
|---|---|
| Create a virtual machine | Control plane |
| Change a VM size | Control plane |
| Connect to and use the VM | Data plane |
| Create a storage account | Control plane |
| Upload or download a blob | Data plane |
| Configure a virtual network | Control plane |
| Send traffic through the network | Data plane |

## 5. Scope and inheritance

### Technical explanation

A scope is the boundary at which a role assignment or governance setting applies. Azure RBAC role assignments can be made at management-group, subscription, resource-group, or resource scope.

Assignments at a parent scope can be inherited by child scopes. Effective permissions depend on applicable role assignments and other authorization controls.

### Simple explanation

If a school principal makes a rule for the whole school, students in individual classrooms follow that rule too. If a teacher makes a rule only for one classroom, it does not automatically apply to the entire school.

| Scope | Example |
|---|---|
| Management group | Governance across descendant subscriptions |
| Subscription | Access across resource groups in that subscription |
| Resource group | Access to resources in one resource group |
| Resource | Access to one individual resource |

Do not assume every permission can be freely overridden. Azure RBAC and deny assignments have specific evaluation behaviour.

## 6. Azure resource providers

### Technical explanation

A resource provider is an Azure service namespace that manages a set of resource types and management operations. Resource types are exposed through provider namespaces.

| Provider namespace | Common responsibility |
|---|---|
| Microsoft.Compute | Compute resources such as virtual machines |
| Microsoft.Storage | Azure Storage resources |
| Microsoft.Network | Networking resources |
| Microsoft.Web | App Service resources |
| Microsoft.Authorization | Authorization-related resources and operations |

### Simple explanation

Imagine a shopping mall with different departments. The electronics department handles electronics, and the grocery department handles food. In Azure, ARM routes a request to the provider responsible for that resource type.

### Provider registration

A provider generally needs to be registered in a subscription before supported resource operations can be performed through it.

- **Registered:** The provider is registered for that subscription.
- **NotRegistered:** The provider has not been registered in that subscription.

Registration does **not** create a resource. Registering Microsoft.Compute does not create a virtual machine; registering Microsoft.Storage does not create a storage account. Resource deployment is a separate operation.

## 7. Resource provider details and API versions

The provider details view can expose:
- Resource types
- Default API version
- Supported API versions
- API profiles
- Capabilities
- Locations

An API version identifies the version of the management API contract used for a resource operation. Different resource types under one provider can have different supported API versions.

**Simple explanation:** An API version is like the edition of an instruction manual that Azure uses to understand a particular management request.

Do not assume the newest listed version is always right for every deployment. Use a supported version appropriate to the resource type and deployment.

## 8. Practical exercise — inspect the subscription

This exercise is read-only. Do not register or unregister providers, deploy resources, or change subscription settings as part of this inspection.

### Azure portal procedure

1. Sign in to the Azure portal: https://portal.azure.com/
2. Search for **Subscriptions**.
3. Open the active subscription.
4. Review the subscription Overview page. Identify the subscription name, status, directory, and your role. Do not publish subscription or tenant identifiers.
5. In the left navigation, expand **Settings**.
6. Select **Resource providers**.
7. Use **Filter by name** to search for `Microsoft.Compute`.
8. Check the provider's **Status** column.
9. Repeat for `Microsoft.Storage`.
10. Open provider details to inspect resource types and API versions. Close the details pane to return to the provider list.

### Verified observations

| Provider | Observed status |
|---|---|
| Microsoft.Compute | Registered |
| Microsoft.Storage | Registered |

These are the statuses observed in the learner's Azure subscription during this exercise. They do not guarantee that every resource type is available in every region, nor that any resource has already been deployed.

## 9. Optional Azure CLI inspection

If Azure CLI is installed and you are signed in, these commands inspect the active context and inventory. They do not deploy resources.

```bash
az account show --output table
az account list --output table
az group list --output table
az resource list --output table
```

Check provider registration state:

```bash
az provider show \
  --namespace Microsoft.Compute \
  --query registrationState \
  --output tsv

az provider show \
  --namespace Microsoft.Storage \
  --query registrationState \
  --output tsv
```

## 10. Optional Azure PowerShell inspection

If the Az PowerShell module is installed:

```powershell
Connect-AzAccount
Get-AzContext
Get-AzSubscription
Get-AzResourceGroup
```

The portal, CLI, and PowerShell examples are alternative inspection methods. Only mark a command exercise as completed after actually running and validating it.

## 11. Knowledge check

1. Which service provides Azure's management and deployment layer?
2. Is a Microsoft Entra tenant the same thing as an Azure subscription?
3. What are the four formal ARM management scopes?
4. What is the difference between a control-plane operation and a data-plane operation?
5. Does registering Microsoft.Compute automatically create a virtual machine?
6. Does registering Microsoft.Storage automatically create a storage account?
7. What does inheritance mean for an RBAC assignment at subscription scope?
8. Which provider namespace is associated with virtual-machine resources?

## 12. Evidence gallery

The practical evidence PDF has been uploaded to this topic's evidence directory.

[**View / open Azure Resource Management Portal Evidence (PDF)**](evidence/AZ104_Azure_Resource_Management_Day1_Evidence.pdf)

The PDF contains:
- Redacted Azure subscription overview.
- Resource Providers blade.
- Microsoft.Compute provider details.
- Microsoft.Storage provider details.

The learner confirmed that Microsoft.Compute and Microsoft.Storage both showed **Registered** in the provider status list. The provider detail-pane screenshots show provider metadata and API versions; they do not independently display the registration-status column.


Add only redacted screenshots that do not expose subscription IDs, tenant IDs, account email addresses, public IP addresses, or other sensitive details.

Suggested evidence filenames:

| Filename | Evidence |
|---|---|
| `01-subscription-overview-redacted.png` | Subscription Overview with sensitive identifiers hidden |
| `02-resource-providers-list.png` | Resource Providers list |
| `03-microsoft-compute-details.png` | Microsoft.Compute details pane |
| `04-microsoft-storage-details.png` | Microsoft.Storage details pane |

When evidence is uploaded to this folder, embed it below using relative links. Until then, these are planned evidence filenames, not uploaded images.

## 13. Key takeaways

- ARM is Azure's management and deployment service.
- The tenant is an identity directory; the four formal ARM scopes are management group, subscription, resource group, and resource.
- A resource group logically organizes related resources within one subscription.
- Control plane means managing a resource; data plane means using its data or functionality.
- Scope determines where permissions and governance settings apply.
- Resource providers manage resource types.
- Registering a provider does not itself deploy a resource.
- The observed Microsoft.Compute and Microsoft.Storage provider statuses were both **Registered**.

## 14. Microsoft Learn references

- [Azure Resource Manager overview](https://learn.microsoft.com/azure/azure-resource-manager/management/overview)
- [Understand scope for Azure RBAC](https://learn.microsoft.com/azure/role-based-access-control/scope-overview)
- [Azure management groups](https://learn.microsoft.com/azure/governance/management-groups/overview)
- [Azure resource providers and types](https://learn.microsoft.com/azure/azure-resource-manager/management/resource-providers-and-types)
- [Azure control plane and data plane](https://learn.microsoft.com/azure/azure-resource-manager/management/control-plane-and-data-plane)

---

*Personal AZ-104 revision material. Confirm exam objectives and Azure service behaviour against the current Microsoft Learn documentation.*
