# Hall of Fame

> A short, verifiable achievement list — each entry with why it fits the products Fytala builds.

---

## 1. The schema engine is Apache-2.0

On 29 October 2026 the complete Bosak.Schema source was published under Apache-2.0 in a
clean public repository: no private history, no activation, no credential or billing
infrastructure — 124 public tests and the content-commit CI green at publication.

**Why it fits.** An engine family is only as strong as the ecosystem on top of it. An
open, zero-friction schema foundation means anyone can evaluate, extend, and ship on
Bosak — and the teams that build on open foundations are the ones who later need the
rest of the family.

## 2. All 30 core W3C XSD 1.1 skips are precisely mapped

Before claiming any XSD 1.1 support, the exact W3C conformance tests the engine skips
(30, confirmed by running the harness) were enumerated — with their skip triggers and a
closure phase per family. The full mapping is public in the
[Bosak.Schema gap matrix](https://github.com/Fytala-Charles/Bosak.Schema/blob/main/docs/XSD11_GAP_MATRIX.md).

**Why it fits.** Schema validation is a trust business. "We know exactly what we do not
yet support — and here is the plan for each gap" is worth more than a vague
"1.1 support" claim that breaks on first contact.

## 3. The REQ-009 staged pipeline never accepts silently

Every compile or validation observation surfaces as an explicit, stable-coded
diagnostic (`BSK-XSD-001`…`BSK-XSD-016`) — unsupported constructs are refused, not
ignored. Phases S1–S5c (compiled model, assertion and facet evaluation, conditional type
assignment, open content, default attributes, wildcard negative constraints) all follow
that posture.

**Why it fits.** Diagnostics consumers can program against are a product feature.
Silent acceptance in a schema layer is how bad data gets a passport.

## 4. The core/plugin boundary held — zero public API changes

The entire XSD 1.1 staged pipeline (S1–S3) was built inside the add-on without changing
any public Bosak API: XSD 1.0 documents flow through the existing stack bit-identically,
and the 1.1 compiler activates only for 1.1 schemas.

**Why it fits.** Add-ons that never break the host engine are the entire business
model. If extending Bosak required forking Bosak, there would be nothing stable left to
build on — this discipline keeps the platform safe for every user and every product on
top of it.

## 5. The 1.1 engine seam is additive and opt-in

The proposed path to in-transform XSD 1.1 typing
([ADR-006](https://github.com/Fytala-Charles/Bosak.Schema/blob/main/docs/ADR-006-xsd11-engine-seam-compatibility.md),
core tracking REQ-139) is a single host-settable callback: with no advisor registered
the engine behaves exactly as today.

**Why it fits.** Power without coercion. Hosts get 1.1 typing when they ask for it,
and everyone else's byte-identical behavior is one null check away.

---

_© Fytala · Last updated: 2026-10-30_
