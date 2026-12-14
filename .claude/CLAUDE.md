# Delphi Spec-Driven

This is the **Delphi Spec-Driven**, the development guide for Delphi (Object Pascal) development in this repository.

## Project Stack
- **Language:** Object Pascal (Delphi)
- **Native IDE:** RAD Studio / Delphi
- **Main Frameworks:** VCL, FMX, FireDAC
- **Tests:** DUnitX
- **Build / Tooling:** MSBuild, dcc32/dcc64, Boss (Package Manager)

## Crucial Directives (Memory Management)
- **Watched Blocks (Required):** Each temporary object you instantiate with `.Create` (if it is `TObject` and does not have `Owner`) **MUST** have a `try..finally` on the IMMEDIATELY subsequent line.
  ```pascal
  Obj := TMyClass.Create;
  try
    Obj.DoSomething;
  finally
    Obj.Free; //or FreeAndNil(Obj)
  end;
  ```
- **DO NOT use** `with`.
- **DO NOT create** God Classes. Use SOLID Principles.
- Isolate visual components (FMX/VCL) from strict business rules. Do not access DBGrid or form edits in pure logical units.
- For dependency injection, pass abstractions in the constructor.

## File Organization & Naming (PascalCase)
- Classes: Start with `T` (ex: `TCustomer`).
- Interfaces: Start with `I` (ex: `ICustomer`).
- Exceptions: Start with `E` (ex: `EValidationError`).
- Private attributes or fields: Start with `F` (ex: `FName`).
- Local variables: Start with `L` (ex: `LCustomer`).
- Parameters: Start with `A` (ex: `ACustomer`).
- Unit nomenclature: `Project.Layer.Domain.Feature.pas`

*(See the `AGENTS.md` global file for guidelines specific to frameworks such as FireDAC, Rest, Horse and Database).*

## Optional Delphi workflow

Delphi Spec-Driven — Adaptive specification-driven development for Delphi, from requirements to verified implementation.

Work under .specs/FEATURE using .specs/templates. Keep trace.md current. Use Analyst, Architect, Planner, Developer, Reviewer and Verifier in sequence. Run the roles yourself if needed.

Use these aliases as prompt labels when requested. Follow the corresponding instructions below. Write project artifacts in English.

### /dsd:specify

Choose Small for local behavior, Medium for multiple layers and Large for cross-module invariants or migrations. Record size and rationale, assign REQ IDs, write observable acceptance criteria and initialize trace.md. Resolve product decisions before coding.

**Example** — Classify an atomic stock reservation and invoice as Large.

### /dsd:design

Small embeds a contract in requirements.md. Medium adds design.md with interfaces, ownership and dependencies. Large adds transaction boundaries, concurrency, migration and rollback. Map contracts to trace rows.

**Example** — Share one IUnitOfWork across stock and invoice repositories.

### /dsd:tasks

Break requirements into ordered increments with prerequisites and a red test per behavior. Place task IDs and expected units in trace.md. Keep Small tasks inline.

**Example** — T1 checks rollback when inserting an invoice fails after stock changed.

### /dsd:execute

Use fakes to observe side effects. Run the failing test, implement one increment, rebuild and rerun. Review the diff against contracts. Update trace rows with actual unit and test names. Invalidate prior evidence after edits.

**Example** — Inject a failing invoice writer and assert Rollback once and Commit never.

### /dsd:verify

Read the original request and diff before developer notes. Run clean builds and look up every expected DUnitX case in fresh XML. Probe uncovered boundaries. Record failed, pending or passed per REQ with evidence. Return defects to execute.

**Example** — Repeat the failure with two line items and inspect stock restoration.

### /dsd:status

Join requirements to trace.md. List absent rows, outstanding tasks, failed tests and stale evidence. Report verified only if all requirements passed on the current revision with no unresolved decisions.

**Example** — Report REQ-02 pending if its XML case was ignored.
