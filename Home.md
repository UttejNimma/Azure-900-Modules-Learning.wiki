# Describe the core architectural components of Azure

1. Azure Regions
Azure is available in multiple geographic regions across the globe. Each region is made up of one or more data centers, deployed within a specific geographic area. Regions allow users to deploy services close to their users, improving performance and meeting data residency requirements.

2. Availability Zones
Availability Zones are physically separate data center locations within a region.Each zone has its own power, cooling, and networking.They are designed to provide high availability, fault tolerance, and resilient application architecture.Services can be either zone-redundant or zonal, depending on the availability model.

3. Resource Groups
A Resource Group is a logical container that holds related Azure resources.Resources in a group share the same lifecycle, such as deployment and deletion. They simplify management, monitoring, access control, and billing for multiple resources.

4. Subscriptions
A Subscription acts as a boundary for:
Billing
Resource management quotas
Access control

Each subscription is linked to an Azure Active Directory (AAD) tenant.Organizations can create multiple subscriptions to isolate environments (e.g., development, testing, production).

5. Management Groups
Management Groups help organize multiple Azure subscriptions into a hierarchy.Policies, RBAC permissions, and compliance rules can be applied at the management group level. Useful for large organizations needing centralized governance across many teams or departments.

6. Azure Resource Manager (ARM)
The Azure Resource Manager is the deployment and management service in Azure.

It provides a consistent management layer through:
Azure Portal
PowerShell
Azure CLI
REST APIs
Enables template-based deployment using ARM templates (JSON format) to automate provisioning.