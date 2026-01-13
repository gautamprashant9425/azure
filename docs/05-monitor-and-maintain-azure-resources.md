# Module 5: Monitor and Maintain Azure Resources (10-15%)

## 📋 Module Overview

This module covers monitoring, alerting, backup, and disaster recovery - essential skills for maintaining Azure infrastructure. While it has the lowest weightage, these topics are critical for real-world administration.

| Topic | Weightage | Importance |
|-------|-----------|------------|
| Azure Monitor | High | ⭐⭐⭐⭐⭐ |
| Alerts and Action Groups | High | ⭐⭐⭐⭐⭐ |
| Azure Backup | Critical | ⭐⭐⭐⭐⭐ |
| Azure Site Recovery | High | ⭐⭐⭐⭐ |

---

## 🎯 Learning Objectives

By the end of this module, you will be able to:
- Configure Azure Monitor and interpret metrics
- Query and analyze logs using Log Analytics
- Set up alerts and action groups
- Configure VM Insights and Network Watcher
- Create and manage backup vaults
- Configure backup policies and perform restore operations
- Implement Azure Site Recovery for disaster recovery

---

## 🏗️ Project Context: Monitoring and Protecting TechCorp's Infrastructure

**Scenario**: With all infrastructure deployed, we now need to implement comprehensive monitoring and protection for TechCorp's Azure environment.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TECHCORP MONITORING ARCHITECTURE                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                         Azure Monitor                                │   │
│   │   ┌────────────────┐  ┌────────────────┐  ┌────────────────┐       │   │
│   │   │    Metrics     │  │     Logs       │  │    Alerts      │       │   │
│   │   │   (Real-time)  │  │ (Log Analytics)│  │ (Notifications)│       │   │
│   │   └───────┬────────┘  └───────┬────────┘  └───────┬────────┘       │   │
│   │           │                    │                    │               │   │
│   │           ▼                    ▼                    ▼               │   │
│   │   ┌─────────────────────────────────────────────────────────────┐   │   │
│   │   │              Azure Monitor Insights                          │   │   │
│   │   │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │   │   │
│   │   │  │VM Insight│  │Container │  │ Network  │  │Application│    │   │   │
│   │   │  │          │  │ Insights │  │ Insights │  │ Insights  │    │   │   │
│   │   │  └──────────┘  └──────────┘  └──────────┘  └──────────┘    │   │   │
│   │   └─────────────────────────────────────────────────────────────┘   │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                         Protection                                   │   │
│   │   ┌────────────────────────┐  ┌────────────────────────┐           │   │
│   │   │    Azure Backup        │  │   Azure Site Recovery  │           │   │
│   │   │  • VM Backups          │  │  • Disaster Recovery   │           │   │
│   │   │  • File Recovery       │  │  • Failover/Failback   │           │   │
│   │   │  • SQL/SAP Backup      │  │  • Cross-region DR     │           │   │
│   │   └────────────────────────┘  └────────────────────────┘           │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

# Part 1: Monitor Resources in Azure

## 1.1 Understanding Azure Monitor

### Azure Monitor Components

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        AZURE MONITOR ARCHITECTURE                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   Data Sources:                                                              │
│   ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐         │
│   │Application│ │   OS     │ │  Azure   │ │Subscription│ │  Tenant  │        │
│   │   Data   │ │  Data    │ │ Resource │ │   Data   │ │   Data   │         │
│   └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘         │
│        │            │            │            │            │                 │
│        └────────────┴─────┬──────┴────────────┴────────────┘                │
│                           │                                                  │
│                           ▼                                                  │
│   Data Platform:                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                                                                      │   │
│   │   ┌──────────────────────┐     ┌──────────────────────┐             │   │
│   │   │       Metrics        │     │        Logs          │             │   │
│   │   │  • Numeric values    │     │  • Text records      │             │   │
│   │   │  • Time-series       │     │  • Structured data   │             │   │
│   │   │  • Near real-time    │     │  • Rich queries      │             │   │
│   │   │  • 93 days retention │     │  • Up to 2 years     │             │   │
│   │   └──────────────────────┘     └──────────────────────┘             │   │
│   │                                                                      │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                           │                                                  │
│                           ▼                                                  │
│   Consumption:                                                               │
│   ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐         │
│   │ Insights │ │Visualize │ │ Analyze  │ │  Alerts  │ │Autoscale │         │
│   │          │ │(Dashboards)│ │  (KQL)   │ │          │ │          │        │
│   └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘         │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Metrics vs Logs

| Feature | Metrics | Logs |
|---------|---------|------|
| Data Type | Numeric values | Text, structured data |
| Collection | Automatic | Requires configuration |
| Latency | Near real-time | Minutes delay |
| Query Language | Metrics explorer | KQL (Kusto) |
| Retention | 93 days | Configurable (up to 2 years) |
| Cost | Included | Based on ingestion |

---

## 1.2 Interpret Metrics in Azure Monitor

### Common VM Metrics

