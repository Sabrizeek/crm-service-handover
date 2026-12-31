# Analysis and recommendations

## Evidence and method
This review used the November 2026 scenario, business requirements, software specification, process diagram, stories and test designs. The analysis compared the current and proposed steps, traced each functional requirement to a test and checked the business rules against the examples. No interviews, field observations, production records or executed tests are claimed.

## Tools and materials
Markdown holds the specifications. SVG and PNG show the process. CSV supports test recording in a spreadsheet. Git tracks the documentation and PDF provides a reading copy. These are documentation tools. The project does not specify a production stack.

## Worked example
An agent saves tomorrow’s next action. CRM-FR-05 defines the required fields, CRM-US-04 explains the agent’s need and CRM-UAT-05 checks the owner’s queue. If the action becomes overdue, CRM-FR-06 adds team-leader visibility.

## Process decision
Assign an owner before saving a lead. Require the checklist before the sale becomes Won. Track service acknowledgement separately so a sale can be Won while handover is pending. This interpretation resolves a timing conflict in the original scenarios and needs stakeholder agreement.

## Gaps to settle before a pilot
- Agree the permitted stage transitions and the owner of a Won lead until service accepts it. Define a route for rejected handovers.
- Decide whether shared contact numbers indicate duplicates, who may merge records and what history survives.
- Agree the business timezone, notification frequency, reassignment rules, retention period and report permissions.

## How to interpret the measures
Count due actions once by action ID, including missed actions in the denominator. Report no due actions as N/A. For first response, define whether automated replies qualify and show unanswered enquiries separately. Count distinct overdue leads at a fixed weekly cut-off.

## Recommended next step
Walk an agent, team leader and service coordinator through one reassignment and one delayed acknowledgement. Check who sees the next action and who remains accountable at each step.

## Additional checks for discussion
These examples extend the original eight scenarios. Inputs are hypothetical and the expected behaviour is proposed. IDs below use the CRM prefix.

| Link | Illustrative input | Expected behaviour |
|---|---|---|
|FR-02|Enter a matching mobile with a new email|Warn before saving and avoid automatic merging|
|FR-03|Reassign with a reason|One active owner, prior owner and timestamp retained|
|FR-05|Save open lead without next action or exception|Block the save and identify missing details|
|FR-07|Attempt Won without checklist, then complete it|Block first attempt, allow Won, await acknowledgement|
|NFR-06|Unauthorised export request|No contact data exported|