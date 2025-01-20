# Introduction

More information on AzGovViz can be found on its [github repo](https://github.com/JulianHayward/Azure-MG-Sub-Governance-Reporting)

On this page we will explain the prerequisites we had to fullfil and the steps we took to run AzGovViz to create the required information for our Azure assessment.

# Prerequisites

- Following API Permission **'PrivilegedAccess.Read.AzureResources'** is required for PIM Eligibility reporting

# Detailed steps

1. Run the following command to launch AzGovViz with the correct parameters:

```PowerShell
./AzGovVizParallel.ps1 -ManagementGroupId <tenantID> -OutputPath /Users/dannywillems/logs/AzGovViz/250117/ -DoAzureConsumptionPreviousMonth -DoTranscript
```

# Remarks

- PIM Eligibility reporting requires to execute the script as ServicePrincipal. API Permission 'PrivilegedAccess.Read.AzureResources' is required
- PSRule integration has been paused in the AzGovViz script so this action will need to be performed separately, see [Run PsRule](./Run-PsRule.md)
