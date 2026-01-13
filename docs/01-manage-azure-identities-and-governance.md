# Module 1: Manage Azure Identities and Governance (20-25%)

## 📋 Module Overview

This module covers the foundation of Azure administration - identity management and governance. You'll learn to manage users, groups, access control, and organizational governance structures.

| Topic | Weightage | Importance |
|-------|-----------|------------|
| Microsoft Entra Users and Groups | High | ⭐⭐⭐⭐⭐ |
| Access to Azure Resources (RBAC) | High | ⭐⭐⭐⭐⭐ |
| Azure Subscriptions and Governance | High | ⭐⭐⭐⭐⭐ |

---

## 🎯 Learning Objectives

By the end of this module, you will be able to:
- Create and manage users and groups in Microsoft Entra ID
- Configure self-service password reset (SSPR)
- Assign and manage Azure RBAC roles
- Implement Azure Policy and resource locks
- Configure management groups and subscriptions
- Manage costs using budgets and alerts

---

## 🏗️ Project Context: Setting Up TechCorp's Identity Foundation

**Scenario**: You've been hired as the Azure Administrator for TechCorp. Your first task is to set up the identity infrastructure and governance framework for the organization.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TECHCORP IDENTITY HIERARCHY                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                    ┌──────────────────────┐                                  │
│                    │   Root Management    │                                  │
│                    │       Group          │                                  │
│                    └──────────┬───────────┘                                  │
│                               │                                              │
│               ┌───────────────┼───────────────┐                              │
│               │               │               │                              │
│               ▼               ▼               ▼                              │
│    ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                     │
│    │  Production  │  │ Development  │  │    Test      │                     │
│    │  Mgmt Group  │  │  Mgmt Group  │  │  Mgmt Group  │                     │
│    └──────┬───────┘  └──────┬───────┘  └──────┬───────┘                     │
│           │                 │                 │                              │
│           ▼                 ▼                 ▼                              │
│    ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                     │
│    │  Prod Sub    │  │   Dev Sub    │  │   Test Sub   │                     │
│    └──────┬───────┘  └──────┬───────┘  └──────┬───────┘                     │
│           │                 │                 │                              │
│           ▼                 ▼                 ▼                              │
│    ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                     │
│    │  Prod-RG     │  │   Dev-RG     │  │   Test-RG    │                     │
│    │  (Resources) │  │  (Resources) │  │  (Resources) │                     │
│    └──────────────┘  └──────────────┘  └──────────────┘                     │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

# Part 1: Manage Microsoft Entra Users and Groups

## 1.1 Understanding Microsoft Entra ID (formerly Azure AD)

> **📝 Exam Tip**: Microsoft Entra ID was formerly known as Azure Active Directory (Azure AD). The exam may use both terms.

### What is Microsoft Entra ID?

Microsoft Entra ID is a cloud-based identity and access management service that helps your employees:
- Sign in and access resources
- Access external resources (Microsoft 365, Azure portal, SaaS apps)
- Access internal resources (apps on corporate network, cloud apps)

### Key Concepts to Remember

| Concept | Description | Exam Focus |
|---------|-------------|------------|
| **Tenant** | A dedicated instance of Microsoft Entra ID | Each organization has one tenant |
| **Directory** | The container for all identity objects | Users, groups, apps stored here |
| **Subscription** | Billing container for Azure resources | Linked to one directory |
| **License** | Determines available features | P1, P2, Free tiers |

### Microsoft Entra ID Editions

```
┌────────────────────────────────────────────────────────────────────────┐
│                   MICROSOFT ENTRA ID EDITIONS                           │
├───────────────┬────────────────┬────────────────┬─────────────────────┤
│    Feature    │     Free       │       P1       │         P2          │
├───────────────┼────────────────┼────────────────┼─────────────────────┤
│ User/Group    │       ✓        │       ✓        │         ✓           │
│ Management    │                │                │                     │
├───────────────┼────────────────┼────────────────┼─────────────────────┤
│ SSPR (Cloud)  │       ✓        │       ✓        │         ✓           │
├───────────────┼────────────────┼────────────────┼─────────────────────┤
│ SSPR          │       ✗        │       ✓        │         ✓           │
│ (On-premises) │                │                │                     │
├───────────────┼────────────────┼────────────────┼─────────────────────┤
│ Conditional   │       ✗        │       ✓        │         ✓           │
│ Access        │                │                │                     │
├───────────────┼────────────────┼────────────────┼─────────────────────┤
│ Dynamic       │       ✗        │       ✓        │         ✓           │
│ Groups        │                │                │                     │
├───────────────┼────────────────┼────────────────┼─────────────────────┤
│ Identity      │       ✗        │       ✗        │         ✓           │
│ Protection    │                │                │                     │
├───────────────┼────────────────┼────────────────┼─────────────────────┤
│ PIM           │       ✗        │       ✗        │         ✓           │
│ (Privileged   │                │                │                     │
│ Identity Mgmt)│                │                │                     │
└───────────────┴────────────────┴────────────────┴─────────────────────┘
```

---

## 1.2 Create and Manage Users

### User Types in Microsoft Entra ID

| User Type | Description | Use Case |
|-----------|-------------|----------|
| **Cloud Identity** | Exists only in Microsoft Entra ID | Native cloud users |
| **Directory-Synchronized** | Synced from on-premises AD | Hybrid environments |
| **Guest User** | From external organization | B2B collaboration |

### 🔧 Hands-On: Creating Users for TechCorp

#### Using Azure Portal

