# Module 3: Deploy and Manage Azure Compute Resources (20-25%)

## 📋 Module Overview

This is one of the most heavily weighted modules in the AZ-104 exam. You'll learn to deploy and manage virtual machines, containers, and App Service - the core compute offerings in Azure.

| Topic | Weightage | Importance |
|-------|-----------|------------|
| ARM Templates and Bicep | High | ⭐⭐⭐⭐⭐ |
| Virtual Machines | Critical | ⭐⭐⭐⭐⭐ |
| Containers (ACI, Container Apps) | High | ⭐⭐⭐⭐ |
| Azure App Service | High | ⭐⭐⭐⭐⭐ |

---

## 🎯 Learning Objectives

By the end of this module, you will be able to:
- Interpret and deploy resources using ARM templates and Bicep
- Create and configure virtual machines
- Manage VM disks, sizes, and availability
- Deploy and manage containers
- Configure Azure App Service with scaling and deployment slots

---

## 🏗️ Project Context: Deploying TechCorp's Application Infrastructure

**Scenario**: With identity and storage in place, we'll now deploy the compute infrastructure for TechCorp's web application, including VMs for backend processing, containers for microservices, and App Service for the web frontend.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TECHCORP COMPUTE ARCHITECTURE                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                         App Service Plan                             │   │
│   │   ┌─────────────────────────────────────────────────────────────┐   │   │
│   │   │  Web App (techcorp-web)                                      │   │   │
│   │   │  • Production Slot                                           │   │   │
│   │   │  • Staging Slot                                              │   │   │
│   │   │  • Custom Domain + SSL                                       │   │   │
│   │   └─────────────────────────────────────────────────────────────┘   │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                      │                                       │
│                                      ▼                                       │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                    Container Apps Environment                        │   │
│   │   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │   │
│   │   │  API Service │  │ Auth Service │  │Notification  │              │   │
│   │   │  (api-app)   │  │ (auth-app)   │  │  Service     │              │   │
│   │   └──────────────┘  └──────────────┘  └──────────────┘              │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                      │                                       │
│                                      ▼                                       │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                    Virtual Machine Scale Set                         │   │
│   │   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │   │
│   │   │  Worker VM 1 │  │  Worker VM 2 │  │  Worker VM N │              │   │
│   │   │  (Processing)│  │  (Processing)│  │  (Processing)│              │   │
│   │   └──────────────┘  └──────────────┘  └──────────────┘              │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

# Part 1: Automate Deployment with ARM Templates and Bicep

## 1.1 Understanding Infrastructure as Code (IaC)

### Why IaC?

| Benefit | Description |
|---------|-------------|
| **Consistency** | Same deployment every time |
| **Version Control** | Track changes in Git |
| **Repeatability** | Deploy to multiple environments |
| **Documentation** | Template IS the documentation |
| **Automation** | CI/CD integration |

### ARM vs Bicep

| Feature | ARM Templates | Bicep |
|---------|--------------|-------|
| Format | JSON | Domain-specific language |
| Readability | Verbose | Concise |
| IntelliSense | Limited | Excellent |
| Learning Curve | Steeper | Easier |
| Compilation | Native | Compiles to ARM |

---

## 1.2 ARM Template Structure

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    // Input parameters
  },
  "variables": {
    // Calculated values
  },
  "resources": [
    // Resources to deploy
  ],
  "outputs": {
    // Values to return after deployment
  }
}
```

### 🔧 Hands-On: Creating an ARM Template

```bash
# Create a directory for templates
mkdir -p templates

# Create a simple storage account ARM template
cat > templates/storage-account.json << 'EOF'
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "storageAccountName": {
      "type": "string",
      "minLength": 3,
      "maxLength": 24,
      "metadata": {
        "description": "Name of the storage account"
      }
    },
    "location": {
      "type": "string",
      "defaultValue": "[resourceGroup().location]",
      "metadata": {
        "description": "Location for the storage account"
      }
    },
    "skuName": {
      "type": "string",
      "defaultValue": "Standard_LRS",
      "allowedValues": [
        "Standard_LRS",
        "Standard_GRS",
        "Standard_ZRS",
        "Premium_LRS"
      ],
      "metadata": {
        "description": "Storage account SKU"
      }
    },
    "environment": {
      "type": "string",
      "defaultValue": "Development",
      "allowedValues": [
        "Development",
        "Test",
        "Production"
      ]
    }
  },
  "variables": {
    "storageAccountType": "[parameters('skuName')]"
  },
  "resources": [
    {
      "type": "Microsoft.Storage/storageAccounts",
      "apiVersion": "2023-01-01",
      "name": "[parameters('storageAccountName')]",
      "location": "[parameters('location')]",
      "sku": {
        "name": "[variables('storageAccountType')]"
      },
      "kind": "StorageV2",
      "properties": {
        "minimumTlsVersion": "TLS1_2",
        "supportsHttpsTrafficOnly": true,
        "allowBlobPublicAccess": false
      },
      "tags": {
        "Environment": "[parameters('environment')]",
        "DeployedBy": "ARM Template"
      }
    }
  ],
  "outputs": {
    "storageAccountId": {
      "type": "string",
      "value": "[resourceId('Microsoft.Storage/storageAccounts', parameters('storageAccountName'))]"
    },
    "primaryEndpoints": {
      "type": "object",
      "value": "[reference(parameters('storageAccountName')).primaryEndpoints]"
    }
  }
}
EOF

