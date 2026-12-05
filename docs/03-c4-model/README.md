# C4 model: architecture diagrams

The [C4 model](https://c4model.com) shows the architecture as a set of maps at different zoom levels, from the whole system down to the code. Each level answers a different question, and each page below covers one level. All diagrams are Mermaid, so they render on GitHub.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The portal as one box, its user and the external system it links to | Everyone |
| 2 | [Container](02-container.md) | The frontend, backend API, worker, upload folder and database | Technical people |
| 3 | [Component](03-component.md) | The main parts inside the backend API, the worker and the frontend | Developers |
| 4 | [Code](04-code.md) | The three stored entities and how they relate | Developers |
| + | [Deployment](05-deployment.md) | Where the containers run locally; production hosting is not defined | Developers, operators |

A "container" in C4 is anything that runs or stores data separately. Here that means the React app, the Express API, the worker process, the uploads folder and MongoDB. It is not the same as a Docker container.

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow has a label that says what it does, with the protocol or technology in brackets.
3. Every diagram has a heading that says its level and scope.
4. A diagram shows at most about 20 elements. Larger parts are split into more than one diagram.
5. Element names are the same on every level, in arc42 and in the ADRs. The names used here are: Job seeker, Resume Job Portal, Frontend, Backend API, Worker, Upload Folder, MongoDB, Employer Apply Page.
6. Only what the code or its configuration shows is drawn. Anything inferred is marked in its label or table.
