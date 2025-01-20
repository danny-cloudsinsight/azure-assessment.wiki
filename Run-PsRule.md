# Introduction

# Prerequisites

# Detailed steps

1. Install PSRule for Azure Powershell module:

```PowerShell
Install-Module -Name 'PSRule.Rules.Azure'
```

2. Run the following command to export all the resources:

```PowerShell
Export-AzRuleData -OutputPath <path to store exported files> -Tenant <tenantId>
````

3. Run the following command to run the PSRule checks:

```PowerShell
Invoke-PSRule -InputPath <path to store exported files> -Module 'PSRule.Rules.Azure' -OutputPath <path to the output file>.csv
 -OutputFormat csv
 ```

# Remarks

- Exports of the resources will be stored in a .json file that then is used as input for the PsRule checks.
- The output of the PSRule checks will be stored in a .csv file or in a .json file.
- The output files need to be stored in a separate folder from the export files as the *Invoke-PsRule* script evaluates all files in the folder InputPath.