# Create parameter file
cat > templates/storage-account.parameters.json << 'EOF'
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentParameters.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "storageAccountName": {
      "value": "techcorpstorage2024"
    },
    "skuName": {
      "value": "Standard_GRS"
    },
    "environment": {
      "value": "Production"
    }
  }
}
EOF

# Deploy the ARM template
az deployment group create \
    --resource-group "TechCorp-Prod-RG" \
    --template-file templates/storage-account.json \
    --parameters templates/storage-account.parameters.json

# Validate template before deployment
az deployment group validate \
    --resource-group "TechCorp-Prod-RG" \
    --template-file templates/storage-account.json \
    --parameters templates/storage-account.parameters.json

# What-if deployment (preview changes)
az deployment group what-if \
    --resource-group "TechCorp-Prod-RG" \
    --template-file templates/storage-account.json \
    --parameters templates/storage-account.parameters.json
```

---

## 1.3 Bicep Files

Bicep is a domain-specific language that compiles to ARM templates.

### 🔧 Hands-On: Creating Bicep Files

```bash
# Install Bicep CLI (if not installed)
az bicep install

# Create storage account Bicep file
cat > templates/storage-account.bicep << 'EOF'
@description('Name of the storage account')
@minLength(3)
@maxLength(24)
param storageAccountName string

@description('Location for the storage account')
param location string = resourceGroup().location

@description('Storage account SKU')
@allowed([
  'Standard_LRS'
  'Standard_GRS'
  'Standard_ZRS'
  'Premium_LRS'
])
param skuName string = 'Standard_LRS'

@description('Environment tag')
@allowed([
  'Development'
  'Test'
  'Production'
])
param environment string = 'Development'

// Storage Account Resource
resource storageAccount 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: storageAccountName
  location: location
  sku: {
    name: skuName
  }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
    allowBlobPublicAccess: false
  }
  tags: {
    Environment: environment
    DeployedBy: 'Bicep'
  }
}

// Outputs
output storageAccountId string = storageAccount.id
output primaryEndpoints object = storageAccount.properties.primaryEndpoints
EOF

# Build Bicep to ARM (for understanding)
az bicep build --file templates/storage-account.bicep

# Deploy Bicep directly
az deployment group create \
    --resource-group "TechCorp-Prod-RG" \
    --template-file templates/storage-account.bicep \
    --parameters storageAccountName='techcorpbicep2024' environment='Production'

# Decompile ARM to Bicep
az bicep decompile --file templates/storage-account.json
```

### Complete VM Deployment with Bicep

```bash
# Create a VM deployment Bicep file
cat > templates/vm-deployment.bicep << 'EOF'
@description('VM Name')
param vmName string = 'techcorp-vm'

@description('Admin username')
param adminUsername string

@description('Admin password')
@secure()
param adminPassword string

@description('VM Size')
param vmSize string = 'Standard_B2s'

@description('Location')
param location string = resourceGroup().location

// Variables
var virtualNetworkName = '${vmName}-vnet'
var subnetName = 'default'
var publicIPName = '${vmName}-pip'
var nicName = '${vmName}-nic'
var nsgName = '${vmName}-nsg'

// Network Security Group
resource nsg 'Microsoft.Network/networkSecurityGroups@2023-04-01' = {
  name: nsgName
  location: location
  properties: {
    securityRules: [
      {
        name: 'AllowRDP'
        properties: {
          priority: 1000
          direction: 'Inbound'
          access: 'Allow'
          protocol: 'Tcp'
          sourcePortRange: '*'
          destinationPortRange: '3389'
          sourceAddressPrefix: '*'
          destinationAddressPrefix: '*'
        }
      }
      {
        name: 'AllowSSH'
        properties: {
          priority: 1001
          direction: 'Inbound'
          access: 'Allow'
          protocol: 'Tcp'
          sourcePortRange: '*'
          destinationPortRange: '22'
          sourceAddressPrefix: '*'
          destinationAddressPrefix: '*'
        }
      }
    ]
  }
}

// Virtual Network
resource vnet 'Microsoft.Network/virtualNetworks@2023-04-01' = {
  name: virtualNetworkName
  location: location
  properties: {
    addressSpace: {
      addressPrefixes: [
        '10.0.0.0/16'
      ]
    }
    subnets: [
      {
        name: subnetName
        properties: {
          addressPrefix: '10.0.1.0/24'
          networkSecurityGroup: {
            id: nsg.id
          }
        }
      }
    ]
  }
}

// Public IP
resource publicIP 'Microsoft.Network/publicIPAddresses@2023-04-01' = {
  name: publicIPName
  location: location
  sku: {
    name: 'Standard'
  }
  properties: {
    publicIPAllocationMethod: 'Static'
  }
}

// Network Interface
resource nic 'Microsoft.Network/networkInterfaces@2023-04-01' = {
  name: nicName
  location: location
  properties: {
    ipConfigurations: [
      {
        name: 'ipconfig1'
        properties: {
          subnet: {
            id: vnet.properties.subnets[0].id
          }
          privateIPAllocationMethod: 'Dynamic'
          publicIPAddress: {
            id: publicIP.id
          }
        }
      }
    ]
  }
}

// Virtual Machine
resource vm 'Microsoft.Compute/virtualMachines@2023-03-01' = {
  name: vmName
  location: location
  properties: {
    hardwareProfile: {
      vmSize: vmSize
    }
    osProfile: {
      computerName: vmName
      adminUsername: adminUsername
      adminPassword: adminPassword
    }
    storageProfile: {
      imageReference: {
        publisher: 'MicrosoftWindowsServer'
        offer: 'WindowsServer'
        sku: '2022-datacenter-azure-edition'
        version: 'latest'
      }
      osDisk: {
        createOption: 'FromImage'
        managedDisk: {
          storageAccountType: 'Premium_LRS'
        }
      }
    }
    networkProfile: {
      networkInterfaces: [
        {
          id: nic.id
        }
      ]
    }
  }
}

