# Sam Freedgood

Software engineer who builds systems that solve real problems. I write code that others can understand, maintain, and extend.

## What I Build

**Full-Stack Applications**
- Built [Async-Games](https://github.com/sfreedgood/Async-Games): TypeScript monorepo with NestJS backend and React frontend for turn-based gaming across timezones. Chose Nx for workspace management because managing multiple interdependent apps requires consistent tooling and build processes.
- Created [PickAPark](https://github.com/sfreedgood/PickAPark_2.0.0_client): React Native mobile app with Express/PostgreSQL backend integrating National Park Service API. Users save park information to their accounts—data persistence matters more than flashy features.
- Developed [Nomadz](https://github.com/sfreedgood/Nomadz): Travel meta-search React application. Replaced existing WordPress site with modern stack deployed to client's HostGator hosting.

**Client Work & Collaboration**
- Rebuilt [Zurutto restaurant website](https://github.com/sfreedgood/Zurutto) working with UX design team. Their designs informed the implementation; my role was translating mockups into working code.
- Delivered [Scribblr](https://github.com/sfreedgood/Scribblr): Online writers' workshop platform. Writers need a safe space to share work and receive feedback—the technical implementation serves that human need.

## How I Work

**Craftsmanship**
- Set up Prettier, ESLint, and EditorConfig in Async-Games before writing application code. Consistent formatting isn't vanity—it eliminates bike-shedding in reviews.
- Chose React Native for PickAPark because write-once-run-anywhere reduces maintenance burden. One codebase, two platforms.
- Migrated Nomadz from WordPress to React. The old site worked, but scaling required different architecture. Migration preserved existing content while enabling future features.

**Collaboration**
- Coordinated with UX team on Zurutto redesign. Designers provided mockups; I flagged technical constraints early rather than building impossible features.
- Used Git and GitHub across all projects. Commit history tells the story of how code evolved—helpful when debugging six months later.
- Created JavaScriptDiscussionGroup repo with colleagues to improve skills and discuss best practices. Learning happens through discussion, not just solo reading.

**Problem-Solving**
- Async-Games tackles async gameplay for complex turn-based games. Magic the Gathering allows actions during opponent turns—this creates challenging async scenarios. Starting with Hearts (simpler turn structure) builds foundation before tackling complex cases.
- PickAPark integrates external API (National Park Service). External services fail, rate-limit, and change schemas. Built error handling and graceful degradation from day one.
- Portfolio project started as fresh rebuild, not refactoring legacy code. Sometimes the right choice is controlled demolition and starting clean with modern tools.

## Technical Approach

**Stack Agnostic with Preferences**
- JavaScript/TypeScript across frontend (React, React Native) and backend (Node.js, Express, NestJS)
- Worked with Ruby/Rails (Zarutto_Server) when project requirements demanded it
- Comfortable with SQL databases (PostgreSQL) for data that needs consistency
- Use Nx monorepos when managing multiple related applications
- Deploy to various platforms: HostGator, Expo, standard hosting

**What Guides Decisions**
- Choose boring, proven technology unless there's clear benefit to bleeding edge
- Monorepos when apps share code; separate repos when they don't
- External APIs require error handling—services fail, plan for it
- Mobile development reaches users where they are, but adds deployment complexity
- Documentation lives with code, not in separate wiki that diverges

## Current Focus

Building [Async-Games](https://github.com/sfreedgood/Async-Games) to solve timezone challenges for playing card games with distributed friends. Exploring how to handle complex async game states. Reading about WebSocket strategies and turn-based state management.

Updating [Portfolio site](https://github.com/sfreedgood/Portfolio) with modern stack. Old one is five years out of date—starting fresh with Vite and TypeScript rather than patching legacy code.

## Projects & Code

Most work is visible in public repositories: [github.com/sfreedgood](https://github.com/sfreedgood)

Specific projects demonstrate different aspects:
- **Async-Games**: Nx monorepo, TypeScript, modern tooling, active development
- **PickAPark**: Mobile development, API integration, backend architecture
- **Nomadz**: Client work, WordPress migration, freelance delivery
- **Zurutto**: Team collaboration, UX integration, redesign project

## Contact

Open to conversations about software engineering, system design, or solving timezone problems for distributed teams. Find me on [LinkedIn](https://www.linkedin.com/in/sfreedgood/) or through GitHub.
