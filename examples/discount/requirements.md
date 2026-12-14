# Small feature decision

The change is limited to an application service with one injected writer and no schema change. Keep the contract inline. Calculate accepts a Currency subtotal and an integer percentage, and Save delegates only after validation.

- AC-01 preserves a zero-discount total.
- AC-02 applies the inclusive upper boundary of ten percent.
- AC-03 rejects eleven percent without writing.

T1 covers valid totals. T2 covers the side-effect boundary with a local fake. Escalate the size if persisted discounts or concurrent stock changes become required.