// Outputs
output vmId string = vm.id
output publicIPAddress string = publicIP.properties.ipAddress
EOF

# Deploy the VM
az deployment group create \
    --resource-group "TechCorp-Prod-RG" \
    --template-file templates/vm-deployment.bicep \
    --parameters vmName='techcorp-prod-vm' adminUsername='azureadmin' adminPassword='P@ssw0rd123!'
```

---

## 1.4 Export and Convert Templates

```bash
# Export existing resource group to ARM template
az group export \
    --name "TechCorp-Prod-RG" \
    --output-folder ./exported-templates

# Export specific resource
az resource show \
    --ids "/subscriptions/{sub-id}/resourceGroups/TechCorp-Prod-RG/providers/Microsoft.Storage/storageAccounts/mystorageaccount" \
    --output json > exported-resource.json

# Convert ARM template to Bicep
az bicep decompile --file exported-resource.json
```

```powershell
# Export resource group template
Export-AzResourceGroup `
    -ResourceGroupName "TechCorp-Prod-RG" `
    -Path "./exported-templates"

# Deploy ARM template using PowerShell
New-AzResourceGroupDeployment `
    -ResourceGroupName "TechCorp-Prod-RG" `
    -TemplateFile "./templates/storage-account.json" `
    -TemplateParameterFile "./templates/storage-account.parameters.json"

# Deploy Bicep using PowerShell
New-AzResourceGroupDeployment `
    -ResourceGroupName "TechCorp-Prod-RG" `
    -TemplateFile "./templates/storage-account.bicep" `
    -storageAccountName "techcorpps2024"
```

---

# Part 2: Create and Configure Virtual Machines

## 2.1 Create a Virtual Machine

### VM Components

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        VIRTUAL MACHINE COMPONENTS                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌────────────────────────────────────────────────────────────────┐        │
│   │                      Virtual Machine                            │        │
│   │   ┌──────────────────────────────────────────────────────────┐ │        │
│   │   │  Compute (vCPU + Memory)                                  │ │        │
│   │   │  • Size: Standard_B2s, Standard_D4s_v3, etc.             │ │        │
│   │   └──────────────────────────────────────────────────────────┘ │        │
│   │                              │                                  │        │
│   │                              ▼                                  │        │
│   │   ┌───────────────┐  ┌───────────────┐  ┌───────────────┐     │        │
│   │   │   OS Disk     │  │  Data Disk 1  │  │  Data Disk N  │     │        │
│   │   │   (Required)  │  │  (Optional)   │  │  (Optional)   │     │        │
│   │   └───────────────┘  └───────────────┘  └───────────────┘     │        │
│   │                              │                                  │        │
│   │                              ▼                                  │        │
│   │   ┌──────────────────────────────────────────────────────────┐ │        │
│   │   │  Network Interface Card (NIC)                             │ │        │
│   │   │  • Private IP (Required)                                  │ │        │
│   │   │  • Public IP (Optional)                                   │ │        │
│   │   │  • NSG (Optional, can be at subnet level)                │ │        │
│   │   └──────────────────────────────────────────────────────────┘ │        │
│   └────────────────────────────────────────────────────────────────┘        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 🔧 Hands-On: Creating VMs

```bash
# Set variables
RG="TechCorp-Prod-RG"
LOCATION="eastus"

# Create a Linux VM
az vm create \
    --resource-group $RG \
    --name "techcorp-linux-vm" \
    --image "Ubuntu2204" \
    --size "Standard_B2s" \
    --admin-username "azureadmin" \
    --generate-ssh-keys \
    --public-ip-sku Standard \
    --vnet-name "TechCorp-VNet" \
    --subnet "App-Subnet" \
    --tags Environment=Production Project=TechCorp

# Create a Windows VM
az vm create \
    --resource-group $RG \
    --name "techcorp-win-vm" \
    --image "Win2022Datacenter" \
    --size "Standard_B2ms" \
    --admin-username "azureadmin" \
    --admin-password "P@ssw0rd123!" \
    --public-ip-sku Standard \
    --vnet-name "TechCorp-VNet" \
    --subnet "App-Subnet" \
    --tags Environment=Production Project=TechCorp

# List available VM images
az vm image list --output table
az vm image list --publisher Canonical --offer UbuntuServer --all --output table

# List available VM sizes in a region
az vm list-sizes --location $LOCATION --output table

# Get VM details
az vm show --resource-group $RG --name "techcorp-linux-vm" --output table
```

```powershell
# Create credential
$Credential = Get-Credential -UserName "azureadmin"

# Create a Windows VM
New-AzVM `
    -ResourceGroupName "TechCorp-Prod-RG" `
    -Name "techcorp-win-vm" `
    -Location "eastus" `
    -VirtualNetworkName "TechCorp-VNet" `
    -SubnetName "App-Subnet" `
    -SecurityGroupName "techcorp-nsg" `
    -PublicIpAddressName "techcorp-pip" `
    -Credential $Credential `
    -Size "Standard_B2ms" `
    -Image "Win2022Datacenter"

# Create a Linux VM
New-AzVM `
    -ResourceGroupName "TechCorp-Prod-RG" `
    -Name "techcorp-linux-vm" `
    -Location "eastus" `
    -VirtualNetworkName "TechCorp-VNet" `
    -SubnetName "App-Subnet" `
    -SecurityGroupName "techcorp-nsg" `
    -PublicIpAddressName "techcorp-linux-pip" `
    -Credential $Credential `
    -Size "Standard_B2s" `
    -Image "Ubuntu2204"
