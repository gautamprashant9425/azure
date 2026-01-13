# Module 2: Implement and Manage Storage (15-20%)

## 📋 Module Overview

This module covers Azure Storage services - the backbone of data storage in Azure. You'll learn to configure storage accounts, manage access, and work with different storage types.

| Topic | Weightage | Importance |
|-------|-----------|------------|
| Configure Access to Storage | High | ⭐⭐⭐⭐⭐ |
| Configure and Manage Storage Accounts | High | ⭐⭐⭐⭐⭐ |
| Configure Azure Files and Blob Storage | High | ⭐⭐⭐⭐ |

---

## 🎯 Learning Objectives

By the end of this module, you will be able to:
- Create and configure storage accounts
- Configure storage redundancy options
- Manage access using SAS tokens, access keys, and Microsoft Entra ID
- Configure Azure Blob Storage with tiers and lifecycle management
- Set up Azure Files and file shares
- Use Azure Storage Explorer and AzCopy

---

## 🏗️ Project Context: Setting Up TechCorp's Storage Infrastructure

**Scenario**: Now that TechCorp's identity foundation is in place, we need to set up storage for our application. We'll create storage accounts for different purposes - application data, file shares, and backups.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TECHCORP STORAGE ARCHITECTURE                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌────────────────────────────────────────────────────────────────────┐    │
│   │                    Storage Account (techcorpprod)                   │    │
│   │                                                                     │    │
│   │   ┌───────────────┐  ┌───────────────┐  ┌───────────────┐          │    │
│   │   │  Blob Storage │  │  File Shares  │  │    Queues     │          │    │
│   │   │               │  │               │  │               │          │    │
│   │   │ • app-data    │  │ • shared-docs │  │ • task-queue  │          │    │
│   │   │ • backups     │  │ • user-home   │  │ • notifications│         │    │
│   │   │ • media       │  │               │  │               │          │    │
│   │   │ • logs        │  │               │  │               │          │    │
│   │   └───────────────┘  └───────────────┘  └───────────────┘          │    │
│   │                                                                     │    │
│   │   ┌───────────────┐                                                 │    │
│   │   │    Tables     │                                                 │    │
│   │   │               │                                                 │    │
│   │   │ • audit-logs  │                                                 │    │
│   │   │ • app-config  │                                                 │    │
│   │   └───────────────┘                                                 │    │
│   │                                                                     │    │
│   └────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│   Access Methods:                                                            │
│   • Storage Access Keys (Full access)                                        │
│   • Shared Access Signatures (Limited, time-bound access)                   │
│   • Microsoft Entra ID + RBAC (Identity-based access)                        │
│   • Private Endpoints (Network-level security)                               │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

# Part 1: Configure and Manage Storage Accounts

## 1.1 Understanding Azure Storage Services

### Azure Storage Services Overview

| Service | Purpose | Use Cases |
|---------|---------|-----------|
| **Blob Storage** | Object storage for unstructured data | Images, videos, backups, logs |
| **Azure Files** | Fully managed file shares | Lift-and-shift, shared storage |
| **Queue Storage** | Message queuing | Async communication between apps |
| **Table Storage** | NoSQL key-value store | App data, metadata |
| **Azure Disks** | Block-level storage for VMs | VM OS and data disks |

### Storage Account Types

| Account Type | Supported Services | Performance Tiers | Use Case |
|--------------|-------------------|-------------------|----------|
| **Standard general-purpose v2** | Blob, File, Queue, Table | Standard (HDD) | Most scenarios |
| **Premium block blobs** | Blob (block blobs only) | Premium (SSD) | High transaction rates |
| **Premium file shares** | File only | Premium (SSD) | Enterprise file shares |
| **Premium page blobs** | Blob (page blobs only) | Premium (SSD) | VM disks |

> **📝 Exam Tip**: Standard general-purpose v2 is the recommended account type for most scenarios. Premium accounts are for specific high-performance needs.

---

## 1.2 Create and Configure Storage Accounts

### Storage Account Naming Rules

- **Length**: 3-24 characters
- **Characters**: Lowercase letters and numbers only
- **Uniqueness**: Must be globally unique across Azure
- **Example**: `techcorpprod2024`

### 🔧 Hands-On: Creating Storage Accounts for TechCorp

```bash
# Set variables
RESOURCE_GROUP="TechCorp-Prod-RG"
LOCATION="eastus"
STORAGE_ACCOUNT="techcorpprod$(date +%s)"  # Ensures unique name

# Create a standard storage account
az storage account create \
    --name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --location $LOCATION \
    --sku Standard_LRS \
    --kind StorageV2 \
    --access-tier Hot \
    --min-tls-version TLS1_2 \
    --allow-blob-public-access false \
    --tags Environment=Production Project=TechCorp

# Verify creation
az storage account show \
    --name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --query "{Name:name, Location:location, Sku:sku.name, Kind:kind}"

# List all storage accounts
az storage account list --resource-group $RESOURCE_GROUP --output table
```