| Metric | Description | Alert Threshold Example |
|--------|-------------|------------------------|
| Percentage CPU | CPU utilization | > 80% |
| Available Memory Bytes | Free memory | < 500 MB |
| Disk Read/Write Bytes | Disk I/O | Varies |
| Network In/Out | Network traffic | Anomaly detection |
| OS Disk Queue Depth | Disk queue length | > 10 |

### 🔧 Hands-On: Working with Metrics

```bash
# Set variables
RG="TechCorp-Prod-RG"
VM_NAME="techcorp-prod-vm"

# List available metrics for a VM
az monitor metrics list-definitions \
    --resource "/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.Compute/virtualMachines/$VM_NAME" \
    --output table

# Get CPU metrics for last hour
az monitor metrics list \
    --resource "/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.Compute/virtualMachines/$VM_NAME" \
    --metric "Percentage CPU" \
    --interval PT1M \
    --start-time $(date -u -v-1H '+%Y-%m-%dT%H:%M:%SZ') \
    --end-time $(date -u '+%Y-%m-%dT%H:%M:%SZ')

# Get multiple metrics
az monitor metrics list \
    --resource "/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.Compute/virtualMachines/$VM_NAME" \
    --metrics "Percentage CPU" "Available Memory Bytes" "Network In" \
    --aggregation Average Maximum \
    --interval PT5M

# Get storage account metrics
az monitor metrics list \
    --resource "/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.Storage/storageAccounts/techcorpstorage" \
    --metric "UsedCapacity" \
    --aggregation Average
```

```powershell
# Get metrics with PowerShell
$VM = Get-AzVM -ResourceGroupName "TechCorp-Prod-RG" -Name "techcorp-prod-vm"

$Metrics = Get-AzMetric `
    -ResourceId $VM.Id `
    -MetricName "Percentage CPU" `
    -TimeGrain 00:01:00 `
    -StartTime (Get-Date).AddHours(-1) `
    -EndTime (Get-Date) `
    -AggregationType Average

$Metrics.Data | Select-Object TimeStamp, Average
```

---

## 1.3 Configure Log Settings in Azure Monitor

### Log Analytics Workspace

A Log Analytics workspace is the central location for collecting and analyzing log data.

### 🔧 Hands-On: Creating Log Analytics Workspace

```bash
# Create Log Analytics workspace
az monitor log-analytics workspace create \
    --resource-group $RG \
    --workspace-name "TechCorp-Logs" \
    --location "eastus" \
    --retention-time 30 \
    --sku PerGB2018

# Get workspace ID
WORKSPACE_ID=$(az monitor log-analytics workspace show \
    --resource-group $RG \
    --workspace-name "TechCorp-Logs" \
    --query customerId -o tsv)

# Get workspace key
WORKSPACE_KEY=$(az monitor log-analytics workspace get-shared-keys \
    --resource-group $RG \
    --workspace-name "TechCorp-Logs" \
    --query primarySharedKey -o tsv)

# Enable diagnostic settings for a VM
az monitor diagnostic-settings create \
    --name "VM-Diagnostics" \
    --resource "/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.Compute/virtualMachines/$VM_NAME" \
    --workspace "/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.OperationalInsights/workspaces/TechCorp-Logs" \
    --metrics '[{"category":"AllMetrics","enabled":true}]'

# Enable diagnostic settings for storage account
az monitor diagnostic-settings create \
    --name "Storage-Diagnostics" \
    --resource "/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.Storage/storageAccounts/techcorpstorage/blobServices/default" \
    --workspace "/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.OperationalInsights/workspaces/TechCorp-Logs" \
    --logs '[{"category":"StorageRead","enabled":true},{"category":"StorageWrite","enabled":true},{"category":"StorageDelete","enabled":true}]' \
    --metrics '[{"category":"AllMetrics","enabled":true}]'

# List diagnostic settings
az monitor diagnostic-settings list \
    --resource "/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.Compute/virtualMachines/$VM_NAME"
```

```powershell
# Create Log Analytics Workspace
$Workspace = New-AzOperationalInsightsWorkspace `
    -ResourceGroupName "TechCorp-Prod-RG" `
    -Name "TechCorp-Logs" `
    -Location "eastus" `
    -Sku PerGB2018 `
    -RetentionInDays 30

# Enable diagnostics for a resource
$VM = Get-AzVM -ResourceGroupName "TechCorp-Prod-RG" -Name "techcorp-prod-vm"

Set-AzDiagnosticSetting `
    -ResourceId $VM.Id `
    -WorkspaceId $Workspace.ResourceId `
    -Enabled $true `
    -Name "VM-Diagnostics" `
    -MetricCategory AllMetrics
```

---

## 1.4 Query and Analyze Logs

### Kusto Query Language (KQL) Basics

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        KQL QUERY STRUCTURE                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   TableName                      ← Start with table                         │
│   | where TimeGenerated > ago(1h)  ← Filter rows                           │
│   | where Column == "value"        ← More filters                          │
│   | project Column1, Column2       ← Select columns                        │
│   | summarize count() by Column    ← Aggregate                             │
│   | order by Count desc            ← Sort                                  │
│   | take 10                        ← Limit results                         │
│                                                                              │
│   Common Operators:                                                          │
│   • where    - Filter rows                                                   │
│   • project  - Select/rename columns                                        │
│   • summarize - Aggregate (count, sum, avg)                                 │
│   • extend   - Create calculated columns                                    │
│   • join     - Combine tables                                               │
│   • render   - Visualize results                                            │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Common KQL Queries

