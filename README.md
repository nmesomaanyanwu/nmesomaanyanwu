<h1 align="center">Nmesoma Anyanwu</h1>

<p align="center">
  Computer Science @ The University of Manchester<br>
  Low-latency systems · applied AI &amp; ML · quantitative finance
</p>

<p align="center">
  I build fast systems in C++ and the reliable, <em>evaluated</em> AI/ML systems that run on top of them —<br>
  with a focus on getting models from prototype to production.
</p>

---

## Experience

- **Software Engineering Intern — Compare the Market** (Jul – Sep 2026)
  Cut **LLM token usage by 69%** by caching repeated prompt prefixes in a file-classification workflow (won Most Ambitious and Best Execution at the internal hackathon). Shipped OAuth 2.0 flows and scope validation in a production .NET identity service, with contract tests that catch schema changes at build time.

- **Nomura Women in Quantitative Finance** (Oct 2026)
  Built a logistic-regression model on 10,000 RFQ records to predict bond-quote win probability, then inverted it to find the spread needed for a target win rate (~80% precision on held-out data).

- **Deputy Sector Lead — Algorithmic Trading Society, University of Manchester** (Sep 2026 – present)
  Co-lead market research and signal development across equities, FX, commodities and fixed income. Design the Algothon simulation grading and wrote the training packs used by sector leads.

- **Technical Lead — Soirée** (Feb 2026 – present)
  Built the frontend and backend of a platform connecting creative students across four Manchester universities. React Native, FastAPI, Supabase. MVP in two weeks, closed beta with 20+ students, launched on the iOS App Store Oct 2026.

- **Engineering Work Experience — Williams Racing F1** (Jul 2026)
  Selected from 3,000+ applicants for a week at Grove with Vehicle Performance engineers. Ran tyre-degradation simulations comparing compounds across circuits to assess position-loss risk and pit-stop timing.

---

## Featured Projects

### [SPARSE9](https://github.com/nmesomaanyanwu/SPARSE9) — Limit Order Book Matching Engine
*C++20 · TCP/IP · CMake*

- Matches buy and sell orders over TCP with full price-time priority, supporting LIMIT, MARKET, IOC and FOK orders
- Cancels any order in O(1) by mapping each order ID straight to its place in the book
- Feeds a single-writer book from a bounded MPSC queue, avoiding locks so updates can't tear or deadlock
- Matches in **84 ns median / 584 ns p99**, and acknowledges orders end-to-end in **14.6 µs median / 43.7 µs p99** over TCP, with deterministic journal replay that reconstructs the exact book and trade stream

### [Lap-Time Optimiser](https://github.com/nmesomaanyanwu/Lap-Time-Optimization-Simulator) — Reinforcement Learning for Race-Car Control
*Python · Gymnasium · Stable-Baselines3 · MongoDB · AWS*

- Built a physics-based race-track simulator and trained a **PPO** agent to drive a lap as fast as possible; diagnosed and fixed a degenerate braking policy via reward shaping
- Training pipeline with parallel environments and **MongoDB** telemetry; containerised training for **AWS Batch (EC2)** with S3 checkpoint storage

### [CineMatch](https://github.com/nmesomaanyanwu/CineMatch) — Conversational LLM Recommender ([live demo](https://cinematch-8x51.onrender.com/chat))
*Python · Flask · OpenAI · scikit-learn*

- Deployed a multi-turn recommender where an **LLM** extracts structured preferences from natural language and deterministic Python enforces them as hard filters, so every result satisfies the stated constraints
- Audited the catalogue, rebuilt on verified real films so it can't surface fabricated titles, and backed it with 21 offline tests

---

## Achievements

