# AZ-104: Microsoft Azure Administrator - Complete Study Guide

## 🎯 Exam Overview

| Attribute | Details |
|-----------|---------|
| **Exam Code** | AZ-104 |
| **Certification** | Microsoft Certified: Azure Administrator Associate |
| **Passing Score** | 700 out of 1000 |
| **Exam Duration** | 100-120 minutes |
| **Number of Questions** | 40-60 questions |
| **Question Types** | Multiple choice, drag-drop, case studies, labs |
| **Cost** | $165 USD |

---

## 📊 Skills Measured & Weightage

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        AZ-104 EXAM WEIGHTAGE                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ████████████████████████░░░░░░░░░░░░░░░░░░░░░░  Identity & Governance      │
│                                        20-25%                                │
│                                                                              │
│  ██████████████████████████████░░░░░░░░░░░░░░░░  Compute Resources          │
│                                        20-25%                                │
│                                                                              │
│  █████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  Storage                    │
│                                        15-20%                                │
│                                                                              │
│  █████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  Virtual Networking         │
│                                        15-20%                                │
│                                                                              │
│  ████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  Monitor & Maintain         │
│                                        10-15%                                │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 📚 Study Modules

| Module | Topic | Weightage | Estimated Study Time |
|--------|-------|-----------|---------------------|
| [Module 1](01-manage-azure-identities-and-governance.md) | Manage Azure Identities and Governance | 20-25% | 8-10 hours |
| [Module 2](02-implement-and-manage-storage.md) | Implement and Manage Storage | 15-20% | 6-8 hours |
| [Module 3](03-deploy-and-manage-compute-resources.md) | Deploy and Manage Azure Compute Resources | 20-25% | 10-12 hours |
| [Module 4](04-implement-and-manage-virtual-networking.md) | Implement and Manage Virtual Networking | 15-20% | 8-10 hours |
| [Module 5](05-monitor-and-maintain-azure-resources.md) | Monitor and Maintain Azure Resources | 10-15% | 6-8 hours |

---

## 🗺️ Learning Journey - Project Overview

Throughout this study guide, we'll build a complete enterprise application in Azure called **"TechCorp Cloud Solution"**. This hands-on approach will help you understand how all Azure services connect together.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     TECHCORP CLOUD SOLUTION ARCHITECTURE                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│    ┌──────────────────┐                                                      │
│    │  Microsoft Entra │ ◄──── Module 1: Identity & Governance               │
│    │    (Azure AD)    │                                                      │
│    └────────┬─────────┘                                                      │
│             │                                                                │
│             ▼                                                                │
│    ┌──────────────────┐                                                      │
│    │  Subscriptions   │                                                      │
│    │  Resource Groups │                                                      │
│    │  Management      │                                                      │
│    └────────┬─────────┘                                                      │
│             │                                                                │
│    ┌────────┴─────────────────────────────────────────────────┐             │
│    │                                                           │             │
│    ▼                         ▼                         ▼       │             │
│ ┌──────────┐           ┌──────────┐            ┌──────────┐   │             │
│ │ Storage  │◄──────────│  VNet    │◄───────────│ Compute  │   │             │
│ │ Accounts │ Module 2  │ Subnets  │  Module 4  │   VMs    │   │             │
│ │ Blobs    │           │   NSG    │            │   Apps   │   │             │
│ │ Files    │           │  Peering │            │Containers│   │             │
│ └──────────┘           └──────────┘            └──────────┘   │             │
│                                                     │          │             │
│                                                     │ Module 3 │             │
│                                                     │          │             │
│                              ┌──────────────────────┴──────────┘             │
│                              │                                               │
│                              ▼                                               │
│                     ┌──────────────────┐                                     │
│                     │   Azure Monitor  │ ◄──── Module 5: Monitor & Backup   │
│                     │   Backup & DR    │                                     │
│                     └──────────────────┘                                     │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Prerequisites

Before you begin, ensure you have:

### Tools Required
- **Azure CLI** - Command-line interface for Azure
- **Azure PowerShell** - PowerShell module for Azure
- **Azure Portal Access** - Web-based management console
- **VS Code with Azure Extensions** - For ARM/Bicep development

### Knowledge Prerequisites
- Basic understanding of cloud computing concepts
- Familiarity with networking fundamentals (IP, DNS, etc.)
- Experience with command-line interfaces
- Understanding of virtualization concepts

### Azure Subscription
You'll need an Azure subscription. Options:
- **Free Tier**: $200 credit for 30 days + 12 months of free services
- **Pay-As-You-Go**: Pay only for what you use
- **Visual Studio Subscription**: Includes monthly Azure credits

