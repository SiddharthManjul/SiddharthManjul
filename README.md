<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:4c1d95&height=170&section=header&text=Siddharth%20Manjul&fontSize=46&fontColor=ffffff&fontAlignY=38&desc=I%20build%20AI-native%20products%20end%20to%20end&descAlignY=60&descSize=16" width="100%" alt="Siddharth Manjul" />

<a href="https://github.com/SiddharthManjul">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=17&pause=1200&color=8B5CF6&center=true&vCenter=true&width=660&lines=Agent+runtimes+and+company+brains+in+Rust;ZK+proofs+that+verify+on+EVM+and+Solana;Interfaces+I+design+and+build+myself;22%2B+hackathons+hosted+%C2%B7+1200%2B+developers+onboarded" alt="Typing SVG" />
</a>

<br/>

[![X](https://img.shields.io/badge/@siddharthmanjul-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/siddharthmanjul)
[![Medium](https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@manjulsiddharth09)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/siddharth-manjul)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/siddharthmanjul)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:manjulsiddharth09@gmail.com)
[![Location](https://img.shields.io/badge/New_Delhi,_IN-FF6B35?style=for-the-badge&logo=googlemaps&logoColor=white)](#)

</div>

<br/>

I take a product from a blank page to something people use: the architecture, the Rust or TypeScript underneath, the interface on top and the launch around it. Most of my work sits where AI agents, developer tools and cryptography meet. Below is what I've built and how I built it.

<table>
<tr>
<td align="center" width="25%"><h3>22+</h3>hackathons hosted</td>
<td align="center" width="25%"><h3>1200+</h3>developers onboarded</td>
<td align="center" width="25%"><h3>4</h3>hackathon wins and podiums</td>
<td align="center" width="25%"><h3>159</h3>tests in my ZK proving stack</td>
</tr>
</table>

## Contents

[Library IDE](#library-ide) · [Shroud Network](#shroud-network) · [Genshi](#genshi) · [AI Library](#ai-library) · [HarnessKit](#harnesskit) · [Rinne](#rinne) · [Yoinky](#yoinky) · [Brier](#brier) · [More projects](#more-projects) · [Design](#design) · [Developer community](#developer-community) · [Writing](#writing) · [Wins](#hackathon-wins) · [Stack](#stack)

---

## Library IDE

**One desktop app where every department of a company runs its own AI agents on one shared company brain.**

`Creator` &nbsp; `Rust` `Tokio` `Postgres` `SurrealDB` `MCP` &nbsp; [**Repo →**](https://github.com/SiddharthManjul/library)

**The problem.** AI tools today are built for one person at one desk. A company runs as departments that depend on each other: design hands off to engineering, marketing needs what engineering shipped, finance and legal must stay sealed off. Nothing gives each team its own agents while keeping everyone working from the same context.

**What I built.** Design, engineering, marketing, finance, legal, operations and the C-suite each get their own workspace and agent toolset. Teams on the same product share context; HR, legal and finance stay sealed. Cross-department work needs sign-off from every department it touches, and leadership gets a "God eye" view across all of it.

<details>
<summary><b>How it works</b></summary>
<br/>

- **Runtime in Rust.** Each department has a conductor, an orchestrator and a synchronizer. They are separate jobs that depend on each other: one decides what runs, one runs it, one keeps state consistent across teams.
- **Local-first by design.** Agents execute in a sandbox on each member's machine. The server stores only state and state changes in Postgres, and every member keeps an embedded SurrealDB replica that syncs in scope order. Teammates' machines can lend spare compute, but nothing depends on it.
- **Bring your own models.** Agents run on the CLIs people already pay for (Claude Code, Codex, Grok, OpenCode), with API keys as an option. A coding provider whose permission prompts can't be verified is disabled, with the same rule for every provider.
- **Ambient agents.** An MCP events adapter lets agents notice changes and propose work without being asked, compatible with existing MCP servers instead of a new protocol.
- **Interface.** A department-first shell with agent controls, a file and tool sidebar, team workspaces and a terminal panel. A programming workspace (Monaco editor, explorer, terminal) sits behind a feature flag. Its own Carbon Ice theme in dark, daylight and dim.
- **Integrations.** Standard plugins for GitHub and Slack, OAuth for Google, Microsoft and GitHub, and anything else through MCP.

</details>

---

## Shroud Network

**Privacy as an API: a ZK privacy protocol on Avalanche with shielded deposits, transfers and withdrawals.**

`Creator` &nbsp; `Circom` `Groth16` `Solidity` `TypeScript` &nbsp; [**Site →**](https://shroudnetwork.xyz) &nbsp; [**Repo →**](https://github.com/SiddharthManjul/shroud-network)

**The problem.** Every transfer on a public chain exposes who paid whom and how much. Apps that want privacy have to become cryptography teams first.

**What I built.** A shielded pool that any app can call as an API. Users deposit into the pool, move value privately inside it and withdraw to any address, and every step is checked on-chain by a Groth16 proof. Top 60 of 1,100 projects in Avalanche Build Games 2026, with a $5,000 grant and a live testnet.

<details>
<summary><b>How it works</b></summary>
<br/>

- **Notes, not balances.** A deposit adds a note commitment to an on-chain Merkle tree. The contract never sees who owns which note.
- **Proofs instead of signatures.** To transfer or withdraw, the user proves in zero knowledge that they own a note in the tree and publishes a nullifier, so the note can't be spent twice and nobody learns which note it was.
- **On-chain verification.** Groth16 proofs are verified by the pool contract, so privacy doesn't rely on a trusted operator.
- **API first.** Apps integrate the pool through an API instead of writing circuits themselves.

</details>

---

## Genshi

**An open-source Rust ZK proving stack where one proof verifies byte-identically on EVM and Solana.**

`Creator` &nbsp; `Rust` `PLONK-KZG` `BN254` `Grumpkin` `Poseidon2` &nbsp; [**Repo →**](https://github.com/Shroud-Network/genshi) &nbsp; [**docs.rs →**](https://docs.rs/genshi-emit-solana)

**The problem.** A privacy protocol that spans chains usually needs a different prover and verifier for each one. That doubles the circuits, the audits and the ways things can break.

**What I built.** One proving system, one proof, two virtual machines. The same proof verifies on Ethereum and on Solana, and Genshi generates the on-chain verifier for each from the circuit's verification key.

<details>
<summary><b>How it works</b></summary>
<br/>

- **Dual-curve design.** Grumpkin handles elliptic-curve operations inside the circuit; BN254 handles the pairings on the verifier side, since both EVM and Solana have native BN254 support.
- **Proving system.** PLONK with KZG commitments over Aztec's Ignition SRS, Poseidon2 hashing and Keccak-256 Fiat-Shamir transcripts, so both chains can recompute the transcript cheaply.
- **Verifier codegen.** `genshi-evm` emits a self-contained Solidity verifier. `genshi-emit-solana` emits a self-contained Anchor program that verifies proofs using only Solana's `alt_bn128` syscalls. Both copy the verifier and transcript at emit time, so the deployed artifact has no runtime dependency and is pinned to one version for audits.
- **Tested.** 159 tests across 5 crates, plus a written security threat analysis with mitigations.

</details>

---

## AI Library

**Production-ready AI kits for real teams: workflows, agents and UI components.**

`Creator` &nbsp; `TypeScript` `Next.js` `shadcn` `Tailwind` `MCP` &nbsp; [**ailibrary.si →**](https://www.ailibrary.si/) &nbsp; [**Repo →**](https://github.com/SiddharthManjul/ailibrary)

**The problem.** Teams know what they want AI to do in sales, support or operations, but every workflow and agent gets rebuilt from scratch, and most never get tested before they touch real customers.

**What I built.** Kits for Sales, Support, Marketing, Engineering and Operations: 60 workflows for n8n, Make and Zapier, tool-using agents that ship with eval suites and human approval steps, and 50 components plus 50 blocks for shadcn and Tailwind.

<details>
<summary><b>How it works</b></summary>
<br/>

- **Three ways to install.** A CLI (`npx ailibrary`), a shadcn registry and an MCP server, so AI coding tools can pull components straight into a project.
- **Agents you can trust.** Every agent ships with evals and approval steps, so a person signs off before anything irreversible happens.
- **Components that fit any brand.** Monochrome by default in light and dark, with accents from presets or any hex value, and consistent semantic states across all of them.
- **Brand and site.** Typography, palette, logo and product site designed end to end.

</details>

---

## HarnessKit

**A harness for building harnesses: one engine to define an agent harness for any niche or task.**

`Co-creator · Marketing and launch` &nbsp; `Rust` `MCP` `Evals` &nbsp; [**harnesskit.pro →**](https://www.harnesskit.pro/) &nbsp; [**Repo →**](https://github.com/Talos-protocol/harnesskit)

**The idea.** Teams rebuild the same agent loop for every use case, and most run their most expensive model on every task. HarnessKit lets anyone define a reusable harness with its own context, tools and checks. Tasks start on a cheap model and move up only when checks show they need to. In pre-registered rounds on 74 tasks from SWE-bench Lite, Aider Polyglot and MuSiQue, it solved 61 against 60 for Opus 5.5 alone, at 23% lower cost per task.

**My part.** I co-created HarnessKit with a friend who built the engine. I owned positioning, the launch and the developer content around it, including my 6-part [harness engineering series](#writing) and the short-form videos cut from it.

---

## Rinne

**An open-source, terminal-first orchestration tool that spreads work across AI coding agents.**

`Creator` &nbsp; `Rust` `Tokio` `ACP`

**The problem.** Developers juggle several AI coding CLIs and model APIs, each good at different things, and pay frontier prices for work a cheap model could do.

**What I built.** A terminal harness you talk to directly. It splits a task, hands the pieces to a pool of coding CLIs and model APIs, and checks the results before accepting them.

<details>
<summary><b>How it works</b></summary>
<br/>

- **Generator-evaluator loop.** One agent produces, another checks, and shared state lives on a filesystem blackboard every agent can read.
- **Cheap conductor.** Planning runs on low-cost backends (Kimi K2.7 Code on Cloudflare, Groq, Ollama) that output a constrained task DAG, and escalates only when its confidence is low.
- **Architecture.** A seven-crate Rust workspace on Tokio, with ACP as an optional transport.

</details>

---

## Yoinky

**A macOS menu bar app that remembers what you work on and acts on it, by voice.**

`Creator` &nbsp; `Swift 6` `SwiftUI` `Elixir` `Cloudflare Workers` `Kuzu` &nbsp; `In progress`

**The problem.** Assistants forget everything between sessions and only act when asked. Real help needs memory that spans apps and the judgment to step in at the right time.

**What I built.** A native Mac app with voice in and voice out, a memory graph of the people, projects and files you touch across apps, and a system that turns repeated patterns into workflows it can run for you.

<details>
<summary><b>How it works</b></summary>
<br/>

- **Five planes.** Perception, memory, cognition, action and trust, split across XPC services.
- **Voice.** AVFoundation capture streaming to xAI's realtime API through a Cloudflare Worker relay, with a Phoenix (Elixir) token service. I fixed the hard parts myself: AVAudioEngine initialization errors, VPIO echo loops and grounding voice answers in live app state.
- **Memory.** Kuzu as a cross-app entity graph and sqlite-vec for similarity search. Privacy is built in through query-time inversion.
- **Action.** A four-tier capability router picks how to execute each request and runs a verify loop before reporting success.

</details>

---

## Brier

**A calibrated decision model paired with a world model, starting with CI for robotics teams.**

`Creator` &nbsp; `Next.js` `TypeScript` `Postgres` `Muse` &nbsp; Built for the Meta Global AI Developer Hackathon

**The problem.** Robotics teams can't tell which changes are risky until they break a test rig or a robot. Most AI tools give confident answers whose confidence means nothing.

**What I built.** A decision model whose probabilities are calibrated, so "80% likely to fail" really fails about 8 times in 10, paired with a world model that simulates what a change will do. Brier gates changes on that risk before they reach hardware. A software CI adapter comes next.

---

## More Projects

| Project | What it is | Built with |
|---|---|---|
| **Trustload** | A trust layer and marketplace where agent skills, context files, MCP servers and APIs are verified and regularly rechecked. Payments over x402, crypto hidden from the UI, its own policy executor | Next.js, TypeScript, Neon Postgres, Monad testnet |
| **Norvyx Capital** | Two-sided matching between founders and the grants, accelerators and investors that fit them, ranked by Saturn, a hybrid of rules, embeddings and a learned ranker. Co-created with Amit Sagar | TypeScript scrapers, Python, Postgres (15 tables) |
| **GIKSN Research** | My open research lab and its Open Build AI program, starting with ThinkGraph, an agent framework in Rust. [giksn.com →](https://www.giksn.com) | Next.js 15, Neon, Drizzle, Better Auth |
| **[Storarc](https://storarc.vercel.app)** | AI search over encrypted, permanently available data, with a Rust core that compresses, encrypts and keeps data searchable at once. [Repo →](https://github.com/SiddharthManjul/Storarc) | Rust, Sui, Walrus, SEAL |
| **Bug bounty harness** | A gated automation harness for Web2 and Web3 bug hunting. Web3 proofs of concept run against local forks with Foundry, with live transactions blocked | Claude Code, Foundry |
| **Earlier Web3 work** | Stealth address systems, ZK circuits in Circom and Noir, the Ephemeral Bridge cross-chain design and contracts on EVM and Solana | Circom, Noir, Solidity, Rust, Move |

## Design

I design what I build. Every product above has a brand and interface I made myself.

- **[Doom Studio](https://thedoomstudio.com)** (`Creator`). A design and engineering studio for teams that need to ship. I designed the DOO glyph logo, the type and the palette, and took the site through five iterations to a final design system.
- **Library IDE.** The Carbon Ice theme, a department-first layout and a logo where every stroke maps to how departments depend on each other.
- **AI Library.** Brand, product site and a component system that adapts to any customer's accent color.
- **Brier and GIKSN.** Full identities, from type pairings and palettes to logos and launch assets.

## Developer Community

- **Developer Evangelist, Monad Foundation** (Nov 2025 to Jun 2026, part-time). Drove developer adoption across India through tiered building, hiring and contributor programs. Wrote tutorials, technical guides and sample apps, built SDKs and developer tooling, and ran hands-on workshops at hackathons and builder events.
- **Creator and Community Lead, [OpenSail](https://github.com/Kali-Decoder/Opensail)** (Mar 2025 to Nov 2025). Ran 7+ multi-city events including 6 Monad Blitz hackathons and Athena HackerHouse. Later absorbed into the Monad Developers India community.

In total: 22+ hackathons hosted, 20+ of them Monad Blitz events, 1200+ developers onboarded and 350+ projects shipped by the people who came.

## Writing

**Agent harness engineering**, a 6-part series on [X](https://x.com/siddharthmanjul), cross-posted to [Medium](https://medium.com/@manjulsiddharth09) and cut into short videos.

| # | Article |
|---|---|
| 1 | The Harness Dilemma |
| 2 | How Claude Code Became the Harness to Beat |
| 3 | The Architecture Behind Claude Code, Codex and Antigravity |
| 4 | Why Claude Code Has a Soul and Your Harness Doesn't |
| 5 | Claude Code Was Built for Code. Here's How to Build a Harness for Marketing |
| 6 | The Last Harness You'll Ever Build |

**Next:** a research-driven series on how teams build their own evals and benchmarks.

**Also:** [The 99.99% Mistake: Stress-Testing Meta's Token-to-Byte Distillation](https://medium.com/@manjulsiddharth09/the-99-99-mistake-stress-testing-metas-token-to-byte-distillation-9fda43b1e281) on Medium and a [technical AI article](https://x.com/siddharthmanjul/status/2113307668307923047) on X.

## Hackathon Wins

| Competition | Result | Project |
|---|---|---|
| 🏆 **Avalanche Build Games 2026** | Top 60 / 1,100 + $5,000 grant | Shroud Network |
| 🥇 **EthGlobal Agentic Ethereum 2025** | Base & Coinbase track winner | S.Y.N.X., an AI agent aggregator for blockchain interactions |
| 🥈 **Polkadot WTH 2024** | Runner Up | PixelProof, content authenticity |
| 🏆 **Arweave India HackerHouse #2 2024** | Cohort Winner | aoVest, a vesting platform |

## Stack

<div align="center">

**AI & Agents**

![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-000000?style=for-the-badge&logo=openai&logoColor=white)
![Cursor](https://img.shields.io/badge/Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-1A1A2E?style=for-the-badge&logo=modelcontextprotocol&logoColor=white)
![Agent Orchestration](https://img.shields.io/badge/Agent_Orchestration-4C1D95?style=for-the-badge)
![Context Engineering](https://img.shields.io/badge/Context_Engineering-5B21B6?style=for-the-badge)
![Agent Memory](https://img.shields.io/badge/Agent_Memory-6D28D9?style=for-the-badge)
![Evals](https://img.shields.io/badge/Agent_Evals-7C3AED?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-8B5CF6?style=for-the-badge)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Make](https://img.shields.io/badge/Make-6D00CC?style=for-the-badge&logo=make&logoColor=white)
![Zapier](https://img.shields.io/badge/Zapier-FF4F00?style=for-the-badge&logo=zapier&logoColor=white)

**Languages**

![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=for-the-badge&logo=solidity&logoColor=white)
![Elixir](https://img.shields.io/badge/Elixir-4B275F?style=for-the-badge&logo=elixir&logoColor=white)
![Erlang](https://img.shields.io/badge/Erlang-A90533?style=for-the-badge&logo=erlang&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Move](https://img.shields.io/badge/Move-1A1A2E?style=for-the-badge)

**Web, Apps & Infra**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0D96F6?style=for-the-badge&logo=swift&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Tokio](https://img.shields.io/badge/Tokio-000000?style=for-the-badge&logo=rust&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SurrealDB](https://img.shields.io/badge/SurrealDB-FF00A0?style=for-the-badge&logo=surrealdb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=for-the-badge&logo=shadcnui&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

**Cryptography**

![Circom](https://img.shields.io/badge/Circom-1A1A2E?style=for-the-badge)
![Noir](https://img.shields.io/badge/Noir-000000?style=for-the-badge)
![Groth16](https://img.shields.io/badge/Groth16-2D3748?style=for-the-badge)
![PLONK-KZG](https://img.shields.io/badge/PLONK--KZG-553C9A?style=for-the-badge)
![Poseidon2](https://img.shields.io/badge/Poseidon2-805AD5?style=for-the-badge)
![Pedersen](https://img.shields.io/badge/Pedersen_Commitments-9F7AEA?style=for-the-badge)

**Design**

![Product Design](https://img.shields.io/badge/Product_Design-0F172A?style=for-the-badge)
![UI/UX](https://img.shields.io/badge/UI%2FUX-1E293B?style=for-the-badge)
![Design Systems](https://img.shields.io/badge/Design_Systems-334155?style=for-the-badge)
![Brand Identity](https://img.shields.io/badge/Brand_Identity-475569?style=for-the-badge)

**Community & Content**

![Tutorials](https://img.shields.io/badge/Tutorials-0F172A?style=for-the-badge)
![Technical Writing](https://img.shields.io/badge/Technical_Writing-1E293B?style=for-the-badge)
![Workshops](https://img.shields.io/badge/Workshop_Speaker-334155?style=for-the-badge)
![SDKs](https://img.shields.io/badge/SDKs_%26_Sample_Apps-475569?style=for-the-badge)
![Events](https://img.shields.io/badge/Hackathons_%26_Events-94A3B8?style=for-the-badge)

</div>

---

<div align="center">

**Building something with agents, dev tools or cryptography?** Reach me by [email](mailto:manjulsiddharth09@gmail.com) or on [X](https://x.com/siddharthmanjul).

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4c1d95,100:0f172a&height=100&section=footer" width="100%" alt="" />

</div>
