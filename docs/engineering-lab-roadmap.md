# Engineering Lab — proposed repository structure

A future practice repository for reproducible, small engineering experiments. This is a learning plan, not a claim that the labs are completed.

```text
engineering-lab/
├── README.md
├── java-backend/
│   ├── rest-validation/
│   ├── transactions/
│   ├── redis-idempotency/
│   └── concurrency/
├── ai-agents/
│   ├── structured-output/
│   ├── tool-calling/
│   ├── rag-retrieval/
│   ├── stateful-workflow/
│   └── evaluation/
└── docs/
    ├── decisions/
    └── results/
```

## Build and verify

| Track | Exercise | Acceptance evidence |
| --- | --- | --- |
| Backend | REST validation and error handling | Valid/invalid request tests |
| Backend | Transaction boundaries | Rollback and failure integration tests |
| Backend | Redis idempotency | Concurrent duplicate requests produce one effect |
| Backend | Concurrency | Reproduce a race, then test a fix |
| AI | Structured output and clarification | Schema validation; missing and ambiguous inputs |
| AI | Tool calling | Tool selection, argument validation, permission and failure cases |
| AI | RAG | Source-linked retrieval; no-answer cases and retrieval metrics |
| AI | Stateful workflow | Explicit state transitions and recovery paths |
| AI | Evaluation | Fixed synthetic dataset; task completion, tool accuracy and latency |

Each completed lab should include a runnable example, dependency instructions, tests, limitations, and a brief explanation of the design choices. Record actual results only; use synthetic data and never commit credentials or private project code.

Start with a single lab and create the repository when it has a meaningful implementation rather than opening empty repositories.