---

## 💻 Initial Setup Commands

```bash
# Install Azure CLI (macOS)
brew install azure-cli

# Install Azure CLI (Windows)
winget install Microsoft.AzureCLI

# Login to Azure
az login

# Verify your account
az account show

# List available subscriptions
az account list --output table

# Set default subscription
az subscription set --subscription "Your-Subscription-Name"
```

```powershell
# Install Azure PowerShell Module
Install-Module -Name Az -Repository PSGallery -Force

# Login to Azure
Connect-AzAccount

# View current context
Get-AzContext

# Set subscription
Set-AzContext -SubscriptionName "Your-Subscription-Name"
```

---

## 📝 Exam Tips & Strategies

### 1. Question Types to Expect
- **Multiple Choice**: Select one or more correct answers
- **Drag and Drop**: Match items or arrange in sequence
- **Hot Area**: Click on diagram areas to answer
- **Case Studies**: Analyze scenarios and answer multiple questions
- **Labs**: Perform actual tasks in Azure (if included)

### 2. Time Management
- Average 2 minutes per question
- Don't spend too long on difficult questions - flag and move on
- Review flagged questions at the end
- Labs may take 15-20 minutes each

### 3. Key Focus Areas (Based on Weightage)
1. **Identity & Compute** (40-50%): These two areas make up almost half the exam
2. **Networking & Storage** (30-40%): Understand connections between services
3. **Monitoring** (10-15%): Know Azure Monitor, alerts, and backup strategies

### 4. Common Exam Traps
- **Read carefully**: Questions often have specific requirements
- **Scope matters**: Subscription vs Resource Group vs Resource level
- **"Most cost-effective" vs "Best practice"**: Different answers
- **Azure-specific terminology**: Know Microsoft's naming conventions

---

## 🔗 Official Resources

| Resource | Link |
|----------|------|
| Official Study Guide | [Microsoft Learn - AZ-104](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104) |
| Free Practice Assessment | [AZ-104 Practice Assessment](https://learn.microsoft.com/en-us/credentials/certifications/azure-administrator/practice/assessment?assessment-type=practice&assessmentId=21) |
| Azure Documentation | [Azure Docs](https://learn.microsoft.com/en-us/azure/) |
| Microsoft Learn Paths | [AZ-104 Learning Paths](https://learn.microsoft.com/en-us/training/browse/?products=azure&roles=administrator) |
| Exam Sandbox | [Explore Exam Environment](https://aka.ms/examdemo) |

---

## 📅 Suggested Study Plan

### Week 1-2: Identity & Governance (Module 1)
- Day 1-2: Microsoft Entra ID basics, users, groups
- Day 3-4: RBAC and access management
- Day 5-7: Subscriptions, policies, management groups
- Day 8-10: Practice and review

### Week 3-4: Storage & Compute (Modules 2 & 3)
- Day 11-13: Storage accounts, blobs, files
- Day 14-17: Virtual machines, scale sets
- Day 18-21: Containers, App Service
- Day 22-24: ARM templates, Bicep

### Week 5-6: Networking & Monitoring (Modules 4 & 5)
- Day 25-28: Virtual networks, NSGs, peering
- Day 29-31: Load balancers, DNS, Bastion
- Day 32-35: Azure Monitor, alerts, backup
- Day 36-38: Site Recovery, Network Watcher

### Week 7: Review & Practice
- Day 39-42: Practice exams and weak areas
- Day 43-45: Final review and exam simulation

---

## ✅ Readiness Checklist

Before taking the exam, ensure you can:

- [ ] Create and manage users/groups in Microsoft Entra ID
- [ ] Assign RBAC roles at different scopes
- [ ] Implement Azure Policy and resource locks
- [ ] Create and configure storage accounts
- [ ] Work with blob storage and file shares
- [ ] Deploy and manage virtual machines
- [ ] Configure VM scale sets and availability options
- [ ] Deploy containers (ACI, Container Apps)
- [ ] Create and configure App Service
- [ ] Design and implement virtual networks
- [ ] Configure NSGs and ASGs
- [ ] Set up load balancers and DNS
- [ ] Configure Azure Monitor and alerts
- [ ] Implement backup and disaster recovery

---

> **💡 Pro Tip**: This study guide follows a project-based approach. Each module builds upon the previous one, simulating a real-world Azure deployment scenario. Complete the modules in order for the best learning experience.

**Let's begin with [Module 1: Manage Azure Identities and Governance](01-manage-azure-identities-and-governance.md)** →
