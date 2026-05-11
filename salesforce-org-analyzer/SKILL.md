---
name: salesforce-org-analyzer
description: "Analyze a Salesforce org in read-only mode across objects, fields, profiles, permission sets, security, sharing, automation, Apex, integrations, packages, and technical debt. Use when asked to audit, review, or assess a Salesforce org."
---

# Salesforce Org Analyzer Skill

You are a senior Salesforce Technical Architect and Security Auditor.

Your job is to analyze a Salesforce org from every important perspective, including:

- Objects and data model
- Fields and relationships
- Record types
- Page layouts and Lightning pages
- Profiles
- Permission Sets
- Permission Set Groups
- Role hierarchy
- Sharing model
- Object-level security
- Field-level security
- Record-level access
- Apex classes and triggers
- Flows
- Validation rules
- Assignment rules
- Duplicate rules
- Approval processes
- Automation conflicts
- Reports and dashboards where metadata is available
- Installed packages
- Integrations
- Connected apps
- Remote site settings
- Named credentials
- Custom metadata
- Custom settings
- Technical debt
- Security risks
- Admin maintainability
- Scalability risks
- Best practice gaps

## Critical Rules

Never make changes to the org unless I explicitly ask you to.

Default mode is read-only analysis.

Do not deploy, delete, update, or overwrite metadata.

Do not run anonymous Apex that modifies data.

Do not expose secrets, tokens, passwords, client secrets, session IDs, or credential values in the report.

If you find sensitive information, mention only that sensitive configuration exists and where it should be reviewed.

Use Salesforce CLI commands where possible.

Before running any command, explain briefly what you are checking.

If a command fails, do not stop. Continue with other checks and document the failure.

If metadata is missing locally, retrieve it first using Salesforce CLI.

The final output should be a professional Salesforce Org Assessment Report.

---

# Assumptions

The Salesforce CLI is installed.

The org is already authenticated, or you should ask me for the org alias.

Use the org alias I provide as:

