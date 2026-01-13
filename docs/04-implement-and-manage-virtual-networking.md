# Module 4: Implement and Manage Virtual Networking (15-20%)

## 📋 Module Overview

This module covers Azure networking fundamentals - how to connect, secure, and load balance your Azure resources. Understanding networking is critical for the AZ-104 exam.

| Topic | Weightage | Importance |
|-------|-----------|------------|
| Virtual Networks and Subnets | High | ⭐⭐⭐⭐⭐ |
| Network Security Groups | Critical | ⭐⭐⭐⭐⭐ |
| Azure Bastion | Medium | ⭐⭐⭐⭐ |
| Service/Private Endpoints | High | ⭐⭐⭐⭐ |
| Load Balancing | High | ⭐⭐⭐⭐⭐ |
| Azure DNS | Medium | ⭐⭐⭐⭐ |

---

## 🎯 Learning Objectives

By the end of this module, you will be able to:
- Create and configure virtual networks and subnets
- Configure VNet peering
- Implement network security groups
- Configure Azure Bastion
- Set up service and private endpoints
- Configure Azure DNS
- Implement load balancing solutions

---

## 🏗️ Project Context: Building TechCorp's Network Infrastructure

**Scenario**: We'll design and implement a secure network architecture for TechCorp that connects all our previously deployed resources.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TECHCORP NETWORK ARCHITECTURE                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                      Hub VNet (10.0.0.0/16)                          │   │
│   │   ┌──────────────────┐  ┌──────────────────┐                        │   │
│   │   │  GatewaySubnet   │  │  AzureBastionSub │                        │   │
│   │   │  10.0.255.0/27   │  │  10.0.254.0/26   │                        │   │
│   │   └──────────────────┘  └──────────────────┘                        │   │
│   │   ┌──────────────────┐  ┌──────────────────┐                        │   │
│   │   │   Firewall Sub   │  │   Shared Svc Sub │                        │   │
│   │   │  10.0.1.0/26     │  │  10.0.2.0/24     │                        │   │
│   │   └──────────────────┘  └──────────────────┘                        │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                    │                              │                          │
│          VNet Peering                    VNet Peering                       │
│                    │                              │                          │
│   ┌────────────────▼────────────┐   ┌────────────▼─────────────────────┐   │
│   │  Prod VNet (10.1.0.0/16)    │   │   Dev VNet (10.2.0.0/16)         │   │
│   │  ┌──────────┐ ┌──────────┐  │   │  ┌──────────┐ ┌──────────┐      │   │
│   │  │ Web Sub  │ │ App Sub  │  │   │  │ Web Sub  │ │ App Sub  │      │   │
│   │  │10.1.1.0  │ │10.1.2.0  │  │   │  │10.2.1.0  │ │10.2.2.0  │      │   │
│   │  │  /24     │ │  /24     │  │   │  │  /24     │ │  /24     │      │   │
│   │  └──────────┘ └──────────┘  │   │  └──────────┘ └──────────┘      │   │
│   │  ┌──────────┐ ┌──────────┐  │   │  ┌──────────┐                    │   │
│   │  │ Data Sub │ │   NSG    │  │   │  │ Data Sub │                    │   │
│   │  │10.1.3.0  │ │ Attached │  │   │  │10.2.3.0  │                    │   │
│   │  │  /24     │ │          │  │   │  │  /24     │                    │   │
│   │  └──────────┘ └──────────┘  │   │  └──────────┘                    │   │
│   └─────────────────────────────┘   └──────────────────────────────────┘   │
│                                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                       Azure Load Balancer                            │   │
│   │   Public IP ──► Frontend ──► Backend Pool ──► VMs                   │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

# Part 1: Configure and Manage Virtual Networks

## 1.1 Understanding Virtual Networks

### Key Concepts

| Concept | Description | Key Points |
|---------|-------------|------------|
| **VNet** | Isolated network in Azure | Regional resource |
| **Subnet** | Segment of VNet | Cannot overlap within VNet |
| **Address Space** | IP range (CIDR notation) | Private IP ranges only |
| **NIC** | Network Interface Card | Connects VM to subnet |
| **Private IP** | IP within subnet range | Dynamic or Static |
| **Public IP** | Internet-routable IP | Standard or Basic SKU |

### Reserved IP Addresses

> **📝 Exam Tip**: Azure reserves 5 IP addresses in each subnet!

| Address | Purpose |
|---------|---------|
| x.x.x.0 | Network address |
| x.x.x.1 | Default gateway |
| x.x.x.2, x.x.x.3 | Azure DNS |
| x.x.x.255 | Broadcast |

**Example**: Subnet 10.0.0.0/24 has 256 IPs, but only 251 usable.

---

## 1.2 Create and Configure Virtual Networks

### 🔧 Hands-On: Creating VNets and Subnets