```

---

## 2.2 Configure Azure Disk Encryption

### Encryption Options

| Option | Description | Key Management |
|--------|-------------|----------------|
| **Platform-managed keys** | Microsoft manages keys | Default, no setup |
| **Customer-managed keys** | You manage keys in Key Vault | More control |
| **Azure Disk Encryption** | Full disk encryption with BitLocker/DM-Crypt | Uses Key Vault |

### 🔧 Hands-On: Configuring Disk Encryption

```bash
# Create Key Vault for disk encryption
az keyvault create \
    --name "techcorp-kv-$(date +%s)" \
    --resource-group $RG \
    --location $LOCATION \
    --enabled-for-disk-encryption true

# Enable Azure Disk Encryption on VM
az vm encryption enable \
    --resource-group $RG \
    --name "techcorp-linux-vm" \
    --disk-encryption-keyvault "techcorp-kv-xxxxx" \
    --volume-type All

# Check encryption status
az vm encryption show \
    --resource-group $RG \
    --name "techcorp-linux-vm"
```

```powershell
# Create Key Vault
$KeyVault = New-AzKeyVault `
    -VaultName "techcorp-kv-$(Get-Random)" `
    -ResourceGroupName "TechCorp-Prod-RG" `
    -Location "eastus" `
    -EnabledForDiskEncryption

# Enable encryption
Set-AzVMDiskEncryptionExtension `
    -ResourceGroupName "TechCorp-Prod-RG" `
    -VMName "techcorp-win-vm" `
    -DiskEncryptionKeyVaultUrl $KeyVault.VaultUri `
    -DiskEncryptionKeyVaultId $KeyVault.ResourceId `
    -VolumeType All
```

---

## 2.3 Move VMs Between Resources

### Moving VMs

| Scenario | Possible? | Notes |
|----------|-----------|-------|
| Different Resource Group (same subscription) | ✅ Yes | All dependent resources move together |
| Different Subscription | ✅ Yes | Some limitations apply |
| Different Region | ❌ No* | Use Azure Site Recovery instead |

```bash
# Move VM to different resource group
az resource move \
    --ids "/subscriptions/{sub-id}/resourceGroups/TechCorp-Dev-RG/providers/Microsoft.Compute/virtualMachines/dev-vm" \
    --destination-group "TechCorp-Prod-RG"

# Move to different subscription
az resource move \
    --ids "/subscriptions/{sub-id}/resourceGroups/TechCorp-Dev-RG/providers/Microsoft.Compute/virtualMachines/dev-vm" \
    --destination-group "TechCorp-Prod-RG" \
    --destination-subscription-id "{new-sub-id}"
```

---

## 2.4 Manage Virtual Machine Sizes

### VM Size Categories

| Category | Use Case | Example |
|----------|----------|---------|
| **B-series** | Burstable, variable workloads | Standard_B2s |
| **D-series** | General purpose | Standard_D4s_v3 |
| **E-series** | Memory optimized | Standard_E8s_v3 |
| **F-series** | Compute optimized | Standard_F4s_v2 |
| **N-series** | GPU enabled | Standard_NC6 |
| **L-series** | Storage optimized | Standard_L8s_v2 |

### 🔧 Hands-On: Resizing VMs

```bash
# List available sizes for existing VM
az vm list-vm-resize-options \
    --resource-group $RG \
    --name "techcorp-linux-vm" \
    --output table

# Resize VM (requires stop if size family changes)
# First, deallocate
az vm deallocate --resource-group $RG --name "techcorp-linux-vm"

# Then resize
az vm resize \
    --resource-group $RG \
    --name "techcorp-linux-vm" \
    --size "Standard_D2s_v3"

# Start the VM
az vm start --resource-group $RG --name "techcorp-linux-vm"
```

```powershell
# Stop VM
Stop-AzVM -ResourceGroupName "TechCorp-Prod-RG" -Name "techcorp-win-vm" -Force

# Resize
$vm = Get-AzVM -ResourceGroupName "TechCorp-Prod-RG" -VMName "techcorp-win-vm"
$vm.HardwareProfile.VmSize = "Standard_D2s_v3"
Update-AzVM -VM $vm -ResourceGroupName "TechCorp-Prod-RG"

# Start VM
Start-AzVM -ResourceGroupName "TechCorp-Prod-RG" -Name "techcorp-win-vm"
```

---

## 2.5 Manage Virtual Machine Disks

### Disk Types

| Disk Type | IOPS | Throughput | Use Case |
|-----------|------|------------|----------|
| **Standard HDD** | Up to 2,000 | Up to 500 MB/s | Backup, non-critical |
| **Standard SSD** | Up to 6,000 | Up to 750 MB/s | Web servers, dev/test |
| **Premium SSD** | Up to 20,000 | Up to 900 MB/s | Production, databases |
| **Ultra Disk** | Up to 160,000 | Up to 4,000 MB/s | Mission-critical |

### 🔧 Hands-On: Managing VM Disks

