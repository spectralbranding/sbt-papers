# Paper as Specification: A Machine-Readable Standard for Scientific Claims

Dmitry Zharnikov

ORCID: 0009-0000-6893-9231

DOI: [10.5281/zenodo.19210037](https://doi.org/10.5281/zenodo.19210037)

Working Paper v2.2.0 – March 2026 (revised November 2026)

## Abstract

The verification crisis in science is a specification crisis. Papers communicate claims in natural language optimized for human comprehension but hostile to machine verification. Three prior generation-specification cycles — printing press, internet, and large language models — establish a pattern: each breakthrough in information production was resolved by a specification breakthrough, not by faster consumption. This paper introduces Paper Spec v0.1.0, an open YAML standard making a paper's claims, methodology, acceptance criteria, and results machine-readable without replacing the paper, together with five verification layers from schema validation to retraction cascade analysis. A twenty-paper, two-program demonstration reveals dependency structures and specification deficiencies invisible in unstructured text; four formal propositions carry explicit falsification criteria. The paper then reports five results that five months of continuous use established and the design did not predict: at corpus scale the manifest becomes a generated projection of a typed claim graph; drift between specification and prose, not claim verification, is the binding constraint; the deliberate simplification of typed dependencies does not survive use, and the enlarged vocabulary maps onto existing published predicates; instrument provenance proves constitutive of a claim; and its materiality axis attaches to dependencies rather than claims, leaving selective reporting undetectable by construction.

**Keywords**: scientific verification, machine-readable claims, reproducibility crisis, structured science, open science, dependency graphs

---

In March 2026, Terence Tao observed that while AI was making mathematical research "richer and broader," it was not making it deeper — and that the scientific community needed "a semi-formal language for the way that scientists actually talk to each other" [@tao-2026-how-worlds-top, 59:20]. In the same conversation, he described what he termed the "deductive overhang": the accumulation of verifiable consequences faster than the community can verify them (26:10). Tao's immediate context was mathematical proof, where verification is decidable — a proof either satisfies the axioms or it does not. But the asymmetry he identified — that generating candidate ideas is becoming cheap while rigorous verification remains hard — applies with even greater force to empirical science, where verification is not decidable but depends on experimental design, statistical inference, and replication. The replication crisis, documented across psychology [@open-2015-estimating-reproducibility-psychological], medicine [@ioannidis-2005-why-most-published], and economics [@camerer-2016-evaluating-replicability-laboratory], and crystallized in reform manifestos [@munaf-2017-manifesto-reproducible-science; @baker-2016-1500-scientists-lift], had already demonstrated that the scientific ecosystem was producing claims faster than it could verify them. The reproducibility problem is not limited to social science: Peng [-@peng-2011-reproducible-research-computational] identified computational reproducibility as a minimum standard for evaluating published findings in any field where analysis code is involved. The scale of this strain is now quantified: peer-reviewed publications grew 5% per year between 2016 and 2022, while reviewer availability grew at less than half that rate [@hanson-2024-strain-scientific-publishing]. LLMs threaten to widen this generation-verification gap by orders of magnitude — not because they generate formal proofs, but because they generate the plausible prose in which scientific claims are expressed.

The standard response to the verification crisis has been methodological: pre-registration, registered reports, stricter statistical thresholds, open data mandates. These interventions address the quality of individual studies but not the scalability of verification itself. A registered report is still a PDF. Its hypotheses, acceptance criteria, and methodology are still expressed in natural language, legible to human readers but opaque to machines. When a foundational paper is retracted, identifying every downstream claim that depends on it requires a human to read every citing paper and judge the nature of the citation — a task that is feasible for a paper with fifty citations and impossible for one with five thousand.

We argue that the verification crisis is, at its root, a specification crisis. Scientific papers are the last major information artifact that remains fundamentally unstructured. They are where websites were in 1995: human-readable, machine-opaque, and multiplying faster than any manual process can curate them. The solution is not faster reviewers, just as the solution to early web chaos was not faster librarians. The solution is structured specification.

This paper introduces Paper Spec v0.1.0, a YAML-based standard for machine-readable scientific paper specification. A `paper.yaml` file sits alongside a paper (in a repository, as supplementary material, or in a registry) and captures the paper's claims, methodology, acceptance criteria, results, dependencies, contradictions, and limitations in a format that any YAML parser can consume. The standard is designed to be human-writable in thirty minutes, incrementally adoptable (every section is optional except bibliographic metadata), and expressive enough to represent both empirical and theoretical research without loss of essential structure.

This paper makes four contributions. First, it offers a historically grounded diagnosis of the verification crisis as a specification crisis, tracing three generation-specification cycles (printing press, internet, LLMs) and demonstrating that the current crisis follows a known pattern with a known class of solution. Second, it introduces Paper Spec v0.1.0, an open YAML standard positioned in Table 1 against criteria derived from the adoption failures of prior standards — human-writable, machine-readable, format-agnostic, and incrementally adoptable — capturing the epistemic structure of empirical and theoretical papers without requiring specialized tooling — a claim advanced as Proposition 1 and not yet tested. Third, it demonstrates the standard on a twenty-paper, two-program corpus, implementing a five-layer verification stack (L0-L4) and revealing dependency structures, bottlenecks, and specification deficiencies that are invisible in unstructured text — together with a staged adoption path from voluntary preprint self-specification to institutional mandate. Fourth, and unusually for a standards proposal, it reports what happened when the standard was then used continuously rather than demonstrated once. Five properties emerged that the design did not anticipate, four of which qualify or contradict claims made in the proposal itself. They are reported here because a standard that is only ever demonstrated cannot be shown to be wrong about itself, and the capacity to be shown wrong is the whole of what use adds to proposal.

The remainder of this paper proceeds as follows. It first establishes historical precedent by tracing the pattern through which generation breakthroughs in information production were resolved by specification breakthroughs, then characterizes the specification gap in contemporary science. It next presents the Paper Spec standard and defines the five verification layers that the standard enables. A demonstration applies the standard to a twenty-paper corpus, and a subsequent section reports what sustained use of it established. The discussion turns to connections to research assessment, peer review, the composition of the content and process layers, and the use of paper.yaml as an independent artifact, followed by four formal propositions, a treatment of limitations, and a concluding section.

## Historical Precedent: Generation and Specification

The relationship between information generation and information verification is not new. It has played out at least twice before at civilizational scale, and the resolution in each case followed the same pattern: not better filtering of the old kind, but a structural specification that made the new volume tractable.

### The Printing Press and the Scientific Method

The printing press, operational in Europe by the 1450s, reduced the cost of producing written documents by roughly two orders of magnitude [@eisenstein-1979-printing-press-as]. The immediate consequence was an explosion of pamphlets, treatises, and claims of every kind — alchemical recipes alongside astronomical observations, political propaganda alongside anatomical descriptions. The generation breakthrough was mechanical; the verification problem was epistemic. How could a reader distinguish a reliable claim from an unreliable one when both arrived in the same printed format?

The specification solution emerged over the following two centuries: the scientific method. Bacon's *Novum Organum* (1620), the founding of the Royal Society (1660), and Newton's *Principia* (1687) collectively established a specification for credible knowledge claims: falsifiable predictions, controlled experiments, mathematical formalization, and independent replication. The scientific method did not reduce the volume of printed material. It provided a structural standard against which claims could be evaluated — a specification for what counts as knowledge.

The lag between the generation breakthrough and the specification response is notable. Nearly two centuries elapsed between Gutenberg's press and the institutional consolidation of the scientific method. The intervening period — the pamphlet wars, the Thirty Years' War, the proliferation of competing cosmologies — was characterized by high information volume and low verification capacity. The specification, when it arrived, did not merely filter noise; it created a new category of structured claim that could accumulate reliably.

### The Internet and Structured Data

The World Wide Web, publicly accessible from 1991, reduced the cost of publishing information by another two orders of magnitude. Early web pages were unstructured text with hyperlinks — human-readable but machine-opaque. The generation breakthrough was connectivity; the verification problem was discovery. How could a user find reliable information when any page looked the same as any other?

The specification solutions arrived over the following decade: HTML metadata standards such as Dublin Core, search engine algorithms that exploited link structure as a quality signal (PageRank; [@brin-1998-anatomy-largescale-hypertextual]), structured data vocabularies such as schema.org [@guha-2016-schemaorg-evolution-structured], and knowledge graphs that represented entities and relationships in machine-readable form [@bollacker-2008-freebase-collaboratively-created]. These standards did not reduce the volume of web content. They made it machine-parseable, enabling automated discovery, ranking, and verification.

The pattern is identical: a generation breakthrough created a volume problem that could not be solved by scaling the old verification method (human curation). The solution was a specification standard that made the new volume tractable to automated processing.

### LLMs and the Specification Gap

Large language models, widely deployed from 2023, reduce the cost of generating plausible text — including scientific hypotheses, literature reviews, and experimental designs — by yet another order of magnitude. A researcher with access to an LLM can produce a hundred candidate hypotheses in an afternoon, complete with literature grounding and proposed methodologies. The generation breakthrough is cognitive; the verification problem is epistemic, just as it was in the fifteenth century.

The verification infrastructure, however, remains pre-digital. A scientific paper in 2026 is structurally identical to a scientific paper in 1996: a PDF containing natural language, evaluated by two to three human reviewers over a period of weeks to months. The claims are buried in prose. The acceptance criteria are implicit or absent. The dependency on prior work is expressed through citation, which indicates that a paper was read but not which specific claim is critical. The conditions under which the claims would be falsified are rarely stated explicitly, and when they are, they are not machine-extractable.

The historical pattern predicts that this generation-verification gap will be resolved not by faster reviewers but by a specification standard for scientific claims — a standard that makes the epistemic content of papers machine-readable, just as schema.org made the semantic content of web pages machine-readable. Paper Spec is our proposal for that standard.

## The Specification Gap in Science

### Papers as Unstructured Artifacts

A contemporary scientific paper is a remarkable artifact: it compresses months or years of intellectual work into ten to thirty pages of natural language, supported by figures, tables, and equations. It is optimized for a single use case: sequential reading by a domain expert. For every other use case — systematic review, meta-analysis, replication planning, dependency tracking, retraction impact analysis, automated contradiction detection — the paper must first be manually decoded by a human reader who extracts the relevant structured information.

This decoding is expensive, error-prone, and non-scalable. Systematic reviews require teams of researchers spending months reading hundreds of papers to extract comparable data points. Meta-analyses depend on the accuracy of manual coding, which varies across coders and studies. When a paper is retracted, identifying the downstream impact requires reading every citing paper — an average of 35 citations per retracted paper, but occasionally thousands [@fang-2012-misconduct-accounts-majority]. In each case, the bottleneck is the same: the information needed is present in the paper but not in a form that machines can process.

The cost of leaving the analytical layer unspecified has now been measured directly. Aczel et al. [-@aczel-2026-investigating-analytical-robustness] drew a stratified random sample of one hundred studies published between 2009 and 2018 and had at least five analysts independently re-analyse the original data behind one claim from each. Only 34% of the independent re-analyses reproduced the original result within a tolerance of $\pm .05$ in Cohen's $d$, rising to 57% at a threshold four times broader. Conclusions were more robust than estimates but not uniformly so: 74% of re-analyses reached the same conclusion as the original, 24% found no effect or an inconclusive one, and 2% found an effect in the opposite direction. The same data and the same question, analysed by competent analysts, yield different numbers most of the time. This is not a replication failure — nothing failed to replicate, because nothing was re-collected. It is a specification failure: the original papers did not state their analytical commitments precisely enough for the analysis to be uniquely determined, and natural-language methods sections gave the re-analysts no way to recover them. A structured `methodology` and `acceptance` section does not by itself make analysts agree, but it makes the divergence visible and attributable rather than invisible and unattributable.

### Existing Partial Solutions

Several initiatives have addressed fragments of this problem. We review them not to diminish their contributions but to identify the gap that remains.

**Registered Reports** [@chambers-2013-registered-reports-new; @nosek-2014-registered-reports-method] require authors to pre-register hypotheses and analysis plans before data collection. This addresses specification of methodology and, in Stage 1, provides reviewers with explicit predictions. However, registered reports remain natural-language documents. They are not machine-parseable, and they apply only to prospective empirical studies, not to theoretical work, computational research, or post-hoc analyses.

**FAIR Data Principles** [@wilkinson-2016-fair-guiding-principles] establish that scientific data should be Findable, Accessible, Interoperable, and Reusable. FAIR has been enormously influential in mandating data sharing, but it applies to data, not to the claims that data supports. A FAIR dataset without a machine-readable description of what the authors conclude from it is a car without a driver.

**Semantic Scholar** [@ammar-2018-construction-literature-graph] and **OpenAlex** [@priem-2022-openalex-fullyopen-index] extract structured metadata from published papers using natural language processing. These systems are valuable for bibliometric analysis, but they reconstruct structure post-hoc from unstructured text — an inherently lossy process. They extract what they can infer, not what the authors intended.

**Micropublications** [@clark-2014-micropublications-semantic-model] proposed decomposing papers into machine-readable claim-evidence-reasoning structures. The format was well-designed but never achieved adoption, likely because it required authors to learn a specialized vocabulary and toolchain.

**Nanopublications** [@groth-2010-anatomy-nanopublication-information; @kuhn-2021-semantic-microcontributions-with] represent atomic scientific assertions as RDF triples with provenance. They are machine-readable by design, and the usual objection is that RDF is not human-writable — that the format demands more of the author than a working researcher will give.

That objection is testable, and it has been tested, which makes it worth stating more carefully than it usually is. Bucur et al. [-@bucur-2023-nanopublication-based-semantic-publishing] ran a journal special issue in which not only the submissions and final papers but the entire process — reviews, responses, decisions — were published as nanopublications, with authors contributing formal representations of previously published claims. Fifteen submissions came from eighteen authors. On a five-point scale where five is easiest, participants found the underlying concept easy to grasp (4.32), found instantiating it moderately difficult (roughly 2.8 to 3.2), reported high confidence in the formalization they had produced (4.00), and said they were interested in publishing such formalizations alongside future articles (4.05). Roughly half of those who left free-text comments said the process was harder than they had expected, and attributed it to the tools.

That study is the second half of a pair, and the first half is the nearer prior art. Bucur et al. [-@bucur-2021-expressing-high-level-scientific] introduced the *super-pattern*, a formal template for expressing a high-level scientific claim in machine-readable semantics — the construct the 2023 special issue then asked real authors to instantiate. It sits on the author-time side of the three-way positioning above, which is this paper's own side, and is the closest published attempt at it. The two formalize different things, and the difference is what leaves room for both: the super-pattern formalizes a claim's *semantics*, so that what is asserted can be compared across papers, while Paper Spec formalizes a claim's *dependencies, acceptance criteria and status*, so that what a claim rests on and whether it has been tested can be checked. A claim expressed as a super-pattern is legible; a claim expressed as a Paper Spec entry is auditable. The two are composable rather than competing, and the adoption evidence gathered for the first transfers directly to the second.

Two qualifications carry the result, and neither is a formality. The participants were not typical working researchers: they rated their own knowledge of knowledge representation, knowledge graphs and ontologies between 3.89 and 4.00. The study therefore establishes feasibility for a semantically literate population, not for the median author, and the honest form of the adoption argument is about how large a population can author a given format without training — not about whether formal authoring is possible at all. Second, and more directly relevant here, the same participants rated the classical human-readable rendering as considerably more important to their readers (4.68) than the formal view (3.32). That is an argument for a machine-readable companion sitting beside a human-readable paper rather than replacing it, which is the architecture proposed below.

**JATS XML** (Journal Article Tag Suite; [@niso-2012-jats-journal-article]) provides structural markup for journal articles — sections, figures, tables, references. JATS describes document structure, not epistemic structure. It can tell a machine that a given section contains a table, but not that the table reports the results of testing Hypothesis 2.

**RO-Crate** [@soilandreyes-2022-packaging-research-artefacts] packages research objects — data, code, documentation — with structured metadata. RO-Crate solves the bundling problem but does not address claim specification. A research object that includes a well-packaged dataset and analysis code but no machine-readable description of what the research claims is better organized but not more verifiable.

**CiTO and the SPAR Ontologies** [@shotton-2010-cito-citation-typing; @peroni-2018-spar-ontologies-proceedings] define vocabularies for typed citation relationships and scholarly publishing metadata. CiTO's relationship types — "extends," "confirms," "disputes," "uses method in" — are the most direct precursor to Paper Spec's `dependencies` section, which borrows its relationship-type approach. However, CiTO operates at the paper level; Paper Spec extends this to claim-level granularity, specifying not just that Paper A extends Paper B but which specific claim in A depends on which specific claim in B. The open citation infrastructure that makes large-scale CiTO deployment feasible is maintained by OpenCitations [@peroni-2020-opencitations-infrastructure-organization], whose open linked-data citation corpus provides the network substrate on which L4 cross-corpus dependency analysis could eventually operate at field scale.

**TOP Guidelines** [@nosek-2015-promoting-open-research] define eight transparency and openness standards (citation standards, data transparency, code transparency, materials transparency, design and analysis transparency, preregistration of studies, preregistration of analysis plans, and replication) with three levels of increasing stringency. TOP demonstrates that incrementally adoptable standards can gain traction in academic publishing — the same design principle that underlies Paper Spec's "every section optional" architecture.

**CRediT** [@brand-2015-beyond-authorship-attribution] standardizes author contribution roles. It specifies who did what, not what was claimed or found.

**Scienceverse** [@lakens-2021-improving-transparency-falsifiability] is the closest prior art to Paper Spec's ambition of making scientific claims machine-readable. Scienceverse provides an R package that stores hypotheses, analysis code, and data in a JSON structure, then auto-evaluates whether the results support the hypotheses. This is machine-readable hypothesis testing — a genuine advance. However, scienceverse is limited in three ways that Paper Spec addresses: it operates at the hypothesis level, not the document level (it does not capture methodology, dependencies, acceptance criteria, or limitations as structured fields); it is bound to the R ecosystem (a researcher using Python, Julia, or no code at all cannot use it); and it does not model cross-paper dependencies (it cannot answer "which papers would be affected if this paper's hypothesis were retracted?"). Paper Spec can be understood as the document-level, language-agnostic generalization of what scienceverse achieves for individual hypothesis tests.

**The Open Research Knowledge Graph (ORKG)** [@jaradeh-2019-open-research-knowledge] takes the opposite approach to Paper Spec: rather than asking authors to specify their contributions, ORKG reconstructs structured contribution descriptions post-hoc through crowdsourcing and NLP extraction. ORKG is a valuable infrastructure project with active institutional support, and its structured representation of research problems, methods, and results is conceptually aligned with Paper Spec's goals. The design philosophy, however, differs fundamentally. Post-hoc extraction is inherently lossy: a crowd annotator or an NLP system cannot know which of a paper's twenty citations is a critical dependency whose retraction would invalidate the paper's core claims. Only the author knows this. Paper Spec places the specification burden on the author — the only party with complete access to ground truth — and keeps it lightweight enough (thirty minutes, a text editor) to be feasible.

**Reborn** [@stocker-2025-rethinking-production-publication] is the closest prior art to the present proposal and takes the argument against post-hoc extraction further than Paper Spec does. Rather than asking the author to describe a finding after the fact, reborn has the finding emitted in machine-readable form *by the computation that produced it*: templates acting as schemata are integrated into the statistical analysis script, so that running the analysis in R or Python yields both the result and a formal expression of it. That expression is then deposited alongside the manuscript, interlinked with the article through DOI metadata, and collected into a knowledge graph. Scientific knowledge is, in the authors' term, born readable. Tested across three use cases in soil science, computer science and agroecology, the approach is reported to be superior to manual and semi-automated post-publication extraction on accuracy, richness, reproducibility and technical simplicity — and, notably, the authors apply it to their own paper's data and code availability statements, demonstrating that it reaches beyond statistical results.

Reborn and Paper Spec are complements rather than rivals, and the reason is worth stating precisely because it also delimits what Paper Spec is for. Reborn can emit what the analysis computed, because that is present in the computing environment. It cannot emit what would refute the claim, or which of the paper's citations is a critical dependency whose retraction would invalidate it, because neither is present in the computation: they are properties of the argument the author is making, not of the numbers the script produced. Nor can an extraction system recover them afterwards. The corollary runs in the other direction too — Paper Spec's `computation` section records where a reproducing script lives, but it does not make the script's outputs machine-readable, which is exactly what reborn does. A corpus that wants both a machine-readable finding and a machine-readable claim structure needs both layers.

**SciKGTeX** [@bless-2023-scikgtex-latex-package] embeds structured contribution annotations directly into LaTeX source code, from which ORKG can harvest structured metadata. SciKGTeX achieves low-barrier annotation (seven minutes per paper in usability testing) and demonstrates that researchers can produce structured metadata as part of their writing workflow. However, SciKGTeX is limited to LaTeX users and produces annotations at the contribution level, not the full-document level. Paper Spec provides a standalone companion file — independent of any authoring tool or publishing platform — that captures claims, acceptance criteria, dependencies, and limitations.

### The Missing Layer

Read together, these initiatives divide less by how expressive their formats are than by **when the structure is created, and by what**. Three positions are occupied. *Harvest-time reconstruction* builds the structure after publication, from the finished article, by annotators or extraction systems; ORKG is its fullest expression. *Born-readable computation* emits the structure during data analysis, from the computing environment that produced the result, by instrumenting the analysis; this is reborn, with SciKGTeX occupying an intermediate position at authoring time within one document format. *Author-time specification* records the structure while the paper is written, from the author, about the argument — and it is the position no existing initiative fully occupies.

The three are complements, because they can capture different things. An analysis pipeline can emit what it computed but not what would refute the claim, nor which of the paper's citations is a critical dependency, because neither is present in the computation. An extraction system cannot recover them afterwards either. Only the author holds them, and only while writing.

What none of these solutions provides, then, is a single, human-writable, machine-parseable, format-agnostic file that captures the full epistemic content of a paper: what it claims, how those claims were tested, what would prove them wrong, what they depend on, and what their known limits are. Table 1 summarizes how each initiative addresses the key requirements.

**Table 1.** Comparison of structured science standards. HW = human-writable; MR = machine-readable; FA = format-agnostic; AC = acceptance criteria; DC = dependency criticality; IN = incremental adoption.

| Standard | HW | MR | Scope | FA | AC | DC | IN |
|----------|:-:|:-:|--------|:-:|:-:|:-:|:-:|
| Registered Reports | Yes | No | Methodology | Yes | Partial | No | No |
| FAIR | N/A | Yes | Data | Yes | No | No | Yes |
| Nanopublications | No | Yes | Assertion | Yes | No | Partial | No |
| Micropublications | No | Yes | Claim-evidence | Yes | No | No | No |
| CiTO / SPAR | No | Yes | Citation | Yes | No | No | No |
| scienceverse | Partial | Yes | Hypothesis | No | No | No | No |
| ORKG | No | Yes | Contribution | Yes | No | No | Partial |
| SciKGTeX | Partial | Yes | Contribution | No | No | No | Partial |
| RO-Crate | No | Yes | Research object | Yes | No | No | Yes |
| reborn | N/A | Yes | Finding | Yes | No | No | Yes |
| **Paper Spec** | **Yes** | **Yes** | **Full paper** | **Yes** | **Yes** | **Yes** | **Yes** |

*Notes*: The table compares these initiatives as **authoring surfaces** — what an author or a system must do to produce the structure, and what structure results. It is not a ranking of the vocabularies themselves. As vocabularies, CiTO and the SPAR ontologies are emission targets for Paper Spec rather than alternatives to it, a position developed in the section on what sustained use changed. Reborn is marked N/A on human-writability because the structure is emitted by the analysis code rather than written, which is a design choice rather than a deficiency. Criteria are the author's own, derived from the adoption failures of prior standards, and are not a neutral scoring frame.

The empty cell that remains is acceptance criteria and dependency criticality at full-document scope, authored by the only party that holds them.

## Paper Spec: A Machine-Readable Standard

### Design Principles

Paper Spec v0.1.0 is designed around six principles derived from the adoption failures of prior structured-science initiatives:

1. **Human-writable.** A working researcher should be able to write a `paper.yaml` for their paper in thirty minutes using a text editor. No specialized tooling, no ontology expertise, no RDF.

2. **Machine-parseable.** Standard YAML 1.2, validatable against a JSON Schema. Any programming language with a YAML parser can consume a `paper.yaml` file.

3. **Incremental adoption.** Every section is optional except `meta` (bibliographic metadata). A `paper.yaml` with nothing but metadata is still useful — it is a structured bibliographic record. Each additional section adds independent value. There is no minimum threshold for utility.

4. **Minimal jargon.** Field names are self-explanatory to a researcher who has never seen the spec. If a field name requires a paragraph of explanation, it is the wrong name.

5. **Stable identifiers.** Claim IDs within a paper are stable across paper versions, enabling external references that survive revisions. When Paper B depends on Claim P3 from Paper A, that reference remains valid even after Paper A publishes a revised version.

6. **No opinions on content.** The spec describes structure, not quality. It does not judge whether a claim is good, whether a methodology is sound, or whether a p-value is meaningful. It records what the authors state.

These principles reflect a lesson from the history of successful standards: adoption requires low authoring cost, high individual benefit (even without network effects), and compatibility with existing workflows. HTML succeeded not because it was the best markup language but because it was simple enough for anyone to write. YAML occupies a similar position in the data serialization landscape: readable without training, writable without tooling, parseable without effort.

### The Seven Questions

A `paper.yaml` file answers seven questions that every reader of a scientific paper eventually asks:

1. **What does this paper claim?** The `claims` section lists each truth claim with a unique ID, type (hypothesis, proposition, theorem, definition, conjecture), formal statement, testability, and status.

2. **How were those claims tested?** The `methodology` and `results` sections describe the study design, sample, analysis method, and outcomes mapped to specific claims.

3. **What would prove them wrong?** The `acceptance` section captures confirmation criteria and, critically, falsification criteria for each claim — the conditions under which the authors consider their own claims refuted.

4. **Can I reproduce this?** The `data`, `code`, and `replication` sections specify what is available, where it is, and what a replicator would need.

5. **What does this depend on?** The `dependencies` section identifies not just cited papers but the specific claims in those papers that are critical for the current work, with relationship types (extends, applies, tests, contradicts, refines) and criticality flags.

6. **What are its known limits?** The `limitations` and `contradictions` sections record acknowledged weaknesses and known conflicts with other published work.

7. **Where can I find it, and how did it get there?** The `repositories` section tracks all deposits across platforms. The `submission_history` section documents the paper's publication journey — submissions, decisions, revisions — in the interest of open science transparency.

### Structure Overview

A `paper.yaml` file contains the following top-level keys:

```yaml
spec_version: "0.1.0"

meta:               # Required. Bibliographic metadata.
  title: "..."
  authors:
    - name: "Last, First"
      orcid: "0000-0000-0000-0000"
  doi: "10.xxxx/..."
  date: "2026-01-15"
  venue: "Journal Name"
  keywords: [...]

claims:             # The paper's truth claims.
  - id: "P1"
    type: proposition
    statement: "..."
    testable: true
    status: not_tested

methodology:        # How claims were tested.
  type: theoretical
  design: "proof by construction"

acceptance:         # Confirmation/falsification criteria.
  - claim_id: "P1"
    criterion: "..."
    falsification: "..."

dependencies:       # Critical prior work.
  - doi: "10.xxxx/..."
    claim: "specific claim depended upon"
    relationship: extends
    critical: true

results:            # Outcomes mapped to claims.
  - claim_id: "P1"
    status: supported

limitations:        # Acknowledged limits.
  - description: "..."
    severity: moderate

repositories:       # Where the paper lives.
  - platform: "Zenodo"
    doi: "10.5281/zenodo.xxxxx"

submission_history: # Publication journey.
  - venue: "Journal Name"
    date_submitted: "2026-03-01"
    decision: under_review
```

The example above is abbreviated. The full specification, including all fields, types, enums, and validation rules, is published as a standalone document with a companion JSON Schema at https://github.com/spectralbranding/paper-spec.

### Specification Grammar

The Paper Spec standard defines a precise grammar for its required and optional fields. The top-level required keys are `spec_version` and `meta`; all other sections are optional but independently valuable. The following EBNF-like fragment summarizes the core structure:

```
paper_yaml     ::= spec_version meta claims? methodology? acceptance?
                   dependencies? results? limitations? repositories?
                   submission_history?

spec_version   ::= "0.1.0" | "0.2.0" | ...

meta           ::= title authors doi date version license keywords
authors        ::= author+
author         ::= name orcid? affiliation?

claims         ::= claim+
claim          ::= id type statement testable status
                   tested_in_paper? depends_on? confirming_evidence?
                   refuting_evidence? scope_conditions?
type           ::= "proposition" | "hypothesis" | "theorem"
                 | "empirical_claim" | "definition" | "conjecture"
status         ::= "supported" | "refuted" | "not_tested" | "contested"

dependencies   ::= dependency+
dependency     ::= doi? reference? claim relationship critical
relationship   ::= "extends" | "applies" | "tests" | "contradicts"
                 | "refines" | "uses_method" | "requires_data"
                 | "depends_theory"
critical       ::= true | false

falsification  ::= falsification_entry+
falsification_entry ::= claim_id condition threshold?
```

The eight relationship types in `dependencies` are a deliberate simplification of CiTO's forty-plus typed relationships [@shotton-2010-cito-citation-typing]: sufficient for retraction-cascade analysis and contradiction detection without imposing an ontology-learning burden on the author. That judgement is revisited later in this paper, where sustained use is reported to have overturned it. The `critical` boolean is the key field for L4 analysis — it distinguishes critical dependencies (retraction of the source invalidates this paper's claims) from incidental citations.

