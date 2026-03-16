<h2><strong>Luis Angelo Hernandez Centti</strong></h2>

# Azure Virtual Machines Infraestructure Automation with Azure Devops DEMO

> **Note:** Before re-running the pipeline from scratch, purge any existing soft-deleted Key Vault to avoid name conflicts (`az keyvault purge --name <kv-name>`).

## Overview

This repository demonstrates an end-to-end Azure DevOps CI/CD pipeline that provisions and manages Azure infrastructure using Terraform, ARM templates, and PowerShell. The pipeline automates:

- Deploying core Azure infrastructure with Terraform
- Installing software packages on a Windows VM using Chocolatey
- Storing VM credentials securely in Azure Key Vault
- Granting Key Vault access to multiple users/service principals
- Rotating the VM admin password and syncing it back to Key Vault

## Repository Structure

```
.
├── azure_pipeline.yml              # Main Azure DevOps pipeline definition
├── install_packages.ps1            # Installs Chocolatey packages on the VM
├── rotate_vm_password.ps1          # Rotates the VM admin password and updates Key Vault
├── update_kv_access_policy_1-5.ps1 # Grants Key Vault access to 5 users/service principals
├── verify_kv_access_policy.ps1     # Verifies and repairs Key Vault access policies
└── terraform/
    ├── backend.tf                  # Terraform remote state config (Azure Blob Storage)
    ├── main.tf                     # Main infrastructure definitions
    ├── bootstrap.ps1               # Helper script for local Terraform setup
    ├── arm-templates/
    │   └── keyvault.json           # ARM template for Key Vault deployment
    └── scripts/
        └── set-keyvault-secrets.sh # Shell script to set initial Key Vault secrets
```

## Pipeline Stages

The pipeline (`azure_pipeline.yml`) is triggered on pushes to the `master` branch and runs the following stages in order:

### 1. PrepareInfrastructure
Creates the Azure Resource Group (`Test_LuisHernandez`) and a Storage Account (`tfstateluishernandez`) with a `tfstate` container used to store the Terraform remote state file.

### 2. DeployInfrastructure
Runs Terraform (`init` → `plan` → `apply`) to provision all Azure resources:

| Resource | Details |
|---|---|
| **Key Vault** | Deployed via ARM template (`arm-templates/keyvault.json`) |
| **Key Vault Secrets** | VM admin username and password stored as secrets |
| **Windows VM** | `vm-testluishernandez` with admin user `azureadmin` |
| **Public IP** | Dynamic public IP attached to the VM |
| **Virtual Network** | `vm-vnet` with address space `10.0.0.0/16` |
| **Subnet** | `internal` — `10.0.2.0/24` |
| **Network Interface** | NIC connected to the subnet and public IP |
| **Network Security Group** | Inbound rules for RDP (3389), HTTP (80), HTTPS (443), SQL (1433), WinRM (5985) |

After apply, the stage reads the Key Vault name and secret names from Terraform outputs and stores the VM credentials as masked pipeline variables.

### 3. Installpackages
Copies `install_packages.ps1` to the build artifact staging directory for use in the next stage.

### 4. SetupVM
Uploads `install_packages.ps1` to the VM and executes it remotely via `Invoke-AzVMRunCommand`. The script:
- Bootstraps Chocolatey if not already installed
- Installs required packages with retry logic (up to 2 attempts per package, 30-second delay between retries)
- The stage waits 60 seconds after execution to allow the VM to stabilize/restart.

### 5. KeyVaultAndPasswordManagement
Runs five Key Vault access policy scripts (`update_kv_access_policy_1.ps1` through `update_kv_access_policy_5.ps1`), each granting a specific user or service principal full `keys` and `secrets` permissions on the Key Vault. Each script tries three methods in order:
1. `Set-AzKeyVaultAccessPolicy` (Az PowerShell)
2. `az keyvault set-policy` (Azure CLI)
3. Azure REST API direct call (last resort)

### 6. CopyScripts
Copies `rotate_vm_password.ps1` and `verify_kv_access_policy.ps1` to the artifact staging directory and publishes them as a build artifact named `scripts`.

### 7. RotatePassword
Downloads the published `scripts` artifact and executes `rotate_vm_password.ps1`, which:
1. Generates a cryptographically strong 16-character password (uppercase, lowercase, digits, special chars)
2. Resets the VM admin password via the Azure VM agent
3. Updates the `vm-admin-password` secret in Key Vault with the new password

## Configuration Variables

All pipeline-level variables are defined at the top of `azure_pipeline.yml`:

| Variable | Value |
|---|---|
| `serviceConnection` | `Service_connection-Test_LuisHernandez` |
| `resourceGroupName` | `Test_LuisHernandez` |
| `location` | `eastus2` |
| `keyVaultName` | `kv-luishernandez-prueba` |
| `vmName` | `vm-testluishernandez` |
| `adminUsername` | `azureadmin` |
| `storageAccountName` | `tfstateluishernandez` |

## Prerequisites

- An Azure subscription with a configured **Azure DevOps Service Connection** (`Service_connection-Test_LuisHernandez`) that has Contributor rights on the subscription.
- The resource group `Test_LuisHernandez` must exist (or the service principal must have permissions to create it).
- Azure DevOps extensions: `TerraformInstaller@0`, `TerraformTaskV2@2`, `AzureCLI@2`, `AzurePowerShell@5`.
- If re-running from scratch: purge any soft-deleted Key Vault with the same name before starting.