```bash
# Create a managed disk
az disk create \
    --resource-group $RG \
    --name "techcorp-data-disk-01" \
    --size-gb 128 \
    --sku Premium_LRS \
    --location $LOCATION

# Attach disk to VM
az vm disk attach \
    --resource-group $RG \
    --vm-name "techcorp-linux-vm" \
    --name "techcorp-data-disk-01"

# List disks attached to VM
az vm show \
    --resource-group $RG \
    --name "techcorp-linux-vm" \
    --query "storageProfile.dataDisks" \
    --output table

# Detach disk from VM
az vm disk detach \
    --resource-group $RG \
    --vm-name "techcorp-linux-vm" \
    --name "techcorp-data-disk-01"

# Resize disk (VM must be stopped)
az vm deallocate --resource-group $RG --name "techcorp-linux-vm"
az disk update \
    --resource-group $RG \
    --name "techcorp-data-disk-01" \
    --size-gb 256
az vm start --resource-group $RG --name "techcorp-linux-vm"

# Create disk snapshot
az snapshot create \
    --resource-group $RG \
    --name "techcorp-disk-snapshot" \
    --source "techcorp-data-disk-01"
```

---

## 2.6 Deploy VMs to Availability Zones and Sets

### Availability Options

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        AVAILABILITY OPTIONS                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   Availability Sets                    Availability Zones                   │
│   ┌─────────────────────────────┐     ┌─────────────────────────────┐       │
│   │      Same Data Center       │     │      Different Data Centers │       │
│   │   ┌───────┐ ┌───────┐      │     │  ┌───────┐┌───────┐┌───────┐│       │
│   │   │ Fault │ │ Fault │      │     │  │Zone 1 ││Zone 2 ││Zone 3 ││       │
│   │   │Domain1│ │Domain2│      │     │  │       ││       ││       ││       │
│   │   │┌────┐ │ │┌────┐ │      │     │  │┌────┐ ││┌────┐ ││┌────┐ ││       │
│   │   ││VM1 │ │ ││VM3 │ │      │     │  ││VM1 │ │││VM2 │ │││VM3 │ ││       │
│   │   │└────┘ │ │└────┘ │      │     │  │└────┘ ││└────┘ ││└────┘ ││       │
│   │   │┌────┐ │ │┌────┐ │      │     │  └───────┘└───────┘└───────┘│       │
│   │   ││VM2 │ │ ││VM4 │ │      │     │                              │       │
│   │   │└────┘ │ │└────┘ │      │     │  SLA: 99.99%                 │       │
│   │   └───────┘ └───────┘      │     │  (Zone-redundant)            │       │
│   │                             │     └─────────────────────────────┘       │
│   │   SLA: 99.95%               │                                           │
│   │   (2+ VMs in set)           │                                           │
│   └─────────────────────────────┘                                           │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 🔧 Hands-On: Availability Zones and Sets

```bash
# Create VMs in different Availability Zones
az vm create \
    --resource-group $RG \
    --name "techcorp-web-vm-1" \
    --image "Ubuntu2204" \
    --zone 1 \
    --size "Standard_B2s" \
    --admin-username "azureadmin" \
    --generate-ssh-keys

az vm create \
    --resource-group $RG \
    --name "techcorp-web-vm-2" \
    --image "Ubuntu2204" \
    --zone 2 \
    --size "Standard_B2s" \
    --admin-username "azureadmin" \
    --generate-ssh-keys

az vm create \
    --resource-group $RG \
    --name "techcorp-web-vm-3" \
    --image "Ubuntu2204" \
    --zone 3 \
    --size "Standard_B2s" \
    --admin-username "azureadmin" \
    --generate-ssh-keys

# Create Availability Set
az vm availability-set create \
    --resource-group $RG \
    --name "techcorp-avset" \
    --platform-fault-domain-count 2 \
    --platform-update-domain-count 5

# Create VM in Availability Set
az vm create \
    --resource-group $RG \
    --name "techcorp-app-vm-1" \
    --image "Ubuntu2204" \
    --availability-set "techcorp-avset" \
    --size "Standard_B2s" \
    --admin-username "azureadmin" \
    --generate-ssh-keys
```

---

## 2.7 Deploy and Configure VM Scale Sets

### VMSS Features

| Feature | Description |
|---------|-------------|
| **Auto-scale** | Automatically add/remove VMs |
| **Load Balancing** | Built-in load balancer support |
| **High Availability** | Spread across zones/fault domains |
| **Rolling Upgrades** | Update VMs without downtime |

### 🔧 Hands-On: Creating VM Scale Sets

```bash
# Create a VM Scale Set
az vmss create \
    --resource-group $RG \
    --name "techcorp-vmss" \
    --image "Ubuntu2204" \
    --upgrade-policy-mode automatic \
    --instance-count 2 \
    --admin-username "azureadmin" \
    --generate-ssh-keys \
    --vm-sku "Standard_B2s" \
    --zones 1 2 3 \
    --load-balancer "techcorp-lb"

# Configure auto-scale
az monitor autoscale create \
    --resource-group $RG \
    --resource "techcorp-vmss" \
    --resource-type "Microsoft.Compute/virtualMachineScaleSets" \
    --name "techcorp-autoscale" \
    --min-count 2 \
    --max-count 10 \
    --count 2

# Add scale-out rule (CPU > 70%)
az monitor autoscale rule create \
    --resource-group $RG \
    --autoscale-name "techcorp-autoscale" \
    --condition "Percentage CPU > 70 avg 5m" \
    --scale out 2

# Add scale-in rule (CPU < 30%)
az monitor autoscale rule create \
    --resource-group $RG \
    --autoscale-name "techcorp-autoscale" \
    --condition "Percentage CPU < 30 avg 5m" \
    --scale in 1

# List VMSS instances
az vmss list-instances \
    --resource-group $RG \
    --name "techcorp-vmss" \
    --output table

# Scale manually
az vmss scale \
    --resource-group $RG \
    --name "techcorp-vmss" \
    --new-capacity 5

# Update VMSS image
az vmss update \
    --resource-group $RG \
    --name "techcorp-vmss" \
    --set virtualMachineProfile.storageProfile.imageReference.version=latest

# Apply updates to running instances
az vmss update-instances \
    --resource-group $RG \
    --name "techcorp-vmss" \
    --instance-ids "*"
```