```kusto
// Get VM heartbeat data
Heartbeat
| where TimeGenerated > ago(1h)
| summarize LastHeartbeat = max(TimeGenerated) by Computer
| order by LastHeartbeat desc

// Find failed login attempts
SecurityEvent
| where TimeGenerated > ago(24h)
| where EventID == 4625
| summarize FailedAttempts = count() by Account, Computer
| order by FailedAttempts desc
| take 10

// VM performance - CPU over 80%
Perf
| where TimeGenerated > ago(1h)
| where ObjectName == "Processor" and CounterName == "% Processor Time"
| where CounterValue > 80
| summarize AvgCPU = avg(CounterValue) by Computer, bin(TimeGenerated, 5m)
| render timechart

// Available memory
Perf
| where TimeGenerated > ago(1h)
| where ObjectName == "Memory" and CounterName == "Available MBytes"
| summarize AvgMemoryMB = avg(CounterValue) by Computer, bin(TimeGenerated, 5m)
| render timechart

// Azure Activity Log - resource changes
AzureActivity
| where TimeGenerated > ago(24h)
| where OperationNameValue contains "write" or OperationNameValue contains "delete"
| project TimeGenerated, Caller, OperationNameValue, ResourceGroup, Resource
| order by TimeGenerated desc

// Storage account access
StorageBlobLogs
| where TimeGenerated > ago(1h)
| where OperationName == "GetBlob"
| summarize AccessCount = count() by CallerIpAddress
| order by AccessCount desc

// Failed operations
AzureDiagnostics
| where TimeGenerated > ago(24h)
| where ResultType == "Failed"
| summarize FailedOps = count() by Resource, OperationName
| order by FailedOps desc

// Network traffic by VM
VMConnection
| where TimeGenerated > ago(1h)
| summarize 
    BytesSent = sum(BytesSent),
    BytesReceived = sum(BytesReceived)
    by Computer, DestinationIp
| order by BytesSent desc
```

### 🔧 Hands-On: Running Log Queries

```bash
# Run a log query
az monitor log-analytics query \
    --workspace "/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.OperationalInsights/workspaces/TechCorp-Logs" \
    --analytics-query "Heartbeat | summarize count() by Computer"

# Export query results
az monitor log-analytics query \
    --workspace "/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.OperationalInsights/workspaces/TechCorp-Logs" \
    --analytics-query "Perf | where ObjectName == 'Processor' | summarize avg(CounterValue) by Computer" \
    --output table
```

---

## 1.5 Set Up Alert Rules and Action Groups

### Alert Types

| Alert Type | Trigger | Use Case |
|------------|---------|----------|
| **Metric Alert** | Metric threshold | CPU > 80%, Memory < 1GB |
| **Log Alert** | Log query results | Error count > 10 |
| **Activity Log Alert** | Azure operations | VM deleted, resource modified |
| **Smart Detection** | AI/ML anomalies | Unusual patterns |

### Action Group Actions

| Action | Description |
|--------|-------------|
| Email/SMS | Send notifications |
| Azure Function | Run serverless code |
| Logic App | Trigger workflow |
| Webhook | Call external URL |
| ITSM | Create ticket in ITSM tool |
| Automation Runbook | Run PowerShell script |

### 🔧 Hands-On: Creating Alerts

```bash
# Create action group
az monitor action-group create \
    --resource-group $RG \
    --name "TechCorp-AlertGroup" \
    --short-name "TechCorpAG" \
    --action email admin admin@techcorp.com \
    --action sms oncall 1 5555551234

# Create metric alert - High CPU
az monitor metrics alert create \
    --resource-group $RG \
    --name "High-CPU-Alert" \
    --description "Alert when CPU > 80%" \
    --scopes "/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.Compute/virtualMachines/$VM_NAME" \
    --condition "avg Percentage CPU > 80" \
    --window-size 5m \
    --evaluation-frequency 1m \
    --action "/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.Insights/actionGroups/TechCorp-AlertGroup" \
    --severity 2

# Create metric alert - Low memory
az monitor metrics alert create \
    --resource-group $RG \
    --name "Low-Memory-Alert" \
    --description "Alert when available memory < 1GB" \
    --scopes "/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.Compute/virtualMachines/$VM_NAME" \
    --condition "avg Available Memory Bytes < 1073741824" \
    --window-size 5m \
    --evaluation-frequency 1m \
    --action "/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.Insights/actionGroups/TechCorp-AlertGroup" \
    --severity 1

# Create log-based alert (scheduled query rule)
az monitor scheduled-query create \
    --resource-group $RG \
    --name "Failed-Logins-Alert" \
    --scopes "/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.OperationalInsights/workspaces/TechCorp-Logs" \
    --condition "count > 5" \
    --condition-query "SecurityEvent | where EventID == 4625 | summarize count()" \
    --evaluation-frequency 5m \
    --window-size 5m \
    --action-groups "/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.Insights/actionGroups/TechCorp-AlertGroup" \
    --severity 2

# Create Activity Log alert - VM deleted
az monitor activity-log alert create \
    --resource-group $RG \
    --name "VM-Deleted-Alert" \
    --description "Alert when any VM is deleted" \
    --condition category=Administrative operationName="Microsoft.Compute/virtualMachines/delete" \
    --scope "/subscriptions/{sub-id}" \
    --action-group "/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.Insights/actionGroups/TechCorp-AlertGroup"

# List alerts
az monitor metrics alert list --resource-group $RG --output table

# List fired alerts
az monitor activity-log list \
    --resource-group $RG \
    --start-time $(date -u -v-1d '+%Y-%m-%dT%H:%M:%SZ') \
    --filter "eventTimestamp ge '$(date -u -v-1d '+%Y-%m-%dT%H:%M:%SZ')'" \
    --query "[?category=='Alert']"
```