```powershell
# Set variables
$ResourceGroup = "TechCorp-Prod-RG"
$Location = "eastus"
$StorageAccount = "techcorpprod" + (Get-Date -Format "yyyyMMddHHmm")

# Create storage account
New-AzStorageAccount `
    -ResourceGroupName $ResourceGroup `
    -Name $StorageAccount `
    -Location $Location `
    -SkuName Standard_LRS `
    -Kind StorageV2 `
    -AccessTier Hot `
    -MinimumTlsVersion TLS1_2 `
    -AllowBlobPublicAccess $false `
    -Tag @{Environment="Production"; Project="TechCorp"}

# Get storage account details
Get-AzStorageAccount -ResourceGroupName $ResourceGroup -Name $StorageAccount
```

### Storage Account Properties

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    STORAGE ACCOUNT CONFIGURATION                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   Performance Tiers              Access Tiers (Blob only)                   │
│   ┌──────────────────────────┐   ┌──────────────────────────┐               │
│   │ Standard                 │   │ Hot      - Frequent access│               │
│   │ • HDD-based             │   │          - Higher storage cost│           │
│   │ • Lower cost            │   │          - Lower access cost│             │
│   │ • Most workloads        │   │                            │              │
│   ├──────────────────────────┤   │ Cool     - Infrequent access│            │
│   │ Premium                  │   │          - Min 30-day storage│           │
│   │ • SSD-based             │   │          - Lower storage cost│            │
│   │ • Low latency           │   │          - Higher access cost│            │
│   │ • High IOPS             │   │                            │              │
│   └──────────────────────────┘   │ Cold     - Rarely accessed│              │
│                                   │          - Min 90-day storage│           │
│                                   │          - Lower storage cost│           │
│                                   │                            │              │
│                                   │ Archive - Long-term storage│             │
│                                   │          - Min 180-day│                  │
│                                   │          - Lowest storage cost│          │
│                                   │          - Rehydration needed│           │
│                                   └──────────────────────────┘               │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 1.3 Configure Azure Storage Redundancy

### Redundancy Options

| Option | Description | Copies | Regions | Durability |
|--------|-------------|--------|---------|------------|
| **LRS** | Locally Redundant Storage | 3 | 1 | 99.999999999% (11 9s) |
| **ZRS** | Zone-Redundant Storage | 3 | 1 (3 zones) | 99.9999999999% (12 9s) |
| **GRS** | Geo-Redundant Storage | 6 | 2 | 99.99999999999999% (16 9s) |
| **GZRS** | Geo-Zone-Redundant Storage | 6 | 2 (3 zones in primary) | 99.99999999999999% (16 9s) |
| **RA-GRS** | Read-Access GRS | 6 | 2 | + Read access in secondary |
| **RA-GZRS** | Read-Access GZRS | 6 | 2 | + Read access in secondary |

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        STORAGE REDUNDANCY OPTIONS                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   LRS (Locally Redundant)              ZRS (Zone Redundant)                 │
│   ┌─────────────────────────┐          ┌─────────────────────────┐          │
│   │   Single Data Center    │          │    Primary Region       │          │
│   │   ┌───┐ ┌───┐ ┌───┐    │          │  ┌───────────────────┐  │          │
│   │   │ 1 │ │ 2 │ │ 3 │    │          │  │Zone1│Zone2│Zone3│  │          │
│   │   └───┘ └───┘ └───┘    │          │  │ ┌─┐ │ ┌─┐ │ ┌─┐ │  │          │
│   │   3 copies, 1 location  │          │  │ │1│ │ │2│ │ │3│ │  │          │
│   └─────────────────────────┘          │  │ └─┘ │ └─┘ │ └─┘ │  │          │
│                                         │  └───────────────────┘  │          │
│   GRS (Geo-Redundant)                  └─────────────────────────┘          │
│   ┌────────────────────────────────────────────────────────┐                │
│   │  Primary Region         Secondary Region               │                │
│   │  ┌───────────────┐     ┌───────────────┐               │                │
│   │  │┌───┐┌───┐┌───┐│ ──► │┌───┐┌───┐┌───┐│ (Async)      │                │
│   │  ││ 1 ││ 2 ││ 3 ││     ││ 4 ││ 5 ││ 6 ││               │                │
│   │  │└───┘└───┘└───┘│     │└───┘└───┘└───┘│               │                │
│   │  └───────────────┘     └───────────────┘               │                │
│   │  6 copies, 2 regions                                   │                │
│   └────────────────────────────────────────────────────────┘                │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 🔧 Hands-On: Changing Redundancy

```bash
# Change redundancy to GRS
az storage account update \
    --name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --sku Standard_GRS