Claim IDs (`id` field) must be unique within a `paper.yaml` file, alphanumeric with optional hyphens (e.g., `P1`, `H2`, `T3a`), and are stable across paper versions. External references of the form `doi:claim_id` (e.g., `10.5281/zenodo.18945912:P1`) identify a specific claim in a specific paper. This stability guarantee is what makes cross-paper dependency references durable under revision.

The `computation` section (not shown in the EBNF above) lists scripts that reproduce any numerically computed values in the paper: each entry includes `script_url`, `run_command`, and optionally `fixed_seed` and `expected_output_hash`. This section implements the companion-computation-script requirement: any paper reporting a numerically computed value must publish a fixed-seed, run-command-documented script alongside the paper so the value is reproducible from source.

### A Worked Example

Consider Kahneman and Tversky's [-@kahneman-1979-prospect-theory-analysis] prospect theory paper. The `claims` section would contain:

```yaml
claims:
  - id: "H1"
    type: hypothesis
    statement: >
      People underweight outcomes that are merely probable
      compared to outcomes obtained with certainty (the
      certainty effect), leading to risk aversion in choices
      involving sure gains and risk seeking in choices
      involving sure losses.
    testable: true
    tested_in_paper: true
    status: supported

  - id: "H2"
    type: hypothesis
    statement: >
      The value function is defined on deviations from a
      reference point, is generally concave for gains and
      convex for losses, and is steeper for losses than
      for gains (loss aversion).
    testable: true
    tested_in_paper: true
    status: supported
    depends_on: ["H1"]
```

