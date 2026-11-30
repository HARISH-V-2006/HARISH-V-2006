# KnowledgeOS

[Back to profile](../README.md)

**Permission-aware document Q&A · Co-developed prototype**

KnowledgeOS lets a workspace member upload documents, ask a question, and open the cited passages behind the answer. I contribute across the React client, Express API, MySQL, and deployment. The frontend repository is under my account. My co-developer owns the separate backend repository.

## Where access is checked

An ingestion worker extracts and chunks text from PDF, Markdown, and plain-text files. At query time, the API uses the active workspace and document permissions to restrict which passages are eligible for retrieval. It ranks the eligible passages, then applies an evidence threshold. The answer streams to the UI with citations when there is enough evidence.

```mermaid
flowchart TD
    Q["Question in a workspace"] --> A["Filter by document access"]
    A --> R["Rank eligible passages"]
    R --> E{"Enough evidence?"}
    E -->|Yes| C["Stream answer and citations"]
    E -->|No| N["Say evidence is insufficient"]
```

A saved conversation brings a second access question. If permissions change, access to a previously cited source needs to be checked again when serving conversation history or source content.

## What the evaluation shows

| Measure | Recorded offline result |
| --- | --- |
| Evaluation set | 40 questions on a fictional corpus |
| Retrieval hit rate | 88.5% |
| Unauthorized retrievals | 0 in this run |

The baseline used local embeddings and extractive answers. Human review of answer correctness and citation accuracy is still open. The hosted workflow and external model provider require separate checks.

**Stack** · React, TypeScript, Vite, Express, MySQL