```powershell
# Create Action Group
$EmailReceiver = New-AzActionGroupEmailReceiverObject `
    -Name "AdminEmail" `
    -EmailAddress "admin@techcorp.com"

$ActionGroup = New-AzActionGroup `
    -ResourceGroupName "TechCorp-Prod-RG" `
    -Name "TechCorp-AlertGroup" `
    -ShortName "TechCorpAG" `
    -EmailReceiver $EmailReceiver `
    -Location "Global"

# Create Metric Alert
$Condition = New-AzMetricAlertRuleV2Criteria `
    -MetricName "Percentage CPU" `
    -Operator GreaterThan `
    -Threshold 80 `
    -TimeAggregation Average

$VM = Get-AzVM -ResourceGroupName "TechCorp-Prod-RG" -Name "techcorp-prod-vm"

Add-AzMetricAlertRuleV2 `
    -Name "High-CPU-Alert" `
    -ResourceGroupName "TechCorp-Prod-RG" `
    -WindowSize 00:05:00 `
    -Frequency 00:01:00 `
    -TargetResourceId $VM.Id `
    -Condition $Condition `
    -ActionGroupId $ActionGroup.Id `
    -Severity 2
```

---

## 1.6 Configure VM Insights, Storage Insights, and Network Watcher

### VM Insights

```bash
# Enable VM Insights (requires Azure Monitor Agent)
az vm extension set \
    --resource-group $RG \
    --vm-name $VM_NAME \
    --name AzureMonitorLinuxAgent \
    --publisher Microsoft.Azure.Monitor \
    --version 1.0

# Associate with Data Collection Rule
az monitor data-collection rule create \
    --resource-group $RG \
    --name "TechCorp-DCR" \
    --location "eastus" \
    --data-flows '[{"streams":["Microsoft-InsightsMetrics","Microsoft-Perf"],"destinations":["la-destination"]}]' \
    --destinations '{"logAnalytics":[{"name":"la-destination","workspaceResourceId":"/subscriptions/{sub-id}/resourceGroups/'"$RG"'/providers/Microsoft.OperationalInsights/workspaces/TechCorp-Logs"}]}'
```

### Network Watcher

```bash
# Enable Network Watcher
az network watcher configure \
    --resource-group "NetworkWatcherRG" \
    --locations "eastus" \
    --enabled true

# Connection Monitor - Monitor connectivity
az network watcher connection-monitor create \
    --resource-group "NetworkWatcherRG" \
    --name "WebToApp-Monitor" \
    --location "eastus" \
    --endpoint source-resource-id="/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.Compute/virtualMachines/WebVM" \
              source-name="WebVM" \
    --endpoint dest-resource-id="/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.Compute/virtualMachines/AppVM" \
              dest-name="AppVM" \
    --test-group name="HTTP-Test" \
               sources="WebVM" \
               destinations="AppVM" \
               test-configurations="HTTP-Config" \
    --test-config name="HTTP-Config" \
                 protocol="Http" \
                 http-method="Get" \
                 http-port=80

# Flow Logs - Enable NSG flow logging
az network watcher flow-log create \
    --resource-group $RG \
    --name "NSG-FlowLog" \
    --nsg "Web-NSG" \
    --storage-account "techcorpstorage" \
    --workspace "/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.OperationalInsights/workspaces/TechCorp-Logs" \
    --enabled true \
    --retention 30 \
    --traffic-analytics true

# Packet Capture - Capture network traffic
az network watcher packet-capture create \
    --resource-group $RG \
    --vm $VM_NAME \
    --name "Capture-01" \
    --storage-account "techcorpstorage" \
    --storage-path "/captures/capture01.cap" \
    --time-limit 60
