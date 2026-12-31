# Audit Evidence Collection Runbook

## Purpose
To provide a standard process for collecting, validating, naming, storing, and sending audit evidence that an auditor can trust and trace back to its source.

## Scope
Applies to evidence for internal audits, external audits, customer assessments, and control testing.

## Preconditions
- Written evidence request that names the control and the audit period
- Named owner for each control
- Read access to the source systems
- Restricted storage location for evidence
- Approved method for sending files to the auditor

## Roles
- Security Analyst: Coordinates requests, validates evidence, and tracks status
- Control Owner: Provides evidence and explains how the control works
- Evidence Reviewer: Checks evidence before release and did not collect it
- Audit Lead: Main contact for the auditor and approves what is sent

## Procedure

### 1. Review the Request
1. Log each request with an ID, control, owner, and due date.
2. Confirm what the auditor needs:
   - The control being tested
   - The audit period or date
   - A full list, a sample, or a single setting
3. Ask the auditor to clarify unclear requests before collecting anything.
4. Check whether evidence already collected covers the same control and period.

### 2. Collect the Evidence
1. Collect directly from the source system. Prefer system exports over screenshots.
2. Record how the evidence was produced:
   - Source system
   - Report name, query, and filters used
   - Date and time, with time zone
   - Name of the person who collected it
3. For full lists, record the total number of records and compare it with the source system.
4. For samples, provide the full list first and let the auditor choose from it.
5. For screenshots, capture the system name, the setting, and the date and time.
6. Keep the original export unchanged. Do any sorting or notes in a copy.

### 3. Validate the Evidence
Complete the [Audit Evidence Collection Template](Templates/audit-evidence-template.md) and confirm that the evidence:

1. Answers the request and matches the control.
2. Covers the correct period and systems.
3. Is complete, with no missing records or hidden filters.
4. Is readable and shows where it came from.
5. Contains no passwords, keys, or personal data the auditor does not need.

If data must be hidden, redact a copy, mark it as redacted, and tell the auditor.

### 4. Name and Store the Evidence
1. Name files in this format:

       RequestID_Control_System_YYYY-MM-DD_v1

   Example: `REQ-014_AC-2_HR-Roster_2026-01-15_v1.csv`
2. Save files in the restricted evidence location, in a folder for that audit.
3. Limit access to people working on the audit.
4. Record a SHA-256 hash for exports so later changes can be detected.
5. Save corrections as a new version. Do not overwrite earlier files.

### 5. Review and Send
1. Have the Evidence Reviewer check the file and sign the template.
2. Get the Audit Lead's approval to release it.
3. Send it through the approved method, encrypted in transit. Do not use personal email or public links.
4. Record what was sent, to whom, and when.
5. Track follow-up questions under the same request ID.

### 6. Handle Gaps
If evidence is missing or shows that a control failed:

1. Tell the Control Owner and Audit Lead right away.
2. Do not create, backdate, or change records to fill the gap.
3. Give the auditor the facts, including what is missing and why.
4. Record the gap with an owner, a fix, and a due date.
5. Collect new evidence after the fix to show that it works.

### 7. Close Out
1. Confirm that every request is accepted, closed, or tracked as a gap.
2. Remove the auditor's access to systems and shared folders.
3. Keep evidence for the required retention period, then dispose of it securely.
4. Note repeat requests that could be collected on a schedule next time.

## Evidence Requirements
- Request log with status and dates
- Completed evidence template for each item
- Original files, with hashes for exports
- Record of what was sent and who approved it
- List of gaps with owners and due dates

## Success Criteria
- All requests are answered by their due dates.
- Another person could repeat the collection and get a comparable result.
- No evidence is rejected for missing dates, sources, or records.
- No sensitive data is shared beyond what the auditor needs.
- All gaps are reported and tracked.

## Framework Alignment

| Framework | Control | Description |
|----------|---------|-------------|
| NIST 800-53 | CA-2 | Control assessments. |
| NIST 800-53 | CA-5 | Plan of action and milestones for gaps. |
| NIST 800-53 | SI-12 | Information management and retention. |
| NIST CSF 2.0 | ID.IM-01 | Improvements are identified from evaluations. |
| NIST CSF 2.0 | PR.AA-05 | Access permissions are managed, enforced, and reviewed. |
| NIST CSF 2.0 | PR.DS-02 | Data in transit is protected. |
| CIS Controls v8 | 3.3 | Limit data access based on need to know. |
| CIS Controls v8 | 3.4 | Retain data for defined periods. |
| CIS Controls v8 | 3.10 | Encrypt sensitive data in transit. |

CIS Controls has no safeguard for audit evidence itself. The ones listed cover how the files are protected and kept.
