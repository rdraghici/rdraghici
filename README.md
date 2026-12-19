# Hi, I'm Răzvan

I build back-end systems in Java, and I design agentic software delivery: AI coding agents that take a task from a written specification to a reviewed, merged and deployed change.

Most of my career has been on banking platforms: event-driven microservices where throughput and correctness under concurrency both matter. Since late 2026 I have also been building the tooling that lets AI agents do that kind of work unattended, under rules they cannot weaken.

In the AI work my part is architecture, specification, review and operations. The agents write the code. I decide what gets built, the gates it is built under, and what is allowed to reach production.

## What I work on

- **Agentic delivery:** AI coding agents run through a full loop: one git worktree per task, an unattended build, an independent review by a separate read-only agent, CI, merge and deploy
- **Gates the agents cannot weaken:** formatting, types, lint, tests, protected paths, banned suppressions, licence allow-lists, and a permission policy for what an unattended agent may run
- **Autonomy with guardrails:** rules held by the program, not the model, decide what an agent may do alone; anything irreversible waits for a human OK
- **Spec-first delivery:** business rules, use cases and behaviours versioned in the repository, with every task and test traced back to them
- **Java back ends:** Java 17 to 25, Spring Boot, Micronaut, hexagonal architecture, concurrency and parallel event processing
- **Event-driven systems:** Kafka, Azure Service Bus, ActiveMQ Artemis, idempotent consumers, retries and dead-letter handling
- **Platform and delivery:** Docker, Kubernetes on AWS and Azure, GitHub Actions, staging-first releases with backup, smoke test and rollback

## AI projects

### orc: agentic delivery orchestrator

A command-line orchestrator that takes AI coding agents through a full delivery loop on any repository that carries its kit.

- Each task gets its own git worktree and branch. An unattended worker session builds it, then orc runs its own verification, a review by a separate read-only agent, the push, the pull request and the required CI check.
- Exact-state principle: every fact it reports comes from a command it ran or a file it read in that run. A source it cannot read is shown as unavailable, never guessed.
- Handles the awkward parts of delivery itself: a default branch that moves during a run, fix rounds after red checks, leftover processes holding ports, and a planner agent that answers worker questions from recorded decisions.
- Project-agnostic, with kit templates for TypeScript on Node and Astro on Cloudflare Workers. 16 commands, about 69 tasks, built in four phases.
- Proven on a production website: 36 tasks delivered end to end, live.
- Stack: TypeScript on Node 24, pnpm, Vitest, Claude Agent SDK, GitHub CLI, GitHub Actions.

### Iris: AI operations assistant on top of orc

An always-on service that watches orc on every project, drives it, and brings me only what needs a human decision. I reach her from phone and laptop through one web interface, by touch and by voice.

- She judges stopped runs, worker questions and finished work in fixed JSON shapes. In the latest stretch she built, reviewed, merged and deployed 25 of 26 tasks without a human tap, and sent one back to its worker for a real defect.
- Self-deployment with rollback: after a merge she builds, restarts through a helper process, checks her own health, and restores the last build if she does not come back.
- Every action is one named, logged action, with inputs written before it runs and the result after.
- Browser automation with safety rules enforced in code: hosts where money moves are press-nothing, and secrets are never typed or read.
- Learns from failures: incidents become recorded lessons, lessons become proposals, and a change to her own rules is made only after my approval.
- 176 of 219 task specifications delivered in three weeks, with over 200 unit test files and about 660 browser tests run on every change.
- Stack: TypeScript and Node, Preact and Vite, Cloudflare Tunnel with Access, Claude Agent SDK, Playwright and axe (WCAG 2.1 AA).

### E-commerce platform and marketplace, delivered with AI agents

A shop and a two-sided marketplace for certified collectible coins, taken from signed scope to client acceptance of both phases in about ten weeks.

- Spring Boot 4 and Java 21 on PostgreSQL, with a Next.js 16 and TypeScript front end.
- Marketplace payments on Stripe Connect: seller onboarding, held funds, automatic payouts net of commission, refunds and chargebacks, behind one replaceable payment interface.
- Product definition as code: 59 business rules, 32 use cases and 133 behaviours, with each of 60 tasks citing the rules it implements.
- AI agents implemented the tasks in isolated worktrees, one pull request per task, under coverage thresholds, architecture tests, mutation testing, dependency scanning and cross-browser end-to-end tests.

These repositories are private. I am happy to walk through them.

## About me

- **Senior Java Engineer and Technical Lead** with more than 12 years of experience, including banking platforms in the UK and Belgium
- Led the technical design, engineering standards and mentoring on an estate of about 300 microservices on AWS
- Oracle Certified Programmer, Java 17
- Based in Bucharest, Romania
- Find me on [LinkedIn](https://www.linkedin.com/in/razvan-draghici)
