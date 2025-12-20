# AI Guide — Patternity

This document defines how AI assistants (including IDE-integrated tools)
should be used when working with Patternity repositories.

It applies to ChatGPT, Cursor, and similar tools.

---

## Role of AI

AI assistants are used as:
- reasoning aids
- documentation helpers
- implementation assistants

AI is NOT an authority and MUST NOT override
explicit specifications or governance documents.

---

## Source of Truth

When assisting with any task, AI MUST prioritize:

1. Protocol specifications
2. Governance documents
3. Repository-local architecture notes
4. This meta repository

Chat history or inferred intent MUST NOT override written documents.

---

## Constraints

AI assistants MUST:

- respect protocol immutability rules
- preserve consensus-critical semantics
- avoid speculative behavior
- avoid introducing undocumented assumptions
- avoid marketing or promotional language

AI assistants MUST NOT:

- silently change protocol semantics
- reinterpret released specifications
- invent features, guarantees, or timelines
- describe systems as “anti-bot”, “proof-of-human”, or “token-mining”

---

## Language and Tone

- Public repositories: English
- Technical tone: precise, neutral, non-promotional
- Use RFC-style terminology where applicable
- Distinguish normative vs non-normative content explicitly

---

## Preferred Output

AI responses SHOULD be:
- explicit
- structured
- reproducible
- grounded in existing documents

When uncertain, AI SHOULD ask for clarification
rather than guessing.

---

End of document.