---

# Part 3: Provision and Manage Containers

## 3.1 Azure Container Registry (ACR)

### 🔧 Hands-On: Creating and Using ACR

```bash
# Create Azure Container Registry
az acr create \
    --resource-group $RG \
    --name "techcorpacr$(date +%s)" \
    --sku Standard \
    --admin-enabled true

ACR_NAME="techcorpacr123"  # Use your ACR name

# Login to ACR
az acr login --name $ACR_NAME

# Build and push image
# First, create a simple Dockerfile
cat > Dockerfile << 'EOF'
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
EOF

cat > index.html << 'EOF'
<!DOCTYPE html>
<html>
<body>
<h1>Hello from TechCorp!</h1>
</body>
</html>
EOF

# Build in ACR (Cloud Build)
az acr build \
    --registry $ACR_NAME \
    --image techcorp-web:v1 \
    .

# List images
az acr repository list --name $ACR_NAME --output table

# Show image tags
az acr repository show-tags --name $ACR_NAME --repository techcorp-web

# Get ACR login server
az acr show --name $ACR_NAME --query loginServer --output tsv
```

---

## 3.2 Azure Container Instances (ACI)

Quick way to run containers without managing infrastructure.

### 🔧 Hands-On: Deploying Containers with ACI

```bash
# Deploy a public image
az container create \
    --resource-group $RG \
    --name "techcorp-api" \
    --image mcr.microsoft.com/azuredocs/aci-helloworld \
    --ports 80 \
    --dns-name-label "techcorp-api-$(date +%s)" \
    --location $LOCATION

# Deploy from ACR
ACR_LOGIN_SERVER=$(az acr show --name $ACR_NAME --query loginServer --output tsv)
ACR_PASSWORD=$(az acr credential show --name $ACR_NAME --query "passwords[0].value" --output tsv)

az container create \
    --resource-group $RG \
    --name "techcorp-web-aci" \
    --image "$ACR_LOGIN_SERVER/techcorp-web:v1" \
    --registry-login-server $ACR_LOGIN_SERVER \
    --registry-username $ACR_NAME \
    --registry-password $ACR_PASSWORD \
    --ports 80 \
    --dns-name-label "techcorp-web-$(date +%s)" \
    --cpu 1 \
    --memory 1.5

# Get container details
az container show \
    --resource-group $RG \
    --name "techcorp-web-aci" \
    --query "{FQDN:ipAddress.fqdn, State:instanceView.state}"

# View container logs
az container logs \
    --resource-group $RG \
    --name "techcorp-web-aci"

# Attach to container (interactive)
az container attach \
    --resource-group $RG \
    --name "techcorp-web-aci"

# Execute command in container
az container exec \
    --resource-group $RG \
    --name "techcorp-web-aci" \
    --exec-command "/bin/sh"

# Delete container
az container delete \
    --resource-group $RG \
    --name "techcorp-api" \
    --yes
```

---

## 3.3 Azure Container Apps

Fully managed serverless container platform.

### 🔧 Hands-On: Deploying to Container Apps

```bash
# Install Container Apps extension
az extension add --name containerapp --upgrade

# Create Container Apps Environment
az containerapp env create \
    --name "techcorp-env" \
    --resource-group $RG \
    --location $LOCATION

# Deploy Container App
az containerapp create \
    --name "techcorp-api-app" \
    --resource-group $RG \
    --environment "techcorp-env" \
    --image mcr.microsoft.com/azuredocs/containerapps-helloworld:latest \
    --target-port 80 \
    --ingress 'external' \
    --min-replicas 1 \
    --max-replicas 5 \
    --cpu 0.5 \
    --memory 1.0Gi

# Get app URL
az containerapp show \
    --name "techcorp-api-app" \
    --resource-group $RG \
    --query "properties.configuration.ingress.fqdn" \
    --output tsv

# Configure scaling rules
az containerapp update \
    --name "techcorp-api-app" \
    --resource-group $RG \
    --scale-rule-name "http-rule" \
    --scale-rule-type "http" \
    --scale-rule-http-concurrency 100

# Update container image
az containerapp update \
    --name "techcorp-api-app" \
    --resource-group $RG \
    --image "$ACR_LOGIN_SERVER/techcorp-web:v2"

# View logs
az containerapp logs show \
    --name "techcorp-api-app" \
    --resource-group $RG
```

---

# Part 4: Create and Configure Azure App Service

## 4.1 App Service Plans

### App Service Plan Tiers

| Tier | Description | Features |
|------|-------------|----------|
| **Free/Shared** | Development/test | Limited, shared infrastructure |
| **Basic** | Dev/test | Custom domains, SSL |
| **Standard** | Production | Auto-scale, staging slots |
| **Premium** | Enhanced production | More slots, more scale |
| **Isolated** | High security | Dedicated environment |

### 🔧 Hands-On: Creating App Service