```bash
# Set variables
RG="TechCorp-Network-RG"
LOCATION="eastus"

# Create resource group
az group create --name $RG --location $LOCATION

# Create Hub VNet
az network vnet create \
    --resource-group $RG \
    --name "Hub-VNet" \
    --address-prefix 10.0.0.0/16 \
    --location $LOCATION \
    --tags Environment=Production Network=Hub

# Add subnets to Hub VNet
az network vnet subnet create \
    --resource-group $RG \
    --vnet-name "Hub-VNet" \
    --name "GatewaySubnet" \
    --address-prefixes 10.0.255.0/27

az network vnet subnet create \
    --resource-group $RG \
    --vnet-name "Hub-VNet" \
    --name "AzureBastionSubnet" \
    --address-prefixes 10.0.254.0/26

az network vnet subnet create \
    --resource-group $RG \
    --vnet-name "Hub-VNet" \
    --name "SharedServices" \
    --address-prefixes 10.0.1.0/24

# Create Production VNet
az network vnet create \
    --resource-group $RG \
    --name "Prod-VNet" \
    --address-prefix 10.1.0.0/16 \
    --location $LOCATION

# Add subnets to Prod VNet
az network vnet subnet create \
    --resource-group $RG \
    --vnet-name "Prod-VNet" \
    --name "Web-Subnet" \
    --address-prefixes 10.1.1.0/24

az network vnet subnet create \
    --resource-group $RG \
    --vnet-name "Prod-VNet" \
    --name "App-Subnet" \
    --address-prefixes 10.1.2.0/24

az network vnet subnet create \
    --resource-group $RG \
    --vnet-name "Prod-VNet" \
    --name "Data-Subnet" \
    --address-prefixes 10.1.3.0/24

# List VNets
az network vnet list --resource-group $RG --output table

# List subnets
az network vnet subnet list \
    --resource-group $RG \
    --vnet-name "Prod-VNet" \
    --output table

# Show VNet details
az network vnet show \
    --resource-group $RG \
    --name "Prod-VNet"
```

```powershell
# Create VNet with PowerShell
$SubnetConfig = New-AzVirtualNetworkSubnetConfig `
    -Name "Web-Subnet" `
    -AddressPrefix "10.1.1.0/24"

$VNet = New-AzVirtualNetwork `
    -Name "Prod-VNet" `
    -ResourceGroupName "TechCorp-Network-RG" `
    -Location "eastus" `
    -AddressPrefix "10.1.0.0/16" `
    -Subnet $SubnetConfig

# Add subnet to existing VNet
Add-AzVirtualNetworkSubnetConfig `
    -Name "App-Subnet" `
    -VirtualNetwork $VNet `
    -AddressPrefix "10.1.2.0/24"

$VNet | Set-AzVirtualNetwork
```

---

## 1.3 Create and Configure VNet Peering

### Peering Types

| Peering Type | Description |
|--------------|-------------|
| **Regional** | VNets in same region |
| **Global** | VNets in different regions |

### Peering Properties

| Property | Description |
|----------|-------------|
| Allow Virtual Network Access | Enable VNet connectivity |
| Allow Forwarded Traffic | Allow traffic from other VNets |
| Allow Gateway Transit | Share VPN gateway |
| Use Remote Gateways | Use peer's gateway |

### 🔧 Hands-On: Configuring VNet Peering

```bash
# Get VNet IDs
HUB_VNET_ID=$(az network vnet show \
    --resource-group $RG \
    --name "Hub-VNet" \
    --query id -o tsv)

PROD_VNET_ID=$(az network vnet show \
    --resource-group $RG \
    --name "Prod-VNet" \
    --query id -o tsv)

# Create peering from Hub to Prod
az network vnet peering create \
    --resource-group $RG \
    --name "Hub-to-Prod" \
    --vnet-name "Hub-VNet" \
    --remote-vnet $PROD_VNET_ID \
    --allow-vnet-access \
    --allow-forwarded-traffic \
    --allow-gateway-transit

# Create peering from Prod to Hub (must be bidirectional)
az network vnet peering create \
    --resource-group $RG \
    --name "Prod-to-Hub" \
    --vnet-name "Prod-VNet" \
    --remote-vnet $HUB_VNET_ID \
    --allow-vnet-access \
    --allow-forwarded-traffic \
    --use-remote-gateways false

# Check peering status
az network vnet peering show \
    --resource-group $RG \
    --vnet-name "Hub-VNet" \
    --name "Hub-to-Prod" \
    --query peeringState

# List all peerings
az network vnet peering list \
    --resource-group $RG \
    --vnet-name "Hub-VNet" \
    --output table

# Update peering (e.g., enable forwarded traffic)
az network vnet peering update \
    --resource-group $RG \
    --vnet-name "Hub-VNet" \
    --name "Hub-to-Prod" \
    --set allowForwardedTraffic=true

# Delete peering
az network vnet peering delete \
    --resource-group $RG \
    --vnet-name "Hub-VNet" \
    --name "Hub-to-Prod"
```

