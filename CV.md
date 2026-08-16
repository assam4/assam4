# Samvel Aslanyan

**Software Engineer · Systems & Full-Stack**

[![Email](https://img.shields.io/badge/Email-samaslanyan3%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:samaslanyan3@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-assam4-181717?style=flat&logo=github)](https://github.com/assam4)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Samvel%20Aslanyan-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/samvel-aslanyan-68679a309)

---

## Profile

Software engineer with a strong foundation in systems programming (C/C++20) and hands-on experience building full-stack TypeScript applications. Comfortable across the entire stack — from low-level memory management and data structures to real-time WebSocket back-ends and cross-platform mobile/web frontends. Currently deepening expertise through the 42 School C++ curriculum and collaborative open-source projects.

---

## Projects

### [Blot Club](https://github.com/assam4/Blot_Club) &nbsp;·&nbsp; 2025 – present

Armenian Blot card game platform — pnpm + Turborepo monorepo.

- Designed the **monorepo architecture** with Turborepo — web app, server, and shared packages (types, ui, game-logic, api-client, config) with strict dependency rules and no circular imports.
- Implemented a complete **authentication system** on Fastify 5: JWT access + refresh-token rotation, Argon2 password hashing, Google / Facebook / VK OAuth 2.0, rate limiting, and Swagger-documented endpoints.
- Modelled the **PostgreSQL schema** with Prisma ORM — users, OAuth accounts, refresh tokens, game rooms, and room seats — with cuid IDs, proper indexes, and relational constraints.
- Built the **Next.js App Router** frontend following **atomic design** — atoms, molecules, and organisms — keeping UI components composable and independently testable.
- Implemented **auth routing**: login, registration, and OAuth callback flows with server-side session validation and protected-route middleware.

`TypeScript` `Next.js` `Atomic Design` `Fastify` `JWT / OAuth` `PostgreSQL` `Prisma` `Turborepo`

---

### [FitSpace](https://github.com/assam4/FitSpace) &nbsp;·&nbsp; 2025

Responsive fitness landing page.

- Built with **React 19 + Vite 8** featuring an auto-playing banner slider, sticky navigation, and split content sections.
- Integrated **React Router DOM 7** for client-side routing; used **Oxlint** for fast, strict linting.

`React 19` `Vite` `React Router` `JavaScript` `CSS`

---

### [Minishell — Unix Shell in C](https://github.com/assam4/Shell_Basic_Implementation) &nbsp;·&nbsp; 2024 – 2025

Basic shell implementation replicating bash/zsh core behaviour.

- Implements command parsing, process execution, environment variable management, I/O redirection, pipelines, and here-doc support.
- Structured into eight modules — lexer, parser, runtime, builtins, environment, optimization, shell core, and `libft` — for clear separation of concerns.
- Built-in commands: `cd`, `echo`, `pwd`, `export`, `unset`, `env`, `exit`; input handling via the **readline** library.

`C` `Unix` `Processes` `Signals` `I/O Redirection` `Makefile`

---

### [B-Tree — C++20 Template Library](https://github.com/assam4/B-Tree) &nbsp;·&nbsp; 2025

- Generic B-Tree in **modern C++20** using concepts, constraints, and full template specialisation.
- Custom `WrapperType<T>` provides optional-like semantics and full comparison operators, enforced at compile-time via C++20 concepts.
- **O(log n)** search and insertion with automatic node splitting; memory managed via RAII / smart pointers.

`C++20` `Templates` `Concepts` `Smart Pointers` `Data Structures`

---

### [DataScope — Async CSV Parsing Library](https://github.com/assam4/DataScope) &nbsp;·&nbsp; 2025

High-performance C++20/23 library for large-scale CSV data processing.

- Designed a **SelectiveStorage** system using compile-time template specialisation and Empty Base Optimization — unused fields consume zero memory.
- Implemented **asynchronous multi-threaded parsing** with a configurable thread pool; achieved ~490 k rows/second on 250+ MB datasets.
- Zero-cost abstractions: all field selection decisions happen at compile time with no runtime overhead.

`C++20/23` `Templates` `Multithreading` `CSV Parsing` `CMake` `Performance`

---

## Education

### 42 School — C++ Curriculum (cpp00 – cpp09) &nbsp;·&nbsp; 2024 – 2026

Peer-to-peer, project-based programme.

- Ten progressive modules: OOP, inheritance, polymorphism, templates, STL containers, and iterators.
- Advanced topics: Unix signals, file I/O, exception handling, design patterns, and custom allocators.
- Each module evaluated through peer code review — strong emphasis on clean, standard-compliant C++.

---

## Technical Skills

| Domain | Technologies |
|---|---|
| **Systems / C++** | C, C++20/23, STL, Templates, Concepts, Smart Pointers, RAII, Multithreading, Unix Signals, Processes |
| **Backend** | TypeScript, Node.js, Fastify, WebSockets, REST API, JWT, OAuth 2.0 |
| **Frontend / Mobile** | React 19, Next.js (App Router), React Native, Expo, Vite |
| **Database** | PostgreSQL, Prisma ORM |
| **Tooling** | Git, Linux, Bash, CMake, Make, pnpm, Turborepo, Vitest, ESLint |
| **CS Fundamentals** | Data Structures, Algorithms, Design Patterns, OOP, Concurrency |

---

## Languages

- Armenian — Native
- Russian — Fluent
- English — Professional
