# SKI manufacturing marketplace

[Back to profile](../README.md) · [Open the hosted preview](https://ski-project-rouge.vercel.app/)

**Machining jobs from quote to delivery · Hosted preview under test**

SKI connects businesses that need machined parts with workshops that can make them. I work across the React frontend, Express API, Prisma/MySQL database, deployment, and workflow testing. The source repository is in my secondary GitHub account, where my main account contributes as a collaborator.

## One job, two organizations

A buyer posts a job and drawing. Workshops submit quotes. After the buyer awards the job, both organizations follow the work through samples, deal signing, production batches, and delivery. The active workspace determines which actions and records are available to a user.

```mermaid
sequenceDiagram
    participant B as Buyer
    participant S as SKI
    participant W as Workshop
    B->>S: Post job and drawing
    W->>S: Submit quote
    B->>S: Award job
    W->>S: Submit sample and report progress
    B->>S: Accept delivery
```

## What the tests covered

A recorded local workflow run passed **42 cases** and skipped **five**. The passing scenarios covered job posting, quote award, sample rework, signing, production batches, delivery, and final acceptance. Separate workspace tests checked switching and organization isolation.

Payment assertions used simulated webhooks. The hosted preview uses Vercel for the UI, Render for the API, and Aiven MySQL for the database. Bug fixing and release checks are in progress.

**Stack** · React, TypeScript, Express, Prisma, MySQL, Socket.IO, Jest, Playwright