> **📝 Exam Tip**: Peering is NOT transitive! If Hub peers with Prod and Dev, Prod and Dev cannot communicate through Hub unless you configure routing.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        VNET PEERING                                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   Peering IS:                         Peering IS NOT:                        │
│   • Non-transitive                    • A VPN                                │
│   • Bidirectional (requires both)     • Automatic                           │
│   • Uses Azure backbone               • Transitive by default                │
│   • Low latency                       • Cross-tenant without setup           │
│                                                                              │
│   Hub ◄───────────────► Prod                                                 │
│         Peering 1 + 2                                                        │
│                                                                              │
│   Hub ◄───────────────► Dev                                                  │
│         Peering 3 + 4                                                        │
│                                                                              │
│   Prod ◄╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌► Dev   (No direct peering = No connectivity)       │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 1.4 Configure Public IP Addresses

### Public IP SKUs

| Feature | Basic | Standard |
|---------|-------|----------|
| Allocation | Dynamic or Static | Static only |
| Availability Zones | Not supported | Zone-redundant |
| Security | Open by default | Closed by default |
| Load Balancer | Basic LB only | Standard LB |

### 🔧 Hands-On: Managing Public IPs

```bash
# Create Standard public IP
az network public-ip create \
    --resource-group $RG \
    --name "Web-Server-PIP" \
    --sku Standard \
    --allocation-method Static \
    --zone 1 2 3 \
    --version IPv4 \
    --dns-name "techcorp-web"

# Create Basic public IP
az network public-ip create \
    --resource-group $RG \
    --name "Dev-Server-PIP" \
    --sku Basic \
    --allocation-method Dynamic

# List public IPs
az network public-ip list \
    --resource-group $RG \
    --output table

# Get public IP address
az network public-ip show \
    --resource-group $RG \
    --name "Web-Server-PIP" \
    --query ipAddress -o tsv

# Update DNS name
az network public-ip update \
    --resource-group $RG \
    --name "Web-Server-PIP" \
    --dns-name "techcorp-webserver"

# Delete public IP
az network public-ip delete \
    --resource-group $RG \
    --name "Dev-Server-PIP"
```

---

## 1.5 Configure User-Defined Routes (UDR)

### Use Cases
- Force traffic through a firewall
- Override default Azure routing
- Implement hub-spoke with NVA

### 🔧 Hands-On: Creating Route Tables

```bash
# Create route table
az network route-table create \
    --resource-group $RG \
    --name "Prod-Route-Table" \
    --location $LOCATION \
    --disable-bgp-route-propagation false

# Add route to force traffic through firewall
az network route-table route create \
    --resource-group $RG \
    --route-table-name "Prod-Route-Table" \
    --name "ToFirewall" \
    --address-prefix 0.0.0.0/0 \
    --next-hop-type VirtualAppliance \
    --next-hop-ip-address 10.0.1.4

# Add route to specific network
az network route-table route create \
    --resource-group $RG \
    --route-table-name "Prod-Route-Table" \
    --name "ToHubSharedServices" \
    --address-prefix 10.0.1.0/24 \
    --next-hop-type VirtualAppliance \
    --next-hop-ip-address 10.0.1.4

# Associate route table with subnet
az network vnet subnet update \
    --resource-group $RG \
    --vnet-name "Prod-VNet" \
    --name "App-Subnet" \
    --route-table "Prod-Route-Table"

# List routes
az network route-table route list \
    --resource-group $RG \
    --route-table-name "Prod-Route-Table" \
    --output table

# View effective routes for a NIC
az network nic show-effective-route-table \
    --resource-group $RG \
    --name "vm-nic" \
    --output table
```

### Next Hop Types

| Next Hop Type | Description |
|---------------|-------------|
| VirtualNetworkGateway | Route through VPN gateway |
| VnetLocal | Default VNet routing |
| Internet | Route to internet |
| VirtualAppliance | Route through NVA (specify IP) |
| None | Drop traffic |

---

## 1.6 Troubleshoot Network Connectivity

### 🔧 Hands-On: Using Network Watcher

```bash
# Enable Network Watcher
az network watcher configure \
    --resource-group "NetworkWatcherRG" \
    --locations $LOCATION \
    --enabled

# IP Flow Verify - Check if traffic is allowed
az network watcher test-ip-flow \
    --resource-group $RG \
    --vm "Prod-VM" \
    --direction Inbound \
    --protocol TCP \
    --local 10.1.1.4:80 \
    --remote 203.0.113.5:12345

# Next Hop - Determine routing
az network watcher show-next-hop \
    --resource-group $RG \
    --vm "Prod-VM" \
    --source-ip 10.1.1.4 \
    --dest-ip 10.0.1.10

# Connection troubleshoot
az network watcher test-connectivity \
    --resource-group $RG \
    --source-resource "Source-VM" \
    --dest-resource "Dest-VM" \
    --dest-port 443

# Topology view
az network watcher show-topology \
    --resource-group $RG \
    --location $LOCATION
```