```

---

# Part 2: Implement Backup and Recovery

## 2.1 Understanding Azure Backup

### Backup Vault Types

| Vault Type | Purpose | Workloads |
|------------|---------|-----------|
| **Recovery Services Vault** | Traditional backup | VMs, SQL, SAP HANA, Files |
| **Backup Vault** | Modern backup | Azure Disks, Blobs, PostgreSQL |

### Backup Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        AZURE BACKUP ARCHITECTURE                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   Workloads                           Recovery Services Vault               │
│   ┌──────────┐                       ┌────────────────────────────────────┐ │
│   │ Azure VMs│ ────────────────────► │  ┌──────────────────────────────┐ │ │
│   └──────────┘                       │  │     Backup Policy            │ │ │
│   ┌──────────┐                       │  │  • Schedule (Daily/Weekly)   │ │ │
│   │ SQL in VM│ ────────────────────► │  │  • Retention (Days/Weeks/    │ │ │
│   └──────────┘                       │  │    Months/Years)             │ │ │
│   ┌──────────┐                       │  │  • Snapshot tier              │ │ │
│   │ Files    │ ────────────────────► │  │  • Vault tier                │ │ │
│   └──────────┘                       │  └──────────────────────────────┘ │ │
│   ┌──────────┐                       │                                    │ │
│   │ SAP HANA │ ────────────────────► │  ┌──────────────────────────────┐ │ │
│   └──────────┘                       │  │     Backup Storage           │ │ │
│   ┌──────────┐                       │  │  • GRS (Default)              │ │ │
│   │On-premises│ ───(MARS Agent)────► │  │  • LRS                        │ │ │
│   └──────────┘                       │  │  • ZRS                        │ │ │
│                                       │  └──────────────────────────────┘ │ │
│                                       └────────────────────────────────────┘ │
│                                                                              │
│   Backup Types:                                                              │
│   • Full backup - Complete copy                                              │
│   • Incremental - Only changes (default for VMs)                            │
│   • Differential - Changes since last full                                  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2.2 Create Recovery Services and Backup Vaults

### 🔧 Hands-On: Creating Vaults

```bash
# Create Recovery Services Vault
az backup vault create \
    --resource-group $RG \
    --name "TechCorp-RSV" \
    --location "eastus"

# Set storage redundancy (must be done before first backup)
az backup vault backup-properties set \
    --resource-group $RG \
    --name "TechCorp-RSV" \
    --backup-storage-redundancy GeoRedundant

# Create Backup Vault (for modern workloads)
az dataprotection backup-vault create \
    --resource-group $RG \
    --vault-name "TechCorp-BV" \
    --location "eastus" \
    --storage-setting datastore-type="VaultStore" type="GeoRedundant"

# List vaults
az backup vault list --resource-group $RG --output table
```

```powershell
# Create Recovery Services Vault
New-AzRecoveryServicesVault `
    -ResourceGroupName "TechCorp-Prod-RG" `
    -Name "TechCorp-RSV" `
    -Location "eastus"

# Set vault context
$Vault = Get-AzRecoveryServicesVault -Name "TechCorp-RSV"
Set-AzRecoveryServicesVaultContext -Vault $Vault

# Set storage redundancy
Set-AzRecoveryServicesBackupProperty `
    -Vault $Vault `
    -BackupStorageRedundancy GeoRedundant
```

---

## 2.3 Create and Configure Backup Policies

### 🔧 Hands-On: Creating Backup Policies

```bash
# Get default VM backup policy
az backup policy show \
    --resource-group $RG \
    --vault-name "TechCorp-RSV" \
    --name "DefaultPolicy"

# Create custom backup policy
cat > backup-policy.json << 'EOF'
{
  "name": "DailyBackupPolicy",
  "properties": {
    "backupManagementType": "AzureIaasVM",
    "schedulePolicy": {
      "schedulePolicyType": "SimpleSchedulePolicy",
      "scheduleRunFrequency": "Daily",
      "scheduleRunTimes": ["2024-01-01T02:00:00Z"]
    },
    "retentionPolicy": {
      "retentionPolicyType": "LongTermRetentionPolicy",
      "dailySchedule": {
        "retentionTimes": ["2024-01-01T02:00:00Z"],
        "retentionDuration": {
          "count": 30,
          "durationType": "Days"
        }
      },
      "weeklySchedule": {
        "daysOfTheWeek": ["Sunday"],
        "retentionTimes": ["2024-01-01T02:00:00Z"],
        "retentionDuration": {
          "count": 12,
          "durationType": "Weeks"
        }
      },
      "monthlySchedule": {
        "retentionScheduleFormatType": "Weekly",
        "retentionScheduleWeekly": {
          "daysOfTheWeek": ["Sunday"],
          "weeksOfTheMonth": ["First"]
        },
        "retentionTimes": ["2024-01-01T02:00:00Z"],
        "retentionDuration": {
          "count": 12,
          "durationType": "Months"
        }
      },
      "yearlySchedule": {
        "retentionScheduleFormatType": "Weekly",
        "monthsOfYear": ["January"],
        "retentionScheduleWeekly": {
          "daysOfTheWeek": ["Sunday"],
          "weeksOfTheMonth": ["First"]
        },
        "retentionTimes": ["2024-01-01T02:00:00Z"],
        "retentionDuration": {
          "count": 10,
          "durationType": "Years"
        }
      }
    },
    "instantRpRetentionRangeInDays": 5,
    "timeZone": "UTC"
  }
}
EOF

az backup policy create \
    --resource-group $RG \
    --vault-name "TechCorp-RSV" \
    --name "DailyBackupPolicy" \
    --policy backup-policy.json

# List policies
az backup policy list \
    --resource-group $RG \
    --vault-name "TechCorp-RSV" \
    --output table
```

