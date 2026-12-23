# CMDB Health Checker

[English](README.md) | [Português](README.pt-BR.md)

A scoped ServiceNow application built in a Personal Developer Instance (PDI) to audit CMDB data quality and record actionable findings.

The application detects:

- Configuration Items without an owner
- Configuration Items not updated for more than 30 days
- Configuration Items with duplicated serial numbers

Each finding is stored in a dedicated audit table with a severity assigned by a Business Rule. A scheduled Flow runs the audit daily and sends an email only when the audit fails or a new high-severity issue is created.

> This is a portfolio and learning project built with fictional data in a PDI. It is not presented as production ITOM experience.

## Why I built it

ServiceNow already provides native CMDB Health capabilities. The goal of this project was not to replace them.

I built a small, focused version to understand how this kind of validation works inside the platform: scoped application design, GlideRecord and GlideAggregate queries, Business Rules, cross-scope access, Flow Designer actions, idempotency, and failure handling.

In a production environment, the native CMDB Health and CSDM capabilities should be evaluated first.

## How it works

```mermaid
flowchart TD
    A[Daily Flow<br/>06:00 instance timezone] --> B[Run CMDB Audit Action]
    B --> C[CMDBHealthChecker.runAudit]
    C --> D[Find CIs without owner]
    C --> E[Find stale CIs]
    C --> F[Find duplicated serial numbers]
    D --> G[_createIssue]
    E --> G
    F --> G
    G --> H[(Audit table)]
    H --> I[Business Rule assigns severity]
    B --> J{Success?}
    J -->|No| K[Failure email]
    J -->|Yes| L{New high-severity issue?}
    L -->|Yes| M[High-severity email]
    L -->|No| N[No email]
```

## Main components

### Scoped application

The project was built as a scoped application:

```text
CMDB Health Checker
Scope: x_2347852_cmdb_h_0
```

Using a scoped application keeps the project artifacts organized and makes cross-scope behavior explicit when the application reads or updates records from global tables such as `cmdb_ci_computer`.

### Audit table

Findings are stored in a dedicated table instead of extending `task`, because these records represent data-quality findings, not work items assigned to a team.

Main fields:

| Field | Purpose |
|---|---|
| `number` | Auto-generated audit record number |
| `ci` | Reference to the affected Configuration Item |
| `issue_type` | `sem_dono`, `desatualizado`, or `serial_duplicado` |
| `severity` | `baixa`, `media`, or `alta` |
| `details` | Human-readable explanation of the finding |
| `resolved` | Whether the finding is still open |

### `CMDBHealthChecker` Script Include

The Script Include contains the audit logic:

| Method | Responsibility |
|---|---|
| `findWithoutOwner()` | Finds test CIs with an empty `owned_by` field |
| `findStale(days)` | Finds test CIs whose `sys_updated_on` is older than the configured limit |
| `findDuplicateSerials()` | Finds CIs whose serial number appears in more than one record |
| `_createIssue(ciSysId, issueType, details)` | Creates an audit record without duplicating an existing open finding |
| `runAudit()` | Runs all detectors and returns a summary |

### Duplicate serial detection

Duplicate detection is done in two phases:

1. `GlideAggregate` groups CIs by `serial_number` and keeps only groups with more than one record.
2. `GlideRecord` loads the individual CIs in each duplicated group, because the audit table needs one finding per affected CI.

Empty serial numbers are ignored. A missing serial number is a data completeness problem, not proof of duplication.

```javascript
var ga = new GlideAggregate('cmdb_ci_computer');
ga.addQuery('name', 'STARTSWITH', this.testPrefix);
ga.addNotNullQuery('serial_number');
ga.groupBy('serial_number');
ga.addAggregate('COUNT');
ga.addHaving('COUNT', '>', 1);
ga.query();
```

### Idempotent issue creation

Running the audit repeatedly should not create repeated open findings for the same CI and issue type.

Before inserting a new audit record, `_createIssue()` checks whether an unresolved record already exists for the same CI and `issue_type`. If it does, the existing record is returned and nothing new is created.

This also prevents the daily Flow from sending a new high-severity alert every day for a problem that was already reported.

### Severity Business Rule

The checker records what the problem is. A `before insert/update` Business Rule decides how severe it is:

| Issue type | Severity |
|---|---|
| `serial_duplicado` | `alta` |
| `sem_dono` | `media` |
| `desatualizado` | `baixa` |

Keeping severity assignment in the Business Rule means every audit record receives the same classification, regardless of whether it was created manually, by a background script, or by the Flow.

### Reusable Flow Action

The Flow does not call the Script Include directly from an isolated Script step. It uses a reusable custom Action named **Run CMDB Audit**.

The Action works as an adapter between Flow Designer and the Script Include. It returns typed outputs instead of a serialized JSON string:

