# Versioning and Immutability — Patternity

This document defines versioning and immutability principles
applied across Patternity repositories.

---

## Immutability Principle

Once a protocol specification or governance document
is released and versioned:

- its semantics are immutable
- it MUST NOT be modified retroactively
- corrections affecting meaning require a new version

Historical versions MUST remain accessible.

---

## Versioning Scope

Versioning applies to:
- protocol specifications
- governance rules
- consensus-critical documents

It does NOT automatically apply to:
- website content
- internal notes
- experimental drafts (unless explicitly released)

---

## Change Discipline

All meaningful changes MUST:
- be explicit
- be documented
- result in a new version or ruleset

Silent or implicit changes are prohibited.

---

## Submodule Usage

When this repository is used as a submodule:

- updates MUST be explicit
- pointer changes MUST be committed
- consumers control when updates are adopted

This ensures reproducibility and auditability.

---

## Design Principle

> Stability and clarity are features, not constraints.

---

End of document.