- **Morgan Stanley FX Trading Challenge** — 1st place (EUR/GBP mean reversion, 1 of 9 teams)
- **QuantiHack 2026** (Jane Street and Optiver) — 3rd of 300+ teams, Best Algorithm by P&L; 8th of 43 at the finals
- **UKIEPC 2026** (ICPC UK & Ireland Subregional) — 1st at Manchester, 13th nationally
- **Jane Street Monthly Puzzle** — Published solver (*Andy's Afternoon Amble*)

---

## Technical Skills

**Systems and low latency**

<p>
  <img src="https://img.shields.io/badge/C%2B%2B-1f6feb?style=for-the-badge" alt="C++"/>
  <img src="https://img.shields.io/badge/C-1f6feb?style=for-the-badge" alt="C"/>
  <img src="https://img.shields.io/badge/Multithreading-1f6feb?style=for-the-badge" alt="Multithreading"/>
  <img src="https://img.shields.io/badge/Atomics%20%26%20Memory%20Ordering-1f6feb?style=for-the-badge" alt="Atomics and Memory Ordering"/><br>
  <img src="https://img.shields.io/badge/Lock--Free%20Queues-1f6feb?style=for-the-badge" alt="Lock-Free Queues"/>
  <img src="https://img.shields.io/badge/TCP%2FIP-1f6feb?style=for-the-badge" alt="TCP/IP"/>
  <img src="https://img.shields.io/badge/Linux-1f6feb?style=for-the-badge" alt="Linux"/>
  <img src="https://img.shields.io/badge/perf-1f6feb?style=for-the-badge" alt="perf"/>
  <img src="https://img.shields.io/badge/gdb-1f6feb?style=for-the-badge" alt="gdb"/>
</p>

**AI and machine learning**

<p>
  <img src="https://img.shields.io/badge/Python-d29922?style=for-the-badge" alt="Python"/>
  <img src="https://img.shields.io/badge/OpenAI%20%2F%20LLM%20APIs-d29922?style=for-the-badge" alt="OpenAI / LLM APIs"/>
  <img src="https://img.shields.io/badge/Prompt%20Engineering-d29922?style=for-the-badge" alt="Prompt Engineering"/><br>
  <img src="https://img.shields.io/badge/scikit--learn-d29922?style=for-the-badge" alt="scikit-learn"/>
  <img src="https://img.shields.io/badge/Reinforcement%20Learning-d29922?style=for-the-badge" alt="Reinforcement Learning"/>
  <img src="https://img.shields.io/badge/Gymnasium-d29922?style=for-the-badge" alt="Gymnasium"/>
  <img src="https://img.shields.io/badge/Stable--Baselines3-d29922?style=for-the-badge" alt="Stable-Baselines3"/>
</p>

**MLOps and infrastructure**

<p>
  <img src="https://img.shields.io/badge/Docker-8957e5?style=for-the-badge" alt="Docker"/>
  <img src="https://img.shields.io/badge/AWS%20(S3%2C%20EC2%2C%20Batch)-8957e5?style=for-the-badge" alt="AWS"/>
  <img src="https://img.shields.io/badge/MongoDB-8957e5?style=for-the-badge" alt="MongoDB"/>
  <img src="https://img.shields.io/badge/GitHub%20Actions-8957e5?style=for-the-badge" alt="GitHub Actions"/>
</p>

**Quant and data**

<p>
  <img src="https://img.shields.io/badge/pandas-2ea043?style=for-the-badge" alt="pandas"/>
  <img src="https://img.shields.io/badge/NumPy-2ea043?style=for-the-badge" alt="NumPy"/>
  <img src="https://img.shields.io/badge/Backtesting-2ea043?style=for-the-badge" alt="Backtesting"/>
  <img src="https://img.shields.io/badge/Time--Series%20Analysis-2ea043?style=for-the-badge" alt="Time-Series Analysis"/>
  <img src="https://img.shields.io/badge/Statistics-2ea043?style=for-the-badge" alt="Statistics"/>
</p>

**Backend and web**

<p>
  <img src="https://img.shields.io/badge/C%23-6e7681?style=for-the-badge" alt="C#"/>
  <img src="https://img.shields.io/badge/.NET-6e7681?style=for-the-badge" alt=".NET"/>
  <img src="https://img.shields.io/badge/FastAPI-6e7681?style=for-the-badge" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/PostgreSQL-6e7681?style=for-the-badge" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/TypeScript-6e7681?style=for-the-badge" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/React-6e7681?style=for-the-badge" alt="React"/>
  <img src="https://img.shields.io/badge/React%20Native-6e7681?style=for-the-badge" alt="React Native"/>
  <img src="https://img.shields.io/badge/Supabase-6e7681?style=for-the-badge" alt="Supabase"/>
</p>

---

## Current Focus

- Building an **AI-agent reliability & evaluation platform** — LLM routing over deterministic tools with an independent validator, plus an eval/analytics layer measuring accuracy, grounding and latency *(in progress)*
- Extending SPARSE9 with cross-venue prediction-market data (Kalshi, Polymarket) to test whether displayed prices are executable at quoted size
- Lock-free data structures, concurrency, operating systems and computer architecture

---

## Writing

I write about systems programming and the design decisions behind SPARSE9 on [The Latency Log](https://nmesomaanyanwu.hashnode.dev).

- [The Networking Layer](https://nmesomaanyanwu.hashnode.dev/latency-the-networking-layer)
- [Traversal Order Is Ownership Order](https://nmesomaanyanwu.hashnode.dev/traversal-order-is-ownership-order)

---

## Connect

<p>
  <a href="https://www.linkedin.com/in/nmesoma-anyanwu-5a40a131b">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:nmesomaanyanwu.work@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</p>
