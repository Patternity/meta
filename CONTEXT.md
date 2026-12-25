# Patternity — Organizational Context

Revision: 2026-12-24 — adds the engineering track and lists current projects.
Earlier revisions remain available in the history of this repository.

Patternity is a research-driven organization studying how repeated
behavior over time becomes a meaningful, verifiable signal in
interactive systems.

This work spans three tracks:
- **protocol research** — protocol-level systems for behavioral
  consensus and off-chain verification;
- **applied research** — prototypes and products that study behavioral
  patterns in real, everyday interactive systems;
- **engineering** — open-source tools, engines and materials: engineering
  knowledge for AI agents and tools for running them, engines for
  interactive interfaces and spaces, and educational guides.

The protocol and applied tracks share one thesis: behavioral processes,
observed over time, can be modeled, evaluated, and put to practical use.

---

## Mission

To model, formalize, and apply behavioral patterns — evaluating
processes rather than identities, outcomes, or intent.

In the protocol track this means deterministic, reproducible protocols.
In the applied track this means research prototypes and products that
learn practical patterns from real behavior under explicit,
reproducible methodology.

---

## Scope of Work

Patternity works on:
- protocol research
- formal specifications
- governance models
- behavioral systems
- applied research prototypes
- consumer-facing products derived from that research
- open-source engineering tools, engines and educational materials

Applied prototypes and products may be developed and offered
commercially. When they are, they are kept in dedicated repositories
and released under their own licensing terms (which may be source-
available or proprietary), separate from the protocol track.

Patternity does NOT work on:
- tokenomics or incentive design
- identity or human-verification systems

Applied work MUST NOT weaken the guarantees, semantics, or neutrality
of the protocol track.

---

## Projects

### Protocol track

#### Proof-of-Game (PoG)

Proof-of-Game (PoG) is the first published protocol by Patternity.

PoG is a consensus protocol for proving the
**uniqueness of behavioral processes**.

Its canonical specification is maintained separately.

#### Other specifications

- **GhostSignal** — a protocol for embedding and extracting structured
  data directly from media streams such as video and audio.
- **NDK (Named Deterministic Keys)** — a convention for deriving a
  deterministic 32-byte seed from a master secret and a named context,
  using SLIP-0021 without modification.

### Applied track

Applied prototypes study behavioral patterns in real interactive
systems. They are experimental unless stated otherwise, and each is
maintained in its own repository under its own license.

Examples include research prototypes for perception and media signals,
and consumer-facing prototypes that learn practical behavioral patterns
(for example, household consumption patterns from grocery and cooking
behavior).

Current examples: LiquidAion Neural Observatory and FLY-TRANCE (research
software built on an authentic FlyWire connectome), and Food Assistant.

### Engineering track

Open-source tools, engines and materials, each in its own repository
under its own license:

- **EngiScrolls** and **Engineering Scroll Authoring** — certified,
  reusable engineering knowledge for AI agents, published in its authors'
  own repositories.
- **Asterism** — central management for persistent AI development agents
  running on remote project servers.
- **Ebiks** — tiny interactive characters that live on web pages (one
  character is an **Ebik**), published at https://ebiks.day/. The runtime
  behind them is **MicroMascot Engine**, which keeps its name in the
  `MicroMascot` repository, the npm package and the API.
- **ScreenGlow** and **SGLP** — spatial lighting driven by screen colors
  and game events, and an open, hardware-agnostic protocol for it.
- **DashABC** (Russian: Азбука Dash) — a beginner's guide to the Dash
  ecosystem, published at https://dashabc.page/.

---

## Principles

These principles govern the protocol track. Other tracks follow them
where they apply.

- determinism over heuristics
- explicit trust boundaries
- off-chain computation, on-chain verification
- minimal and well-defined sensor surfaces
- immutability of published protocol semantics

---

## Interpretation Rule

If ambiguity arises between intent and text,
the **written specification always prevails**.

---

End of document.
