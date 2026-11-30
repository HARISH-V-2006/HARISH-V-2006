# KnowledgeOS

KnowledgeOS is a document question-answering prototype for teams. A user can upload a document to a workspace, ask a question, and open the cited passage from the answer. The project is co-developed. I work across the React frontend, Express API, MySQL, and deployment.

## How a question is answered

1. An ingestion worker extracts and chunks text from PDF, Markdown, and plain-text files.
2. The API retrieves passages from documents the current user is allowed to read within the selected workspace.
3. It ranks the passages and uses an evidence threshold to decide whether to answer or say it has too little evidence.
4. The UI streams the response and displays the source passages as citations.

The application checks access before selecting context for an answer. That design also needs to account for access changes after a conversation has been saved.

## What we tested

A recorded offline evaluation on a fictional corpus used 40 questions. It reported an **88.5% retrieval hit rate** and **zero unauthorized retrievals in that run**. Human review of answer correctness and citation accuracy remains open. The offline run used local embeddings and extractive answers. A full hosted walkthrough and an external-provider evaluation are separate milestones.

**Stack** · React, TypeScript, Vite, Node.js, Express, MySQL
