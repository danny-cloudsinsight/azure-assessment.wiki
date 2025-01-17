# Actions

All below actions will be performed using Terraform via automated pipelines in Azure DevOps.

Some global variables need to be defined:

- *managementGroupId*: the id of the management group where custom policies and initiatives will be created. This should be the top management group (just below root) created earlier.
- *subscriptionId*: the Id of an existing subscription as this is required by the Terraform AzureRM provider.

## Add new custom initiative definition

1. Search for the policies you would like to add to this custom initiative on [AzPolicyAdviser](https://www.azadvertizer.net/azpolicyadvertizer_all.html).
2. Add the required information in the customInitiatives variable.
   - *name*: Name for the initiative (format: "custom-\<camelCaseInitiativeName\>-ini").
   - *displayName*: Display Name of the initiative.
   - *description*: Description of the initiative.
   - *policyDefinitions*: List of policies that are part of the initiative with the following attributes for each:
     - *name*: Display Name of the policy.
     - *id*: full id for the policy (format: "/providers/Microsoft.Authorization/policyDefinitions/\<Id>").
     - *parameters*: required parameters for the policy.
3. Push the changes to the repository and create a pull request.
4. Once the pull request is approved and merged, the pipeline will automatically create the custom initiative definition in the Azure Policy.
5. Validate the changes in the Azure Policy in the Azure Portal.

## Add new policy assignment

1. Add the required information in the *policyAssignments* variable.
   - *name*: Name for the assignment in camelCase
   - *managementGroupId*: the id of the management group where the assignment will be applied.
   - *policyDefinitionId*<sup>1</sup>: full id for the initiative (format "/providers/Microsoft.Management/managementGroups/\<managementGroupId\>/providers/Microsoft.Authorization/policySetDefinitions/\<customInitiativeName\>-ini")
   - *parameters*: required parameters for the initiative.
   - *identityRequired*: boolean indicating if the initiative requires an identity for remediation.
   - *rbacGroups*: list of Entra Id groups that the managed identity shoud be added to in order to have all required permissions for remediation.
   - *location*: location where the policy assignment will be created. This is required when an identity is required for remediation.
2. Check if additional RBAC role(s) are required by the initiative. If so, add the Entra Id group<sup>2</sup> for the required roles in the rbacGroups attribute of the correct assignment in *policyAssignments*
3. Push the changes to the repository and create a pull request.
4. Once the pull request is approved and merged, the pipeline will automatically create the policy assignment in the Azure Policy.
5. Validate the changes in the Azure Policy in the Azure Portal.

## Add additional Azure Policy to existing custom initiative definition

1. Search for the policy on [AzPolicyAdviser](https://www.azadvertizer.net/azpolicyadvertizer_all.html).
2. Add the required information in the correct initiative in the policyDefinitions attribute of the *customInitiatives* variable:
   - *name*: Display Name of the policy.
   - *id*: full id for the policy (format "/providers/Microsoft.Authorization/policyDefinitions/\<Id>")
   - *parameters*: required parameters for the policy.
3. Check if additional RBAC role(s) are required by the policy. If so, add the Entra Id group<sup>2</sup> for the required roles in the rbacGroups attribute of the correct assignment in *policyAssignments*
4. Push the changes to the repository and create a pull request.
5. Once the pull request is approved and merged, the pipeline will automatically update the custom initiative definition in the Azure Policy.
6. Validate the changes in the Azure Policy in the Azure Portal.

<sup>1</sup>: The initiative with this policyDefinitionId should already exist in the management group or it should be created in the same pipeline execution as the policy assignment.
<sup>2</sup>: If the Entra Id group does not exist yet, it should be added to the *ManagementGroupHierarchyConfig.json* configuration file in the masterclass-alz repository. After it is added rerun the script **CreateManagementGroupHierarchy.ps1**
