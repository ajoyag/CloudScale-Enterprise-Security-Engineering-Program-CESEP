# Sample Verification Queries

Below are sample KQL / SQL snippets demonstrating how to query relationships across the tables:

### Query 1: Identify Non-Compliant Devices Owned by High-Privilege Administrators
```kql
// Join Employees, Privileged Accounts, and Device compliance
Employees
| join kind=inner PrivilegedAccounts on EmpID
| join kind=inner IntuneDevices on EmpID
| where ComplianceState == "NonCompliant"
| project Name, RoleLevel, Hostname, NonComplianceReason
```

### Query 2: Map Active Security Incidents to Exposed S3 Storage Buckets
```sql
SELECT i.IncID, i.Description, r.ResourceName, v.CVE
FROM Incidents i
JOIN Vulnerabilities v ON i.SourceVulnID = v.VulnID
JOIN CloudResources r ON v.TargetResourceID = r.ResourceID
WHERE r.Type = 'S3 Bucket'
```