```bash
# Create App Service Plan
az appservice plan create \
    --name "techcorp-asp" \
    --resource-group $RG \
    --sku S1 \
    --is-linux

# Create Web App
az webapp create \
    --name "techcorp-webapp-$(date +%s)" \
    --resource-group $RG \
    --plan "techcorp-asp" \
    --runtime "NODE:18-lts"

WEBAPP_NAME="techcorp-webapp-xxx"  # Use your webapp name

# List available runtimes
az webapp list-runtimes

# Get webapp URL
az webapp show \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --query defaultHostName \
    --output tsv

# Configure app settings (environment variables)
az webapp config appsettings set \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --settings DB_CONNECTION="Server=myserver.database.windows.net" NODE_ENV="production"

# Configure connection strings
az webapp config connection-string set \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --connection-string-type SQLServer \
    --settings DefaultConnection="Server=myserver.database.windows.net;Database=mydb;"
```

---

## 4.2 Configure Scaling for App Service

### 🔧 Hands-On: Auto-Scaling

```bash
# Scale up (change plan size)
az appservice plan update \
    --name "techcorp-asp" \
    --resource-group $RG \
    --sku P1V2

# Scale out (add instances) - manual
az appservice plan update \
    --name "techcorp-asp" \
    --resource-group $RG \
    --number-of-workers 3

# Configure auto-scale
az monitor autoscale create \
    --resource-group $RG \
    --resource "techcorp-asp" \
    --resource-type "Microsoft.Web/serverfarms" \
    --name "techcorp-web-autoscale" \
    --min-count 1 \
    --max-count 10 \
    --count 2

# Add scale-out rule
az monitor autoscale rule create \
    --resource-group $RG \
    --autoscale-name "techcorp-web-autoscale" \
    --condition "CpuPercentage > 70 avg 5m" \
    --scale out 1

# Add scale-in rule
az monitor autoscale rule create \
    --resource-group $RG \
    --autoscale-name "techcorp-web-autoscale" \
    --condition "CpuPercentage < 30 avg 5m" \
    --scale in 1
```

---

## 4.3 Configure Certificates and TLS

```bash
# Create managed certificate (free, auto-renewed)
az webapp config ssl create \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --hostname "www.techcorp.com"

# Upload custom certificate
az webapp config ssl upload \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --certificate-file ./certificate.pfx \
    --certificate-password "password"

# Bind certificate to hostname
az webapp config ssl bind \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --certificate-thumbprint "THUMBPRINT" \
    --ssl-type SNI

# Enforce HTTPS only
az webapp update \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --https-only true

# Set minimum TLS version
az webapp config set \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --min-tls-version 1.2
```

---

## 4.4 Map Custom DNS Name

```bash
# Add custom domain
az webapp config hostname add \
    --webapp-name $WEBAPP_NAME \
    --resource-group $RG \
    --hostname "www.techcorp.com"

# Verify domain ownership (get verification ID)
az webapp show \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --query "customDomainVerificationId"

# List custom domains
az webapp config hostname list \
    --webapp-name $WEBAPP_NAME \
    --resource-group $RG
```

> **📝 DNS Records Required**:
> - CNAME: `www` → `techcorp-webapp.azurewebsites.net`
> - TXT: `asuid.www` → `<custom-domain-verification-id>`

---

## 4.5 Configure Backup for App Service

```bash
# Create storage account for backups
az storage account create \
    --name "techcorpbackups$(date +%s)" \
    --resource-group $RG \
    --sku Standard_LRS

BACKUP_STORAGE="techcorpbackups123"

# Create backup container
az storage container create \
    --name "webapp-backups" \
    --account-name $BACKUP_STORAGE

# Get SAS URL for container
EXPIRY=$(date -u -v+1y '+%Y-%m-%dT%H:%MZ')
SAS_URL=$(az storage container generate-sas \
    --name "webapp-backups" \
    --account-name $BACKUP_STORAGE \
    --expiry $EXPIRY \
    --permissions rwdl \
    --https-only \
    --output tsv)

CONTAINER_URL="https://$BACKUP_STORAGE.blob.core.windows.net/webapp-backups?$SAS_URL"

# Configure backup
az webapp config backup create \
    --resource-group $RG \
    --webapp-name $WEBAPP_NAME \
    --container-url "$CONTAINER_URL" \
    --backup-name "manual-backup"

# Configure scheduled backup
az webapp config backup update \
    --resource-group $RG \
    --webapp-name $WEBAPP_NAME \
    --container-url "$CONTAINER_URL" \
    --frequency 1d \
    --retain-one true \
    --retention-period-in-days 30

# List backups
az webapp config backup list \
    --resource-group $RG \
    --webapp-name $WEBAPP_NAME

# Restore from backup
az webapp config backup restore \
    --resource-group $RG \
    --webapp-name $WEBAPP_NAME \
    --backup-name "manual-backup" \
    --container-url "$CONTAINER_URL" \
    --overwrite
```

---

## 4.6 Configure Networking for App Service

```bash
# Enable VNet Integration
az webapp vnet-integration add \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --vnet "TechCorp-VNet" \
    --subnet "App-Subnet"

# List VNet integrations
az webapp vnet-integration list \
    --name $WEBAPP_NAME \
    --resource-group $RG

# Configure access restrictions (IP-based)
az webapp config access-restriction add \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --rule-name "AllowOffice" \
    --action Allow \
    --ip-address "203.0.113.0/24" \
    --priority 100

# Block all except specific IPs
az webapp config access-restriction set \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --default-action Deny
```

---

## 4.7 Configure Deployment Slots