# Change to ZRS (only if account supports it)
az storage account update \
    --name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --sku Standard_ZRS
```

```powershell
# Update storage account redundancy
Set-AzStorageAccount `
    -ResourceGroupName $ResourceGroup `
    -Name $StorageAccount `
    -SkuName Standard_GRS
```

> **📝 Exam Question Pattern**: "A company requires read access to data in a secondary region for disaster recovery. What redundancy option should you choose?"
> 
> **Answer**: RA-GRS (Read-Access Geo-Redundant Storage) or RA-GZRS

---

## 1.4 Configure Object Replication

Object replication asynchronously copies block blobs between storage accounts.

### Use Cases
- **Minimize latency**: Keep data close to users
- **Increase efficiency**: Process data in different regions
- **Data distribution**: Share data across regions
- **Cost optimization**: Move data to cheaper regions

### 🔧 Hands-On: Configuring Object Replication

```bash
# Create destination storage account
DEST_STORAGE="techcorpdest$(date +%s)"
az storage account create \
    --name $DEST_STORAGE \
    --resource-group $RESOURCE_GROUP \
    --location "westus2" \
    --sku Standard_LRS

# Enable versioning (required for replication)
az storage account blob-service-properties update \
    --account-name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --enable-versioning true

az storage account blob-service-properties update \
    --account-name $DEST_STORAGE \
    --resource-group $RESOURCE_GROUP \
    --enable-versioning true

# Enable change feed (required for replication)
az storage account blob-service-properties update \
    --account-name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --enable-change-feed true
```

---

## 1.5 Configure Storage Account Encryption

### Encryption Options

| Feature | Description | Default |
|---------|-------------|---------|
| **Service-Side Encryption (SSE)** | Automatic encryption at rest | Always enabled |
| **Microsoft-managed keys** | Microsoft manages encryption keys | Default |
| **Customer-managed keys** | You manage keys in Key Vault | Optional |
| **Infrastructure encryption** | Double encryption | Optional |

```bash
# Enable infrastructure encryption (double encryption)
# Must be set at account creation
az storage account create \
    --name "techcorpsecure$(date +%s)" \
    --resource-group $RESOURCE_GROUP \
    --location $LOCATION \
    --sku Standard_LRS \
    --kind StorageV2 \
    --require-infrastructure-encryption true
```

---

## 1.6 Manage Data Using Azure Storage Explorer and AzCopy

### Azure Storage Explorer

A standalone desktop application for managing Azure Storage.

**Key Features**:
- Browse and manage blobs, files, queues, and tables
- Connect with Microsoft Entra ID, SAS, or access keys
- Upload/download files with drag-and-drop
- Manage access policies

### AzCopy

A command-line tool for high-performance data transfer.

### 🔧 Hands-On: Using AzCopy

```bash
# Download and install AzCopy (macOS)
brew install azcopy

# Login to AzCopy
azcopy login

# Alternative: Use SAS token (no login required)
# Get storage account key
ACCOUNT_KEY=$(az storage account keys list \
    --account-name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --query "[0].value" -o tsv)

# Create a container
az storage container create \
    --name "app-data" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY

# Upload a single file
azcopy copy "./myfile.txt" \
    "https://$STORAGE_ACCOUNT.blob.core.windows.net/app-data/myfile.txt" \
    --account-key $ACCOUNT_KEY

# Upload a directory
azcopy copy "./mydata/*" \
    "https://$STORAGE_ACCOUNT.blob.core.windows.net/app-data/" \
    --recursive \
    --account-key $ACCOUNT_KEY

# Download files
azcopy copy \
    "https://$STORAGE_ACCOUNT.blob.core.windows.net/app-data/*" \
    "./downloads/" \
    --recursive \
    --account-key $ACCOUNT_KEY

# Sync directories (only copies new/modified files)
azcopy sync "./local-folder" \
    "https://$STORAGE_ACCOUNT.blob.core.windows.net/app-data" \
    --account-key $ACCOUNT_KEY

# Copy between storage accounts
azcopy copy \
    "https://source.blob.core.windows.net/container/*" \
    "https://dest.blob.core.windows.net/container/" \
    --recursive
```

```powershell
# Get storage context
$Context = (Get-AzStorageAccount -ResourceGroupName $ResourceGroup -Name $StorageAccount).Context

# Create container
New-AzStorageContainer -Name "app-data" -Context $Context

# Upload file
Set-AzStorageBlobContent `
    -Container "app-data" `
    -File ".\myfile.txt" `
    -Blob "myfile.txt" `
    -Context $Context

# Download file
Get-AzStorageBlobContent `
    -Container "app-data" `
    -Blob "myfile.txt" `
    -Destination ".\downloads\" `
    -Context $Context
