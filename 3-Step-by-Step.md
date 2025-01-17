# Prerequisites

We assume the following is in place beforing starting with the Azure Landing Zone setup:

- Microsoft Entra ID Tenant

# Required Decisions before starting

Some initial decisions need to be captured before being able to start with the actual setup of the Azure Landing Zone:

- Naming conventions
  - Resources
  - DevOps components
  - Entra ID resources: admin users, groups, service principals...
- RBAC model (eg. Use Entra ID groups to assign all RBAC roles, PIM for Groups)

The above list contains decisions that are required before they are handled in detail by one of the steps mentioned below.

# Overview Steps

## Global Steps

The following list provides an high-level overview of the steps that need to be performed to get the Azure Landing Zone up and running. Each step is described in more detail in the following sections:

1. Create Azure DevOps Organization and Project (Manual)
   - Decide on process to use
   - Import baseline of required Epics, Features and User Stories
   - Adapt configuration to your needs
     - Add additional status
     - Configure Boards
2. Configure Management Group Hierarchy and settings (PowerShell)
3. Create subscription for infrastructure management (Manual)
4. Create service connections (PowerShell)
   - infrastructure management subscription
   - Azure policy initiatives and assignments
5. Add Terraform state storage account, containers and RBAC groups (PowerShell)
6. Add central Log Analytics workspace (Terraform), include *Log Analytics Contributor* role assignment
   - Rerun service principal creation script to include Log Analytics Contributor role assignment for the infrastructure management subscription service connection.
7. Add Azure Policy definitions and assignments (Terraform)
8. Deploy foundation/subscriptionConfig to the infrastructure management subscription (Terraform)

# Configuration Steps for Application Team

1. Create Azure DevOps project for application team (Manual).
2. Create subscription(s) for application team and add to correct management group (Manual).
3. Create service connections for subscription(s) (PowerShell).
   - include Log Analytics Contributor role assignment to the central Log Analytics workspace.
4. Add Terraform state storage account, containers and RBAC groups (PowerShell).
5. Deploy foundation/subscriptionConfig to the application team subscription (Terraform)
