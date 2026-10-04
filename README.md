# Salih Camcı

Backend Engineer — Reliable AI & Data Systems · Basel, Switzerland
MSc Data Science student, University of Basel

I build backends where failure is explicit: workflows that survive restarts,
event streams that replay or name their gaps, and ML evaluations that report a
null result instead of a lucky one.

## Work

**[SAMS reliability core](https://github.com/Salih04/sams-reliability-core)** —
a curated extract of the reliability layer of a larger private system for LLM
agent workflows: resumable event delivery over Redis Streams with stream
epochs and a gap-free replay→live handoff, first-write-wins human approvals,
fail-closed tenancy, single-use refresh tokens, and a Temporal workflow
verified on a real server. Each guarantee is checked against real Redis,
PostgreSQL or Temporal, with negative controls that break it on purpose.

**[FinanceIQ](https://github.com/Salih04/capstone-financeIQ)** — a reproducible
walk-forward evaluation harness for ranking BIST equities, with permutation
nulls, power analysis and planted-defect controls. Its one positive result
(baseline IC 0.150) turned out to use annual statements before they were
public; re-evaluated point-in-time it is 0.031 (p = 0.63). Both results are
kept, with the audit and the registered correction.

Case studies: [salih04.github.io](https://salih04.github.io/)

## Experience

Backend Engineering Intern, Crytek (May–Jul 2026) — Go services for the live
backend of *Hunt: Showdown*.

## How I work

Built with AI coding agents under a spec → review → CI-gate workflow. I own the
system architecture, engineering decisions, acceptance criteria and technical
validation.

[Portfolio](https://salih04.github.io/) · [LinkedIn](https://www.linkedin.com/in/salih-camci/) · salihcamci04@gmail.com