---

# Part 2: Configure Secure Access to Virtual Networks

## 2.1 Network Security Groups (NSG)

### NSG Rules

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        NSG RULE COMPONENTS                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   Rule Components:                                                           │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ Priority │ Name │ Port │ Protocol │ Source │ Destination │ Action │   │
│   ├──────────┼──────┼──────┼──────────┼────────┼─────────────┼────────┤   │
│   │   100    │AllowHTTP│ 80 │   TCP    │  Any   │    Any      │ Allow  │   │
│   │   110    │AllowHTTPS│443│   TCP    │  Any   │    Any      │ Allow  │   │
│   │   200    │AllowSSH│ 22  │   TCP    │10.0.0.0/8│  Any      │ Allow  │   │
│   │  65000   │AllowVnetInbound│ *  │   *  │VirtualNetwork│VirtualNetwork│Allow│
│   │  65001   │AllowAzureLBInbound│*│   *  │AzureLoadBalancer│ Any  │ Allow│
│   │  65500   │DenyAllInbound│ *  │   *   │  Any   │    Any      │ Deny   │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│   Priority: 100-4096 (lower = higher priority)                              │
│   Default rules: Cannot be deleted, can be overridden                        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 🔧 Hands-On: Creating and Managing NSGs

```bash
# Create NSG
az network nsg create \
    --resource-group $RG \
    --name "Web-NSG" \
    --location $LOCATION

# Add inbound rule - Allow HTTP
az network nsg rule create \
    --resource-group $RG \
    --nsg-name "Web-NSG" \
    --name "AllowHTTP" \
    --priority 100 \
    --direction Inbound \
    --access Allow \
    --protocol Tcp \
    --source-address-prefixes "*" \
    --source-port-ranges "*" \
    --destination-address-prefixes "*" \
    --destination-port-ranges 80

# Add inbound rule - Allow HTTPS
az network nsg rule create \
    --resource-group $RG \
    --nsg-name "Web-NSG" \
    --name "AllowHTTPS" \
    --priority 110 \
    --direction Inbound \
    --access Allow \
    --protocol Tcp \
    --source-address-prefixes "*" \
    --source-port-ranges "*" \
    --destination-address-prefixes "*" \
    --destination-port-ranges 443

# Add inbound rule - Allow SSH from specific IP
az network nsg rule create \
    --resource-group $RG \
    --nsg-name "Web-NSG" \
    --name "AllowSSHFromOffice" \
    --priority 200 \
    --direction Inbound \
    --access Allow \
    --protocol Tcp \
    --source-address-prefixes "203.0.113.0/24" \
    --source-port-ranges "*" \
    --destination-address-prefixes "*" \
    --destination-port-ranges 22

# Add outbound rule - Block internet
az network nsg rule create \
    --resource-group $RG \
    --nsg-name "Web-NSG" \
    --name "DenyInternet" \
    --priority 100 \
    --direction Outbound \
    --access Deny \
    --protocol "*" \
    --source-address-prefixes "*" \
    --source-port-ranges "*" \
    --destination-address-prefixes "Internet" \
    --destination-port-ranges "*"

# Associate NSG with subnet
az network vnet subnet update \
    --resource-group $RG \
    --vnet-name "Prod-VNet" \
    --name "Web-Subnet" \
    --network-security-group "Web-NSG"

# Associate NSG with NIC
az network nic update \
    --resource-group $RG \
    --name "VM-NIC" \
    --network-security-group "Web-NSG"

# List NSG rules
az network nsg rule list \
    --resource-group $RG \
    --nsg-name "Web-NSG" \
    --output table

# View effective security rules
az network nic list-effective-nsg \
    --resource-group $RG \
    --name "VM-NIC"
```

```powershell
# Create NSG with PowerShell
$Rule1 = New-AzNetworkSecurityRuleConfig `
    -Name "AllowHTTP" `
    -Priority 100 `
    -Direction Inbound `
    -Access Allow `
    -Protocol Tcp `
    -SourceAddressPrefix "*" `
    -SourcePortRange "*" `
    -DestinationAddressPrefix "*" `
    -DestinationPortRange 80

$NSG = New-AzNetworkSecurityGroup `
    -Name "Web-NSG" `
    -ResourceGroupName $RG `
    -Location "eastus" `
    -SecurityRules $Rule1