```

---

# Part 2: Configure Access to Storage

## 2.1 Manage Access Keys

### Storage Account Keys

Each storage account has two 512-bit access keys that provide full access to the storage account.

> **⚠️ Security Warning**: Access keys provide full access. Treat them like passwords!

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        ACCESS KEY ROTATION                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   Why Two Keys?                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                                                                      │   │
│   │   Step 1: Update apps to use Key 2                                  │   │
│   │   Step 2: Regenerate Key 1                                          │   │
│   │   Step 3: Update apps to use new Key 1                              │   │
│   │   Step 4: Regenerate Key 2                                          │   │
│   │                                                                      │   │
│   │   This allows key rotation without downtime!                        │   │
│   │                                                                      │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 🔧 Hands-On: Managing Access Keys

```bash
# List access keys
az storage account keys list \
    --account-name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --output table

# Regenerate key1
az storage account keys renew \
    --account-name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --key key1

# Regenerate key2
az storage account keys renew \
    --account-name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --key key2
```

```powershell
# Get access keys
Get-AzStorageAccountKey -ResourceGroupName $ResourceGroup -Name $StorageAccount

# Regenerate key
New-AzStorageAccountKey `
    -ResourceGroupName $ResourceGroup `
    -Name $StorageAccount `
    -KeyName key1
```

---

## 2.2 Create and Use Shared Access Signatures (SAS)

### SAS Types

| SAS Type | Description | Use Case |
|----------|-------------|----------|
| **Account SAS** | Access to multiple services | Broad access to storage account |
| **Service SAS** | Access to single service | Access to specific container/share |
| **User Delegation SAS** | Secured with Microsoft Entra ID | Most secure option |

### SAS Components

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        SAS TOKEN COMPONENTS                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   https://techcorpprod.blob.core.windows.net/container/blob.txt             │
│   ?sv=2022-11-02                     ← API version                          │
│   &ss=b                              ← Services (b=blob, f=file, q=queue)   │
│   &srt=sco                           ← Resource types                        │
│   &sp=rwdlacup                       ← Permissions                          │
│   &se=2024-12-31T23:59:59Z           ← Expiry time                         │
│   &st=2024-01-01T00:00:00Z           ← Start time                          │
│   &spr=https                         ← Protocol                             │
│   &sig=signature_here                ← Signature                            │
│                                                                              │
│   Permissions:                                                               │
│   r=Read, w=Write, d=Delete, l=List, a=Add, c=Create, u=Update, p=Process  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 🔧 Hands-On: Creating SAS Tokens

```bash
# Create account SAS
EXPIRY=$(date -u -v+1d '+%Y-%m-%dT%H:%MZ')  # 1 day from now

az storage account generate-sas \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY \
    --expiry $EXPIRY \
    --permissions rwdlacup \
    --resource-types sco \
    --services bfqt \
    --https-only

# Create container SAS (Service SAS)
az storage container generate-sas \
    --name "app-data" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY \
    --expiry $EXPIRY \
    --permissions rwdl \
    --https-only

# Create blob SAS
az storage blob generate-sas \
    --account-name $STORAGE_ACCOUNT \
    --container-name "app-data" \
    --name "myfile.txt" \
    --account-key $ACCOUNT_KEY \
    --expiry $EXPIRY \
    --permissions r \
    --https-only

# Create User Delegation SAS (most secure)
# First, login with Entra ID
az login

# Generate user delegation key
az storage blob generate-sas \
    --account-name $STORAGE_ACCOUNT \
    --container-name "app-data" \
    --name "myfile.txt" \
    --auth-mode login \
    --as-user \
    --expiry $EXPIRY \
    --permissions r
```

```powershell
# Generate Account SAS
$Context = (Get-AzStorageAccount -ResourceGroupName $ResourceGroup -Name $StorageAccount).Context
$StartTime = Get-Date
$ExpiryTime = $StartTime.AddDays(1)

$SasToken = New-AzStorageAccountSASToken `
    -Context $Context `
    -Service Blob,File,Table,Queue `
    -ResourceType Service,Container,Object `
    -Permission "rwdlacup" `
    -StartTime $StartTime `
    -ExpiryTime $ExpiryTime `
    -Protocol HttpsOnly

# Generate Container SAS
$ContainerSas = New-AzStorageContainerSASToken `
    -Context $Context `
    -Name "app-data" `
    -Permission rwdl `
    -StartTime $StartTime `
    -ExpiryTime $ExpiryTime

# Generate Blob SAS
$BlobSas = New-AzStorageBlobSASToken `
    -Context $Context `
    -Container "app-data" `
    -Blob "myfile.txt" `
    -Permission r `
    -StartTime $StartTime `
    -ExpiryTime $ExpiryTime
```