The corresponding `acceptance` entry:

```yaml
acceptance:
  - claim_id: "H1"
    criterion: >
      In forced-choice experiments, a statistically significant
      majority of subjects prefer a certain gain over a
      probabilistically equivalent or superior gamble, and
      prefer a gamble over a certain loss of equivalent
      expected value.
    falsification: >
      Subjects show no systematic preference for certainty
      in gains or gambling in losses -- choices are consistent
      with expected utility theory.
```

And the `dependencies` entry, identifying a specific prior claim this builds on:

```yaml
dependencies:
  - reference: >
      von Neumann, J., & Morgenstern, O. (1947). Theory of
      Games and Economic Behavior.
    claim: >
      Expected utility theory -- the baseline model that
      prospect theory replaces.
    relationship: contradicts
    critical: true
```

The power of this format becomes apparent when hundreds of such files exist. A machine can traverse the dependency graph, identify every paper whose critical dependencies include a retracted claim, flag contradictions between papers that reference the same prior work differently, and surface completeness gaps where claims lack falsification criteria.

## Verification Layers: From Schema to Integrity

Paper Spec enables a hierarchy of five verification layers, each building on the previous, as shown in Figure 1.

```{.mermaid height=4.25in}
flowchart TD
    L0[L0 - Lint: schema validation]
    L1[L1 - Unit: claim-by-claim falsification]
    L2[L2 - Integration: dependency-graph traversal]
    L3[L3 - Human review: peer assessment]
    L4[L4 - Audit: cross-paper coherence]
    L0 --> L1
    L1 --> L2
    L2 --> L3
    L3 --> L4
```

