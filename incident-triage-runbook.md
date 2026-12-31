# Incident Triage Runbook

## Purpose
To provide a structured workflow for evaluating and triaging reported security events.

## Scope
Applies to all user-reported incidents, system alerts, and observed suspicious activity.

## Preconditions
- Access to logging tools and security console
- Defined severity classification model

## Roles
- Security Analyst: Performs triage
- IT Support: Assists with containment
- System Owner: Provides system context

## Procedure
1. Gather initial details:
   - Reporter name
   - Timestamp
   - Affected system
   - Description of event
2. Classify event type.
3. Identify potential impact and severity.
4. Collect logs, alerts, or screenshots.
5. Perform initial containment if required.
6. Escalate high-severity incidents to the incident response team.
7. Document initial findings and actions taken.

## Evidence Requirements
- Triage notes
- Logs or screenshots collected
- Severity assessment

## Success Criteria
- Events accurately classified.
- Critical issues escalated immediately.
- Triage records complete and auditable.

## Framework Alignment

| Framework | Control | Description |
|----------|---------|-------------|
| NIST 800-53 | IR-4 | Incident handling and triage. |
| NIST 800-53 | IR-5 | Incident monitoring. |
| NIST 800-53 | AU-6 | Log review and analysis during triage. |
| NIST CSF 2.0 | DE.CM-01 | Networks are monitored for potentially adverse events. |
| NIST CSF 2.0 | DE.AE-02 | Potentially adverse events are analyzed. |
| NIST CSF 2.0 | RS.MA-02 | Incident reports are triaged and validated. |
| CIS Controls v8 | 17.4 | Establish and maintain an incident response process. |
| CIS Controls v8 | 17.9 | Set thresholds that separate incidents from events. |