1. Navigate to **Microsoft Entra ID** → **Users** → **New user** → **Create new user**
2. Fill in required fields:
   - User principal name: `john.doe@techcorp.onmicrosoft.com`
   - Display name: `John Doe`
   - Password: Auto-generate or create manually

#### Using Azure CLI

```bash
# Create a new user
az ad user create \
    --display-name "John Doe" \
    --user-principal-name "john.doe@techcorp.onmicrosoft.com" \
    --password "P@ssw0rd123!" \
    --force-change-password-next-sign-in true

# Verify user creation
az ad user show --id "john.doe@techcorp.onmicrosoft.com"

# List all users
az ad user list --output table

# Update user properties
az ad user update \
    --id "john.doe@techcorp.onmicrosoft.com" \
    --job-title "Cloud Engineer" \
    --department "IT"

# Delete a user
az ad user delete --id "john.doe@techcorp.onmicrosoft.com"
```

#### Using Azure PowerShell

```powershell
# Create a password profile
$PasswordProfile = @{
    Password = "P@ssw0rd123!"
    ForceChangePasswordNextSignIn = $true
}

# Create a new user
New-MgUser `
    -DisplayName "Jane Smith" `
    -UserPrincipalName "jane.smith@techcorp.onmicrosoft.com" `
    -PasswordProfile $PasswordProfile `
    -AccountEnabled `
    -MailNickname "janesmith"

# Get user details
Get-MgUser -UserId "jane.smith@techcorp.onmicrosoft.com"

# List all users
Get-MgUser -All | Select-Object DisplayName, UserPrincipalName, JobTitle

# Update user
Update-MgUser -UserId "jane.smith@techcorp.onmicrosoft.com" `
    -JobTitle "Senior Developer" `
    -Department "Engineering"

# Remove user
Remove-MgUser -UserId "jane.smith@techcorp.onmicrosoft.com"
```

### Bulk User Operations

> **📝 Exam Question Pattern**: "Your organization needs to create 500 new users. What is the most efficient method?"

**Answer**: Use bulk operations with CSV file upload.

```csv
# Sample CSV format for bulk user creation
# users.csv
version:v1.0
Name [displayName] Required,User name [userPrincipalName] Required,Initial password [passwordProfile] Required,Block sign in (Yes/No) [accountEnabled] Required,First name [givenName],Last name [surname],Job title [jobTitle],Department [department]
John Doe,john.doe@techcorp.onmicrosoft.com,P@ssw0rd1,No,John,Doe,Developer,Engineering
Jane Smith,jane.smith@techcorp.onmicrosoft.com,P@ssw0rd2,No,Jane,Smith,Manager,Sales
```

**Steps for Bulk Upload**:
1. Go to **Microsoft Entra ID** → **Users** → **Bulk operations** → **Bulk create**
2. Download the CSV template
3. Fill in user details
4. Upload the completed CSV file
5. Submit and monitor the operation status

---

## 1.3 Create and Manage Groups

### Group Types

| Group Type | Description | Members Can Be |
|------------|-------------|----------------|
| **Security** | Used for access management | Users, devices, service principals, groups |
| **Microsoft 365** | Collaboration (email, SharePoint) | Users only |

### Membership Types

| Membership Type | Description | License Required |
|-----------------|-------------|------------------|
| **Assigned** | Manually add/remove members | Free |
| **Dynamic User** | Auto-populate based on user attributes | P1 or P2 |
| **Dynamic Device** | Auto-populate based on device attributes | P1 or P2 |

### 🔧 Hands-On: Creating Groups for TechCorp

```bash
# Create a security group
az ad group create \
    --display-name "TechCorp-Developers" \
    --mail-nickname "developers" \
    --description "All developers in TechCorp"

# Add a member to the group
az ad group member add \
    --group "TechCorp-Developers" \
    --member-id "<user-object-id>"

# List group members
az ad group member list \
    --group "TechCorp-Developers" \
    --output table

# Check if user is member of group
az ad group member check \
    --group "TechCorp-Developers" \
    --member-id "<user-object-id>"

# Remove member from group
az ad group member remove \
    --group "TechCorp-Developers" \
    --member-id "<user-object-id>"
```

```powershell
# Create a security group
New-MgGroup `
    -DisplayName "TechCorp-Admins" `
    -MailEnabled:$false `
    -SecurityEnabled:$true `
    -MailNickname "admins" `
    -Description "Administrative team"

# Add member to group
New-MgGroupMember `
    -GroupId "<group-id>" `
    -DirectoryObjectId "<user-id>"

# Get group members
Get-MgGroupMember -GroupId "<group-id>" | Select-Object Id
```

### Dynamic Group Membership Rules

> **📝 Exam Tip**: Know the syntax for dynamic membership rules!

Common dynamic group queries:

```
# All users in the Sales department
(user.department -eq "Sales")

# All users with job title containing "Manager"
(user.jobTitle -contains "Manager")

# All users from a specific company
(user.companyName -eq "TechCorp")

# All users with assigned licenses
(user.assignedPlans -any (assignedPlan.servicePlanId -eq "guid-here" -and assignedPlan.capabilityStatus -eq "Enabled"))

# Combine multiple conditions (AND)
(user.department -eq "Engineering") -and (user.city -eq "Seattle")

# Combine multiple conditions (OR)
(user.department -eq "Sales") -or (user.department -eq "Marketing")

# All guest users
(user.userType -eq "Guest")

# All member users (not guests)
(user.userType -eq "Member")
```

---

## 1.4 Manage Licenses in Microsoft Entra ID

### License Management Concepts

- Licenses are assigned at the **user level** or through **group-based licensing**
- **Group-based licensing** requires Microsoft Entra ID P1 or P2
- License inheritance flows from groups to member users