---

## 2.3 Configure Stored Access Policies

Stored access policies provide an additional level of control over service-level SAS tokens.

### Benefits
- Modify SAS parameters after issuing
- Revoke SAS without regenerating keys
- Central management of SAS permissions

### 🔧 Hands-On: Creating Stored Access Policies

```bash
# Create a stored access policy
az storage container policy create \
    --container-name "app-data" \
    --name "ReadOnlyPolicy" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY \
    --expiry "2024-12-31T23:59:59Z" \
    --permissions r

# Generate SAS using the stored access policy
az storage container generate-sas \
    --name "app-data" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY \
    --policy-name "ReadOnlyPolicy"

# List stored access policies
az storage container policy list \
    --container-name "app-data" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY

# Update a stored access policy (this invalidates SAS tokens using it)
az storage container policy update \
    --container-name "app-data" \
    --name "ReadOnlyPolicy" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY \
    --permissions rl  # Added list permission

# Delete a stored access policy (revokes all SAS tokens using it)
az storage container policy delete \
    --container-name "app-data" \
    --name "ReadOnlyPolicy" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY
```

```powershell
# Create stored access policy
New-AzStorageContainerStoredAccessPolicy `
    -Container "app-data" `
    -Policy "ReadOnlyPolicy" `
    -Context $Context `
    -Permission r `
    -ExpiryTime (Get-Date).AddYears(1)

# Generate SAS with policy
New-AzStorageContainerSASToken `
    -Context $Context `
    -Name "app-data" `
    -Policy "ReadOnlyPolicy"

# Remove policy (revokes all SAS using it)
Remove-AzStorageContainerStoredAccessPolicy `
    -Container "app-data" `
    -Policy "ReadOnlyPolicy" `
    -Context $Context
```

---

## 2.4 Configure Azure Storage Firewalls and Virtual Networks

### Network Security Options

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    STORAGE NETWORK SECURITY                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                        Storage Account                               │   │
│   │                                                                      │   │
│   │   Network Access Options:                                            │   │
│   │                                                                      │   │
│   │   1. Public: All Networks ────────────► Open to internet            │   │
│   │                                                                      │   │
│   │   2. Public: Selected Networks ──────► Specific VNets/IPs only     │   │
│   │      • Virtual Network rules                                        │   │
│   │      • IP address rules                                             │   │
│   │      • Exceptions for Azure services                                │   │
│   │                                                                      │   │
│   │   3. Disabled ───────────────────────► Private endpoints only       │   │
│   │      • Most secure option                                           │   │
│   │      • Requires private endpoint                                    │   │
│   │                                                                      │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 🔧 Hands-On: Configuring Network Rules

```bash
# Get current network rules
az storage account show \
    --name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --query "networkRuleSet"

# Enable firewall (deny all by default)
az storage account update \
    --name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --default-action Deny

# Add IP address rule (your IP)
MY_IP=$(curl -s ifconfig.me)
az storage account network-rule add \
    --account-name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --ip-address $MY_IP

# Add virtual network rule
az storage account network-rule add \
    --account-name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --vnet-name "TechCorp-VNet" \
    --subnet "App-Subnet"

# Allow Azure services access
az storage account update \
    --name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --bypass AzureServices

# Remove IP rule
az storage account network-rule remove \
    --account-name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --ip-address $MY_IP

# Reset to allow all
az storage account update \
    --name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --default-action Allow
```

```powershell
# Update to deny all traffic
Update-AzStorageAccountNetworkRuleSet `
    -ResourceGroupName $ResourceGroup `
    -Name $StorageAccount `
    -DefaultAction Deny

# Add IP rule
Add-AzStorageAccountNetworkRule `
    -ResourceGroupName $ResourceGroup `
    -Name $StorageAccount `
    -IPAddressOrRange "203.0.113.0/24"

# Add virtual network rule
$Subnet = Get-AzVirtualNetwork -ResourceGroupName $ResourceGroup -Name "TechCorp-VNet" | 
    Get-AzVirtualNetworkSubnetConfig -Name "App-Subnet"

Add-AzStorageAccountNetworkRule `
    -ResourceGroupName $ResourceGroup `
    -Name $StorageAccount `
    -VirtualNetworkResourceId $Subnet.Id

# Allow trusted Azure services
Update-AzStorageAccountNetworkRuleSet `
    -ResourceGroupName $ResourceGroup `
    -Name $StorageAccount `
    -Bypass AzureServices
