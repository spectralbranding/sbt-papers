<!-- GENERATED FILE - do not hand-edit. This glossary is a rendered projection of the corpus ontology graph, regenerated on each release. -->

## Glossary

_Terms used by **2026u** (Research as Repository: Infrastructure for Transparent, Attributed, and Machine-Readable Scholarly Communication). Defined terms this paper introduces, refines, or imports from the corpus ontology._

*Terms introduced by this paper*

- **Anti-drift gate** (write: `anti-drift gate`)
  - A continuous-integration-style check run after every paper edit and before commit that fails the build when a paper drifts from its companion artifacts (citations, ontology module, claim graph) or when a dangling import, incompatible refinement, or definitional drift appears in the linked corpus.
  - first use: A realized instance
- **Bundle as render** (write: `bundle-as-render`)
  - The view that a paper's published bundle (the prose plus its claim graph, ontology module, and rendered glossary) is a render of the substrate at a point on its timeline, kept consistent with the source by the anti-drift gate.
  - first use: A realized instance
- **Commit-reveal privacy primitive** (write: `commit-reveal privacy primitive`)
  - A primitive that lets researchers establish cryptographic priority and provenance through public commit hashes while keeping content disclosure under their own control.
  - first use: Abstract
- **Link-time compatibility check** (write: `link-time compatibility check`)
  - A check, performed by a linker over the corpus's per-paper modules, that treats each paper as a module in a typed codebase and enforces one owner per term, no dangling import or refine, compatible refinement, and acyclic narrowing — the type-checking step of the substrate-as-repository.
  - first use: A realized instance
- **Peer alignment event** (write: `peer alignment event`)
  - A reconception of journal publication not as the endpoint of research but as a synchronization point at which the scientific community confirms that a render of the ongoing research is sound at a given stage.
  - first use: 1.4 The Value Stream
- **Research as Repository** (write: `Research-as-Repository`)
  - A protocol that treats every research program as a version-controlled repository (the evolving SSOT) of which a paper is a render at a point on its timeline, a submission is a fork, peer review is attributed commits on a review branch, and publication is a merge.
  - first use: 1. Introduction
- **Substrate as repository** (write: `substrate-as-repository`)
  - The realized instantiation of Research-as-Repository: a single content-addressed store unifying a corpus's terms, claims, and citations graphs as one source of truth, of which papers, glossaries, BibTeX, and other artifacts are projections (renders).
  - first use: A realized instance

*Imported terms (defined elsewhere)*

- **Paper Spec**
  - An open, human-writable, machine-readable YAML standard that captures a paper's claims, methodology, acceptance criteria, results, dependencies, contradictions, and limitations in a companion paper.yaml file without replacing the paper itself.
  - _defined by 2026t_
- **six-tier ontology**
  - The ontology that decomposes an organization into six nested specification tiers, always in the order Intent -> Business Model -> Business Entity -> Product -> Process -> Organization. Each tier answers a distinct governing question and transfers differently on sale. Full form: "six-tier ontology of a business". It is the analyst's common language for a business, set apart from a stakeholder ontology, which is the business's own ontology as one named position writes it. Position-symmetric (every position has the same row: its intent at Tier 1, its commitments at Tiers 2-6) but not observer-free: the analyst's position configures it. Each position's Tier 1 content is its Intent and its stakeholder ontology; the position reads the six tiers in that ontology.
  - _defined by 2026ag_
- **Spectral Brand Theory**
  - The theory that a brand is not a property of an object but a signal completed in the observer: an 8-dimensional spectral profile that, when received by an observer cohort, collapses into a distribution of brand convictions (a perception cloud). Brand is measured, not managed.
  - _defined by 2026a_
  - _not_: spectral brand theory
- **Spine (semantic substrate)** (write: `spine`)
  - The semantic substrate S = sigma(L): a typed directed acyclic graph extracted from the log substrate whose vertices are claims, observations, methods, findings, propositions, derivations, and rivals, with typed edges among them.
  - _defined by 2026ao_
- **Spine-First Drafting Protocol** (write: `spine-first drafting protocol`)
  - The cost-minimizing intervention of locking the substrate before drafting prose, tracing every prose claim to a substrate entry, resolving orphan claims as fork or rebase, and evaluating substrate coherence and prose craft separately.
  - _defined by 2026ao_
