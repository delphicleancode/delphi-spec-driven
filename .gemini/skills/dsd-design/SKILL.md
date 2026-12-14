---
name: dsd-design
description: "Design contracts to match the feature size with Delphi Spec-Driven (/dsd:design)."
---

# Design contracts to match the feature size

Work under .specs/FEATURE using .specs/templates. Keep trace.md current. Use Analyst, Architect, Planner, Developer, Reviewer and Verifier in sequence. Run the roles yourself if needed.

Small embeds a contract in requirements.md. Medium adds design.md with interfaces, ownership and dependencies. Large adds transaction boundaries, concurrency, migration and rollback. Map contracts to trace rows.

## Example

Share one IUnitOfWork across stock and invoice repositories.
