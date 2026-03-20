# SharePoint Document Management System

A structured document management system built on SharePoint Online, featuring document categorisation, metadata tagging, retention rules, automated workflows, and advanced search filtering.

---

## Architecture

```
┌──────────────────────────────────────┐
│         SharePoint Online            │
│                                      │
│  ┌─────────────────────────────┐     │
│  │  Document Library           │     │
│  │  "Organisation Documents"   │     │
│  │                             │     │
│  │  Folders / Views:           │     │
│  │  • Policies                 │     │
│  │  • Procedures               │     │
│  │  • Templates                │     │
│  │  • Reports                  │     │
│  │  • Contracts                │     │
│  └──────────────┬──────────────┘     │
│                 │                    │
│  ┌──────────────▼──────────────┐     │
│  │  Metadata Columns           │     │
│  │  (Content Type + Tags)      │     │
│  └──────────────┬──────────────┘     │
│                 │                    │
│  ┌──────────────▼──────────────┐     │
│  │  Retention Policy Labels    │     │
│  │  (Microsoft Purview)        │     │
│  └─────────────────────────────┘     │
└──────────┬───────────────────────────┘
           │  Trigger on create/modify
           ▼
┌──────────────────────────────────────┐
│  Power Automate Flows                │
│  • Approval on upload                │
│  • Expiry notification (30 days)     │
│  • Archive on retention date         │
└──────────────────────────────────────┘
```

---

## Project Structure

```
7-sharepoint-document-management
├── README.md
├── sharepoint
│   ├── library-schema.md           # Column definitions
│   ├── content-types.md            # Content type configuration
│   ├── views-config.md             # Saved views setup
│   └── permissions-matrix.md      # Permission levels
├── power-automate
│   ├── expiry-notification-flow.json
│   └── new-document-flow.json
└── docs
    └── setup-guide.md
```

---

## Document Library Columns

### Standard Metadata (All Documents)

| Column | Type | Required | Values |
|--------|------|----------|--------|
| DocumentTitle | Single line | Yes | Free text |
| DocumentCategory | Managed Metadata | Yes | Policy / Procedure / Template / Report / Contract |
| Department | Choice | Yes | HR / Finance / IT / Operations / Legal |
| DocumentOwner | Person | Yes | Responsible officer |
| EffectiveDate | Date | Yes | When document comes into effect |
| ReviewDate | Date | Yes | Next scheduled review |
| ExpiryDate | Date | No | If applicable |
| Version | Number | Yes | e.g. 1.0, 2.1 |
| Status | Choice | Yes | Draft / Active / Under Review / Archived |
| Keywords | Multiple lines | No | Search tags |
| RetentionLabel | Managed Metadata | No | Applied by Purview policy |
| ConfidentialityLevel | Choice | Yes | Public / Internal / Confidential / Restricted |

---

## Content Types

### 1. Policy Document
- Inherits: Document (base)
- Extra columns: PolicyNumber, LegalBasis, ApprovalAuthority
- Retention: 7 years after expiry

### 2. Procedure
- Inherits: Document
- Extra columns: ProcessOwner, RelatedPolicy
- Retention: 5 years after superseded

### 3. Contract
- Inherits: Document
- Extra columns: ContractValue, ContractParty, ContractEndDate
- Retention: 10 years after end date

---

## Saved Views

| View Name | Filter | Sorted By |
|-----------|--------|-----------|
| All Active Documents | Status = Active | ReviewDate ASC |
| My Documents | DocumentOwner = [Me] | Modified DESC |
| Expiring This Month | ExpiryDate within 30 days | ExpiryDate ASC |
| Policies Only | Category = Policy | EffectiveDate DESC |
| Awaiting Review | ReviewDate < Today | ReviewDate ASC |
| Archived | Status = Archived | Modified DESC |

---

## Retention Rules

| Document Type | Retention Period | Action on Expiry |
|---------------|-----------------|-----------------|
| Policy | 7 years after expiry | Move to Archive, notify owner |
| Contract | 10 years after end | Legal hold notification |
| Procedure | 5 years after superseded | Move to Archive |
| Report | 3 years | Delete with approval |

---

## Power Automate Flows

### Flow 1: New Document Notification
- Trigger: Item created
- Actions: Notify DocumentOwner, set SubmittedDate, trigger approval if Policy/Contract

### Flow 2: Expiry Warning
- Trigger: Scheduled (daily)
- Logic: Find documents where ExpiryDate within 30 days
- Actions: Email DocumentOwner and Department Head

### Flow 3: Review Reminder
- Trigger: Scheduled (weekly Monday)
- Logic: Find documents where ReviewDate within 14 days
- Actions: Email DocumentOwner with review checklist link

---

## Skills Demonstrated
- SharePoint content types and metadata design
- Managed metadata taxonomy
- Document library configuration
- Permission level design
- Power Automate scheduled and triggered flows
- Information governance and retention planning