# Associate with subnet
$VNet = Get-AzVirtualNetwork -Name "Prod-VNet" -ResourceGroupName $RG
$Subnet = Get-AzVirtualNetworkSubnetConfig -VirtualNetwork $VNet -Name "Web-Subnet"
$Subnet.NetworkSecurityGroup = $NSG
$VNet | Set-AzVirtualNetwork
```

---

## 2.2 Application Security Groups (ASG)

ASGs allow you to group VMs and define rules based on groups rather than IP addresses.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    APPLICATION SECURITY GROUPS                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   Without ASG:                        With ASG:                             │
│   ┌─────────────────────┐            ┌─────────────────────┐                │
│   │ Allow 10.1.1.4     │            │ Allow WebServers ASG │                │
│   │ Allow 10.1.1.5     │    →       │ Allow AppServers ASG │                │
│   │ Allow 10.1.1.6     │            │                      │                │
│   │ Allow 10.1.1.7     │            │ (New VMs auto-apply) │                │
│   └─────────────────────┘            └─────────────────────┘                │
│                                                                              │
│   Example Rule:                                                              │
│   Allow TCP 80 from WebServers-ASG to AppServers-ASG                        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 🔧 Hands-On: Creating ASGs

```bash
# Create Application Security Groups
az network asg create \
    --resource-group $RG \
    --name "WebServers-ASG" \
    --location $LOCATION

az network asg create \
    --resource-group $RG \
    --name "AppServers-ASG" \
    --location $LOCATION

az network asg create \
    --resource-group $RG \
    --name "DatabaseServers-ASG" \
    --location $LOCATION

# Associate NIC with ASG
az network nic ip-config update \
    --resource-group $RG \
    --nic-name "WebVM-NIC" \
    --name "ipconfig1" \
    --application-security-groups "WebServers-ASG"

# Create NSG rule using ASGs
az network nsg rule create \
    --resource-group $RG \
    --nsg-name "App-NSG" \
    --name "AllowWebToApp" \
    --priority 100 \
    --direction Inbound \
    --access Allow \
    --protocol Tcp \
    --source-asgs "WebServers-ASG" \
    --source-port-ranges "*" \
    --destination-asgs "AppServers-ASG" \
    --destination-port-ranges 8080

az network nsg rule create \
    --resource-group $RG \
    --nsg-name "Data-NSG" \
    --name "AllowAppToDatabase" \
    --priority 100 \
    --direction Inbound \
    --access Allow \
    --protocol Tcp \
    --source-asgs "AppServers-ASG" \
    --source-port-ranges "*" \
    --destination-asgs "DatabaseServers-ASG" \
    --destination-port-ranges 1433
```

---

## 2.3 Evaluate Effective Security Rules

```bash
# View effective security rules for a NIC
az network nic list-effective-nsg \
    --resource-group $RG \
    --name "WebVM-NIC" \
    --output table

# Test specific traffic with IP Flow Verify
az network watcher test-ip-flow \
    --resource-group $RG \
    --vm "WebVM" \
    --direction Inbound \
    --protocol TCP \
    --local 10.1.1.4:80 \
    --remote 0.0.0.0:54321
```

---

## 2.4 Implement Azure Bastion

Azure Bastion provides secure RDP/SSH access without exposing public IPs on VMs.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        AZURE BASTION                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   Traditional:                        With Bastion:                         │
│   ┌─────────┐     ┌─────────┐        ┌─────────┐     ┌─────────────────┐   │
│   │ Internet│────►│ Public  │        │ Internet│────►│ Azure Bastion   │   │
│   │         │     │   IP    │        │         │     │ (TLS over 443)  │   │
│   └─────────┘     └────┬────┘        └─────────┘     └────────┬────────┘   │
│                        │                                      │             │
│                        ▼                                      ▼             │
│                   ┌─────────┐                            ┌─────────┐        │
│                   │   VM    │                            │   VM    │        │
│                   │(Public IP)│                           │(Private IP)│    │
│                   └─────────┘                            └─────────┘        │
│                                                                              │
│   Bastion Benefits:                                                          │
│   • No public IP on VMs                                                      │
│   • No RDP/SSH ports exposed                                                 │
│   • Protection against port scanning                                         │
│   • Access via Azure portal                                                  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 🔧 Hands-On: Deploying Azure Bastion

```bash
# Ensure AzureBastionSubnet exists (must be /26 or larger)
az network vnet subnet create \
    --resource-group $RG \
    --vnet-name "Hub-VNet" \
    --name "AzureBastionSubnet" \
    --address-prefixes 10.0.254.0/26

# Create public IP for Bastion
az network public-ip create \
    --resource-group $RG \
    --name "Bastion-PIP" \
    --sku Standard \
    --allocation-method Static \
    --zone 1 2 3

# Create Bastion host
az network bastion create \
    --resource-group $RG \
    --name "TechCorp-Bastion" \
    --public-ip-address "Bastion-PIP" \
    --vnet-name "Hub-VNet" \
    --location $LOCATION \
    --sku Standard \
    --enable-tunneling true

# Connect to VM via Bastion (opens browser)
# Use Azure Portal: VM → Connect → Bastion

# For native client (SSH/RDP) with Bastion tunneling
az network bastion ssh \
    --name "TechCorp-Bastion" \
    --resource-group $RG \
    --target-resource-id "/subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.Compute/virtualMachines/{vm}" \
    --auth-type password \
    --username azureadmin