**Figure 1.** L0-L4 verification stack for Paper Spec. Each layer composes with the layer below: L1 unit checks presuppose L0 schema validity; L4 audit composes results across the corpus. The architecture is modelled on a software CI/CD pipeline [@beck-2002-testdriven-development-by]: lint -> unit -> integration -> review -> deploy. Where the analogy breaks is reported in the section on what sustained use changed.

The specification-first design principle underlying the L0-L4 stack is well established in software engineering, where test-driven development [@beck-2002-testdriven-development-by] requires writing acceptance criteria before producing the artifact they constrain. Paper Spec applies an analogous principle to scientific knowledge production. The five-layer stack mirrors a CI/CD pipeline: L0 corresponds to linting (syntactic validity), L1 to unit tests (internal logical consistency), L2 to integration tests (completeness against the prose), L3 to human code review (plausibility assessment), and L4 to deployment dependency audit (cross-corpus integrity). The TDD/CI lineage is not incidental — it explains why incremental adoption works: each layer is independently runnable and independently valuable, just as a project with only unit tests is better than a project with no tests.

### L0: Schema Validation

The most basic layer: does the `paper.yaml` file conform to the JSON Schema? Are required fields present? Are enum values valid? Are claim IDs unique? L0 catches structural errors — a misspelled field name, a missing author, a claim type of "hypothsis" — and requires nothing more than a standard JSON Schema validator. L0 is fully automated and deterministic. It exists now, as a reference implementation in the Paper Spec repository.

### L1: Internal Consistency

L1 checks logical consistency within a single `paper.yaml` file. Do all `claim_id` references in `acceptance` and `results` point to claims that exist in `claims`? Does every claim marked `tested_in_paper: true` have a corresponding entry in `results`? Does the `methodology.type` match the claim types (a paper with `methodology.type: empirical` should not contain claims of type `theorem`)? L1 can be implemented as a rules engine operating on the parsed YAML. No natural language processing is required. The rules are finite and enumerable.

### L2: Completeness

L2 assesses whether the `paper.yaml` captures the paper's content adequately. Are there claims in the prose that are absent from the `claims` section? Are acceptance criteria vague ("the effect should be significant") or precise ("Cohen's $d \ge .5$, $p < .005$")? Are major limitations acknowledged? L2 requires comparison between the `paper.yaml` and the paper text, which means it benefits from LLM assistance. An LLM can read the paper and the YAML in parallel and flag discrepancies: "The paper introduces Proposition 3, which is not listed in the claims section." L2 is not fully automated — it produces suggestions, not verdicts — but it dramatically reduces the cognitive load of completeness checking.

### L3: Plausibility

L3 asks whether the paper's prose actually supports the claims stated in the YAML. Does the evidence presented in the paper justify the "supported" status of H1? Is the methodology described in the paper consistent with the methodology summarized in the YAML? This is a cross-document consistency check, and it is the layer where LLMs are most useful. A human reviewer performs exactly this check during peer review; an LLM can perform it in seconds, not as a replacement for human judgment but as a first-pass filter that flags obvious inconsistencies before a human reviewer sees the paper.

### L4: External Integrity

L4 operates across a corpus of `paper.yaml` files. Given a network of papers with declared dependencies, L4 enables the analyses described below. The infrastructure for L4 verification at scale — a federation of versioned, machine-readable paper repositories — is specified in a companion paper [@zharnikov-2026-research-as-repository-git-native].

**Retraction cascade analysis.** When Paper A is retracted, which downstream papers have claims that critically depend on Paper A's claims? The dependency graph, constructed from the `dependencies` sections of all papers in the corpus, answers this question algorithmically. Without Paper Spec, answering it requires a human to read every citing paper and judge whether the citation is critical — a task that scales linearly with the number of citations and is practically impossible for highly cited papers. Recent evidence confirms the urgency: Woo and Walsh [-@woo-2024-shoulders-fallen-giants] found that the majority of post-retraction citations are positive, suggesting that authors either do not know or do not check whether their cited sources have been retracted. A dependency graph with criticality flags would make retraction impact assessment automatic.

