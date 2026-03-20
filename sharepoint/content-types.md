# Content Types

## Content Type Hierarchy

```
Document (built-in base)
├── Policy Document
├── Procedure
├── Template
├── Report
└── Contract
```

## Policy Document
- **Inherits from:** Document
- **Site columns added:** PolicyNumber, LegalBasis, ApprovalAuthority
- **Retention:** 7 years after ExpiryDate
- **Required approver level:** Director or above

## Procedure
- **Inherits from:** Document
- **Site columns added:** RelatedPolicy (lookup to Policy list), ProcessOwner
- **Retention:** 5 years after superseded
- **Required approver level:** Head of Department

## Contract
- **Inherits from:** Document
- **Site columns added:** ContractParty, ContractValue, ContractStartDate, ContractEndDate, ContractReference
- **Retention:** 10 years after ContractEndDate
- **Required approver level:** Finance Director + Legal (dual approval)

---

# Saved Views Configuration

| View Name | Filter | Sort | Columns Shown |
|-----------|--------|------|---------------|
| All Active | Status = Active | ReviewDate ASC | Title, Category, Department, Owner, ReviewDate, Status |
| My Documents | Owner = [Me] | Modified DESC | Title, Category, Status, ReviewDate, Version |
| Expiring This Month | ExpiryDate ≤ [Today]+30 AND Status ≠ Archived | ExpiryDate ASC | Title, Department, Owner, ExpiryDate |
| Awaiting Review | ReviewDate ≤ Today AND Status = Active | ReviewDate ASC | Title, Owner, ReviewDate, Department |
| Policies Only | Category = Policy | EffectiveDate DESC | Title, PolicyNumber, Owner, EffectiveDate, Status |
| Contracts | Category = Contract | ContractEndDate ASC | Title, ContractParty, ContractValue, ContractEndDate, Owner |
| Draft Documents | Status = Draft | Modified DESC | Title, Category, Owner, Modified |
| Archived | Status = Archived | Modified DESC | Title, Category, Department, Modified |

---

# Permissions Matrix

| Role | SP Permission Level | Can Upload | Can Approve | Can Delete | Can Admin |
|------|--------------------|----|----|----|-----|
| General Staff | Contribute | ✅ own docs | ❌ | ❌ | ❌ |
| Document Owner | Contribute + Manage own | ✅ | ❌ | ✅ own | ❌ |
| Approver | Approve (custom level) | ✅ | ✅ | ❌ | ❌ |
| Department Head | Design | ✅ | ✅ | ✅ dept | ❌ |
| Records Manager | Full Control (no site settings) | ✅ | ✅ | ✅ | Partial |
| Site Admin | Full Control | ✅ | ✅ | ✅ | ✅ |
| External (read-only) | Read | ❌ | ❌ | ❌ | ❌ |

## Custom Permission Level: "Approve"
Built from these individual permissions:
- View Items ✅
- Open Items ✅
- View Versions ✅
- Edit Items ✅ (needed to update Status column)
- Approve Items ✅
- View Application Pages ✅