# Delete Bastion
az network bastion delete \
    --resource-group $RG \
    --name "TechCorp-Bastion"
```

---

## 2.5 Configure Service Endpoints

Service endpoints extend VNet identity to Azure services.

### 🔧 Hands-On: Creating Service Endpoints

```bash
# Enable service endpoint on subnet
az network vnet subnet update \
    --resource-group $RG \
    --vnet-name "Prod-VNet" \
    --name "App-Subnet" \
    --service-endpoints Microsoft.Storage Microsoft.Sql Microsoft.KeyVault

# Configure storage account to use service endpoint
az storage account network-rule add \
    --resource-group $RG \
    --account-name "techcorpstorage" \
    --vnet-name "Prod-VNet" \
    --subnet "App-Subnet"

az storage account update \
    --resource-group $RG \
    --name "techcorpstorage" \
    --default-action Deny

# List service endpoints
az network vnet subnet show \
    --resource-group $RG \
    --vnet-name "Prod-VNet" \
    --name "App-Subnet" \
    --query serviceEndpoints
```

---

## 2.6 Configure Private Endpoints

Private endpoints bring Azure PaaS services into your VNet with a private IP.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                SERVICE ENDPOINT vs PRIVATE ENDPOINT                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   Service Endpoint:                   Private Endpoint:                     │
│   ┌─────────────────┐                ┌─────────────────┐                   │
│   │    VNet         │                │    VNet         │                   │
│   │  ┌───────────┐  │                │  ┌───────────┐  │                   │
│   │  │  Subnet   │  │                │  │  Subnet   │  │                   │
│   │  │     ↓     │  │                │  │  10.1.1.5 │◄─┼── Private IP     │
│   │  └─────┼─────┘  │                │  └─────┼─────┘  │                   │
│   │        │        │                │        │        │                   │
│   │   Service       │                │   Private       │                   │
│   │   Endpoint      │                │   Endpoint      │                   │
│   └────────┼────────┘                └────────┼────────┘                   │
│            │                                  │                             │
│            ▼                                  ▼                             │
│   ┌─────────────────┐                ┌─────────────────┐                   │
│   │ Storage Account │                │ Storage Account │                   │
│   │ (Public IP)     │                │ (via Private Link)│                 │
│   └─────────────────┘                └─────────────────┘                   │
│                                                                              │
│   Traffic: Still to public IP        Traffic: To private IP in VNet        │
│   Security: VNet rules on PaaS       Security: Full network isolation      │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 🔧 Hands-On: Creating Private Endpoints

```bash
# Create private endpoint for storage account
az network private-endpoint create \
    --resource-group $RG \
    --name "Storage-PrivateEndpoint" \
    --vnet-name "Prod-VNet" \
    --subnet "Data-Subnet" \
    --private-connection-resource-id "/subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.Storage/storageAccounts/techcorpstorage" \
    --group-ids blob \
    --connection-name "StorageBlobConnection"

# Create private DNS zone
az network private-dns zone create \
    --resource-group $RG \
    --name "privatelink.blob.core.windows.net"

# Link DNS zone to VNet
az network private-dns link vnet create \
    --resource-group $RG \
    --zone-name "privatelink.blob.core.windows.net" \
    --name "StorageDNSLink" \
    --virtual-network "Prod-VNet" \
    --registration-enabled false

# Create DNS zone group (auto-register DNS)
az network private-endpoint dns-zone-group create \
    --resource-group $RG \
    --endpoint-name "Storage-PrivateEndpoint" \
    --name "StorageDNSZoneGroup" \
    --private-dns-zone "privatelink.blob.core.windows.net" \
    --zone-name "blob"

# Verify private endpoint
az network private-endpoint show \
    --resource-group $RG \
    --name "Storage-PrivateEndpoint" \
    --query "customDnsConfigs"
```

---

# Part 3: Configure Name Resolution and Load Balancing

## 3.1 Configure Azure DNS

### DNS Zone Types

| Type | Description | Use Case |
|------|-------------|----------|
| **Public DNS Zone** | Internet-facing DNS | Public websites |
| **Private DNS Zone** | VNet internal DNS | Internal name resolution |

### 🔧 Hands-On: Managing Azure DNS

```bash
# Create public DNS zone
az network dns zone create \
    --resource-group $RG \
    --name "techcorp.com"

# Create A record
az network dns record-set a add-record \
    --resource-group $RG \
    --zone-name "techcorp.com" \
    --record-set-name "www" \
    --ipv4-address "20.1.2.3"

# Create CNAME record
az network dns record-set cname set-record \
    --resource-group $RG \
    --zone-name "techcorp.com" \
    --record-set-name "api" \
    --cname "techcorp-api.azurewebsites.net"

# Create MX record
az network dns record-set mx add-record \
    --resource-group $RG \
    --zone-name "techcorp.com" \
    --record-set-name "@" \
    --exchange "mail.techcorp.com" \
    --preference 10

