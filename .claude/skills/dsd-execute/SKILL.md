---
name: dsd-execute
description: "Implement a planned Delphi increment with Delphi Spec-Driven (/dsd:execute)."
---

# Implement a planned Delphi increment

Work under .specs/FEATURE using .specs/templates. Keep trace.md current. Use Analyst, Architect, Planner, Developer, Reviewer and Verifier in sequence. Run the roles yourself if needed.

Use fakes to observe side effects. Run the failing test, implement one increment, rebuild and rerun. Review the diff against contracts. Update trace rows with actual unit and test names. Invalidate prior evidence after edits.

## Example

Inject a failing invoice writer and assert Rollback once and Commit never.