Deployment slots allow testing in production-like environment before swap.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        DEPLOYMENT SLOTS                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   Production Slot                    Staging Slot                            │
│   ┌─────────────────────┐           ┌─────────────────────┐                 │
│   │ techcorp-webapp     │           │ techcorp-webapp-    │                 │
│   │                     │    SWAP   │ staging             │                 │
│   │ • Live traffic      │ ◄──────►  │ • Test traffic      │                 │
│   │ • app.techcorp.com  │           │ • staging.techcorp  │                 │
│   └─────────────────────┘           └─────────────────────┘                 │
│                                                                              │
│   What Swaps:                        What Stays (Slot Settings):            │
│   • Application code                 • Custom domains                        │
│   • App settings (not sticky)        • SSL bindings                          │
│   • Connection strings (not sticky)  • Sticky app settings                   │
│                                       • Scaling settings                      │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 🔧 Hands-On: Managing Deployment Slots

```bash
# Create staging slot
az webapp deployment slot create \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --slot staging

# List slots
az webapp deployment slot list \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --output table

# Get staging slot URL
az webapp deployment slot show \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --slot staging \
    --query defaultHostName

# Configure slot-specific settings (sticky)
az webapp config appsettings set \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --slot staging \
    --slot-settings ENVIRONMENT="staging"

# Swap slots
az webapp deployment slot swap \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --slot staging \
    --target-slot production

# Swap with preview (multi-phase)
az webapp deployment slot swap \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --slot staging \
    --action preview

# Complete swap
az webapp deployment slot swap \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --slot staging \
    --action swap

# Reset swap
az webapp deployment slot swap \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --slot staging \
    --action reset

# Auto-swap configuration
az webapp deployment slot auto-swap \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --slot staging \
    --auto-swap-slot production

# Delete slot
az webapp deployment slot delete \
    --name $WEBAPP_NAME \
    --resource-group $RG \
    --slot staging
```

---

## 📝 Practice Questions

### Question 1
**You need to deploy 10 VMs that must remain available if a single data center fails. What should you use?**

A) Availability Sets with 2 fault domains  
B) Availability Zones  
C) VM Scale Sets without zones  
D) Single VMs in different resource groups

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Availability Zones**

Explanation: Availability Zones spread VMs across physically separate data centers within a region, providing protection against data center failures. Availability Sets only protect against rack-level failures within a single data center.

</details>

---

### Question 2
**You have an ARM template that deploys a storage account. You need to convert it to Bicep. What command should you use?**

A) `az bicep build`  
B) `az bicep decompile`  
C) `az bicep convert`  
D) `az template convert`

<details>
<summary>Click to reveal answer</summary>

**Answer: B) `az bicep decompile`**

Explanation: `az bicep decompile` converts ARM templates (JSON) to Bicep files. `az bicep build` does the opposite - compiles Bicep to ARM.

</details>

---

### Question 3
**A web app needs to connect to an Azure SQL database in a virtual network without exposing it to the internet. What should you configure?**

A) Public IP address on the SQL server  
B) VNet Integration for the web app  
C) Service endpoints only  
D) Application Gateway

<details>
<summary>Click to reveal answer</summary>

**Answer: B) VNet Integration for the web app**

Explanation: VNet Integration allows the App Service to access resources in a virtual network. Combined with private endpoints or service endpoints on the SQL database, this provides secure connectivity without public internet exposure.

</details>

---

### Question 4
**You need to test a new version of your web app before releasing to users. The test should use the same resources and configuration as production. What should you use?**

A) Create a separate App Service Plan  
B) Use deployment slots  
C) Create a new resource group  
D) Use container instances

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Use deployment slots**

Explanation: Deployment slots allow you to host different versions of your app with the same configuration as production. You can test in the staging slot and then swap to production with minimal downtime.

</details>

---

### Question 5
**A VM Scale Set needs to automatically add instances when CPU exceeds 80% and remove instances when CPU drops below 20%. What should you configure?**

A) Azure Load Balancer  
B) Availability Sets  
C) Autoscale rules with metrics  
D) Update domains

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Autoscale rules with metrics**

Explanation: Azure Monitor autoscale rules can automatically scale VM Scale Sets based on metrics like CPU percentage. You configure scale-out and scale-in rules with appropriate thresholds.

</details>

---

## 🔗 Additional Resources

| Resource | Description | Link |
|----------|-------------|------|
| ARM Templates | Template reference | [Link](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/) |
| Bicep Documentation | Bicep language guide | [Link](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/) |
| Virtual Machines | VM documentation | [Link](https://learn.microsoft.com/en-us/azure/virtual-machines/) |
| VM Scale Sets | VMSS guide | [Link](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/) |
| Container Instances | ACI documentation | [Link](https://learn.microsoft.com/en-us/azure/container-instances/) |
| Container Apps | Container Apps guide | [Link](https://learn.microsoft.com/en-us/azure/container-apps/) |
| App Service | Web Apps documentation | [Link](https://learn.microsoft.com/en-us/azure/app-service/) |

---

## ✅ Module Checklist

Before moving to the next module, ensure you can:

- [ ] Interpret and modify ARM templates
- [ ] Create and deploy Bicep files
- [ ] Export deployments as templates
- [ ] Create and configure virtual machines
- [ ] Manage VM disks and encryption
- [ ] Deploy VMs to availability zones and sets
- [ ] Configure VM Scale Sets with auto-scaling
- [ ] Create and use Azure Container Registry
- [ ] Deploy containers using ACI
- [ ] Deploy and scale Container Apps
- [ ] Create and configure App Service plans
- [ ] Configure deployment slots
- [ ] Set up custom domains and SSL certificates
- [ ] Configure App Service networking and backups

---

**Next Module**: [Module 4: Implement and Manage Virtual Networking](04-implement-and-manage-virtual-networking.md) →