```

---

## 2.5 Configure Identity-Based Access for Azure Files

Azure Files supports identity-based authentication using:
- Microsoft Entra Domain Services
- On-premises AD DS (with Azure AD Connect)
- Microsoft Entra Kerberos

### 🔧 Hands-On: Setting Up Identity-Based Access

```bash
# Enable identity-based access for Azure Files
az storage account update \
    --name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --enable-files-adds true \
    --domain-name "techcorp.local" \
    --net-bios-domain-name "TECHCORP" \
    --forest-name "techcorp.local" \
    --domain-guid "<domain-guid>" \
    --domain-sid "<domain-sid>" \
    --azure-storage-sid "<azure-storage-sid>"

# For Microsoft Entra Kerberos
az storage account update \
    --name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --enable-files-aadkerb true
```

---

# Part 3: Configure Azure Files and Blob Storage

## 3.1 Create and Configure Blob Storage

### Blob Types

| Blob Type | Description | Use Case |
|-----------|-------------|----------|
| **Block Blobs** | Large objects, optimized for streaming | Files, images, videos |
| **Append Blobs** | Optimized for append operations | Log files |
| **Page Blobs** | Random read/write operations | VM disks |

### 🔧 Hands-On: Working with Blob Storage

```bash
# Create containers
az storage container create \
    --name "app-data" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY

az storage container create \
    --name "backups" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY

az storage container create \
    --name "logs" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY

# Upload blob
az storage blob upload \
    --container-name "app-data" \
    --name "config.json" \
    --file "./config.json" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY

# List blobs
az storage blob list \
    --container-name "app-data" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY \
    --output table

# Download blob
az storage blob download \
    --container-name "app-data" \
    --name "config.json" \
    --file "./downloaded-config.json" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY

# Delete blob
az storage blob delete \
    --container-name "app-data" \
    --name "config.json" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY
```

---

## 3.2 Configure Storage Tiers

### Access Tiers Comparison

| Tier | Storage Cost | Access Cost | Min Duration | Use Case |
|------|--------------|-------------|--------------|----------|
| Hot | Highest | Lowest | None | Frequent access |
| Cool | Medium | Medium | 30 days | Infrequent access |
| Cold | Lower | Higher | 90 days | Rarely accessed |
| Archive | Lowest | Highest | 180 days | Long-term archive |

### 🔧 Hands-On: Managing Blob Tiers

```bash
# Set default access tier for storage account
az storage account update \
    --name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --access-tier Cool

# Upload blob to specific tier
az storage blob upload \
    --container-name "backups" \
    --name "backup-2024.tar.gz" \
    --file "./backup.tar.gz" \
    --tier Archive \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY

# Change blob tier
az storage blob set-tier \
    --container-name "backups" \
    --name "backup-2024.tar.gz" \
    --tier Cool \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY

# Rehydrate from Archive (takes hours)
az storage blob set-tier \
    --container-name "backups" \
    --name "backup-2024.tar.gz" \
    --tier Hot \
    --rehydrate-priority Standard \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY
```

```powershell
# Upload blob to specific tier
Set-AzStorageBlobContent `
    -Container "backups" `
    -File ".\backup.tar.gz" `
    -Blob "backup-2024.tar.gz" `
    -StandardBlobTier Archive `
    -Context $Context

# Change blob tier
$Blob = Get-AzStorageBlob -Container "backups" -Blob "backup-2024.tar.gz" -Context $Context
$Blob.BlobClient.SetAccessTier("Cool")
```

---

## 3.3 Configure Soft Delete for Blobs and Containers

### Soft Delete Features

| Feature | Description | Max Retention |
|---------|-------------|---------------|
| **Blob soft delete** | Recover deleted blobs | 365 days |
| **Container soft delete** | Recover deleted containers | 365 days |
| **Versioning** | Maintain previous versions | Unlimited |

### 🔧 Hands-On: Configuring Soft Delete

```bash
# Enable blob soft delete
az storage account blob-service-properties update \
    --account-name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --enable-delete-retention true \
    --delete-retention-days 30

# Enable container soft delete
az storage account blob-service-properties update \
    --account-name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --enable-container-delete-retention true \
    --container-delete-retention-days 30

# Enable versioning
az storage account blob-service-properties update \
    --account-name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --enable-versioning true

# List deleted blobs
az storage blob list \
    --container-name "app-data" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY \
    --include d  # d = deleted

# Restore deleted blob
az storage blob undelete \
    --container-name "app-data" \
    --name "deleted-file.txt" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY
```

```powershell
# Enable blob soft delete
Enable-AzStorageBlobDeleteRetentionPolicy `
    -ResourceGroupName $ResourceGroup `
    -StorageAccountName $StorageAccount `
    -RetentionDays 30