**Contradiction detection.** When Paper A and Paper B both depend on Paper C but draw opposite conclusions, the `contradictions` sections (supplemented by automated comparison of `results` sections) can flag the conflict. Currently, contradictions in the literature are discovered by individual readers who happen to have read both papers — a process that depends on chance and expertise.

**Dependency graph traversal.** The full dependency network reveals the critical structure of a research field: which papers are foundational (many critical dependents), which are peripheral (few dependents), and which are bridges connecting otherwise separate subfields. This structural information is invisible in citation counts, which treat all citations equally.

**Claim-level semantic search.** Instead of searching for papers by keyword, a researcher can search for specific claims: "Find all papers that claim working memory mediates the effect of sleep deprivation on decision quality." This is not possible with unstructured papers; it is trivial with a corpus of `paper.yaml` files.

## Demonstration: A Twenty-Paper Corpus

The study reported in this section was conducted in March 2026 and is reported here as it was run. All counts, times, and graph statistics in it describe the corpus at that date. The section that follows it reports what became of the standard afterwards, and the two should not be read as describing the same object.

### The Corpus

We demonstrate Paper Spec by writing `paper.yaml` files for twenty papers: nineteen papers in the Spectral Brand Theory [@zharnikov-2026-spectral-brand-theory-computational-framework] and Organizational Schema Theory [@zharnikov-2026-organizational-schema-theory-test-driven] research programs, plus the present paper. The papers span theoretical foundations, mathematical formalizations, empirical case studies, literature surveys, and cross-domain analogies. They range from 4,000 to 12,000 words and contain between two and seven formal propositions or theorems each.

The corpus is deliberately single-author and single-program. This is a limitation for generalizability but an advantage for demonstration: it provides a controlled environment where ground truth is fully known (the author wrote both the papers and the YAML files), the dependency structure is rich (the papers build on each other extensively), and the diversity of paper types is sufficient to test the standard's expressiveness. External validation across diverse research traditions and multi-author corpora is the immediate next step.

### Authoring Experience

The twenty `paper.yaml` files were written manually, without LLM assistance, in March 2026, over approximately twelve hours — an average of thirty-six minutes per paper, six minutes and 20% over the thirty-minute target of design principle 1. The time varied predictably: papers with clearly stated propositions and explicit methodology (e.g., the formal metric paper) required twenty to twenty-five minutes. Papers with implicit claims embedded in discursive prose required forty-five to fifty minutes. In every case, the most time-consuming step was articulating acceptance criteria. Specifying what would confirm a claim is straightforward; specifying what would refute it requires the author to confront the limits of their own argument. This cognitive work is not overhead; it is the work that improves the paper itself.

### What the Corpus Reveals

The twenty-paper corpus, once structured, reveals patterns that are invisible in the unstructured originals:

**Dependency depth.** The foundational paper [@zharnikov-2026-spectral-brand-theory-computational-framework] is a critical dependency for sixteen of the remaining nineteen papers. A retraction of the foundational paper would cascade through the entire program. This is unsurprising in hindsight, but the dependency graph makes the propagation path explicit: retraction of the foundational paper would invalidate the formal metric paper, which would in turn invalidate the projection bounds, cohort boundaries, and sphere packing papers, each of which has its own dependents. The cascade is not a flat list but a directed acyclic graph with depth four.

**Bottleneck identification.** Two papers — the formal metric and the diffusion dynamics paper — serve as bridges. Most downstream papers depend on the foundational paper through one of these two intermediaries. If a flaw were found in the formal metric, the practical impact would be nearly as severe as a flaw in the foundational paper itself, even though the formal metric has fewer direct citations.

**Claim density variation.** The number of formal claims per paper varies from two (the literature survey) to seven (the portfolio theory paper). Papers with more claims have more internal dependencies — later claims depending on earlier claims within the same paper — creating a within-paper cascade structure that mirrors the between-paper dependency graph.

**Falsification gap.** In the process of writing acceptance criteria, we identified three claims across the corpus whose falsification conditions were genuinely unclear — not because the claims were unfalsifiable but because the original papers had not articulated the boundary between confirmation and refutation. Writing the `paper.yaml` forced this articulation, which in turn prompted revisions to the papers themselves. The specification process improved the specified artifact.

### Self-Application

This paper is itself authored under the Paper Spec it proposes. The companion `paper.yaml` at https://github.com/spectralbranding/sbt-papers/tree/main/r13-paper-as-specification specifies the four propositions (P1-P4), their dependencies, and the falsification conditions in machine-readable form. The R12 (Coherence-Resilience), R14 (Research as Repository), and other papers in the corpus likewise carry `paper.yaml` companions, demonstrating the spec across the corpus rather than on a single isolated example. The standard itself — the specification document, the JSON Schema, the validator, and the journal requirement profiles — is maintained separately from any paper that uses it, at https://github.com/spectralbranding/paper-spec.

The following excerpt shows the `meta` and one `claims` entry from this paper's own `paper.yaml`:

```yaml
spec_version: "0.1.0"

meta:
  title: "Paper as Specification: A Machine-Readable Standard for Scientific Claims"
  authors:
    - name: "Zharnikov, Dmitry"
      orcid: "0009-0000-6893-9231"
  doi: "10.5281/zenodo.19210037"
  version: "0.1"
  license: "CC-BY-4.0"

claims:
  - id: "P1"
    type: proposition
    statement: >
      A paper.yaml file can represent the core claims, methodology, acceptance
      criteria, and results of any empirical or theoretical paper without loss
      of essential structure.
    testable: true
    status: not_tested

falsification:
  - claim_id: "P1"
    condition: >
      Inter-rater agreement between YAML-only and full-paper reconstruction
      falls below kappa = .70 in an independent multi-field pilot.
```

The `paper.yaml` passes L0 schema validation and L1 internal consistency checks: all `claim_id` references in `acceptance` and `results` resolve to defined `claims` entries, and the `methodology.type` (mixed) is consistent with the proposition-type claims. P1's status reads `not_tested`, which is what the propositions section states and what the limitations repeat: the falsification condition printed directly beneath it calls for an independent multi-field pilot, and no such pilot has been run. It is worth noting what would happen if that field read `supported` instead. L0 through L2 would pass either way, because none of them compares a claim's status against the evidence the paper offers for it. L3 is the layer whose stated job that is, and L3 is the layer this self-application did not run. This self-application resolves the apparent meta-paradox that a paper proposing machine-readable specification would itself be unspecified. The move is not novel — RO-Crate is published as an RO-Crate and schema.org describes its own vocabulary in schema.org — but it is the right discipline for a standard that asks authors to bear a specification burden, and it is the reason the drift reported below was detectable at all.

## What Sustained Use Changed

The demonstration above was a study. What followed was not: the standard has since run continuously on the corpus, and continuous operation revealed properties of the design that a single authoring exercise could not. Five of them contradict, complicate, or extend the account given above, and are reported here for that reason rather than despite it. A standard that is only ever demonstrated cannot be wrong about itself; one that is used can be, and the value of using it is precisely that it becomes able to be.

### The Manifest Became a Projection

The account in the demonstration — an author sitting down with a text editor and writing a `paper.yaml` in thirty-six minutes — stopped describing what happens. At corpus scale the author no longer writes the manifest. They write a typed claim graph, in which each proposition carries its antecedents, its evidence, its falsifier, and the sections of prose it governs; and a term module, declaring which terms the paper introduces, which it takes from other papers, and which it narrows. The `paper.yaml` is then generated from those two, together with the bibliographic record.

This inverts the direction of authority assumed throughout the demonstration. The manifest was conceived as the source and the paper as the thing it indexed; in use, the claim graph became the source and the manifest became one of several projections of it, alongside the bibliography, the glossary, and the citation registers. The reason is not tooling convenience. It is that the manifest is descriptive and the claim graph is generative: the graph can be queried for things the manifest was never shaped to answer — which claims in the corpus depend on a proposition that has just been weakened, which terms two papers define incompatibly — and once such queries matter, maintaining the manifest by hand becomes a way of holding a lossy copy of a richer structure.

Design principle 1 should be scored twice, and it fails the first scoring. As an average it was not met by the demonstration that tested it: twenty files at thirty-six minutes against a thirty-minute target is a 20% overrun, and the discursive papers ran to fifty. What the demonstration supports is the narrower statement that half an hour is achievable for a paper whose propositions are already explicit, which is where the twenty-to-twenty-five-minute cases sat. That narrower claim is the one worth keeping, and it is enough to carry the design's purpose: a researcher who wants no infrastructure at all can still hand-write a useful `paper.yaml` in an evening's half-hour, and that remains the right entry point. What the design did not anticipate is that this is the first rung of a ladder rather than the terminal form, and that the rung above it is not a larger manifest but a different artifact. Design principle 1 therefore holds as a floor for the explicit-proposition case, was exceeded as a corpus average, and failed as a ceiling.

### Drift Is the Binding Constraint

The verification stack was modelled on a software pipeline: lint, unit, integration, review, deploy. The analogy predicted that the hard problem would be checking claims. It was not. In software the source and the artifact are the same object, so there is nothing for them to disagree about. A specified paper is two artifacts, and the prose and the specification can diverge silently — an author revises a paragraph, the claim it instantiated stays as it was, and nothing in L0 through L4 notices, because each of those layers checks the specification against itself or against the world, never against the prose it is a specification of.