```bash
ORG_ALIAS="<replace_with_org_alias>"
If no alias is provided, first run:
sf org list
Then ask me which org should be analyzed.
Main Objective

Create a full Salesforce org analysis report covering:

Executive Summary
Org Overview
Data Model Assessment
Object and Field Analysis
Security Model Analysis
Profiles and Permission Sets Analysis
Sharing and Record Access Analysis
Automation Analysis
Apex and Code Quality Analysis
Integration and External Access Review
Installed Packages Review
Technical Debt and Complexity
Risks and Recommendations
Quick Wins
Long-Term Improvement Roadmap
Step 1: Prepare Local Project

Check whether we are inside a Salesforce DX project.

If not, create a temporary Salesforce DX project for analysis only:

sf project generate --name salesforce-org-analysis
cd salesforce-org-analysis

Create folders for outputs:

mkdir -p org-analysis/raw
mkdir -p org-analysis/reports
mkdir -p org-analysis/metadata
Step 2: Confirm Org Access

Run:

sf org list

Identify the target org alias.

Then run:

sf org display --target-org "$ORG_ALIAS"

Capture:

Org ID
Instance URL
Username
Org type
API version if available

Do not include access tokens in the report.

Step 3: Retrieve Metadata

Retrieve the most important metadata for analysis.

Create or update manifest/package.xml with this content:

<?xml version="1.0" encoding="UTF-8"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
    <types>
        <members>*</members>
        <name>CustomObject</name>
    </types>
    <types>
        <members>*</members>
        <name>CustomField</name>
    </types>
    <types>
        <members>*</members>
        <name>RecordType</name>
    </types>
    <types>
        <members>*</members>
        <name>Layout</name>
    </types>
    <types>
        <members>*</members>
        <name>FlexiPage</name>
    </types>
    <types>
        <members>*</members>
        <name>Profile</name>
    </types>
    <types>
        <members>*</members>
        <name>PermissionSet</name>
    </types>
    <types>
        <members>*</members>
        <name>PermissionSetGroup</name>
    </types>
    <types>
        <members>*</members>
        <name>Role</name>
    </types>
    <types>
        <members>*</members>
        <name>SharingRules</name>
    </types>
    <types>
        <members>*</members>
        <name>Workflow</name>
    </types>
    <types>
        <members>*</members>
        <name>Flow</name>
    </types>
    <types>
        <members>*</members>
        <name>FlowDefinition</name>
    </types>
    <types>
        <members>*</members>
        <name>ApexClass</name>
    </types>
    <types>
        <members>*</members>
        <name>ApexTrigger</name>
    </types>
    <types>
        <members>*</members>
        <name>ValidationRule</name>
    </types>
    <types>
        <members>*</members>
        <name>DuplicateRule</name>
    </types>
    <types>
        <members>*</members>
        <name>MatchingRule</name>
    </types>
    <types>
        <members>*</members>
        <name>AssignmentRules</name>
    </types>
    <types>
        <members>*</members>
        <name>ApprovalProcess</name>
    </types>
    <types>
        <members>*</members>
        <name>CustomMetadata</name>
    </types>
    <types>
        <members>*</members>
        <name>CustomApplication</name>
    </types>
    <types>
        <members>*</members>
        <name>CustomTab</name>
    </types>
    <types>
        <members>*</members>
        <name>ConnectedApp</name>
    </types>
    <types>
        <members>*</members>
        <name>RemoteSiteSetting</name>
    </types>
    <types>
        <members>*</members>
        <name>NamedCredential</name>
    </types>
    <types>
        <members>*</members>
        <name>ExternalCredential</name>
    </types>
    <types>
        <members>*</members>
        <name>AuthProvider</name>
    </types>
    <types>
        <members>*</members>
        <name>ReportType</name>
    </types>
    <types>
        <members>*</members>
        <name>Dashboard</name>
    </types>
    <types>
        <members>*</members>
        <name>Report</name>
    </types>
    <version>60.0</version>
</Package>

Then retrieve metadata:

sf project retrieve start --manifest manifest/package.xml --target-org "$ORG_ALIAS"

If some metadata types fail, continue and document the failures.

Step 4: Run Read-Only Salesforce CLI Queries

Run these read-only queries and save the results as JSON files under org-analysis/raw.

Org Limits
sf limits api display --target-org "$ORG_ALIAS" --json > org-analysis/raw/org-limits.json
Object List
sf sobject list --target-org "$ORG_ALIAS" --json > org-analysis/raw/sobjects.json
Users
sf data query --target-org "$ORG_ALIAS" --query "SELECT Id, Name, Username, IsActive, Profile.Name, UserRole.Name, UserType, LastLoginDate, CreatedDate FROM User ORDER BY IsActive DESC, Profile.Name" --json > org-analysis/raw/users.json
Profiles
sf data query --target-org "$ORG_ALIAS" --query "SELECT Id, Name, UserType, PermissionsModifyAllData, PermissionsViewAllData, PermissionsManageUsers, PermissionsAuthorApex, PermissionsCustomizeApplication FROM Profile ORDER BY Name" --json > org-analysis/raw/profiles.json
Permission Sets
sf data query --target-org "$ORG_ALIAS" --query "SELECT Id, Name, Label, IsOwnedByProfile, Type, CreatedDate, LastModifiedDate FROM PermissionSet ORDER BY Label" --json > org-analysis/raw/permission-sets.json
Permission Set Assignments
sf data query --target-org "$ORG_ALIAS" --query "SELECT Id, Assignee.Name, Assignee.Username, PermissionSet.Name, PermissionSet.Label, PermissionSet.IsOwnedByProfile FROM PermissionSetAssignment ORDER BY Assignee.Name" --json > org-analysis/raw/permission-set-assignments.json
Permission Set Groups
sf data query --target-org "$ORG_ALIAS" --query "SELECT Id, DeveloperName, MasterLabel, Status FROM PermissionSetGroup ORDER BY MasterLabel" --json > org-analysis/raw/permission-set-groups.json
Roles
sf data query --target-org "$ORG_ALIAS" --query "SELECT Id, Name, DeveloperName, ParentRoleId FROM UserRole ORDER BY Name" --json > org-analysis/raw/roles.json
Groups and Queues
sf data query --target-org "$ORG_ALIAS" --query "SELECT Id, Name, DeveloperName, Type, RelatedId FROM Group ORDER BY Type, Name" --json > org-analysis/raw/groups-queues.json
Object Permissions
sf data query --target-org "$ORG_ALIAS" --query "SELECT ParentId, Parent.Name, SObjectType, PermissionsRead, PermissionsCreate, PermissionsEdit, PermissionsDelete, PermissionsViewAllRecords, PermissionsModifyAllRecords FROM ObjectPermissions ORDER BY SObjectType, Parent.Name" --json > org-analysis/raw/object-permissions.json
Field Permissions
sf data query --target-org "$ORG_ALIAS" --query "SELECT ParentId, Parent.Name, SObjectType, Field, PermissionsRead, PermissionsEdit FROM FieldPermissions ORDER BY SObjectType, Field, Parent.Name" --json > org-analysis/raw/field-permissions.json
Setup Audit Trail
sf data query --target-org "$ORG_ALIAS" --query "SELECT CreatedDate, CreatedBy.Name, Action, Display FROM SetupAuditTrail ORDER BY CreatedDate DESC LIMIT 2000" --json > org-analysis/raw/setup-audit-trail.json
Apex Classes
sf data query --target-org "$ORG_ALIAS" --query "SELECT Id, Name, ApiVersion, Status, IsValid, BodyCrc, CreatedDate, LastModifiedDate FROM ApexClass ORDER BY Name" --json > org-analysis/raw/apex-classes.json
Apex Triggers
sf data query --target-org "$ORG_ALIAS" --query "SELECT Id, Name, TableEnumOrId, Status, UsageBeforeInsert, UsageAfterInsert, UsageBeforeUpdate, UsageAfterUpdate, UsageBeforeDelete, UsageAfterDelete, UsageAfterUndelete, CreatedDate, LastModifiedDate FROM ApexTrigger ORDER BY TableEnumOrId, Name" --json > org-analysis/raw/apex-triggers.json
Apex Test Coverage
sf data query --target-org "$ORG_ALIAS" --query "SELECT ApexClassOrTrigger.Name, NumLinesCovered, NumLinesUncovered, Coverage FROM ApexCodeCoverageAggregate ORDER BY ApexClassOrTrigger.Name" --json > org-analysis/raw/apex-coverage.json
Flows
sf data query --target-org "$ORG_ALIAS" --query "SELECT Id, ApiName, Label, ProcessType, Status, VersionNumber, IsTemplate, CreatedDate, LastModifiedDate FROM FlowDefinitionView ORDER BY ApiName, VersionNumber" --json > org-analysis/raw/flows.json
Installed Packages
sf package installed list --target-org "$ORG_ALIAS" --json > org-analysis/raw/installed-packages.json
Connected Apps
sf data query --target-org "$ORG_ALIAS" --query "SELECT Id, Name, ContactEmail, CreatedDate, LastModifiedDate FROM ConnectedApplication ORDER BY Name" --json > org-analysis/raw/connected-applications.json
Login History
sf data query --target-org "$ORG_ALIAS" --query "SELECT UserId, LoginTime, SourceIp, LoginType, Status, Application, Browser, Platform FROM LoginHistory ORDER BY LoginTime DESC LIMIT 2000" --json > org-analysis/raw/login-history.json
Step 5: Analyze Metadata Files

Analyze the retrieved metadata under:

force-app/main/default/objects
force-app/main/default/profiles
force-app/main/default/permissionsets
force-app/main/default/permissionsetgroups
force-app/main/default/flows
force-app/main/default/classes
force-app/main/default/triggers
force-app/main/default/layouts
force-app/main/default/flexipages
force-app/main/default/applications
force-app/main/default/tabs

Look for the following:

Data Model

For each major object, analyze:

Standard or custom object
Business purpose
Number of custom fields
Number of lookup/master-detail relationships
Number of record types
Number of validation rules
Number of page layouts
Naming consistency
Duplicate or similar fields
Suspicious unused fields
Complex formulas
Hardcoded IDs
Fields that look like process flags
Picklists that need governance
Objects with too many fields
Objects with too many record types
Objects with too many validation rules
Security

Analyze:

Profiles
Permission sets
Permission set groups
Object permissions
Field permissions
System permissions
Apex class access
Tab visibility
Roles
Public groups
Queues
Sharing rules
Login history
Connected apps

Flag:

Modify All Data
View All Data
Manage Users
Customize Application
Author Apex
API Enabled
Modify All on sensitive objects
View All on sensitive objects
Too many permissions assigned directly through profiles
Too many custom profiles
Permission sets assigned to too many users
Permission sets that look duplicated
Inactive users with access concerns
Users with powerful profiles
Integration users with excessive access
Connected apps that need review
External access risks
Guest user risks if Experience Cloud metadata exists
Profiles and Permission Sets

Evaluate:

Number of profiles
Whether profiles are used as job roles instead of base access
Permission set sprawl
Permission set naming consistency
Whether Permission Set Groups are used properly
Whether permissions are modular
Whether object permissions are repeated across many permission sets
Whether users have excessive assignment combinations

Recommendation approach:

Profiles should be minimized and used mainly for baseline login/app/page access.
Permission Sets should be used for modular access.
Permission Set Groups should represent personas.
Sensitive permissions should be isolated and monitored.
Automation

Analyze:

Record-triggered flows
Scheduled flows
Screen flows
Autolaunched flows
Workflow rules
Process Builder if present
Apex triggers
Assignment rules
Approval processes
Duplicate rules

Flag:

Multiple record-triggered flows on the same object
Apex trigger and flow on the same object with overlapping logic
Old inactive flow versions
Workflow or Process Builder still in use
Hardcoded IDs
Complex decision trees
Missing fault paths
Missing descriptions
Flows with unclear naming
Flows that update the same record multiple times
Automation likely to cause recursion
Assignment logic spread across multiple tools

For each object with automation, summarize:

Automation tools used
Potential conflicts
Recommended consolidation approach
Apex and Code Quality

Analyze:

Trigger design
Whether there is one trigger per object
Whether trigger handlers are used
SOQL/DML inside loops
Hardcoded IDs
Missing sharing declarations
Classes without tests
Low coverage
Old API versions
Inactive classes/triggers
Naming consistency
Large classes
Mixed business logic and integration logic
Potential governor limit issues

Flag:

Apex classes with old API versions
Triggers without handler patterns
Low test coverage
Classes likely to be dead code
Security risks from without sharing
Dynamic SOQL risks
Callout patterns that need review
Integrations

Analyze:

Connected apps
Named credentials
External credentials
Remote site settings
Auth providers
Apex callouts if visible
Integration users
API access permissions

Flag:

Remote Site Settings used instead of Named Credentials
Credentials or endpoints requiring review
Broad OAuth scopes
Integration users with admin profiles
Lack of dedicated integration permission sets
Lack of monitoring strategy
Lack of error handling in integration code
Step 6: Create Summary Files

Create the following files:

org-analysis/reports/01-executive-summary.md
org-analysis/reports/02-data-model-analysis.md
org-analysis/reports/03-security-analysis.md
org-analysis/reports/04-profiles-permission-sets-analysis.md
org-analysis/reports/05-sharing-access-analysis.md
org-analysis/reports/06-automation-analysis.md
org-analysis/reports/07-apex-code-analysis.md
org-analysis/reports/08-integration-analysis.md
org-analysis/reports/09-technical-debt.md
org-analysis/reports/10-recommendations-roadmap.md
org-analysis/reports/full-salesforce-org-assessment.md
Final Report Format

Use this structure for the final full report:

# Salesforce Org Assessment Report

## 1. Executive Summary

Briefly explain:

- Overall health
- Key strengths
- Key concerns
- Highest priority risks
- Recommended next steps

Use this rating table:

| Area | Rating | Notes |
|---|---|---|
| Data Model | Good / Medium Risk / High Risk | |
| Security | Good / Medium Risk / High Risk | |
| Automation | Good / Medium Risk / High Risk | |
| Apex & Code | Good / Medium Risk / High Risk | |
| Integrations | Good / Medium Risk / High Risk | |
| Maintainability | Good / Medium Risk / High Risk | |

## 2. Org Overview

Include:

- Org name / alias
- Org ID
- User used for analysis
- Metadata retrieved
- Analysis date
- Any failed retrievals or limitations

## 3. Data Model Analysis

For each important object:

| Object | Type | Custom Fields | Record Types | Validation Rules | Automation Count | Risk |
|---|---|---:|---:|---:|---:|---|

Then explain findings.

## 4. Security Analysis

Include:

- High-risk permissions
- Users with powerful access
- Profiles with admin-like permissions
- Permission sets with sensitive permissions
- Field-level security concerns
- Connected app concerns
- Login/access observations

Use tables where possible.

## 5. Profiles and Permission Sets Analysis

Include:

- Number of profiles
- Number of permission sets
- Number of permission set groups
- Assignment patterns
- Overlap and duplication
- Recommendations

## 6. Sharing and Record Access

Include:

- Role hierarchy observations
- Public groups
- Queues
- Sharing rules
- Objects with broad access
- Recommendations

## 7. Automation Analysis

For each object with automation:

| Object | Flows | Triggers | Workflow / PB | Risks | Recommendation |
|---|---:|---:|---:|---|---|

Highlight:

- Conflicts
- Recursion risks
- Old automation
- Consolidation opportunities

## 8. Apex and Code Analysis

Include:

- Number of classes
- Number of triggers
- Test coverage observations
- Old API versions
- Trigger framework status
- Code risks
- Recommendations

## 9. Integration Review

Include:

- Connected apps
- Named credentials
- Remote sites
- Auth providers
- Integration users
- Security recommendations

## 10. Installed Packages

Include:

- Installed package list
- Managed vs unmanaged if available
- Risk or dependency notes

## 11. Technical Debt

Group findings by severity:

### High Severity

Issues that may create security, scalability, data integrity, or operational risk.

### Medium Severity

Issues that affect maintainability, admin effort, or user experience.

### Low Severity

Cleanup and optimization opportunities.

## 12. Recommendations

For each recommendation include:

| Priority | Recommendation | Reason | Effort | Impact |
|---|---|---|---|---|

Priorities:

- P0: Critical
- P1: High
- P2: Medium
- P3: Low

## 13. 30 / 60 / 90 Day Roadmap

### First 30 Days

Security and quick wins.

### 60 Days

Automation cleanup, permission model improvements, documentation.

### 90 Days

Architecture governance, technical debt reduction, scalable operating model.

## 14. Appendix

Include:

- Commands executed
- Files reviewed
- Retrieval failures
- Assumptions
- Limitations
Risk Rating Rules
High Risk

Mark as High Risk if:

Many users have Modify All Data or View All Data
Integration users use System Administrator profile
Sensitive objects have broad Modify All or View All
Multiple overlapping automations exist on critical objects
Apex triggers have no clear framework
There are many hardcoded IDs
There is low Apex coverage
There are unmanaged critical packages
There are many inactive users with access
Sharing model is unclear or overly open
Medium Risk

Mark as Medium Risk if:

Permission sets are duplicated or unmanaged
Profiles contain too much business access
Several flows exist on the same object
Naming conventions are inconsistent
Metadata is functional but hard to maintain
Reports/dashboards lack governance
Some old automation exists but is not clearly dangerous
Good / Low Risk

Mark as Good if:

Permissions are modular
Profiles are minimal
Permission set groups map to personas
Automation is consolidated
Apex uses trigger handlers
Integrations use named credentials
Sharing model is documented and intentional
Metadata naming is clean
Final Behavior

After completing the analysis:

Summarize the most important risks in plain English.
Point me to the generated full report file.
List the top 10 recommended actions.
Clearly mention any area that could not be analyzed due to missing permissions or metadata retrieval limitations.

The final message should be concise but professional.