### 🔧 Hands-On: Managing Licenses

```powershell
# View available licenses in tenant
Get-MgSubscribedSku | Select-Object SkuPartNumber, ConsumedUnits, `
    @{Name="AvailableUnits";Expression={$_.PrepaidUnits.Enabled - $_.ConsumedUnits}}

# Assign license to user
Set-MgUserLicense -UserId "john.doe@techcorp.onmicrosoft.com" `
    -AddLicenses @{SkuId = "<sku-id>"} `
    -RemoveLicenses @()

# Remove license from user
Set-MgUserLicense -UserId "john.doe@techcorp.onmicrosoft.com" `
    -AddLicenses @() `
    -RemoveLicenses @("<sku-id>")

# Assign license via group (preferred method)
# First, get the group and SKU IDs, then:
$params = @{
    addLicenses = @(
        @{
            skuId = "<sku-id>"
        }
    )
    removeLicenses = @()
}
Set-MgGroupLicense -GroupId "<group-id>" -BodyParameter $params
```

---

## 1.5 Manage External Users (Guest Users)

### B2B Collaboration

External users can be invited to collaborate using **Azure AD B2B**.

> **📝 Exam Question Pattern**: "A partner company needs access to specific Azure resources. What should you configure?"

**Answer**: Invite them as Guest users using B2B collaboration.

### 🔧 Hands-On: Inviting External Users

```bash
# Invite external user using CLI
az ad user create \
    --display-name "External Partner" \
    --user-principal-name "partner@external.com#EXT#@techcorp.onmicrosoft.com" \
    --user-type Guest \
    --mail "partner@external.com"
```

```powershell
# Invite external user using PowerShell
New-MgInvitation `
    -InvitedUserEmailAddress "partner@external.com" `
    -InvitedUserDisplayName "External Partner" `
    -InviteRedirectUrl "https://portal.azure.com" `
    -SendInvitationMessage:$true
