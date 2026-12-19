<h1 align="center">Hi, I'm Rogério 👋</h1>

<p align="center">
  <b>Software engineer · Backend (Rust) · Systems integration</b> · Brazil 🇧🇷
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/dev-rogerio-anderson">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:rogerio_anderson@protonmail.com">
    <img src="https://img.shields.io/badge/Email-6D4AFF?style=for-the-badge&logo=protonmail&logoColor=white" alt="Email" />
  </a>
</p>

---

## 👨‍💻 About me

I build backends that connect modern apps to **legacy systems** without letting the legacy model leak into the new one. My daily work is understanding how old systems really behave, then wrapping them behind clean, well-tested boundaries, mostly in **Rust**.

I've been working in tech since 2017. I'm currently a **Software Engineer at a company I can't name yet**, and I'm **open to new job opportunities**, including international ones.

Before that, I was a **Technical Specialist at TechSoft**, working as a systems analyst: gathering requirements, writing documentation, building features, tracking bugs, and handling data conversion and migration between systems. Earlier, I was a **freelance developer** (2020–2024), delivering websites, e-commerce stores, ReactJS applications, and REST and GraphQL APIs, and a **Technical Specialist at TI Linux** (2017–2018), working with MySQL, Terminal Server environments, and Docker.

I'm currently studying **Software Engineering**.

## 🛠️ Tech stack

**Main:**

<p>
  <img src="https://skillicons.dev/icons?i=rust,actix,mysql,postgres,docker,linux,git" alt="Main technologies" />
</p>

**Also used:**

<p>
  <img src="https://skillicons.dev/icons?i=ts,react,astro,elysia,graphql" alt="Other technologies" />
</p>

## 🚧 What I'm working on

Most of my work lives in private repositories, so here's a quick overview:

- **Sales-force API in Rust + Actix** for field salespeople, built to serve one mobile app while talking to several legacy ERPs (via REST or direct database access). The legacy system is treated as an adapter behind **hexagonal architecture** and an **Anti-Corruption Layer**, so the domain stays generic and a new ERP only means a new adapter.
  - **Offline-first sync:** every document carries a client-generated ID, so retries are idempotent and a queued batch can be replayed safely, with a per-item result.
  - **Business rules that matter:** orders, quotes and sales (including partial billing), stock loads and reservations, credit limits, price tables with hierarchical pricing, and maximum-discount enforcement on the server.
  - **Safety by design:** per-seller licenses, JWT sessions, Argon2id password hashing, AES-GCM encrypted credentials, optimistic concurrency with revisions, and lock-aware writes against the legacy system.
  - **Quality:** unit tests, API tests on a throwaway PostgreSQL database per test, and integration tests against a disposable MySQL 5.7, plus CI and detailed API and architecture docs.
- **Database tooling in Rust**: dumping MySQL databases larger than 1 GB with multithreading, and restoring a database from SQL log files, with a CLI, a progress bar, and `.sql` file generation.
- **CSV → SQL converter in TypeScript**, driven by schema recipes, that generates MySQL `INSERT` statements with per-column rules.
- **Reusable Rust libraries** for configuration loading and encryption, with `Result`-based error handling.
- **Domain modeling** for restaurant orders, including status rules between items and orders.

## 📫 Get in touch

- LinkedIn: [dev-rogerio-anderson](https://www.linkedin.com/in/dev-rogerio-anderson)
- Email: [rogerio_anderson@protonmail.com](mailto:rogerio_anderson@protonmail.com)