| Output | Type |
|---|---|
| `success` | True/False |
| `error_message` | String |
| `total_found` | Integer |
| `total_created` | Integer |
| `sem_dono_created` | Integer |
| `desatualizado_created` | Integer |
| `serial_duplicado_created` | Integer |
| `alta_created` | Integer |

Typed outputs make the contract visible in Flow Designer and allow conditions such as `Alta Created > 0` without parsing JSON inside the Flow.

### Daily Flow

The **Daily CMDB Health Audit** Flow:

- Runs daily at 06:00 in the instance timezone
- Runs as **System User**, so it does not depend on a personal user account
- Calls the **Run CMDB Audit** Action
- Sends a failure email when `success = false`
- Sends a high-severity email when `alta_created > 0`
- Sends nothing when the audit succeeds and no new high-severity issue was created

The demonstration recipient is fictional:

```text
cmdb-health-alerts@example.com
```

## Test data

The project includes a `CMDBTestDataSeeder` Script Include that creates fictional computer CIs named `NB-TESTE-001` through `NB-TESTE-008`.

The seeded scenario contains:

- 3 valid CIs
- 2 CIs without owner
- 2 CIs sharing the same serial number
- 1 stale CI

The seeder is idempotent: running it again updates the intended test scenario instead of creating another set of CIs with the same names.

## Validation performed

The detectors and audit flow were tested in the PDI with the fictional data set.

| Scenario | Expected result |
|---|---|
| Find CIs without owner | 2 records: `NB-TESTE-004` and `NB-TESTE-005` |
| Find stale CIs | 1 record: `NB-TESTE-008` |
| Find duplicated serials | 2 records: `NB-TESTE-006` and `NB-TESTE-007` |
| Create the same issue twice | First call creates the record; second call returns the existing record |
| Run the complete audit again | Existing open findings are not duplicated |
| Daily Flow with no new issue | No email is sent |
| Daily Flow with a new duplicated serial | A high-severity audit record and email are generated |
| Repeat the same scenario | No duplicate finding and no repeated high-severity email |

The initial audit created five findings:

| Number | CI | Issue | Severity |
|---|---|---|---|
| `AUDIT0001001` | `NB-TESTE-006` | Duplicated serial | High |
| `AUDIT0001002` | `NB-TESTE-004` | No owner | Medium |
| `AUDIT0001003` | `NB-TESTE-005` | No owner | Medium |
| `AUDIT0001004` | `NB-TESTE-008` | Stale | Low |
| `AUDIT0001005` | `NB-TESTE-007` | Duplicated serial | High |

## Design decisions

### Business logic in the Script Include

The Flow is only the scheduler and notification layer. Detection, issue creation, idempotency, and summary generation stay in `CMDBHealthChecker`, where they can be tested independently from Flow Designer.

### Typed Action outputs instead of JSON

A single JSON output would be flexible, but it would hide the Action contract from Flow Designer. Typed outputs make the available data explicit and allow native Flow conditions and email data pills.

### Error returned as data

The Action catches audit failures and returns:

```text
success = false
error_message = <failure message>
```

This allows the Flow to distinguish three situations:

1. The audit failed.
2. The audit succeeded and created a new high-severity issue.
3. The audit succeeded and there is nothing new to report.

Without this distinction, silence could mean either “everything is fine” or “the audit never ran correctly.”

### Alert only on new high-severity findings

The daily Flow does not send a report every day. It alerts only when a new high-severity finding is created or when the audit fails. Existing open findings remain in the audit table without generating repeated alerts.

## Repository structure

This repository is managed through ServiceNow Source Control. Most application artifacts are serialized as XML by the platform, which is the standard format for classic scoped applications.

The main JavaScript logic is stored inside the Script Include XML records under the `update` directory.

## Limitations

- Built and tested only in a PDI with fictional data.
- The detectors currently focus on test CIs using the `NB-TESTE` name prefix.
- Only computer CIs (`cmdb_ci_computer`) are covered.
- The stale threshold is fixed at 30 days in the current version.
- Email delivery is demonstrated with a fictional recipient; in a PDI, generated messages may remain in `sys_email` instead of being delivered externally.
- The application does not automatically resolve findings when the underlying CI is corrected.
- It does not replace native CMDB Health, CSDM governance, discovery, or data certification processes.

## Possible future improvements

- Automatically resolve findings after the CI data is corrected
- Suggest an owner for ownerless CIs based on historical CI data
- Create correction tasks for the responsible team
- Add a simple data-quality score per CI
- Make the stale threshold and CI classes configurable
- Add automated tests with ATF
- Add a dedicated read role and ACLs for the audit table
- Convert the application to the ServiceNow SDK / Fluent format as a separate migration

## Author

**Matheus Aguiar de Almeida**

ServiceNow Developer | CSA & CAD

- GitHub: [Matheus-Aguiarr](https://github.com/Matheus-Aguiarr)
- LinkedIn: [matheusaguiardealmeida](https://www.linkedin.com/in/matheusaguiardealmeida/)