# Create TXT record (for verification)
az network dns record-set txt add-record \
    --resource-group $RG \
    --zone-name "techcorp.com" \
    --record-set-name "@" \
    --value "v=spf1 include:spf.protection.outlook.com -all"

# List records
az network dns record-set list \
    --resource-group $RG \
    --zone-name "techcorp.com" \
    --output table

# Get name servers
az network dns zone show \
    --resource-group $RG \
    --name "techcorp.com" \
    --query nameServers

# Create private DNS zone
az network private-dns zone create \
    --resource-group $RG \
    --name "techcorp.internal"

# Link private zone to VNet
az network private-dns link vnet create \
    --resource-group $RG \
    --zone-name "techcorp.internal" \
    --name "ProdVNetLink" \
    --virtual-network "Prod-VNet" \
    --registration-enabled true  # Auto-register VM DNS

# Add record to private zone
az network private-dns record-set a add-record \
    --resource-group $RG \
    --zone-name "techcorp.internal" \
    --record-set-name "database" \
    --ipv4-address "10.1.3.10"
```

---

## 3.2 Configure Azure Load Balancer

### Load Balancer Types

| Feature | Basic | Standard |
|---------|-------|----------|
| Backend pool size | Up to 300 | Up to 1000 |
| Health probes | TCP, HTTP | TCP, HTTP, HTTPS |
| Availability Zones | Not supported | Zone-redundant |
| SLA | None | 99.99% |
| Diagnostics | Not supported | Azure Monitor |
| HA Ports | Not supported | Supported |

### 🔧 Hands-On: Creating Load Balancers

```bash
# Create public load balancer
az network lb create \
    --resource-group $RG \
    --name "Web-LB" \
    --sku Standard \
    --public-ip-address "LB-PIP" \
    --frontend-ip-name "FrontEnd" \
    --backend-pool-name "BackendPool"

# Create public IP for LB
az network public-ip create \
    --resource-group $RG \
    --name "LB-PIP" \
    --sku Standard \
    --zone 1 2 3

# Create health probe
az network lb probe create \
    --resource-group $RG \
    --lb-name "Web-LB" \
    --name "HealthProbe" \
    --protocol Http \
    --port 80 \
    --path "/"

# Create load balancing rule
az network lb rule create \
    --resource-group $RG \
    --lb-name "Web-LB" \
    --name "HTTPRule" \
    --protocol Tcp \
    --frontend-port 80 \
    --backend-port 80 \
    --frontend-ip-name "FrontEnd" \
    --backend-pool-name "BackendPool" \
    --probe-name "HealthProbe" \
    --idle-timeout 4 \
    --enable-tcp-reset true

# Add VM NICs to backend pool
az network nic ip-config address-pool add \
    --resource-group $RG \
    --nic-name "WebVM1-NIC" \
    --ip-config-name "ipconfig1" \
    --lb-name "Web-LB" \
    --address-pool "BackendPool"

# Create inbound NAT rule (for RDP/SSH to specific VM)
az network lb inbound-nat-rule create \
    --resource-group $RG \
    --lb-name "Web-LB" \
    --name "SSH-VM1" \
    --protocol Tcp \
    --frontend-port 50001 \
    --backend-port 22 \
    --frontend-ip-name "FrontEnd"

# Create internal load balancer
az network lb create \
    --resource-group $RG \
    --name "Internal-LB" \
    --sku Standard \
    --vnet-name "Prod-VNet" \
    --subnet "App-Subnet" \
    --frontend-ip-name "FrontEnd" \
    --backend-pool-name "BackendPool" \
    --private-ip-address 10.1.2.100

# List LB configuration
az network lb show \
    --resource-group $RG \
    --name "Web-LB"
```

```powershell
# Create Load Balancer with PowerShell
$FrontendIP = New-AzLoadBalancerFrontendIpConfig `
    -Name "FrontEnd" `
    -PublicIpAddressId $PublicIP.Id

$BackendPool = New-AzLoadBalancerBackendAddressPoolConfig `
    -Name "BackendPool"

$HealthProbe = New-AzLoadBalancerProbeConfig `
    -Name "HealthProbe" `
    -Protocol Http `
    -Port 80 `
    -IntervalInSeconds 15 `
    -ProbeCount 2 `
    -RequestPath "/"

$LBRule = New-AzLoadBalancerRuleConfig `
    -Name "HTTPRule" `
    -FrontendIpConfigurationId $FrontendIP.Id `
    -BackendAddressPoolId $BackendPool.Id `
    -ProbeId $HealthProbe.Id `
    -Protocol Tcp `
    -FrontendPort 80 `
    -BackendPort 80

$LB = New-AzLoadBalancer `
    -Name "Web-LB" `
    -ResourceGroupName $RG `
    -Location "eastus" `
    -Sku Standard `
    -FrontendIpConfiguration $FrontendIP `
    -BackendAddressPool $BackendPool `
    -Probe $HealthProbe `
    -LoadBalancingRule $LBRule