```powershell
# Create backup policy
$SchPol = Get-AzRecoveryServicesBackupSchedulePolicyObject -WorkloadType "AzureVM"
$RetPol = Get-AzRecoveryServicesBackupRetentionPolicyObject -WorkloadType "AzureVM"

# Customize schedule - Daily at 2 AM
$SchPol.ScheduleRunTimes.Clear()
$ScheduleTime = (Get-Date "02:00:00").ToUniversalTime()
$SchPol.ScheduleRunTimes.Add($ScheduleTime)

# Customize retention - 30 days daily, 12 weeks weekly
$RetPol.DailySchedule.DurationCountInDays = 30
$RetPol.WeeklySchedule.DurationCountInWeeks = 12

# Create policy
New-AzRecoveryServicesBackupProtectionPolicy `
    -Name "DailyBackupPolicy" `
    -WorkloadType AzureVM `
    -RetentionPolicy $RetPol `
    -SchedulePolicy $SchPol
```

---

## 2.4 Perform Backup and Restore Operations

### 🔧 Hands-On: VM Backup and Restore

```bash
# Enable backup for VM
az backup protection enable-for-vm \
    --resource-group $RG \
    --vault-name "TechCorp-RSV" \
    --vm $VM_NAME \
    --policy-name "DailyBackupPolicy"

# Trigger immediate backup
az backup protection backup-now \
    --resource-group $RG \
    --vault-name "TechCorp-RSV" \
    --container-name "IaasVMContainer;iaasvmcontainerv2;$RG;$VM_NAME" \
    --item-name "VM;iaasvmcontainerv2;$RG;$VM_NAME" \
    --retain-until "31-12-2024"

# List backup items
az backup item list \
    --resource-group $RG \
    --vault-name "TechCorp-RSV" \
    --output table

# List recovery points
az backup recoverypoint list \
    --resource-group $RG \
    --vault-name "TechCorp-RSV" \
    --container-name "IaasVMContainer;iaasvmcontainerv2;$RG;$VM_NAME" \
    --item-name "VM;iaasvmcontainerv2;$RG;$VM_NAME" \
    --output table

# Restore VM to original location
RECOVERY_POINT=$(az backup recoverypoint list \
    --resource-group $RG \
    --vault-name "TechCorp-RSV" \
    --container-name "IaasVMContainer;iaasvmcontainerv2;$RG;$VM_NAME" \
    --item-name "VM;iaasvmcontainerv2;$RG;$VM_NAME" \
    --query "[0].name" -o tsv)

az backup restore restore-disks \
    --resource-group $RG \
    --vault-name "TechCorp-RSV" \
    --container-name "IaasVMContainer;iaasvmcontainerv2;$RG;$VM_NAME" \
    --item-name "VM;iaasvmcontainerv2;$RG;$VM_NAME" \
    --rp-name $RECOVERY_POINT \
    --storage-account "techcorpstorage" \
    --target-resource-group $RG

# Monitor backup job
az backup job list \
    --resource-group $RG \
    --vault-name "TechCorp-RSV" \
    --output table

# File recovery - mount recovery point (for individual file restore)
az backup restore files mount-rp \
    --resource-group $RG \
    --vault-name "TechCorp-RSV" \
    --container-name "IaasVMContainer;iaasvmcontainerv2;$RG;$VM_NAME" \
    --item-name "VM;iaasvmcontainerv2;$RG;$VM_NAME" \
    --rp-name $RECOVERY_POINT
```

```powershell
# Enable backup for VM
$Vault = Get-AzRecoveryServicesVault -Name "TechCorp-RSV"
Set-AzRecoveryServicesVaultContext -Vault $Vault

$Policy = Get-AzRecoveryServicesBackupProtectionPolicy -Name "DailyBackupPolicy"
$VM = Get-AzVM -ResourceGroupName "TechCorp-Prod-RG" -Name "techcorp-prod-vm"

Enable-AzRecoveryServicesBackupProtection `
    -Policy $Policy `
    -Name $VM.Name `
    -ResourceGroupName $VM.ResourceGroupName

# Trigger immediate backup
$Container = Get-AzRecoveryServicesBackupContainer -ContainerType AzureVM
$Item = Get-AzRecoveryServicesBackupItem -Container $Container -WorkloadType AzureVM
Backup-AzRecoveryServicesBackupItem -Item $Item

# Get recovery points
$StartDate = (Get-Date).AddDays(-30)
$EndDate = Get-Date
$RecoveryPoints = Get-AzRecoveryServicesBackupRecoveryPoint `
    -Item $Item `
    -StartDate $StartDate `
    -EndDate $EndDate

# Restore VM
Restore-AzRecoveryServicesBackupItem `
    -RecoveryPoint $RecoveryPoints[0] `
    -TargetResourceGroupName "TechCorp-Prod-RG" `
    -StorageAccountName "techcorpstorage" `
    -StorageAccountResourceGroupName "TechCorp-Prod-RG"
```

---

## 2.5 Configure Azure Site Recovery