# Enable container soft delete
Enable-AzStorageContainerDeleteRetentionPolicy `
    -ResourceGroupName $ResourceGroup `
    -StorageAccountName $StorageAccount `
    -RetentionDays 30

# Enable versioning
Update-AzStorageBlobServiceProperty `
    -ResourceGroupName $ResourceGroup `
    -StorageAccountName $StorageAccount `
    -IsVersioningEnabled $true
```

---

## 3.4 Configure Blob Lifecycle Management

Lifecycle management automatically transitions blobs between tiers and deletes old data.

### 🔧 Hands-On: Creating Lifecycle Policies

```bash
# Create lifecycle policy JSON
cat > lifecycle-policy.json << 'EOF'
{
  "rules": [
    {
      "enabled": true,
      "name": "MoveToCooltier",
      "type": "Lifecycle",
      "definition": {
        "actions": {
          "baseBlob": {
            "tierToCool": {
              "daysAfterModificationGreaterThan": 30
            },
            "tierToArchive": {
              "daysAfterModificationGreaterThan": 90
            },
            "delete": {
              "daysAfterModificationGreaterThan": 365
            }
          },
          "snapshot": {
            "delete": {
              "daysAfterCreationGreaterThan": 90
            }
          }
        },
        "filters": {
          "blobTypes": ["blockBlob"],
          "prefixMatch": ["backups/", "logs/"]
        }
      }
    }
  ]
}
EOF

# Apply lifecycle policy
az storage account management-policy create \
    --account-name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --policy @lifecycle-policy.json

# View current policy
az storage account management-policy show \
    --account-name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP
```

```powershell
# Create lifecycle policy
$Action = Add-AzStorageAccountManagementPolicyAction `
    -BaseBlobAction TierToCool `
    -daysAfterModificationGreaterThan 30

$Action = Add-AzStorageAccountManagementPolicyAction `
    -InputObject $Action `
    -BaseBlobAction TierToArchive `
    -daysAfterModificationGreaterThan 90

$Action = Add-AzStorageAccountManagementPolicyAction `
    -InputObject $Action `
    -BaseBlobAction Delete `
    -daysAfterModificationGreaterThan 365

$Filter = New-AzStorageAccountManagementPolicyFilter `
    -PrefixMatch "backups/","logs/" `
    -BlobType blockBlob

$Rule = New-AzStorageAccountManagementPolicyRule `
    -Name "MoveToCooltier" `
    -Action $Action `
    -Filter $Filter

Set-AzStorageAccountManagementPolicy `
    -ResourceGroupName $ResourceGroup `
    -StorageAccountName $StorageAccount `
    -Rule $Rule
```

---

## 3.5 Configure Blob Versioning

Versioning automatically maintains previous versions of blobs.

```bash
# Enable versioning (already done above)
az storage account blob-service-properties update \
    --account-name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --enable-versioning true

# List blob versions
az storage blob list \
    --container-name "app-data" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY \
    --include v  # v = versions
```

---

## 3.6 Create and Configure Azure Files

### Azure Files Overview

| Feature | Description |
|---------|-------------|
| Protocol | SMB 3.0, NFS 4.1 |
| Max File Share Size | 100 TiB |
| Max File Size | 4 TiB |
| IOPS | Up to 100,000 (premium) |

### 🔧 Hands-On: Creating File Shares

```bash
# Create a file share
az storage share create \
    --name "shared-docs" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY \
    --quota 100  # 100 GB

# Create directory in file share
az storage directory create \
    --share-name "shared-docs" \
    --name "finance" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY

# Upload file
az storage file upload \
    --share-name "shared-docs" \
    --source "./report.pdf" \
    --path "finance/report.pdf" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY

# List files
az storage file list \
    --share-name "shared-docs" \
    --path "finance" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY \
    --output table

# Download file
az storage file download \
    --share-name "shared-docs" \
    --path "finance/report.pdf" \
    --dest "./downloaded-report.pdf" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY

# Get connection script for mounting
az storage account show-connection-string \
    --name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP
```

### Mounting Azure Files

**Windows (PowerShell)**:
```powershell
# Mount as network drive
$StorageAccount = "techcorpprod"
$ShareName = "shared-docs"
$StorageKey = "your-storage-key"

$connectTestResult = Test-NetConnection -ComputerName "$StorageAccount.file.core.windows.net" -Port 445
if ($connectTestResult.TcpTestSucceeded) {
    # Mount the drive
    cmd.exe /C "net use Z: \\$StorageAccount.file.core.windows.net\$ShareName /u:Azure\$StorageAccount $StorageKey"
}
```

**Linux/macOS**:
```bash
# Install cifs-utils (Linux)
sudo apt-get install cifs-utils