```

### External User Access Controls

| Setting | Description |
|---------|-------------|
| **Guest user access** | What guests can see in the directory |
| **Guest invite settings** | Who can invite guests |
| **External collaboration settings** | Domains allowed/blocked |

---

## 1.6 Configure Self-Service Password Reset (SSPR)

### SSPR Components

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        SSPR AUTHENTICATION METHODS                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│   │    Email     │  │    Phone     │  │  Authenticator│  │   Security   │   │
│   │  Notification│  │    (SMS)     │  │     App      │  │   Questions  │   │
│   └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘   │
│                                                                              │
│   Recommendation: Require at least 2 methods for password reset             │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### SSPR Configuration Options

| Setting | Options | Exam Notes |
|---------|---------|------------|
| **SSPR Enabled** | None, Selected, All | Start with "Selected" for pilot |
| **Authentication Methods** | 1 or 2 required | Microsoft recommends 2 |
| **Registration** | Required at sign-in | Set to "Yes" |
| **Notifications** | Notify users/admins | Enable both |
| **Password Writeback** | Sync to on-premises | Requires Azure AD Connect |

### 🔧 Hands-On: Configuring SSPR

**Portal Steps**:
1. Go to **Microsoft Entra ID** → **Password reset**
2. Under **Properties**, set SSPR to **Selected** or **All**
3. Under **Authentication methods**:
   - Set methods required to reset: **2**
   - Select available methods: Email, Mobile phone, Authenticator app
4. Under **Registration**:
   - Require users to register: **Yes**
   - Days before users are asked to re-confirm: **180**
5. Under **Notifications**:
   - Notify users on password resets: **Yes**
   - Notify all admins when other admins reset their password: **Yes**

> **📝 Exam Question Pattern**: "Users report they cannot reset their passwords. What should you check?"
> 
> **Answer**: Check if:
> 1. SSPR is enabled for the user's group
> 2. User has registered authentication methods
> 3. Required number of methods are registered
> 4. License requirements are met (P1/P2 for on-premises writeback)

---

# Part 2: Manage Access to Azure Resources

## 2.1 Understanding Azure RBAC

### What is Azure RBAC?

Azure Role-Based Access Control (RBAC) provides fine-grained access management for Azure resources.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            RBAC COMPONENTS                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│      Security          Role              Scope                               │
│      Principal    +    Definition   +    (Where)      =    Role Assignment  │
│      (Who)             (What)                                                │
│                                                                              │
│   ┌───────────┐    ┌───────────────┐    ┌────────────────┐                  │
│   │   User    │    │   Actions     │    │ Management     │                  │
│   │   Group   │ +  │   NotActions  │ +  │ Group          │  = Access        │
│   │ Service   │    │   DataActions │    │ Subscription   │                  │
│   │ Principal │    │ NotDataActions│    │ Resource Group │                  │
│   │ Managed ID│    │               │    │ Resource       │                  │
│   └───────────┘    └───────────────┘    └────────────────┘                  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### RBAC vs Microsoft Entra ID Roles

| Aspect | Azure RBAC | Microsoft Entra ID Roles |
|--------|------------|-------------------------|
| **Scope** | Azure resources | Microsoft Entra ID directory |
| **Examples** | Owner, Contributor, Reader | Global Admin, User Admin |
| **Purpose** | Manage Azure resources | Manage directory objects |
| **Assignment** | Subscription, RG, Resource | Directory-wide |

---

## 2.2 Built-in Azure Roles

### Fundamental Roles (Most Important for Exam)

| Role | Description | Key Permissions |
|------|-------------|-----------------|
| **Owner** | Full access including assigning roles | `*` (all actions) |
| **Contributor** | Full access except role assignments | `*` except `Microsoft.Authorization/*` |
| **Reader** | View all resources | `*/read` |
| **User Access Administrator** | Manage user access only | `Microsoft.Authorization/*` |

> **📝 Exam Tip**: Know the differences between Owner and Contributor!
> - **Owner** = Contributor + can assign roles
> - **Contributor** CANNOT assign roles to others

### Common Service-Specific Roles

| Role | Scope | Description |
|------|-------|-------------|
| Virtual Machine Contributor | VMs | Manage VMs, not network/storage |
| Network Contributor | Networking | Manage networks, not access VMs |
| Storage Account Contributor | Storage | Manage storage accounts |
| Storage Blob Data Contributor | Blob Data | Read/write blob data |
| Storage Blob Data Reader | Blob Data | Read blob data only |
| Backup Operator | Recovery Services | Manage backup (not remove) |

### Role Hierarchy

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        ROLE PERMISSION HIERARCHY                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                              ┌────────────┐                                  │
│                              │   Owner    │ ◄── Full control + RBAC         │
│                              └─────┬──────┘                                  │
│                                    │                                         │
│                    ┌───────────────┼───────────────┐                        │
│                    │               │               │                        │
│                    ▼               ▼               ▼                        │
│           ┌────────────┐   ┌─────────────┐   ┌──────────────────┐          │
│           │ Contributor│   │ User Access │   │ Service-Specific │          │
│           │            │   │ Administrator│   │     Roles        │          │
│           └─────┬──────┘   └─────────────┘   └──────────────────┘          │
│                 │                                                            │
│                 ▼                                                            │
│           ┌────────────┐                                                    │
│           │   Reader   │ ◄── View only                                      │
│           └────────────┘                                                    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2.3 Assign Roles at Different Scopes

### Scope Hierarchy

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            SCOPE HIERARCHY                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                     Management Group                                 │   │
│   │   Scope: /providers/Microsoft.Management/managementGroups/{id}      │   │
│   │   ┌─────────────────────────────────────────────────────────────┐   │   │
│   │   │                    Subscription                              │   │   │
│   │   │   Scope: /subscriptions/{subscription-id}                   │   │   │
│   │   │   ┌─────────────────────────────────────────────────────┐   │   │   │
│   │   │   │               Resource Group                         │   │   │   │
│   │   │   │   Scope: /subscriptions/{id}/resourceGroups/{name}  │   │   │   │
│   │   │   │   ┌─────────────────────────────────────────────┐   │   │   │   │
│   │   │   │   │               Resource                       │   │   │   │   │
│   │   │   │   │   Scope: /subscriptions/{id}/resourceGroups/ │   │   │   │   │
│   │   │   │   │          {rg}/providers/{provider}/{resource}│   │   │   │   │
│   │   │   │   └─────────────────────────────────────────────┘   │   │   │   │
│   │   │   └─────────────────────────────────────────────────────┘   │   │   │
│   │   └─────────────────────────────────────────────────────────────┘   │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│   ⬆ Role assignments INHERIT downward                                       │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 🔧 Hands-On: Assigning RBAC Roles

```bash
# Get your subscription ID
SUBSCRIPTION_ID=$(az account show --query id -o tsv)

# Get user's object ID
USER_ID=$(az ad user show --id "john.doe@techcorp.onmicrosoft.com" --query id -o tsv)

# Assign Contributor role at subscription scope
az role assignment create \
    --assignee $USER_ID \
    --role "Contributor" \
    --scope "/subscriptions/$SUBSCRIPTION_ID"

# Assign Reader role at resource group scope
az role assignment create \
    --assignee $USER_ID \
    --role "Reader" \
    --scope "/subscriptions/$SUBSCRIPTION_ID/resourceGroups/TechCorp-Prod-RG"

# Assign VM Contributor at specific resource
az role assignment create \
    --assignee $USER_ID \
    --role "Virtual Machine Contributor" \
    --scope "/subscriptions/$SUBSCRIPTION_ID/resourceGroups/TechCorp-Prod-RG/providers/Microsoft.Compute/virtualMachines/prod-vm-01"

# List role assignments for a user
az role assignment list --assignee $USER_ID --output table

# Remove role assignment
az role assignment delete \
    --assignee $USER_ID \
    --role "Contributor" \
    --scope "/subscriptions/$SUBSCRIPTION_ID"
```

```powershell
# Get subscription ID
$SubscriptionId = (Get-AzContext).Subscription.Id

# Assign role at subscription scope
New-AzRoleAssignment `
    -ObjectId "<user-object-id>" `
    -RoleDefinitionName "Contributor" `
    -Scope "/subscriptions/$SubscriptionId"

# Assign role at resource group scope
New-AzRoleAssignment `
    -SignInName "john.doe@techcorp.onmicrosoft.com" `
    -RoleDefinitionName "Reader" `
    -ResourceGroupName "TechCorp-Prod-RG"

# Assign role to a group
New-AzRoleAssignment `
    -ObjectId "<group-object-id>" `
    -RoleDefinitionName "Virtual Machine Contributor" `
    -ResourceGroupName "TechCorp-Dev-RG"

# List all role assignments for a scope
Get-AzRoleAssignment -Scope "/subscriptions/$SubscriptionId/resourceGroups/TechCorp-Prod-RG"

# Remove role assignment
Remove-AzRoleAssignment `
    -SignInName "john.doe@techcorp.onmicrosoft.com" `
    -RoleDefinitionName "Contributor" `
    -Scope "/subscriptions/$SubscriptionId"
```

---

## 2.4 Interpret Access Assignments

### Viewing Effective Permissions

> **📝 Exam Question Pattern**: "A user reports they cannot create a VM. How do you troubleshoot?"

**Answer**: Check the user's effective access.

```bash
# List all role assignments for a user (including inherited)
az role assignment list --all --assignee "john.doe@techcorp.onmicrosoft.com" --output table

# Check access for specific scope
az role assignment list \
    --scope "/subscriptions/$SUBSCRIPTION_ID/resourceGroups/TechCorp-Prod-RG" \
    --output table
```

```powershell
# Get all permissions for a user
Get-AzRoleAssignment -SignInName "john.doe@techcorp.onmicrosoft.com" -ExpandPrincipalGroups

# Check effective permissions on a resource
Get-AzRoleAssignment -Scope "/subscriptions/$SubscriptionId/resourceGroups/TechCorp-Prod-RG"
```

### Access Assignment Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ACCESS DETERMINATION FLOW                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   User Request                                                               │
│        │                                                                     │
│        ▼                                                                     │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  1. Check Direct Role Assignments                                    │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│        │                                                                     │
│        ▼                                                                     │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  2. Check Group Memberships (inherited roles)                        │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│        │                                                                     │
│        ▼                                                                     │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  3. Check Parent Scope Assignments (inheritance)                     │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│        │                                                                     │
│        ▼                                                                     │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  4. Combine All Permissions (additive model)                         │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│        │                                                                     │
│        ▼                                                                     │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  5. Apply Deny Assignments (if any)                                  │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│        │                                                                     │
│        ▼                                                                     │
│   ALLOW or DENY                                                              │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

> **📝 Important**: Azure RBAC is **additive** - permissions are combined from all role assignments. The only exception is **Deny assignments**, which override Allow.

---

# Part 3: Manage Azure Subscriptions and Governance

## 3.1 Implement and Manage Azure Policy

### What is Azure Policy?

Azure Policy helps enforce organizational standards and assess compliance at-scale.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        AZURE POLICY COMPONENTS                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   Policy Definition           Policy Assignment          Compliance          │
│   (What to check)      +      (Where to apply)     =     Results            │
│                                                                              │
│   ┌───────────────┐          ┌───────────────┐        ┌───────────────┐     │
│   │ JSON document │   ───►   │ Scope         │  ───►  │ Compliant     │     │
│   │ - Conditions  │          │ - Mgmt Group  │        │ Non-Compliant │     │
│   │ - Effect      │          │ - Subscription│        │ Exempt        │     │
│   │ - Parameters  │          │ - RG          │        │               │     │
│   └───────────────┘          └───────────────┘        └───────────────┘     │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Policy Effects

| Effect | Description | When to Use |
|--------|-------------|-------------|
| **Audit** | Log non-compliance, allow creation | Assessment only |
| **Deny** | Prevent non-compliant resources | Enforcement |
| **Append** | Add fields to resources | Add tags, settings |
| **Modify** | Add, update, or remove properties | Remediation |
| **DeployIfNotExists** | Deploy a resource if condition met | Auto-remediation |
| **AuditIfNotExists** | Audit if related resource missing | Logging |
| **Disabled** | Don't evaluate the policy | Temporarily disable |

### Common Built-in Policies

| Policy Name | Effect | Purpose |
|-------------|--------|---------|
| Allowed locations | Deny | Restrict resource locations |
| Allowed VM SKUs | Deny | Control VM sizes |
| Require tag on resources | Deny | Enforce tagging |
| Inherit tag from RG | Modify | Copy tags from RG to resources |
| Deploy Azure Monitor agent | DeployIfNotExists | Auto-deploy monitoring |

### 🔧 Hands-On: Implementing Azure Policy

```bash
# List built-in policy definitions
az policy definition list --query "[?policyType=='BuiltIn']" --output table

# Get a specific policy definition
az policy definition show --name "e765b5de-1225-4ba3-bd56-1ac6695af988"

# Assign a policy at subscription scope (Allowed locations)
az policy assignment create \
    --name "AllowedLocations" \
    --display-name "Restrict to specific regions" \
    --policy "/providers/Microsoft.Authorization/policyDefinitions/e765b5de-1225-4ba3-bd56-1ac6695af988" \
    --params '{"listOfAllowedLocations": {"value": ["eastus", "eastus2", "westus2"]}}' \
    --scope "/subscriptions/$SUBSCRIPTION_ID"

# Assign policy at resource group scope
az policy assignment create \
    --name "RequireTag-Environment" \
    --display-name "Require Environment Tag" \
    --policy "96670d01-0a4d-4649-9c89-2d3abc0a5025" \
    --params '{"tagName": {"value": "Environment"}}' \
    --scope "/subscriptions/$SUBSCRIPTION_ID/resourceGroups/TechCorp-Prod-RG"

# Check compliance
az policy state list --resource "/subscriptions/$SUBSCRIPTION_ID"

# List non-compliant resources
az policy state list \
    --filter "complianceState eq 'NonCompliant'" \
    --output table
```

```powershell
# Get built-in policy definitions
Get-AzPolicyDefinition | Where-Object {$_.Properties.PolicyType -eq "BuiltIn"}

# Assign policy
$Policy = Get-AzPolicyDefinition -Id "/providers/Microsoft.Authorization/policyDefinitions/e765b5de-1225-4ba3-bd56-1ac6695af988"

$Params = @{
    "listOfAllowedLocations" = @("eastus", "eastus2", "westus2")
}

New-AzPolicyAssignment `
    -Name "AllowedLocations" `
    -DisplayName "Restrict to specific regions" `
    -PolicyDefinition $Policy `
    -Scope "/subscriptions/$SubscriptionId" `
    -PolicyParameterObject $Params

# Check compliance
Get-AzPolicyState -SubscriptionId $SubscriptionId
```

### Policy Initiatives (Policy Sets)

An **Initiative** is a collection of related policies.

```bash
# Create a policy initiative (policy set)
az policy set-definition create \
    --name "TechCorpGovernance" \
    --display-name "TechCorp Governance Initiative" \
    --definitions '[
        {
            "policyDefinitionId": "/providers/Microsoft.Authorization/policyDefinitions/e765b5de-1225-4ba3-bd56-1ac6695af988",
            "parameters": {
                "listOfAllowedLocations": {"value": ["eastus", "eastus2"]}
            }
        },
        {
            "policyDefinitionId": "/providers/Microsoft.Authorization/policyDefinitions/96670d01-0a4d-4649-9c89-2d3abc0a5025",
            "parameters": {
                "tagName": {"value": "Environment"}
            }
        }
    ]'

# Assign the initiative
az policy assignment create \
    --name "TechCorpGovernanceAssignment" \
    --policy-set-definition "TechCorpGovernance" \
    --scope "/subscriptions/$SUBSCRIPTION_ID"
```

---

## 3.2 Configure Resource Locks

### Lock Types

| Lock Type | Effect | Can Delete? | Can Modify? |
|-----------|--------|-------------|-------------|
| **CanNotDelete** | Prevent deletion | ❌ No | ✅ Yes |
| **ReadOnly** | Prevent any changes | ❌ No | ❌ No |

> **📝 Exam Tip**: Locks are inherited! A lock on a resource group applies to all resources within it.

### 🔧 Hands-On: Applying Resource Locks

```bash
# Apply CanNotDelete lock to a resource group
az lock create \
    --name "PreventDeletion" \
    --lock-type CanNotDelete \
    --resource-group "TechCorp-Prod-RG" \
    --notes "Prevent accidental deletion of production resources"

# Apply ReadOnly lock to a specific resource
az lock create \
    --name "ReadOnlyLock" \
    --lock-type ReadOnly \
    --resource-group "TechCorp-Prod-RG" \
    --resource-type "Microsoft.Storage/storageAccounts" \
    --resource "prodstorageaccount"

# List all locks
az lock list --resource-group "TechCorp-Prod-RG" --output table

# Delete a lock (required before deleting locked resource)
az lock delete --name "PreventDeletion" --resource-group "TechCorp-Prod-RG"
```

```powershell
# Create a CanNotDelete lock
New-AzResourceLock `
    -LockName "PreventDeletion" `
    -LockLevel CanNotDelete `
    -ResourceGroupName "TechCorp-Prod-RG" `
    -LockNotes "Prevent accidental deletion"

# Create a ReadOnly lock on a resource
New-AzResourceLock `
    -LockName "ReadOnlyLock" `
    -LockLevel ReadOnly `
    -ResourceGroupName "TechCorp-Prod-RG" `
    -ResourceType "Microsoft.Storage/storageAccounts" `
    -ResourceName "prodstorageaccount"

# List locks
Get-AzResourceLock -ResourceGroupName "TechCorp-Prod-RG"

# Remove a lock
Remove-AzResourceLock -LockName "PreventDeletion" -ResourceGroupName "TechCorp-Prod-RG"
```

> **📝 Exam Question Pattern**: "An admin cannot modify a storage account even with Owner role. What is the likely cause?"
> 
> **Answer**: A ReadOnly resource lock is applied to the resource or its parent scope.

---

## 3.3 Apply and Manage Tags on Resources

### Tagging Best Practices

| Tag Name | Purpose | Example Values |
|----------|---------|----------------|
| Environment | Identify environment | Production, Development, Test |
| Owner | Resource owner | john.doe@techcorp.com |
| CostCenter | Cost allocation | CC-1234 |
| Project | Project name | TechCorp-WebApp |
| Department | Business unit | Engineering, Marketing |

### 🔧 Hands-On: Managing Tags

```bash
# Add tags to a resource group
az group update \
    --name "TechCorp-Prod-RG" \
    --tags Environment=Production Owner=admin@techcorp.com CostCenter=CC-001

# Add tags to a resource
az resource tag \
    --tags Environment=Production Project=WebApp \
    --ids "/subscriptions/$SUBSCRIPTION_ID/resourceGroups/TechCorp-Prod-RG/providers/Microsoft.Storage/storageAccounts/prodstorageaccount"

# Add a tag without removing existing tags
az resource update \
    --ids "/subscriptions/$SUBSCRIPTION_ID/resourceGroups/TechCorp-Prod-RG/providers/Microsoft.Storage/storageAccounts/prodstorageaccount" \
    --set tags.Department=IT

# List resources by tag
az resource list --tag Environment=Production --output table

# Remove all tags
az resource tag --tags --ids "<resource-id>"
```

```powershell
# Get current tags
$Resource = Get-AzResource -Name "prodstorageaccount" -ResourceGroupName "TechCorp-Prod-RG"
$Resource.Tags

# Set tags (replaces existing)
$Tags = @{
    "Environment" = "Production"
    "Owner" = "admin@techcorp.com"
    "CostCenter" = "CC-001"
}
Set-AzResource -ResourceId $Resource.Id -Tag $Tags -Force

# Merge new tags with existing
$ExistingTags = (Get-AzResource -ResourceId $Resource.Id).Tags
$ExistingTags["Department"] = "IT"
Set-AzResource -ResourceId $Resource.Id -Tag $ExistingTags -Force

# Find resources by tag
Get-AzResource -Tag @{"Environment"="Production"}
```

---

## 3.4 Manage Resource Groups

### Resource Group Concepts

- Resources can only exist in **one** resource group
- Resource groups can contain resources from **different regions**
- Deleting a resource group deletes **all resources** within it
- Resource groups have their own **location** (for metadata storage)

### 🔧 Hands-On: Managing Resource Groups

```bash
# Create resource groups for TechCorp
az group create --name "TechCorp-Prod-RG" --location "eastus" --tags Environment=Production
az group create --name "TechCorp-Dev-RG" --location "eastus" --tags Environment=Development
az group create --name "TechCorp-Test-RG" --location "eastus" --tags Environment=Test

# List all resource groups
az group list --output table

# Show details of a resource group
az group show --name "TechCorp-Prod-RG"

# List resources in a resource group
az resource list --resource-group "TechCorp-Prod-RG" --output table

# Move resource to another resource group
az resource move \
    --ids "/subscriptions/$SUBSCRIPTION_ID/resourceGroups/TechCorp-Dev-RG/providers/Microsoft.Storage/storageAccounts/devstorageaccount" \
    --destination-group "TechCorp-Prod-RG"

# Delete a resource group (and all resources within)
az group delete --name "TechCorp-Test-RG" --yes --no-wait
```

```powershell
# Create resource group
New-AzResourceGroup `
    -Name "TechCorp-Prod-RG" `
    -Location "eastus" `
    -Tag @{Environment="Production"}

# Get resource group
Get-AzResourceGroup -Name "TechCorp-Prod-RG"

# Move resources between resource groups
$Resource = Get-AzResource -ResourceName "devstorageaccount" -ResourceGroupName "TechCorp-Dev-RG"
Move-AzResource -DestinationResourceGroupName "TechCorp-Prod-RG" -ResourceId $Resource.Id

# Delete resource group
Remove-AzResourceGroup -Name "TechCorp-Test-RG" -Force
```

---

## 3.5 Manage Subscriptions

### Subscription Types

| Subscription Type | Description | Use Case |
|-------------------|-------------|----------|
| Free | $200 credit for 30 days | Learning/Testing |
| Pay-As-You-Go | Pay for what you use | Small projects |
| Enterprise Agreement | Prepaid, discounted | Large organizations |
| CSP | Cloud Solution Provider | Managed services |
| Dev/Test | Discounted for dev/test | Development workloads |

### 🔧 Hands-On: Managing Subscriptions

```bash
# List all subscriptions
az account list --output table

# Get current subscription
az account show

# Switch subscription context
az account set --subscription "Development-Subscription"

# Get subscription details
az account show --subscription "Development-Subscription"
```

```powershell
# List all subscriptions
Get-AzSubscription

# Set subscription context
Set-AzContext -SubscriptionName "Development-Subscription"

# Get current context
Get-AzContext
```

---

## 3.6 Manage Costs Using Alerts, Budgets, and Azure Advisor

### Azure Cost Management Components

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      COST MANAGEMENT COMPONENTS                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌───────────────┐    ┌───────────────┐    ┌───────────────┐              │
│   │   Budgets     │    │    Alerts     │    │ Azure Advisor │              │
│   │               │    │               │    │               │              │
│   │ • Set limits  │    │ • Email       │    │ • Cost        │              │
│   │ • Monthly     │    │ • Action      │    │   recommendations│           │
│   │ • Quarterly   │    │   Groups      │    │ • Right-sizing │              │
│   │ • Annual      │    │ • Logic Apps  │    │ • Reservations │              │
│   └───────────────┘    └───────────────┘    └───────────────┘              │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 🔧 Hands-On: Creating Budgets and Alerts

```bash
# Create a budget (using Azure Portal is recommended for complex budgets)
# Budgets are typically created via portal or ARM templates

# Get Azure Advisor recommendations
az advisor recommendation list --output table

# Filter for cost recommendations
az advisor recommendation list --category Cost --output table
```

```powershell
# Create a budget
$BudgetParams = @{
    Name = "Monthly-Prod-Budget"
    ResourceGroupName = "TechCorp-Prod-RG"
    Amount = 1000
    Category = "Cost"
    TimeGrain = "Monthly"
    StartDate = (Get-Date).ToString("yyyy-MM-01")
    EndDate = (Get-Date).AddYears(1).ToString("yyyy-MM-01")
}
# Note: Full budget creation requires Cost Management API

# Get Advisor recommendations
Get-AzAdvisorRecommendation | Where-Object {$_.Category -eq "Cost"}
```

**Portal Steps for Creating a Budget**:
1. Go to **Cost Management + Billing** → **Cost Management** → **Budgets**
2. Click **+ Add**
3. Configure:
   - Name: `Monthly-Prod-Budget`
   - Reset period: Monthly
   - Budget amount: $1000
4. Add Alert conditions:
   - At 80% of budget: Email notification
   - At 100% of budget: Email + Action Group
5. Save

---

## 3.7 Configure Management Groups

### Management Group Hierarchy

Management groups provide a level of scope above subscriptions for organizing resources and applying governance.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    MANAGEMENT GROUP HIERARCHY                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                        ┌─────────────────────┐                               │
│                        │  Root Management    │  ◄── Tenant Root Group       │
│                        │      Group          │                               │
│                        └──────────┬──────────┘                               │
│                                   │                                          │
│               ┌───────────────────┼───────────────────┐                     │
│               │                   │                   │                     │
│               ▼                   ▼                   ▼                     │
│      ┌──────────────┐    ┌──────────────┐    ┌──────────────┐              │
│      │     IT       │    │    Sales     │    │  Marketing   │              │
│      │  Mgmt Group  │    │  Mgmt Group  │    │  Mgmt Group  │              │
│      └──────┬───────┘    └──────┬───────┘    └──────────────┘              │
│             │                   │                                           │
│      ┌──────┴──────┐           ▼                                           │
│      │             │     ┌──────────┐                                       │
│      ▼             ▼     │Sales Sub │                                       │
│ ┌────────┐   ┌────────┐  └──────────┘                                       │
│ │Prod Sub│   │ Dev Sub│                                                     │
│ └────────┘   └────────┘                                                     │
│                                                                              │
│   Key Benefits:                                                              │
│   • Apply policies at management group level                                 │
│   • Inherit RBAC roles across subscriptions                                  │
│   • Organize subscriptions by business unit                                  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 🔧 Hands-On: Creating Management Groups

```bash
# Create a management group
az account management-group create \
    --name "TechCorp-IT" \
    --display-name "TechCorp IT Department"

# Create child management group
az account management-group create \
    --name "TechCorp-IT-Prod" \
    --display-name "TechCorp IT Production" \
    --parent "TechCorp-IT"

# Move subscription to management group
az account management-group subscription add \
    --name "TechCorp-IT-Prod" \
    --subscription "$SUBSCRIPTION_ID"

# List management groups
az account management-group list --output table

# Show hierarchy
az account management-group show --name "TechCorp-IT" --expand --recurse
```

```powershell
# Create management group
New-AzManagementGroup -GroupId "TechCorp-IT" -DisplayName "TechCorp IT Department"

# Create child management group
New-AzManagementGroup `
    -GroupId "TechCorp-IT-Prod" `
    -DisplayName "TechCorp IT Production" `
    -ParentId "/providers/Microsoft.Management/managementGroups/TechCorp-IT"

# Move subscription to management group
New-AzManagementGroupSubscription `
    -GroupId "TechCorp-IT-Prod" `
    -SubscriptionId $SubscriptionId

# Get management groups
Get-AzManagementGroup
```

---

## 📝 Practice Questions

### Question 1
**A company needs to ensure that all Azure resources in a subscription are deployed only to the East US and West US regions. What should you configure?**

A) Resource locks  
B) Azure RBAC  
C) Azure Policy  
D) Management groups

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Azure Policy**

Explanation: Azure Policy with the "Allowed locations" built-in policy is the correct solution to restrict where resources can be deployed.

</details>

---

### Question 2
**You need to grant a user the ability to manage virtual machines in a resource group, but not manage the virtual network. Which role should you assign?**

A) Owner  
B) Contributor  
C) Virtual Machine Contributor  
D) Virtual Machine User Login

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Virtual Machine Contributor**

Explanation: Virtual Machine Contributor allows managing VMs but not the virtual network or storage account they're connected to.

</details>

---

### Question 3
**A user with the Contributor role at the subscription level cannot delete a storage account. What is the most likely cause?**

A) The user needs Owner role  
B) A CanNotDelete lock is applied  
C) The storage account is in a different subscription  
D) The user is not a Global Administrator

<details>
<summary>Click to reveal answer</summary>

**Answer: B) A CanNotDelete lock is applied**

Explanation: Resource locks override RBAC permissions. A Contributor has delete permissions, but a CanNotDelete lock prevents deletion regardless of role.

</details>

---

### Question 4
**You need to automatically populate a group with all users from the Sales department. What should you create?**

A) Security group with assigned membership  
B) Security group with dynamic membership  
C) Microsoft 365 group with assigned membership  
D) Distribution group

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Security group with dynamic membership**

Explanation: Dynamic membership uses rules to automatically add/remove users based on attributes like department. Rule: `(user.department -eq "Sales")`

</details>

---

### Question 5
**An external partner needs access to a specific Azure storage account. They should be able to view and download blobs. What is the MINIMUM required configuration?**

A) Create a cloud identity for the partner  
B) Invite the partner as a guest user and assign Storage Blob Data Reader role  
C) Give the partner Owner access to the subscription  
D) Share the storage account access keys

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Invite the partner as a guest user and assign Storage Blob Data Reader role**

Explanation: B2B guest users with appropriate RBAC roles follow the principle of least privilege. Storage Blob Data Reader provides read-only access to blob data.

</details>

---

## 🔗 Additional Resources

| Resource | Description | Link |
|----------|-------------|------|
| Microsoft Entra ID Documentation | Official documentation | [Link](https://learn.microsoft.com/en-us/entra/identity/) |
| Azure RBAC Documentation | Complete RBAC guide | [Link](https://learn.microsoft.com/en-us/azure/role-based-access-control/) |
| Azure Policy Documentation | Policy implementation guide | [Link](https://learn.microsoft.com/en-us/azure/governance/policy/) |
| Management Groups Documentation | Hierarchy setup | [Link](https://learn.microsoft.com/en-us/azure/governance/management-groups/) |
| Azure Cost Management | Cost optimization | [Link](https://learn.microsoft.com/en-us/azure/cost-management-billing/) |

---

## ✅ Module Checklist

Before moving to the next module, ensure you can:

- [ ] Create and manage users in Microsoft Entra ID
- [ ] Create security groups with dynamic membership
- [ ] Configure SSPR authentication methods
- [ ] Invite and manage guest users
- [ ] Assign RBAC roles at different scopes
- [ ] Interpret effective access for users
- [ ] Create and assign Azure Policy
- [ ] Apply resource locks
- [ ] Manage tags on resources
- [ ] Create and organize management groups
- [ ] Configure budgets and cost alerts

---

**Next Module**: [Module 2: Implement and Manage Storage](02-implement-and-manage-storage.md) →