### Site Recovery Scenarios

| Scenario | Description |
|----------|-------------|
| **Azure to Azure** | Replicate VMs between Azure regions |
| **On-premises to Azure** | Migrate or DR to Azure |
| **On-premises to on-premises** | Replicate between data centers |

### 🔧 Hands-On: Azure Site Recovery (Azure to Azure)

```bash
# Create Recovery Services Vault for ASR (in secondary region)
az backup vault create \
    --resource-group "TechCorp-DR-RG" \
    --name "TechCorp-ASR-Vault" \
    --location "westus2"

# Enable replication for VM (Portal is recommended for initial setup)
# The following shows the conceptual commands

# Get source VM details
SOURCE_VM_ID=$(az vm show \
    --resource-group $RG \
    --name $VM_NAME \
    --query id -o tsv)

# Enable replication (simplified - actual command is complex)
az site-recovery vmware-site create \
    --resource-group "TechCorp-DR-RG" \
    --vault-name "TechCorp-ASR-Vault" \
    --site-name "Primary-Site"

# Monitor replication
az site-recovery replication-protected-item list \
    --resource-group "TechCorp-DR-RG" \
    --vault-name "TechCorp-ASR-Vault"
```

```powershell
# Set up Site Recovery (Azure to Azure)
# Note: Full setup typically done in Portal

# Get vault
$Vault = Get-AzRecoveryServicesVault -Name "TechCorp-ASR-Vault" -ResourceGroupName "TechCorp-DR-RG"
Set-AzRecoveryServicesAsrVaultContext -Vault $Vault

# Create fabric for source region
$SourceFabric = New-AzRecoveryServicesAsrFabric -Name "eastus-fabric" -Azure -Location "eastus"

# Create fabric for target region  
$TargetFabric = New-AzRecoveryServicesAsrFabric -Name "westus2-fabric" -Azure -Location "westus2"

# Create protection container
$SourceContainer = New-AzRecoveryServicesAsrProtectionContainer `
    -InputObject $SourceFabric `
    -Name "eastus-container"

$TargetContainer = New-AzRecoveryServicesAsrProtectionContainer `
    -InputObject $TargetFabric `
    -Name "westus2-container"

# Create replication policy
$ReplicationPolicy = New-AzRecoveryServicesAsrPolicy `
    -Name "24-hour-retention-policy" `
    -ReplicationProvider "A2A" `
    -ApplicationConsistentSnapshotFrequencyInHours 4 `
    -RecoveryPointRetentionInHours 24
```

---

## 2.6 Perform Failover and Configure Reports

### 🔧 Hands-On: Failover Operations

```bash
# Test failover (non-disruptive)
az site-recovery replication-protected-item test-failover \
    --resource-group "TechCorp-DR-RG" \
    --vault-name "TechCorp-ASR-Vault" \
    --name "protected-vm" \
    --network-id "/subscriptions/{sub}/resourceGroups/DR-RG/providers/Microsoft.Network/virtualNetworks/DR-VNet"

# Clean up test failover
az site-recovery replication-protected-item test-failover-cleanup \
    --resource-group "TechCorp-DR-RG" \
    --vault-name "TechCorp-ASR-Vault" \
    --name "protected-vm"

# Planned failover (when primary is still available)
az site-recovery replication-protected-item planned-failover \
    --resource-group "TechCorp-DR-RG" \
    --vault-name "TechCorp-ASR-Vault" \
    --name "protected-vm"

# Unplanned failover (when primary is down)
az site-recovery replication-protected-item failover \
    --resource-group "TechCorp-DR-RG" \
    --vault-name "TechCorp-ASR-Vault" \
    --name "protected-vm" \
    --failover-direction PrimaryToRecovery

# Commit failover (finalize after verification)
az site-recovery replication-protected-item commit \
    --resource-group "TechCorp-DR-RG" \
    --vault-name "TechCorp-ASR-Vault" \
    --name "protected-vm"

# Reprotect (prepare for failback)
az site-recovery replication-protected-item re-protect \
    --resource-group "TechCorp-DR-RG" \
    --vault-name "TechCorp-ASR-Vault" \
    --name "protected-vm"
```

### Backup Reports

```bash
# Configure backup reports (sends data to Log Analytics)
az backup vault backup-properties set \
    --resource-group $RG \
    --name "TechCorp-RSV" \
    --log-analytics-workspace-id "/subscriptions/{sub-id}/resourceGroups/$RG/providers/Microsoft.OperationalInsights/workspaces/TechCorp-Logs"

# Query backup reports in Log Analytics
# Example queries:

# Backup job summary
# AzureBackupReport_CL
# | where TimeGenerated > ago(7d)
# | summarize 
#     TotalJobs = count(),
#     SuccessfulJobs = countif(JobStatus_s == "Completed"),
#     FailedJobs = countif(JobStatus_s == "Failed")
#     by BackupItemUniqueId_s

# Storage consumption
# AzureBackupReport_CL
# | where TimeGenerated > ago(1d)
# | summarize StorageGB = sum(ProtectedItemDataSourcesSize_s) / 1024 / 1024 / 1024
```

---

## 📝 Practice Questions

