# SKI manufacturing marketplace

SKI connects businesses that need machined parts with workshops that can make them. The workflow starts with a buyer posting a job and drawing. Workshops submit quotes, the buyer awards the job, and both sides track samples, deal signing, production batches, and delivery.

I work across the React frontend, Express API, Prisma/MySQL database, deployment, and workflow testing.

## A workflow we tested

A recorded local workflow run progressed from job posting and quote award through sample rework, deal signing, production, delivery, and final acceptance. It passed **42 of 47 cases**, with **five skipped**. Payment assertions used simulated webhooks. Separate workspace-switching tests checked that actions and data stay scoped to the active organization.

The hosted preview uses Vercel, Render, and Aiven MySQL. Bug fixing and release testing are in progress.

**Stack** · React, TypeScript, Vite, Express, Prisma, MySQL, Socket.IO, Jest, Playwright