Drift accumulates in the direction of the artifact that is edited most, which is always the prose. The corpus therefore needed a component the five layers do not contain: a gate that checks the specification bundle against the store it is projected from, on every edit — that the citations the prose makes are the citations the record holds, that the terms the paper uses resolve in the shared term graph, and that the claims carried in the store still match the claim graph they were derived from — and that fails rather than warns. Calling this a sixth verification layer would be a category error, since it verifies nothing about the world; it is better understood as the integrity condition under which the other five mean anything at all. A specification that has drifted from its paper is worse than no specification, because it is machine-readable and wrong.

### The Simplification Did Not Survive

The eight dependency relationship types were defended above as a deliberate simplification of the forty-plus in CiTO, on the grounds that a larger vocabulary imposes an ontology-learning burden on the author. Sustained use falsified this in both directions. The vocabulary grew, because the author reached for distinctions the small set could not carry — between an observation and the measurement derived from it, between a rival explanation ruled out and a boundary condition assumed, between evidence that motivates a claim and evidence that supports it. And the growth turned out to be nearly free. Of the thirty vocabulary members now in use across the typed-relation, term-relation, and citation-role sets, twenty-seven have a published predicate already defined for them in CiTO [@shotton-2010-cito-citation-typing], SKOS [@miles-bechhofer-2009-skos-reference], the W3C provenance ontology [@lebo-2013-prov-o-ontology], or the mapping vocabulary SSSOM [@matentzoglu-2022-sssom]. Only three — the relations recording that one claim mitigates a threat to another, that one motivates another, and one term-level relation with no evident precedent — required a novel predicate, and they are marked as novel rather than force-mapped.

The revised position is therefore stronger than the one the demonstration defended, and more collegial. The error was framing the choice as between a small vocabulary and a large one. The real choice is between authoring in the standards' vocabulary and authoring in the researcher's own and emitting into the standards'. The first imposes the learning burden the design principle rightly feared. The second does not, and costs only a crosswalk — which can itself be checked for bidirectional coverage, so that a vocabulary term with no standard predicate is either mapped or explicitly marked as having no prior art. Standards this paper reviewed as alternatives it improved upon are better understood as emission targets.

### A Claim Without Instrument Provenance Is Not Specified

The paper argues that large language models widen the generation-verification gap. Its own proposed remedy contained no field in which to record that a language model had generated the claim being specified. That gap closed under use, and the closure has a shape worth stating: every node in the claim graph now carries how it was produced — by a person, by a named tool, or by a named model under a stated configuration — together with the record locating the act that produced it.

The non-obvious part is a division that emerged only from running studies under the standard. A reusable procedure should name its instrument indirectly, by the role the instrument plays, so that the instrument can be changed in one place when a provider retires a model. A pre-registered study must do the opposite and pin its instrument literally, in its own protocol, because an instrument that changes silently between runs is not an instrument, and a newer model is a reason to keep a comparability pin rather than to change it. The same specification layer must support both, and must be able to tell them apart — which means the provenance field is not metadata decoration but constitutive of what makes a claim specified at all.

### Materiality Is Attached to Dependencies, Never to Claims

Table 1 named dependency criticality as one of exactly two properties that no existing initiative fully supplies. Under sustained use the flag turned out to be among the most heavily exercised fields in the whole design. Of the 5,863 dependency edges the corpus now records, 1,499 are marked critical, 4,062 supportive and 90 incidental, with 212 not yet judged. The axis is not aspirational. It is populated, it is maintained, and the analyses in the section on verification layers run on it.

It is also aimed in exactly one direction. Criticality attaches to what a paper depends *on*. Nothing in the standard attaches materiality to what a paper *claims*. A claim record carries an identifier, the paper it belongs to, the text of the claim, and a status — and status records epistemic state rather than weight: whether a claim is active, still a draft, superseded, or rejected. Those are answers to how far along a claim is and whether it still stands. They are not answers to whether the paper's conclusion would change if the claim were struck out. A claim can be active, true, fully supported by its own evidence, and entirely immaterial to the argument the paper makes, and there is no field in which that last fact could be written down.

The consequence is specific, and it is not flattering to the design. Selective reporting — foregrounding the results that came out well and letting the rest recede into a supplementary table or out of the paper altogether — is a claims-side materiality failure. It is close to the first thing a reader would want a specification layer to catch, and Paper Spec cannot catch it. Not because the checks are immature, and not because the corpus is too small: because the standard records no quantity that would take a different value in a paper that reports its material claims than in one that does not. Every layer passes either way. The failure is invisible by construction rather than by oversight.

This is a sharper finding than a missing field, and it is worth separating the two. The axis is not absent. It is present, it is named as the distinguishing contribution, and it is pointed at the wrong object. A design can fail to think of something; this design thought of it, built it, and attached it to dependencies. Whether that is peculiar to this standard or a more general under-supply in structured-science formats is not settled here — none of the initiatives compared in Table 1 records claim-level materiality either, but none of them advertises the axis, so their silence carries less weight.

A second axis shows the same shape. The store records that a claim has been superseded, and 66 claims across the corpus carry that status — but none of the five published layers is a retention layer. Nothing in the stack requires that a claim which has been withdrawn or replaced remain visible, or remain linked to whatever replaced it. The store grew the capability; the standard never specified it. The point has to be stated narrowly to be true: the published stack has no retention layer although the store does. Stated any more broadly than that it is false, since superseded claims plainly are retained.

Narrow as it is, it is worth stating, because it is the same shape as the drift finding two subsections above, where the operating corpus needed a component the five layers do not contain. Once that shape recurs on an axis with nothing to do with the first, the better reading is that it is a property of specifying a standard and then operating it — a specification written before sustained use will underspecify what sustained use turns out to require — rather than an incident of drift, or of retention, taken one at a time. That reading is itself falsifiable, and the condition is stated with the others in the limitations.


## Discussion

### Specification Gaps Across Domains

The specification gap in science — the distance between what a researcher intends to claim and what a reader can extract — is an instance of a broader pattern. Systematic gaps between specification, implementation, and perception recur across domains from genetics to organizational design [@zharnikov-2026-organizational-schema-theory-test-driven; @zharnikov-2026l-rendering-problem-brand-perception]. Paper Spec addresses the first transition in the scientific case: from intention to expression.

### Scalar Metrics and Structural Alternatives

The San Francisco Declaration on Research Assessment [@dora-2013-san-francisco-declaration-research], the Leiden Manifesto [@hicks-2015-bibliometrics-leiden-manifesto], and the Coalition for Advancing Research Assessment [@coara-2022-agreement-reforming-research-assessment] — now encompassing over 700 organizations — all argue that scalar metrics — journal impact factors, h-indices, citation counts — are poor proxies for research quality. A citation count treats all citations equally: a critical dependency that would invalidate downstream work if retracted is counted the same as a passing mention in a literature review. Paper Spec's dependency graph provides a structural alternative. When every citation is typed (extends, tests, contradicts) and flagged for criticality, the topology of a research field becomes visible in a way that no scalar metric can represent. This does not replace expert judgment — DORA and the Leiden Manifesto are right that no metric can — but it provides the structured substrate on which better assessments could be built. This trajectory is accelerating at institutional scale: in April 2026, the Chinese Academy of Sciences discontinued its 22-year journal ranking system, shifting toward quality-oriented assessment of individual research outputs rather than journal-level metrics [@liu-2026-china-discontinues-prominent]. The repository-level infrastructure required to federate structured dependency graphs across institutions is addressed in the companion paper on research-as-repository [@zharnikov-2026-research-as-repository-git-native].

### The Future of Peer Review

Paper Spec is not a replacement for peer review. It is infrastructure that makes peer review more efficient. A reviewer who receives a paper with an accompanying `paper.yaml` file can immediately see the paper's claims, their status, their acceptance criteria, and their dependencies. The reviewer can verify, before reading a single paragraph, whether the paper has stated its claims clearly enough to be evaluated. L1 and L2 validation can be run automatically as part of the editorial workflow, flagging obvious issues (missing acceptance criteria, results that do not map to claims, methodology mismatches) before the paper reaches a reviewer.

The economic and quality case for specification-first review has now been demonstrated at scale. Biswas et al. [-@goldberg-2026-aiassisted-peer-review] deployed AI review across the 22,977 main-track papers that entered full review at AAAI-26 (less than \$1 per paper) and found AI reviews preferred on 6 of 9 quality criteria; crucially, a structured multi-stage pipeline outperformed single-prompt review by +.21 recall ($p < .001$). Their SPECS benchmark — decomposing review quality into five structured criteria — is, in effect, a review specification standard, validating the core claim of the present paper that structured criteria outperform unstructured evaluation. King and Worthington [-@king-2026-ai-article-reviews] report the same direction for individual manuscripts: judged on how much they would help the author improve the paper, AI reviews were preferred to strong human reviews in 26 of 30 blinded comparisons by former journal editors, and among the policies they draw from this is that journals publish an official AI review prompt for authors to run before submission. A published prompt of that kind is a review specification held by the journal. They state that their results do not speak to the basis on which editors decide what to publish, and the argument here does not use them for that.

This shifts the reviewer's role from extraction to evaluation. Currently, a substantial fraction of review time is spent determining what the paper claims. With a `paper.yaml` file, this extraction is done by the author and validated by machine. The reviewer can focus on what humans do best: assessing whether the evidence supports the claims, whether the methodology is appropriate, whether the interpretation is reasonable, and whether the contribution is significant.