### Question 1
**You need to monitor CPU usage across all VMs in a resource group and send an email when any VM exceeds 80% CPU for 5 minutes. What should you configure?**

A) Log-based alert with email action  
B) Metric alert with action group  
C) Activity log alert with webhook  
D) Smart detection alert

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Metric alert with action group**

Explanation: CPU percentage is a metric (numeric, real-time data). Create a metric alert with threshold > 80%, window size 5 minutes, and configure an action group with email action.

</details>

---

### Question 2
**A backup job for a VM failed. Where would you find detailed information about the failure?**

A) Azure Activity Log  
B) Recovery Services Vault → Backup Jobs  
C) Azure Monitor Metrics  
D) VM Boot Diagnostics

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Recovery Services Vault → Backup Jobs**

Explanation: Backup job status and error details are found in the Recovery Services Vault under Backup Jobs. You can see the job status, duration, and error messages.

</details>

---

### Question 3
**You need to run a KQL query that counts failed login attempts in the last 24 hours, grouped by account. Which query is correct?**

A) `SecurityEvent | where EventID == 4625 | count() by Account`  
B) `SecurityEvent | where TimeGenerated > ago(24h) | where EventID == 4625 | summarize count() by Account`  
C) `SecurityEvent | filter EventID == 4625 | group by Account | count`  
D) `SELECT count(*) FROM SecurityEvent WHERE EventID = 4625 GROUP BY Account`

<details>
<summary>Click to reveal answer</summary>

**Answer: B) `SecurityEvent | where TimeGenerated > ago(24h) | where EventID == 4625 | summarize count() by Account`**

Explanation: KQL uses `|` (pipe) operator, `where` for filtering, and `summarize` for aggregation. Event ID 4625 is failed login in Windows Security events.

</details>

---

### Question 4
**A company wants to protect Azure VMs against a regional outage. Which service should they implement?**

A) Azure Backup  
B) Azure Site Recovery  
C) Availability Sets  
D) Availability Zones

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Azure Site Recovery**

Explanation: Azure Site Recovery replicates VMs to a secondary Azure region, providing disaster recovery against regional outages. Azure Backup provides data protection but not region-level failover. Availability Zones protect against datacenter failures within a region, not regional outages.

</details>

---

### Question 5
**After a test failover in Azure Site Recovery, what must you do before performing another test failover?**

A) Commit the failover  
B) Clean up test failover  
C) Reprotect the VM  
D) Delete the recovery point

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Clean up test failover**

Explanation: Test failover creates resources in the target region. You must clean up these test resources before running another test failover. This removes the test VMs and associated resources.

</details>

---

## 🔗 Additional Resources

| Resource | Description | Link |
|----------|-------------|------|
| Azure Monitor | Complete monitoring guide | [Link](https://learn.microsoft.com/en-us/azure/azure-monitor/) |
| KQL Reference | Query language documentation | [Link](https://learn.microsoft.com/en-us/azure/data-explorer/kusto/query/) |
| Azure Backup | Backup service documentation | [Link](https://learn.microsoft.com/en-us/azure/backup/) |
| Site Recovery | DR documentation | [Link](https://learn.microsoft.com/en-us/azure/site-recovery/) |
| Network Watcher | Network monitoring | [Link](https://learn.microsoft.com/en-us/azure/network-watcher/) |

---

## ✅ Module Checklist

Before completing your exam preparation, ensure you can:

- [ ] Configure Azure Monitor for metrics and logs
- [ ] Create and query Log Analytics workspace
- [ ] Write basic KQL queries
- [ ] Set up metric alerts with action groups
- [ ] Create log-based alerts
- [ ] Configure VM Insights and Network Watcher
- [ ] Create Recovery Services and Backup vaults
- [ ] Configure backup policies with schedules
- [ ] Perform backup and restore operations
- [ ] Configure Azure Site Recovery
- [ ] Execute test and planned failovers
- [ ] Configure backup reports

---

## 🎓 Final Exam Preparation

Congratulations on completing all modules! Here are final tips for your AZ-104 exam:

### Key Areas by Weightage
1. **Identity & Governance (20-25%)**: RBAC, Policies, Microsoft Entra ID
2. **Compute (20-25%)**: VMs, Scale Sets, App Service, Containers
3. **Storage (15-20%)**: Storage accounts, SAS, access tiers
4. **Networking (15-20%)**: VNets, NSGs, Load Balancers, DNS
5. **Monitoring (10-15%)**: Azure Monitor, Backup, Site Recovery

### Exam Day Tips
- Read questions carefully - look for keywords
- Eliminate obviously wrong answers first
- Manage your time - don't spend too long on one question
- Review flagged questions at the end
- For labs, complete all required tasks before verifying

### Practice Resources
- [Microsoft Learn Practice Assessment](https://learn.microsoft.com/en-us/credentials/certifications/azure-administrator/practice/assessment?assessment-type=practice)
- [Exam Sandbox](https://aka.ms/examdemo)
- Azure free account for hands-on practice

---

**Good luck with your AZ-104 exam! 🍀**

← [Back to Overview](00-overview-and-study-guide.md)
