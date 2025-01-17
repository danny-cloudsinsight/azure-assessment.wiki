# Steps

1. Add **Owner** role on top management group
   - Add "Owner" to the roles in the configuration file *ManagementGroupHierarchyConfig.json* (areas/01-foundation/scripts/managementGroups)
   - Run the script *CreateManagementGroupHierarchy.ps1* in the same folder
2. Create Azure DevOps service connection for subscription management
   - Create *s-devops-subscription-management-sp.json* config file in folder areas/01-foundation/scripts/serviceConnections based on the example config. Adapt the following configuration settings:
     - service principal name: *s-devops-subscription-management-sp*
     - service connection name: *s-devops-subscription-management-sc*
     - Role Groups:
       - cpa-\<managementGroupId\>-owner
       - dpa-pterraformst6271-tfstate-production-storageBlobDataContributor
       - cpa-pterraformst6271-reader (optional for clarity reasons as already included in owner role on management group level)
     - Graph Permissions:
       - Group.ReadWrite.All
       - Directory.Read.All
       - RoleManagementPolicy.ReadWrite.AzureADGroup
     - serviceConnectionScope: "managementGroup"
     - managementGroupName: "\<managementGroupId\>"
   - Run the script *CreateServiceConnection.ps1* in the same folder with the config file as parameter
3. Since this service connection has a lot of permissions, add appropriate security to the service connection, like approval before usage.
4. Create Terraform code for subscription management (subscriptionConfig) in the ALZ repo. Include following resources:
   - Management resource group: *\<environment\>-infra-\<application/businessUnit\>-rg*
   - Send subscription activity logs to central log analytics workspace
   - Key vault: *\<environment\>-infra-\<application/businessUnit\>-kv-\<4-digit_random_number\>*
   - (optional) spoke network: *\<environment\>-infra-\<application/businessUnit\>-vnet*
   - (optional) storage account: *\<environment\>infra\<application/businessUnit\>st\<4-digit_random_number\>*
5. Create a new pipeline in the Azure DevOps ALZ project for managing the subscription
   - Service connection: *s-devops-subscription-management-sc*
   - Variable group: *\<environment\>-subscriptionConfig-\<application/businessUnit\>*
6. Make sure the pipeline has permission to use both the service connection and the variable group
7. Execute the Terraform code to create the subscription management resources
8. (optional) Once the spoke network is created, add the virtual network peering to the hub network if required
9. Create policy that blocks change network configuration in a subscription (unless explicitly allowed), since this is the responsibility of the infrastructure team
