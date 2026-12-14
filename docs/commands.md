# Commands

Use these aliases as plain prompt labels. Only tools with installed command adapters interpret slash commands directly. In other tools use the request column with the feature description.

| Command alias | Natural language request | Example |
|---|---|---|
| `/dsd:specify` | Classify a Delphi feature and extract requirements | Classify an atomic stock reservation and invoice as Large. |
| `/dsd:design` | Design contracts to match the feature size | Share one IUnitOfWork across stock and invoice repositories. |
| `/dsd:tasks` | Plan testable vertical changes | T1 checks rollback when inserting an invoice fails after stock changed. |
| `/dsd:execute` | Implement a planned Delphi increment | Inject a failing invoice writer and assert Rollback once and Commit never. |
| `/dsd:verify` | Recheck each requirement independently | Repeat the failure with two line items and inspect stock restoration. |
| `/dsd:status` | Summarize feature readiness | Report REQ-02 pending if its XML case was ignored. |
