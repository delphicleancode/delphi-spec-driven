# Delphi Spec-Driven walkthrough

> /dsd:specify Add an order discount with a maximum of 10%. Reject 11% before writing to FireDAC. Preserve the total for zero discount.

Work under .specs/FEATURE using .specs/templates. Keep trace.md current. Use Analyst, Architect, Planner, Developer, Reviewer and Verifier in sequence. Run the roles yourself if needed.

| Input | Expected result | DUnitX case |
|---|---|---|
| 0% on 100 | 100 | Calculate_Zero_ReturnsSubtotal |
| 10% on 100 | 90 | Calculate_Maximum_ReturnsDiscountedTotal |
| 11% | Reject before saving | Save_AboveLimit_DoesNotWrite |

| Command alias | Natural language request | Example |
|---|---|---|
| `/dsd:specify` | Classify a Delphi feature and extract requirements | Classify an atomic stock reservation and invoice as Large. |
| `/dsd:design` | Design contracts to match the feature size | Share one IUnitOfWork across stock and invoice repositories. |
| `/dsd:tasks` | Plan testable vertical changes | T1 checks rollback when inserting an invoice fails after stock changed. |
| `/dsd:execute` | Implement a planned Delphi increment | Inject a failing invoice writer and assert Rollback once and Commit never. |
| `/dsd:verify` | Recheck each requirement independently | Repeat the failure with two line items and inspect stock restoration. |
| `/dsd:status` | Summarize feature readiness | Report REQ-02 pending if its XML case was ignored. |

## Example artifacts

[Requirements](discount/requirements.md) · [Trace](discount/trace.md)

## Run the discount example

From a RAD Studio PowerShell session, run [Test-Example.ps1](../scripts/Test-Example.ps1) from the repository root. It compiles the [DUnitX runner](../examples/discount/DiscountTests.dpr) in a temporary directory and checks three acceptance IDs against a fresh NUnit XML report. The [test fixture](../examples/discount/Discount.Tests.Orders.Service.pas) verifies the zero and maximum discounts and proves an invalid discount never reaches persistence.
