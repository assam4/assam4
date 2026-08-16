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

Real-time multiplayer Armenian Blot card game — pnpm + Turborepo monorepo.

- Architected a monorepo spanning **web, mobile, and server** apps with five shared packages: `types`, `game-logic`, `ui`, `api-client`, `config`.
- Built the back-end with **Fastify 5**: JWT + refresh-token auth, Argon2 password hashing, Google / Facebook / VK OAuth, rate limiting, CORS, and auto-generated Swagger docs.
- Designed the **PostgreSQL schema** using Prisma ORM — users, OAuth accounts, refresh tokens, game rooms, and seats, with proper indexes and constraints.
- Implemented real-time gameplay over **WebSockets**; game rules and state transitions isolated in a framework-agnostic `game-logic` package.
- Developed the **Next.js App Router** web client and an **Expo React Native** mobile client sharing UI components and types.
- Integration tests with **Vitest + Supertest**; code quality enforced with ESLint and Prettier.

`TypeScript` `Next.js` `React Native` `Fastify` `WebSockets` `PostgreSQL` `Prisma` `JWT / OAuth` `Turborepo` `Vitest`

---

### [B-Tree — C++20 Template Library](https://github.com/assam4/B-Tree) &nbsp;·&nbsp; 2025

- Generic B-Tree implemented in **modern C++20** using concepts, constraints, and full template specialisation.
- Custom `WrapperType<T>` provides optional-like semantics, explicit conversions, and full comparison operators — enforced at compile-time via C++20 concepts.
- **O(log n)** search and insertion with automatic node splitting and rebalancing; memory managed via **RAII / smart pointers**.
- Test suite covers edge cases, extreme values, custom types, and benchmarks (10 k elements: insert ≈70 ms, search ≈25 ms).

`C++20` `Templates` `Concepts` `Smart Pointers` `Data Structures`

---

### [Sorting Algorithms](https://github.com/assam4/Algorithms) &nbsp;·&nbsp; 2024

Clean C++ implementations of Bubble Sort, Quick Sort, and Selection Sort with iterative refinements.

`C++` `Algorithms`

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
| **Systems** | C, C++20, STL, Templates, Concepts, Smart Pointers, RAII, Multithreading, Unix Signals |
| **Backend** | TypeScript, Node.js, Fastify, WebSockets, REST API, JWT, OAuth 2.0 |
| **Frontend / Mobile** | Next.js (App Router), React, React Native, Expo |
| **Database** | PostgreSQL, Prisma ORM, Schema design |
| **Tooling** | Git, Linux, Bash, pnpm, Turborepo, Vitest, ESLint, Prettier |
| **CS Fundamentals** | Data Structures, Algorithms, Design Patterns, OOP |

---

## Languages

- Armenian — Native
- Russian — Fluent
- English — Professional
