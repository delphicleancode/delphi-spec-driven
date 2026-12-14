# Requirement trace

| ID | Task | Unit and method | DUnitX case | Evidence |
|---|---|---|---|---|
| AC-01 | T1 | Discount.Application.Orders.Service.Calculate | Calculate_Zero_ReturnsSubtotal | Pending local run |
| AC-02 | T1 | Discount.Application.Orders.Service.Calculate | Calculate_Maximum_ReturnsDiscountedTotal | Pending local run |
| AC-03 | T2 | Discount.Application.Orders.Service.Save | Save_AboveLimit_DoesNotWrite | Pending local run |

Run Test-Example.ps1 on the current checkout. Each row needs a matching passing case in the resulting XML. Invalidate the evidence if the code changes.