# Create mount point
sudo mkdir /mnt/shared-docs

# Mount the share
sudo mount -t cifs \
    //$STORAGE_ACCOUNT.file.core.windows.net/shared-docs \
    /mnt/shared-docs \
    -o vers=3.0,username=$STORAGE_ACCOUNT,password=$ACCOUNT_KEY,dir_mode=0777,file_mode=0777
```

---

## 3.7 Configure Snapshots and Soft Delete for Azure Files

### 🔧 Hands-On: File Share Snapshots

```bash
# Create snapshot
az storage share snapshot \
    --name "shared-docs" \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY

# List snapshots
az storage share list \
    --account-name $STORAGE_ACCOUNT \
    --account-key $ACCOUNT_KEY \
    --include-snapshots

# Enable soft delete for file shares
az storage account file-service-properties update \
    --account-name $STORAGE_ACCOUNT \
    --resource-group $RESOURCE_GROUP \
    --enable-delete-retention true \
    --delete-retention-days 14
```

---

## 📝 Practice Questions

### Question 1
**A company needs to store backup files that will be accessed once a year for compliance audits. The data must be retained for 7 years. Which access tier is most cost-effective?**

A) Hot  
B) Cool  
C) Cold  
D) Archive

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Archive**

Explanation: Archive tier has the lowest storage cost and is designed for data that is rarely accessed and stored for long periods. The 180-day minimum retention and high access costs are acceptable for yearly access.

</details>

---

### Question 2
**You need to give a third-party vendor temporary read-only access to a specific blob container for 7 days. What should you use?**

A) Share the storage account access keys  
B) Create a container-level SAS token with read permission and 7-day expiry  
C) Add the vendor as a Guest user and assign Contributor role  
D) Enable anonymous blob access

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Create a container-level SAS token with read permission and 7-day expiry**

Explanation: A SAS token provides granular, time-limited access without sharing keys or requiring user accounts. This follows the principle of least privilege.

</details>

---

### Question 3
**A storage account is configured with "Selected networks" and a specific VNet is added. Users on that VNet still cannot access storage. What is the likely issue?**

A) The service endpoint is not enabled on the subnet  
B) The storage account requires premium tier  
C) Users need Owner role on the storage account  
D) The VNet must be in the same region

<details>
<summary>Click to reveal answer</summary>

**Answer: A) The service endpoint is not enabled on the subnet**

Explanation: When using VNet integration with storage, the Microsoft.Storage service endpoint must be enabled on the subnet. Without this, traffic cannot route to the storage account.

</details>

---

### Question 4
**You want to automatically move blobs older than 30 days to Cool tier and delete blobs older than 365 days. What should you configure?**

A) Azure Policy  
B) Blob versioning  
C) Lifecycle management policy  
D) Object replication

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Lifecycle management policy**

Explanation: Lifecycle management policies automate tier transitions and blob deletion based on conditions like age, last access time, or blob type.

</details>

---

### Question 5
**A SAS token was compromised. How can you immediately revoke all SAS tokens created with that stored access policy without regenerating storage keys?**

A) Delete the storage account  
B) Disable the firewall  
C) Delete or modify the stored access policy  
D) Change the storage account tier

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Delete or modify the stored access policy**

Explanation: SAS tokens linked to a stored access policy become invalid when the policy is deleted or modified. This is a key benefit of using stored access policies.

</details>

---

## 🔗 Additional Resources

| Resource | Description | Link |
|----------|-------------|------|
| Azure Storage Documentation | Complete storage guide | [Link](https://learn.microsoft.com/en-us/azure/storage/) |
| Azure Blob Storage | Blob storage deep dive | [Link](https://learn.microsoft.com/en-us/azure/storage/blobs/) |
| Azure Files | File share documentation | [Link](https://learn.microsoft.com/en-us/azure/storage/files/) |
| AzCopy Documentation | Data transfer tool | [Link](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10) |
| Storage Security | Security best practices | [Link](https://learn.microsoft.com/en-us/azure/storage/common/storage-security-guide) |

---

## ✅ Module Checklist

Before moving to the next module, ensure you can:

- [ ] Create and configure storage accounts
- [ ] Choose appropriate redundancy options
- [ ] Manage storage access keys securely
- [ ] Create and use SAS tokens
- [ ] Configure stored access policies
- [ ] Set up storage firewalls and virtual networks
- [ ] Create and manage blob containers
- [ ] Configure access tiers and lifecycle policies
- [ ] Enable soft delete and versioning
- [ ] Create and mount Azure file shares
- [ ] Use AzCopy for data transfer

---

**Next Module**: [Module 3: Deploy and Manage Azure Compute Resources](03-deploy-and-manage-compute-resources.md) →
