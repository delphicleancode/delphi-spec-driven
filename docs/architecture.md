# Delphi Spec-Driven architecture

Work under .specs/FEATURE using .specs/templates. Keep trace.md current. Use Analyst, Architect, Planner, Developer, Reviewer and Verifier in sequence. Run the roles yourself if needed.

Use Presentation → Application → Domain ← Infrastructure. Declare repository contracts in Domain. Inject implementations at the composition root. Keep FireDAC and form dependencies outside Domain. Model UI lifetime separately from worker lifetime.

[Workflow decisions](workflows.md)