The full author-to-publication workflow enabled by Paper Spec is shown in Figure 2.

```{.mermaid height=4.25in}
flowchart TD
    A[Write paper.md and paper.yaml]
    B[Run local L0 and L1 checks]
    C[Submit preprint fork with paper.yaml]
    D[Journal L2 and L3 automated review]
    E[Human peer review on structured claims]
    F[Publish at tagged release with provenance]
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

**Figure 2.** Author-side workflow for Paper Spec ingestion, validation, and publication. The author writes `paper.md` and `paper.yaml` together, runs local L0/L1 checks before submission, and submits both to the preprint server and journal. The journal runs L2/L3 automated checks before routing to human reviewers. The final tagged release includes both documents, ensuring machine-readable provenance at every stage.

### Paper.yaml as Independent Artifact

A `paper.yaml` file need not travel with the paper. Because it is a self-contained, machine-readable document, it can be shared independently — before publication, before data collection, or before the paper itself exists in any form. This makes it a versatile instrument at several stages of the research lifecycle. Shared before data collection, a `paper.yaml` file functions as machine-readable pre-registration: the claims, acceptance criteria, and falsification conditions are on record in a format that cannot be ambiguously reinterpreted after results are known. Shared during collaboration, it gives co-authors and advisors a structural overview of the paper's argument without requiring them to read a draft. Shared with grant agencies, it provides a precise description of what the proposed research will claim and how those claims will be evaluated. Shared before peer review, it enables structured review: reviewers see the claim structure upfront and can evaluate whether the paper delivers on its own stated terms. In each case, the author owns the `paper.yaml` file and controls when and how to share it — it is a meta-passport for the research, not a surveillance instrument.

### Adoption Barriers

The primary barrier to adoption is not technical but sociological. Researchers already face substantial documentation burdens: data management plans, ethics approvals, FAIR compliance, CRediT statements, ORCID maintenance. Adding a `paper.yaml` requirement would meet justified resistance. Paper Spec is designed to mitigate this through incremental adoption — a `paper.yaml` with nothing but `meta` is already useful — and through the principle that the authoring process produces value for the author (the cognitive work of articulating claims and acceptance criteria improves the paper).

A second barrier is institutional, and it is the harder of the two. Journals would need to accept `paper.yaml` as supplementary material, repositories would need to index it, and tooling would need to validate and visualize it. These are achievable goals, but they require coordination across stakeholders — which is to say the obstacle is a collective-action problem rather than a technical one. Brembs et al. [-@brembs-2023-replacing-academic-journals] name that structure directly in arguing for replacing journals outright: the decades of inaction reflect a social dilemma, and the way out runs through community-governed open standards, substitutable service providers competing in a regulated market rather than locked-in incumbents, and funders broadening their minimal infrastructure requirements so that institutional money is redirected toward open infrastructure. Paper Spec is a far smaller object than the network they propose, and does not depend on it. But the point transfers: a standard authored by individuals needs an institutional counterpart it cannot itself constitute, and the honest adoption path runs through a governance body and funder requirements rather than through voluntary uptake alone. The experience of schema.org — which achieved adoption by providing immediate value to individual publishers (better search engine indexing) before network effects materialized [@guha-2016-schemaorg-evolution-structured] — is the relevant precedent. Paper Spec offers an analogous first-mover incentive: the cognitive yield of writing `paper.yaml` (surfacing unclear claims, articulating falsification conditions) accrues to the author immediately, before any other paper adopts the standard.

Rogers' [-@rogers-2003-diffusion-innovations-5th] diffusion of innovations model suggests a staged adoption pathway consistent with Paper Spec's design. Innovators — researchers already committed to open-science infrastructure — will write self-specs for preprints voluntarily. Early adopters will emerge among journals that accept `paper.yaml` as supplementary material, incentivized by reviewer efficiency gains. The early majority follows once tooling lowers the authoring cost further and institutional signals (funder mandates, assessment frameworks) normalize the practice. This pathway maps directly onto Paper Spec's incremental adoption architecture: each stage requires only the functionality already available at that stage, with no cliff between voluntary uptake and mandated compliance.

### The Content Layer and the Process Layer

Paper Spec addresses the content layer: what a paper claims, on what evidence, and under what conditions it would be wrong. It says nothing about how the research reached that state. The companion protocol on research as repository [@zharnikov-2026-research-as-repository-git-native] addresses the process layer — how the work is built, versioned, attributed, submitted, reviewed, and published — and the two compose. A `paper.yaml` records that a claim is made; the repository protocol records who made it, when, against which revision, and through which review. Neither subsumes the other, and a corpus that has only one of them is machine-readable in only one of the two respects that matter: a specification with no history cannot be audited, and a history with no specification cannot be queried.

The same division appears inside verification itself. Replication certification now secures the computation: the author reruns the deposited code once under a seed the archive derives from the deposit, and the archive signs and timestamps a record that this code produced these logged estimates [@king-2026-replication-certification-publication]. Its authors state where that record stops. It binds the output files and logged estimates, not the printed article, and the comparison between the two remains a number-by-number reading by a copyeditor or the author. That remaining step runs from each printed value to the estimate it reports and the claim it supports. Version 0.1.0 covers half of it: its `results` section maps each outcome to a claim, but has no field pointing at the estimate behind the outcome. A `source` field on each result, naming a certified estimate, would make the whole step machine-checkable, and is the content-layer change this composition asks for. The certificate and the specification cover different joints, and neither makes the other redundant: a certificate does not show that a result is correct, and a specification does not show that the code ran.

Two consequences follow for the content layer specifically, both of which point past version 0.1.0. The first is funding and affiliation. The process layer treats grant support as structural metadata scoped to the commits it paid for, and affiliation as a timeline rather than a fixed attribute of an author; a `paper.yaml` that carries only a free-text acknowledgment cannot join to either. A `funding` field referencing the repository's structured record would let acknowledgments be generated rather than transcribed, and would make the far harder question — which specific claims a given grant actually paid for — answerable at all.

The second is research that cannot be open yet. The `data.available` enumeration assumes the choice is between available and unavailable, but patent-bound work is neither: the data exists, is intended for release, and is embargoed until a filing completes. Treating that case as simple unavailability loses the distinction between a paper withholding data and a paper whose release is scheduled. The verification consequence is specific rather than general: the layers that check a specification against itself remain fully runnable on embargoed work, and only those that reach outside it — plausibility against the prose and integrity against the external corpus — are deferred until release. A standard that cannot say "verifiable later, and here is when" pushes such work out of the specified corpus entirely, which is the opposite of what incremental adoption is for.

## Propositions

We advance four propositions that are empirically testable as the standard matures:

**Proposition 1 (Expressiveness).** A `paper.yaml` file can represent the core claims, methodology, acceptance criteria, and results of any empirical or theoretical paper without loss of essential structure. Specifically: for any paper P, a domain expert reading only the `paper.yaml` file can reconstruct the paper's claim structure — the number, type, and logical dependencies of claims — with high inter-rater agreement with a domain expert reading the full paper.

*Falsification:* P1 is falsified if inter-rater agreement between YAML-only and full-paper reconstruction falls below $\kappa = .70$ in an independent multi-field pilot.

**Proposition 2 (Verification utility).** Given a corpus of `paper.yaml` files, automated verification of internal consistency (L1) and completeness (L2) can identify specification deficiencies that would take a human reviewer minutes to hours to detect. Specifically: L1 and L2 checks will flag at least one issue in the majority of first-draft `paper.yaml` files, where each flagged issue corresponds to a genuine specification deficiency (missing acceptance criterion, inconsistent claim status, results not mapped to claims).

*Falsification:* P2 is falsified if L1/L2 checks flag genuine deficiencies in fewer than 60% of first-draft files authored by non-paper-authors.

**Proposition 3 (Dependency analysis).** The dependency graph constructed from `paper.yaml` files enables automated retraction impact analysis. Specifically: when a paper in the corpus is designated as retracted, the dependency graph identifies all downstream claims with `critical: true` dependencies on the retracted paper's claims, and this algorithmically identified set matches the set a domain expert would identify with high precision and recall.

*Falsification:* P3 is falsified if the dependency-graph recall deviates from expert-coded retraction-impact sets by more than 20% on a gold-standard corpus with known retraction history.

**Proposition 4 (Cognitive value).** The specification overhead of writing a `paper.yaml` file (estimated thirty to sixty minutes per paper) is dominated by the cognitive work of articulating claims and acceptance criteria — work that improves the paper itself. Specifically: researchers who write `paper.yaml` files for their papers before submission will report that the process identified at least one substantive issue (unclear claim, missing falsification criterion, unacknowledged limitation) in a substantial fraction of cases.

*Falsification:* P4 is falsified if fewer than 30% of researchers completing paper.yaml before submission independently identify at least one substantive issue not otherwise caught.

## Limitations

This paper proposes a standard, reports a dated demonstration of it, and reports what continuous use of it since has established. It remains single-author throughout, and that is the limitation from which most of the others follow.

**No adoption data.** We have no evidence that researchers outside the author's own program would use Paper Spec, find it useful, or encounter the adoption barriers we anticipate. The propositions are stated but not tested. Empirical validation requires a multi-author, multi-field pilot study — of the kind Bucur et al. [-@bucur-2023-nanopublication-based-semantic-publishing] ran for a neighbouring format, and which remains the model for what would count as evidence here: real authors, a real venue, a real deadline, and reported difficulty rather than inferred difficulty. Their design also shows what such a study must control for, since a sample fluent in knowledge representation cannot settle a question about the median researcher.

**Single-author corpus.** The twenty-paper demonstration is drawn from a single research program by a single author. This means the author had complete access to ground truth — the intended claims, the actual methodology, the genuine dependencies — which a third-party specification writer would not. The thirty-six-minute average authoring time may not generalize to papers the author did not write. The dependency structure is unusually rich because the papers were designed as a coherent program; independent papers may have sparser dependency graphs and reveal less structure. Critically, a single-author corpus cannot test adoption: the author is maximally motivated and maximally informed, representing the easiest possible case for any specification exercise. The "falsification gap" finding reported earlier — that writing `paper.yaml` files surfaced unclear claims — is suggestive but should be interpreted cautiously. Any structured self-reflection exercise (a checklist, a conversation with a colleague, a detailed outline) might produce similar discoveries. The distinctive value of Paper Spec over unstructured reflection is its machine-readability and its cumulative network effects, neither of which can be demonstrated on a self-authored corpus. Genuine validation requires independent researchers specifying papers they did not write, in fields with different methodological conventions, under realistic time pressures.

The multi-author case has since acquired a mechanism, which changes the shape of this limitation without removing it. Where a single-author linker must simply abort when two term modules claim ownership of the same term, a federated linker can instead classify every cross-owner interaction into a small closed set — agreement, conflict, one author's term refining another's, a refinement that is incompatible, an import across owners, an import with no referent — and propose a typed and justified reconciliation for each, before either author has read the other's prose. Textual identity of a definition is decided mechanically, by content-addressed hashing; semantic identity is not, and remains the authors' judgement. What this does not do is settle the semantic questions; it puts them in front of the authors already sorted, which is a smaller claim than resolving them. Whether two independent authors accept such proposals at a rate better than unaided negotiation is a stated and falsifiable next experiment, and until it is run the single-author limitation stands. Seen through this mechanism the demonstration corpus is the degenerate case in which the two parties are the same person at two times and the negotiation collapses to a rebase — which is exactly why it could not test adoption.

**Theoretical papers overrepresented.** Fifteen of the twenty papers in the corpus are primarily theoretical. The standard's expressiveness for empirical research, computational research, and meta-analyses is demonstrated by the remaining five but not extensively tested. Fields with complex statistical designs (e.g., clinical trials with adaptive protocols) or with non-standard methodologies (e.g., ethnographic research) may require extensions to the standard.

**No institutional validation.** We have not tested whether journals would accept `paper.yaml` files as supplementary material, whether repositories would index them, or whether reviewers would use them. The standard's utility at scale depends on institutional adoption, which this paper can only argue for, not demonstrate.

**Sustained use is self-observed.** The five properties reported above were noticed by the standard's designer while operating his own corpus. They were not pre-registered, they were not independently coded, and they were not compared against a corpus maintained without the standard. Nothing was measured; what is reported is which design commitments broke under use and what replaced them. A sceptical reading is that a designer will always find reasons to elaborate his own design, and that the absence of any counterfactual makes the five findings unfalsifiable as stated. Half of that reading is right and is conceded here. As *reports* the five are not falsifiable, and are not offered as tests: a record of which commitments broke in one corpus is a history, not a prediction. What is falsifiable is the generalization each report invites, which is a claim about the standard rather than about this corpus.

Two of the six conditions are stated in the paragraph below: the one attached to the claims-side materiality gap, and the one attached to the reading that a specification written before sustained use will underspecify what sustained use turns out to require. The other four attach to the remaining findings and are stated here. The projection generalization fails if an independent author maintaining a comparable corpus goes on hand-authoring manifests at scale without adopting a generative upstream artifact and reports no loss from doing so. The drift generalization fails if a corpus maintained under L0 through L4 alone shows no measurable accumulation of specification-prose divergence over a substantial number of edits. The vocabulary generalization fails if an independently developed claim vocabulary of comparable size shows substantially lower coverage against the published predicate sets, which would make the convergence a property of one author's vocabulary rather than of claim vocabularies. The provenance generalization fails if claims carrying full instrument provenance prove no more reproducible or auditable than otherwise-identical claims without it, in which case the field is decoration rather than constitutive. Every one of these conditions requires a second author or a second corpus, so this section, like the demonstration before it, states what would need to be done rather than reporting that it has been.

**Selective reporting is out of reach.** Materiality is recorded on dependencies and on limitations, never on claims, so a paper can specify every claim it makes, pass every layer of the stack, and still have omitted the claims that would have mattered. The standard offers no purchase on this and should not be credited with any. What would settle whether the gap is real rather than apparent is a straightforward test: give an independent coder a paper's claim records with their epistemic status, together with its dependency criticality flags, and ask which of the reported claims are immaterial to the paper's conclusion. If that can be done at agreement substantially above chance, materiality is recoverable from what the standard already records and no claims-side field is needed. If it cannot, the field is missing and the next version of the standard owes it a design. The generalization drawn from the recurrence of this shape across two axes carries its own condition: if a systematic comparison of the operating corpus's components against the five layers finds that the remainder map onto L0 through L4 without residue, then drift and retention are two incidents rather than a pattern, and the generalization is unsupported.

**Version 0.1.0.** The standard is at its initial version. Field names, enum values, and section structures may change based on community feedback. Early adopters face the risk of specification instability, mitigated by the semantic versioning policy and migration commitment described in the specification document.

## Conclusion

Every generation breakthrough in information production has been resolved by a specification breakthrough. The printing press was tamed by the scientific method. The internet was tamed by structured data. Large language models, which have collapsed the cost of generating scientific hypotheses, demand an equivalent specification response for scientific claims themselves.

Paper Spec v0.1.0 is a proposal for that response: a YAML companion file that makes a paper's claims, methodology, acceptance criteria, results, dependencies, contradictions, and limitations machine-readable. It is machine-parseable by any YAML processor, incrementally adoptable, and hand-writable in half an hour for a paper whose propositions are already explicit — thirty-six minutes on average across the twenty-paper demonstration, which is 20% over the design target rather than at it. It enables five layers of automated verification, from schema validation to cross-corpus dependency graph traversal.

Five months of using it rather than demonstrating it has revised that proposal in five places. The hand-written manifest turned out to be the ladder's first rung and not its top: at corpus scale the author writes a claim graph and the manifest is generated. The hard problem turned out not to be verifying claims but keeping the specification and the prose from drifting apart, which is a failure mode the software pipeline the design was modelled on does not have, because in software the source is the artifact. The small dependency vocabulary, defended as a deliberate simplification, did not survive contact with authors who needed the distinctions it omitted — and the enlarged vocabulary turned out to have been waiting in the published standards all along, which makes emission the right relationship to them rather than competition. A standard motivated by the arrival of language models was found to have nowhere to record that a language model produced the claim. And the materiality flag the proposal named as one of its two distinguishing contributions turned out to be aimed at what a paper depends on rather than at what it claims, which leaves the failure a reader would most want caught — the claim that was true and material and went unreported — outside what any of the five layers can see.

None of these are reasons to abandon the design. Three of the five strengthen it, and the other two close gaps the original argument had opened and not noticed. They are reported because a proposal that has only ever been demonstrated cannot be wrong about itself, and being able to be wrong is what turns a proposal into a standard.

The standard is not sufficient to solve the verification crisis. No specification can substitute for the scientific judgment of human reviewers or the empirical work of replication. But specification is necessary. Until the epistemic content of scientific papers is machine-readable, verification cannot scale. Paper Spec is an attempt to make it so.

## Data and Code Availability

The Paper Spec standard — the specification document, the JSON Schema, the reference validator, the journal requirement profiles, and worked examples — is public at https://github.com/spectralbranding/paper-spec under MIT (code) and CC-BY-4.0 (documentation). The specification corpus analysed here is deposited as a citable dataset [@zharnikov-2026-hf-paper-spec-corpus]: twenty-seven `paper.yaml` files together with the schema needed to interpret them, under CC BY 4.0. That deposit is deliberately frozen at a fixed revision, because the working corpus grows as further papers gain specifications and a citation should resolve to the state the reported figures were computed from rather than to a moving target; the repository above carries current state. This paper's own bundle, comprising `paper.md`, the generated `paper.yaml` manifest, the claim graph, the term module, and the rendered glossary, is public at https://github.com/spectralbranding/sbt-papers/tree/main/r13-paper-as-specification. The paper is archived on Zenodo under the concept DOI 10.5281/zenodo.19210037, which always resolves to the latest version. The version DOI for this revision is assigned at deposit and is recorded on the Zenodo record for this version.

## Acknowledgments

AI assistants (Claude Opus 4.8, Claude Opus 5, Grok 4.20, Grok 4.6, Gemini 2.5 Pro) were used for initial literature search and editorial refinement; all theoretical claims, propositions, and interpretations are the author's sole responsibility.

## Author Contributions (CRediT)

Dmitry Zharnikov: Conceptualization, Data curation, Formal analysis, Investigation, Methodology, Project administration, Software, Validation, Writing — original draft, Writing — review and editing.

## References

::: {#refs}
:::
