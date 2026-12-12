# Hi, I'm Deborah Anyachukwu

I'm a backend engineer who builds APIs, works with databases, and enjoys
figuring out how to make systems work reliably. My experience is mainly
with TypeScript, Node.js, PostgreSQL, and Linux.

I've worked on projects involving background jobs, healthcare records,
assessment platforms, authentication, and data validation. I'm looking
for opportunities to contribute to a team, learn from other engineers,
and grow by working on real technical problems.

[Portfolio](https://zubbee.me) ·
[LinkedIn](https://linkedin.com/in/deborahanyachukwu) ·
[Email](mailto:deborahanyachukwunz@gmail.com)

## What I'm working on

I'm currently volunteering as a software engineer with Develop For Good, contributing
to the early development of an open-source 911 dispatch simulator. My work
focuses on caller-response handling and emergency protocol coverage.

## Projects

### [Zubbee Scheduler](https://github.com/zub-bee/background-job-scheduler)

A background job scheduler for creating, queuing, processing, and tracking
jobs, with a React dashboard for inspecting their state.

- Built priority scheduling with a min-heap and timing wheel, plus
  starvation prevention and DAG-based task dependencies.
- Added retries, cancellation handling, and a dead-letter queue for jobs
  that exhaust their retry attempts.
- Used SQLite WAL mode and write transactions to coordinate access under
  multi-worker load.
- Deployed to a Linux server with Nginx and HTTPS.

**Stack:** Node.js, Express, TypeScript, SQLite, React, AWS, Nginx

### [Medidoc EHR API](https://github.com/desktop-ng/Medidoc)

A multi-tenant electronic health records API designed to serve patient
apps, clinical dashboards, and provider portals. This was a collaborative
project; my work covered much of the core API outside appointments,
payments, and consent forms.

- Built authentication and authorization flows, including patient access
  grants and revocation for organizations and practitioners.
- Modelled care episodes, clinical entries, and versioned medical summaries
  in PostgreSQL, with Drizzle migrations.
- Worked on organization and practitioner management, platform
  administration, organization verification, and audit logs.

**My pull requests:**
- [Authorization middleware and role-based access](https://github.com/desktop-ng/Medidoc/pull/8)
- [Patient records, clinical entries, summaries, and care episodes](https://github.com/desktop-ng/Medidoc/pull/15)
- [Schema migrations and patient endpoint groundwork](https://github.com/desktop-ng/Medidoc/pull/6)

**Stack:** Node.js, Express, TypeScript, PostgreSQL, Drizzle ORM, Redis, Docker

### Insighta Profiles

A profile management system with an API, web portal, and CLI.

- Designed the PostgreSQL schema and built the API with role-based access
  control and GitHub OAuth using PKCE.
- Built a rule-based search parser that turns queries such as “adult males
  from Kenya” into parameterized SQL conditions without an LLM.
- Added Redis-backed rate limiting and token blacklisting, CSV export, and
  integrations with demographic prediction APIs.

**Repositories:** [API](https://github.com/zub-bee/ubiquitous-chainsaw-api) ·
[Web portal](https://github.com/zub-bee/insighta-web-portal) ·
[CLI](https://github.com/zub-bee/insighta-cli-tool)

**Stack:** Node.js, Express, PostgreSQL, Redis, JavaScript

### [HTTP Retry Engine](https://github.com/zub-bee/retry-engine)

A background service that retries failed HTTP requests.

- Built a worker that polls for pending requests and retries server failures
  with exponential backoff and jitter.
- Stops retrying on client errors or when the retry limit is reached, and
  records attempt history for inspection.
- Used SQLite transactions for atomic database updates and built endpoints
  for submitting and inspecting requests.

**Stack:** Node.js, Express, SQLite

### [Event Registration & QR Check-In](https://github.com/zub-bee/event-registration)

A registration and check-in system for an event.

- Built attendee registration, emailed QR tickets, and a staff dashboard.
- Added camera-based QR scanning that marks tickets as used and rejects
  repeat scans.
- Worked through a deployment issue caused by ephemeral SQLite storage and
  moved storage to Turso/libSQL.

**Stack:** Node.js, Express, SQLite/libSQL, JavaScript, html5-qrcode

### Other Fun Projects I'm Working On
[Build wc](https://github.com/zub-bee/build-wc)

A Go implementation of the Unix `wc` utility, for counting bytes, lines,
words, and characters from a file or standard input.

[A Claude Code clone (coding agent)](https://github.com/zub-bee/codecrafters-claude-code-typescript)

A TypeScript coding challenge exploring an agent loop, model tool calls,
and local read, write, and Bash tools.

[Building a shell](https://github.com/zub-bee/codecrafters-shell-go)

A CodeCrafters shell challenge in Go.

## Team contributions

### [SkillBridge API](https://github.com/hngprojects/skill-bridge-api)

I contributed to this NestJS assessment and employer-candidate matching
platform during my backend internship at HNG.

- **Assessment data model:** Worked on the PostgreSQL/TypeORM schema for
  questions, attempts, responses, results, and question history.
  [See PR #19](https://github.com/hngprojects/skill-bridge-api/pull/19)

- **Resource validation:** Built validation and resolution for
  AI-recommended resource links, using YouTube and search integrations to
  address broken links. In our testing, broken links dropped from 95% to
  5%. [See PR #208](https://github.com/hngprojects/skill-bridge-api/pull/208)

- **Background cache warming:** Worked on generating learning resources in
  the background so users didn't have to wait for generation on page load.
  [See PR #164](https://github.com/hngprojects/skill-bridge-api/pull/164)

- **Employer trust:** Added the employer verification schema and worked on
  verification logic, SSRF-hardened website checks, and enforcement gates.
  [Schema PR #121](https://github.com/hngprojects/skill-bridge-api/pull/121) ·
  [Verification logic PR #124 — closed, not merged](https://github.com/hngprojects/skill-bridge-api/pull/124) ·
  [Enforcement gates PR #126 — closed, not merged](https://github.com/hngprojects/skill-bridge-api/pull/126)

- **Employer profiles and hiring:** Added public employer trust signals
  and a hire-complete flow.
  [See PR #129](https://github.com/hngprojects/skill-bridge-api/pull/129)

- **Assessment catalogue:** Added a catalogue entity, migration, listing
  endpoint, and validation for selecting a pre-built assessment.
  [See PR #212](https://github.com/hngprojects/skill-bridge-api/pull/212)

- **Offer lifecycle:** Worked on offer state transitions, database
  constraints, notifications, and expiry handling.
  [See PR #214](https://github.com/hngprojects/skill-bridge-api/pull/214)

### [SkillBridge backend](https://github.com/hngprojects/skillbridge-be)

An earlier team backend repository where I worked on authentication and
profile handling.

- [Google OAuth routes, strategy, and account linking](https://github.com/hngprojects/skillbridge-be/pull/8)
- [Handling missing profile names](https://github.com/hngprojects/skillbridge-be/pull/29)

### [CredLane backend](https://github.com/project-skillbridge/credlane-be)

- [Production migration configuration](https://github.com/project-skillbridge/credlane-be/pull/18)
- [DNS resolution fix](https://github.com/project-skillbridge/credlane-be/pull/20)


<!-- ### [Chingu Voyage team project](https://github.com/chingu-voyages/V63-tier3-team-32) -->

### [Chingu Voyage team project](https://github.com/chingu-voyages/V63-tier3-team-32)

<!-- - [Proposed API endpoint inventory for events and registrations](https://github.com/chingu-voyages/V63-tier3-team-32/pull/53)
  — closed without merging. -->

## Tools I use

[![Stats](https://github-stats-extended.vercel.app/api/top-langs/?username=zub-bee&hide_title=false&card_width=400&hide_border=true&title_color=fff&text_color=fff&bg_color=0d1117&icon_color=79ff97&hide=html,css&hide_border=true&card_width=400&langs_count=4&layout=compact&count_private=true)](https://github.com/stats-organization/github-stats-extended)

**Languages:** TypeScript, JavaScript, SQL, Python, Go  
**Backend:** Node.js, Express, NestJS, REST APIs  
**Data:** PostgreSQL, SQLite, MongoDB, Redis
**Tools and deployment:** Git, GitHub Actions, Linux, Docker, AWS EC2/S3, Nginx  
**Frontend:** React

I'm open to backend engineering roles and collaborations.

<!-- <div>
  <a href="https://commit-history.com/zub-bee">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://commit-history.com/embed/zub-bee?theme=dark" />
      <img alt="zub-bee's commit history" src="https://commit-history.com/embed/zub-bee?01-01-2026-" />
    </picture>
  </a>
</div> -->
