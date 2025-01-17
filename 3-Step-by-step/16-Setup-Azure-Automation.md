# Introduction

This page will explain how to setup Azure automation so that it can be used to gather the required data for calculating the different Azure Landing Zone KPIs.

# Prerequisites

Following resources need to be in place before starting with the setup of Azure automation in the management subscription

- Resource Group (p-infra-management-rg)
- Key Vault (p-infra-management-kv)
- Storage Account (pinframanagementst1719)
- Log Analytics Workspace (p-infra-management-law)
- Azure DevOps organization and project (cloudsinsight/Custom Cloud Adoption Framework)
- Runbooks to upload

# Steps

1. Create Azure automation account
   - Name: 'p-infra-automation'
   - Resource Group: 'p-infra-management-rg'
   - System assigned managed identity
   - Public access
2. Add the managed identity to the DevOps organization as a Project Administrator for the ALZ project
   - Add managed identity to the organization (CloudsInsight)
   - Add managed identity to the project (Custom Cloud Adoption Framework)
3. Give managed identity access to the key vault:
   - Key vault: 'p-infra-management-kv'
   - Role Group: 'dpa-p-infra-management-kv-keyVaultAdministrator'
4. Give managed identity access to the automation account resource group:
   - Resource Group: 'p-infra-management-rg'
   - Role Group: 'cpa-p-infra-management-rg-contributor'
5. Give managed identity access to the Log Analytics workspace: (only required if in another resource group than the automation account)
   - Log Analytics workspace: 'p-infra-management-law'
   - Role Group: 'cpa-p-infra-management-law-logAnalyticsContributor'
6. Give manage identity access to the storage account:
   - Storage account: 'pinframanagementst1719'
   - container: 'governance'
   - Role Group: 'dpa-pinframanagementst1719-storageBlobDataContributor'
7. Add Source Control to the automation account
   - Name: 'ALZ-repo'
   - Source control type: 'Azure DevOps (Git)'
   - Repository: 'ALZ-repo'
   - Branch: 'updateRunbooks'
   - Folder path: '/runbooks'
   - Auto Sync: 'Off'
   - Publish Runbooks: 'Off'
8. Create following variables in the automation account:
   - automationAccountName: "p-infra-automation"
   - currentDevOpsItemsFile: "dummmy" (will be updated by the runbook updateDevOpsItems)
   - currentKPIStatusFile: "dummy" (will be updated by the runbook calculateKPIScore)
   - devOpsAppId: "499b84ac-1321-427f-aa17-267ca6975798"
   - devOpsOrganization: "cloudsinsight"
   - devOpsProject: "Custom Cloud Adoption Framework"
   - devOpsQueryId: "\<id of the Azure DevOps query that will return all open work items including their hierarchy>"
   - devOpsWikiIdentifier: "Custom-Cloud-Adoption-Framework.wiki"
   - devOpsWikiPath: "Governance-Dashboard"
   - featureWeightsFile: "featureWeights.csv"
   - infraStorageAccountName: "pinframanagementst1719"
   - infraStorageContainer: "governance"
   - resourceGroupName: "p-infra-management-rg"
9. Add the following scripts to the automation account (via the source control sync):
   - calculateKPIScore
   - updateDevOpsItems
   - updateKPIStatus
10. After testing, publish the runbooks
11. Create a schedule to run the runbooks
    - Name: 'Update DevOps Items'
    - Schedule: 'Weekly'
    - Start time: '18:00'
    - Recurrence: 'Every 1 week'
    - Runbook: 'updateDevOpsItems'
    - Parameters: none
