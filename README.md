# Microsoft Entra ID Identity & Access Management Implementation

Enterprise-style Identity and Access Management (IAM) implementation using **Microsoft Entra ID (Azure Active Directory)**, **Azure CLI**, **PowerShell (Microsoft Graph)**, and the **Azure Portal**.

This project demonstrates how cloud administrators manage **users, security groups, and access assignments** across multiple administration interfaces in Microsoft Azure.

The goal was to simulate real-world identity governance operations used in enterprise cloud environments.

---

# Project Overview

Identity and Access Management is a critical component of secure cloud infrastructure.  
This project demonstrates the practical implementation of IAM operations within **Microsoft Entra ID**, focusing on:

- Security group architecture
- User provisioning
- Role-based access control
- Identity lifecycle management
- Administrative automation using CLI and PowerShell

Administrative tasks were completed using three primary interfaces:

- Azure CLI
- PowerShell with the Microsoft Graph module
- Microsoft Entra ID Portal

---

# Environment Details

| Component | Value |
|---|---|
| Directory | Default Directory |
| Tenant | ChrisG@tijanioluwasoji.onmicrosoft.com |
| Platform | Microsoft Entra ID |
| Tools | Azure CLI, PowerShell, Azure Portal |
| Date Completed | March 9, 2026 |

---

# Identity Architecture

The identity structure implemented in this project simulates a common enterprise administrative model using **security groups to manage role-based access**.

Microsoft Entra ID Tenant
│
├── Service Desk (Security Group)
│ └── Bordock Williams
│
├── Junior Admins (Security Group)
│ └── Clara Garcia
│
└── Senior Admins (Security Group)
└── Joseph Myers


Security groups were used to organize administrative roles and control access to resources through **role-based access control (RBAC)**.

---

# Security Groups Created

| Group Name | Purpose | Tool Used |
|---|---|---|
| Service Desk | Operational support access | Azure CLI |
| Junior Admins | Infrastructure administration | PowerShell |
| Senior Admins | Privileged administrative operations | Azure Portal |

---

# Users Provisioned

| User | Created With | Assigned Group |
|---|---|---|
| Bordock Williams | Azure CLI | Service Desk |
| Clara Garcia | PowerShell | Junior Admins |
| Joseph Myers | Azure Portal | Senior Admins |

Each user account was configured with **secure onboarding practices**, including forced password change during first login.

---

# Azure CLI Operations

Azure CLI was used to perform identity administration tasks including authentication, security group creation, and user provisioning.

### Authenticate to Azure

```bash
az login

Create Service Desk Security Group
az ad group create --display-name "Service Desk" --mail-nickname "servicedesk"

The above command creates the security group and returns a JSON response containing the directory object ID.


Create User Account
az ad user create \
--display-name "Bordock Williams" \
--user-principal-name bordock.williams@tijanioluwasoji.onmicrosoft.com \
--password 'TempP@ssword123!' \
--mail-nickname bordockwilliams
Add User to Security Group
GROUP_ID=$(az ad group show --group "Service Desk" --query id --output tsv)

az ad group member add --group $GROUP_ID --member-id $USER_ID
PowerShell Identity Automation

PowerShell with the Microsoft Graph module was used to automate directory operations.

Install Microsoft Graph Module
Install-Module Microsoft.Graph
Connect to Microsoft Graph
Connect-MgGraph -Scopes "Group.ReadWrite.All","User.Read.All"
Create Junior Admins Security Group
New-MgGroup `
-DisplayName "Junior Admins" `
-MailEnabled:$false `
-MailNickname "junioradmins" `
-SecurityEnabled:$true
Create User Account
$PasswordProfile = @{
Password = "TempP@ssword123!"
ForceChangePasswordNextSignIn = $true
}

New-MgUser `
-DisplayName "Clara Garcia" `
-GivenName "Clara" `
-Surname "Garcia" `
-UserPrincipalName "clara.garcia@tijanioluwasoji.onmicrosoft.com" `
-MailNickname "claragarcia" `
-AccountEnabled:$true `
-PasswordProfile $PasswordProfile
Add User to Group
$user = Get-MgUser -Filter "displayName eq 'Clara Garcia'"
$group = Get-MgGroup -Filter "displayName eq 'Junior Admins'"

New-MgGroupMember -GroupId $group.Id -DirectoryObjectId $user.Id
Verify Group Membership
Get-MgGroupMember -GroupId $group.Id

The returned directory object ID confirms successful membership assignment.

Azure Portal Identity Administration

The Azure Portal was used to perform the same identity management operations through a graphical interface.

Administrative tasks performed:

Creating the Senior Admins security group

Creating the Joseph Myers user account

Assigning the user to the security group

Verifying group membership


