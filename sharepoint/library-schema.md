# SharePoint Document Library Schema

## Library: Organisation Documents

### Standard Columns (all document types)

| Column | Type | Required | Options / Notes |
|--------|------|----------|-----------------|
| DocumentTitle | Single line | Yes | Full title of document |
| DocumentCategory | Managed Metadata | Yes | Policy; Procedure; Template; Report; Contract |
| Department | Choice | Yes | HR; Finance; IT; Operations; Legal; Property; Governance |
| DocumentOwner | Person | Yes | Person responsible for content |
| EffectiveDate | Date/Time | Yes | When the document becomes active |
| ReviewDate | Date/Time | Yes | Scheduled next review |
| ExpiryDate | Date/Time | No | For time-limited documents |
| Version | Number | Yes | Default: 1.0 |
| Status | Choice | Yes | Draft; Active; Under Review; Superseded; Archived — Default: Draft |
| Keywords | Multiple lines | No | Comma-separated search tags |
| ConfidentialityLevel | Choice | Yes | Public; Internal; Confidential; Restricted — Default: Internal |
| RetentionLabel | Managed Metadata | No | Applied by Microsoft Purview |

### Policy-Specific Columns

| Column | Type | Notes |
|--------|------|-------|
| PolicyNumber | Single line | Format: POL-YYYY-NNN |
| LegalBasis | Multiple lines | Legislation or regulation reference |
| ApprovalAuthority | Person | Senior approver (e.g. Director) |

### Contract-Specific Columns

| Column | Type | Notes |
|--------|------|-------|
| ContractParty | Single line | Supplier or organisation name |
| ContractValue | Currency | Annual or total value |
| ContractStartDate | Date/Time | Contract commencement |
| ContractEndDate | Date/Time | Expiry date |
| ContractReference | Single line | Internal or supplier reference |