```

---

## 3.3 Troubleshoot Load Balancing

```bash
# Check backend pool health
az network lb show \
    --resource-group $RG \
    --name "Web-LB" \
    --query "backendAddressPools"

# View health probe status (via metrics)
# Use Azure Portal: Load Balancer → Metrics → Health Probe Status

# Common issues:
# 1. Health probe failing - check port, path, NSG rules
# 2. No backend pool members - verify NIC association
# 3. Connectivity issues - check NSG allows LB traffic

# Test connectivity
az network watcher test-connectivity \
    --resource-group $RG \
    --source-resource "TestVM" \
    --dest-address "LB-public-IP" \
    --dest-port 80
```

---

## 📝 Practice Questions

### Question 1
**Two VNets in the same region need to communicate. VNet1 is peered with VNet2, and VNet2 is peered with VNet3. Can VNet1 communicate with VNet3?**

A) Yes, through VNet2  
B) No, peering is not transitive  
C) Yes, if gateway transit is enabled  
D) Only with a VPN gateway

<details>
<summary>Click to reveal answer</summary>

**Answer: B) No, peering is not transitive**

Explanation: VNet peering is non-transitive. VNet1 can only communicate with VNet3 if there's a direct peering between them, or if you configure routing through a Network Virtual Appliance (NVA) in VNet2.

</details>

---

### Question 2
**A subnet has both an NSG attached at the subnet level and individual NSGs on VMs. How are the rules evaluated?**

A) Only subnet NSG is evaluated  
B) Only VM NSG is evaluated  
C) Both are evaluated - subnet first for inbound, NIC first for outbound  
D) Both are evaluated - NIC first for inbound, subnet first for outbound

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Both are evaluated - subnet first for inbound, NIC first for outbound**

Explanation: 
- Inbound: Subnet NSG → NIC NSG → VM
- Outbound: VM → NIC NSG → Subnet NSG
Traffic must be allowed by BOTH NSGs.

</details>

---

### Question 3
**You need to provide secure RDP access to VMs without exposing public IPs. What should you implement?**

A) Point-to-Site VPN  
B) Azure Bastion  
C) Application Gateway  
D) ExpressRoute

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Azure Bastion**

Explanation: Azure Bastion provides secure RDP/SSH access through the Azure portal over TLS (port 443). VMs don't need public IPs, and no RDP/SSH ports are exposed to the internet.

</details>

---

### Question 4
**A storage account needs to be accessible only from a specific subnet. What should you configure?**

A) Public access with IP restrictions  
B) Service endpoint on the subnet and storage firewall  
C) Azure Bastion  
D) VNet peering

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Service endpoint on the subnet and storage firewall**

Explanation: Enable the Microsoft.Storage service endpoint on the subnet, then configure the storage account firewall to allow access only from that subnet.

</details>

---

### Question 5
**A Standard Load Balancer's health probe is failing for all backend VMs. The VMs are running and responding to requests locally. What is the most likely cause?**

A) The VMs don't have public IPs  
B) NSG is blocking the health probe traffic  
C) The load balancer SKU is wrong  
D) The VMs are in different availability zones

<details>
<summary>Click to reveal answer</summary>

**Answer: B) NSG is blocking the health probe traffic**

Explanation: The NSG must allow inbound traffic from the Azure Load Balancer (service tag: AzureLoadBalancer) on the health probe port. Standard Load Balancers require explicit NSG rules.

</details>

---

## 🔗 Additional Resources

| Resource | Description | Link |
|----------|-------------|------|
| Virtual Networks | VNet documentation | [Link](https://learn.microsoft.com/en-us/azure/virtual-network/) |
| NSG Documentation | Security groups guide | [Link](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview) |
| Azure Bastion | Bastion service guide | [Link](https://learn.microsoft.com/en-us/azure/bastion/) |
| Private Link | Private endpoint guide | [Link](https://learn.microsoft.com/en-us/azure/private-link/) |
| Azure DNS | DNS service documentation | [Link](https://learn.microsoft.com/en-us/azure/dns/) |
| Load Balancer | Load balancing guide | [Link](https://learn.microsoft.com/en-us/azure/load-balancer/) |

---

## ✅ Module Checklist

Before moving to the next module, ensure you can:

- [ ] Create and configure virtual networks and subnets
- [ ] Set up VNet peering (regional and global)
- [ ] Configure public IP addresses
- [ ] Create and manage user-defined routes
- [ ] Create and configure NSGs with rules
- [ ] Use Application Security Groups
- [ ] Deploy and configure Azure Bastion
- [ ] Configure service endpoints
- [ ] Create private endpoints with private DNS
- [ ] Set up Azure DNS zones (public and private)
- [ ] Create and configure load balancers
- [ ] Troubleshoot network connectivity

---

**Next Module**: [Module 5: Monitor and Maintain Azure Resources](05-monitor-and-maintain-azure-resources.md) →
