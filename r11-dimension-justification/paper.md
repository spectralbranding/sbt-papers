# Why Eight? Completeness and Necessity of the SBT Dimensional Taxonomy

Dmitry Zharnikov

ORCID: 0009-0000-6893-9231

DOI: [10.5281/zenodo.19207599](https://doi.org/10.5281/zenodo.19207599)

Working Paper v1.5.0 – March 2026 (revised November 2026)

## Abstract

How many distinct channels transmit meaning from brands to consumers? Extant frameworks diverge widely — five personality dimensions [@aaker-1997-dimensions-brand-personality], six prism facets [@kapferer-2008-new-strategic-brand], two-to-three MDS solutions — yet none provides theoretical justification for its chosen dimensionality. This paper derives an eight-dimensional taxonomy from first principles. Brand perception occurs through eight independent meaning channels — semiotic, narrative, ideological, experiential, social, economic, cultural, and temporal — each rooted in a distinct academic tradition. Independence is demonstrated through counter-example brand pairs differing on one channel while matched on the others; non-redundancy follows because removing any channel collapses discriminative power for at least one pair. Completeness is shown by reducing five proposed ninth dimensions to combinations of existing channels. The apparent conflict with low-dimensional MDS solutions is resolved via concentration-of-measure mathematics: low-dimensional projections capture most variance while losing the profile-shape information that distinguishes coherence types. Robustness checks on AI-observer data show the cross-model ranking survives every single-dimension removal against a random-re-ranking null; the variance-share decomposition is reported as inconclusive. The taxonomy integrates prior meaning frameworks while satisfying psychometric criteria for theoretical derivation [@borsboom-2003-theoretical-status-latent; @rossiter-2002-coarse-procedure-scale], offering consumer researchers a coordinate system for studying meaning transfer, cultural branding, and perceptual coherence.

**Keywords**: dimensional taxonomy, brand perception, completeness argument, independence proof, multi-dimensional scaling, meaning channels

---

## The Dimension Selection Problem

Every multi-dimensional brand theory must answer a question it would prefer to avoid: why this many dimensions and not some other number? The question is uncomfortable because the answer, in most cases, is that the dimensionality was chosen for convenience, tradition, or the interpretive preferences of the researcher — not derived from first principles.

The disagreement across frameworks is striking. J. Aaker's [-@aaker-1997-dimensions-brand-personality] brand personality scale, developed through factor analysis of 114 personality traits rated across 37 brands, yielded five factors: sincerity, excitement, competence, sophistication, and ruggedness. Keller's [-@keller-1993-conceptualizing-measuring-managing] Customer-Based Brand Equity framework organizes brand knowledge around four hierarchical levels: identity, meaning, response, and relationships. Kapferer's [-@kapferer-2008-new-strategic-brand, 4th ed.] brand identity prism posits six facets: physique, personality, culture, relationship, reflection, and self-image. De Chernatony and McDonald [-@chernatony-2003-creating-powerful-brands] catalog eleven "roles" a brand can play. Meanwhile, the multidimensional scaling tradition, dating from Torgerson [-@torgerson-1952-multidimensional-scaling-i] through Green and Rao [-@green-1972-applied-multidimensional-scaling] and Bijmolt and Wedel [-@bijmolt-1999-comparison-multidimensional-scaling], consistently finds that two to three dimensions suffice to explain most variance in perceptual similarity data.

These are not minor discrepancies. A five-dimensional space has fundamentally different geometric properties than a two-dimensional space or an eleven-dimensional space. The number of possible observer weight profiles, the volume of cohort boundaries, the capacity for brand differentiation, and the information loss under projection all depend critically on dimensionality — as the results in Zharnikov [-@zharnikov-2026-spectral-metamerism-brand-perception-projection] and Zharnikov [-@zharnikov-2026-cohort-boundaries-high-dimensional-perception] make formally explicit. Choosing the wrong dimensionality is not a matter of imprecision; it is a structural error that propagates through every downstream analysis.

Two approaches to justifying dimensionality are available. The first is **empirical discovery**: collect perception data across many potential attributes, then use factor analysis or principal component analysis to determine how many latent factors the data support. This is the approach J. Aaker [-@aaker-1997-dimensions-brand-personality] took for brand personality. Its strength is empirical grounding; its weakness is that the discovered factors depend on the input variables — if no items measuring temporal perception are included in the survey, no temporal factor can emerge. The method discovers structure within the measured space, not the completeness of the measurement itself.

The second approach is **theoretical derivation**: argue from established theory that brand perception must involve exactly $n$ channels of meaning transmission, then verify independence and completeness. This is the approach SBT takes, and this paper formalizes. The strength of theoretical derivation is that it can identify dimensions that surveys miss because no one thought to measure them. Its weakness is that the argument depends on the completeness of the theoretical inventory — the claim that all relevant meaning channels have been enumerated. Sweeney and Soutar [-@sweeney-2001-consumer-perceived-value] provide a related example from the consumer value literature: their PERVAL scale, developed through systematic conceptual analysis followed by scale purification, identified four consumer value dimensions (quality, emotional, price, social) that differ from Aaker's personality factors precisely because the two teams started from different theoretical entry points — one from value theory, one from personality psychology. The dimensionality of the output reflects the dimensionality of the input theoretical lens, not the dimensionality of the underlying construct space. This reinforces SBT's argument that theoretical derivation is necessary alongside, not merely supplementary to, empirical discovery.

This paper provides the formal argument for SBT's eight dimensions. It first enumerates the meaning channels from established academic traditions, then establishes independence via counter-example brands and argues non-redundancy. It next demonstrates completeness by showing that candidate additional dimensions reduce to existing ones, compares SBT's taxonomy with alternative frameworks, and resolves the apparent contradiction with MDS findings. It then discusses limitations and provides an empirical robustness test using R15 cross-cultural LLM data, before concluding.

The contribution is a novel theoretical derivation that integrates psychometric and cross-disciplinary criteria to establish an eight-dimensional brand perception taxonomy — to our knowledge, the first completeness-and-independence argument in the brand theory literature to derive the dimensional count from a cross-disciplinary enumeration of meaning-transmission channels and to verify completeness through a constructive reduction test of candidate additional dimensions, drawing on the spectral framework articulated in [@zharnikov-2026-spectral-brand-theory-computational-framework]. MacInnis [-@macinnis-2011-framework-conceptual-contributions] identifies "explicating" contributions — those that clarify the nature of a construct or establish its boundaries — as among the most durable conceptual advances in marketing; this paper aims for that category. Three numbered contributions follow.

1. **Meaning-channel versus content-domain distinction** — a principled stopping rule derived from cross-disciplinary academic traditions rather than factor analysis, preventing indefinite dimensional inflation as new content domains arise.

2. **Constructive independence-and-non-redundancy proof** via brand-pair witnesses and a reduction test for five candidate ninth dimensions, establishing eight as the minimal complete set rather than an arbitrary count.

3. **Empirical robustness test using AI-observer data** subjecting the framework to drop-one, drop-pair, and augmentation perturbations, showing the cross-model ranking pattern is overdetermined — no single dimension carries it — while reporting explicitly which of the three perturbations answers the question it was posed and which do not.

Whether the dimensions are "correct" in an empirical sense remains a question for factor-analytic studies that this paper's argument motivates but does not replace.

Churchill [-@churchill-1979-paradigm-developing-better] established the paradigm for multi-step scale development in marketing, demonstrating that sound measurement begins with conceptual domain specification before moving to item generation and factor analysis. Subsequent work on multi-dimensional brand equity measurement — exemplified by Netemeyer et al. [-@netemeyer-2004-developing-validating-measures], who developed and validated a four-facet consumer-based brand equity scale through systematic conceptual analysis followed by empirical purification — demonstrated both the power and the limitation of the domain-first approach: scales can be psychometrically rigorous within their specified domain while the domain itself remains theoretically underspecified. Rossiter [-@rossiter-2002-coarse-procedure-scale] extended this logic in his C-OAR-SE procedure, arguing that conceptual analysis should precede — and can supersede — factor-analytic dimension identification in many theoretical contexts; dimensions derived from theory carry their own epistemic warrant and need not await factor-analytic confirmation to be considered valid candidates for empirical investigation. SBT takes a further step that Rossiter's C-OAR-SE does not: verifying domain *completeness* through a constructive reduction test. The C-OAR-SE procedure accepts the researcher's domain specification as given; this paper provides the missing argument for why the brand perception domain contains exactly eight dimensions rather than some other number. The disagreement across existing frameworks reflects what Flake and Fried [-@flake-2020-measurement-schmeasurement-questionable] identify as a questionable measurement practice: dimensionality chosen for convenience, tradition, or the output of factor analysis applied to incomplete item sets, rather than derived from a principled specification of the construct domain. The philosophical warrant for prioritizing theoretical specification before measurement rests on the recognition that factor analysis cannot identify construct domains from within; it can only recover structure placed into the item space by the researcher's prior choices [@borsboom-2003-theoretical-status-latent].

This paper's "why eight?" argument belongs to a methodological tradition of theoretically derived dimensional systems. The PAD (Pleasure-Arousal-Dominance) model of affect [@mehrabian-1974-approach-environmental-psychology] justified three dimensions from environmental psychology theory rather than from factor analysis; Russell's [-@russell-1980-circumplex-model-affect] circumplex model of affect provided a precedent for theoretically derived two-dimensional affective space that preceded and shaped subsequent empirical confirmations. More recently, Ashton and Lee [-@ashton-2007-empirical-theoretical-practical] explicitly argued for the HEXACO model's six personality dimensions — including the theoretically motivated Honesty-Humility factor — on cross-cultural and theoretical grounds before large-scale empirical confirmation was available. Cross-cultural research further demonstrates that theoretically derived dimensions may have varying surface expressions across cultures while the underlying dimensional structure remains stable [@benetmartnez-2008-culture-personality-o] — a challenge that applies to SBT's cultural and temporal channels specifically and that motivates the cross-cultural limitations acknowledged below. R11 follows this tradition: deriving dimensionality from theory is not a departure from scientific rigor but a necessary precursor to the empirical work that the theory motivates.

## Completeness from Meaning-Channel Enumeration

### The Meaning-Channel Principle

The central insight of this paper is that brand perception is mediated by meaning, and meaning is transmitted through discrete channels that have been independently studied across distinct academic traditions, synthesizing the cross-disciplinary survey assembled in [@zharnikov-2026-geometric-approaches-brand-perception-critical]. A "meaning channel" is a pathway through which a brand's emissions are interpreted by an observer to form a component of perception. The claim is not that brands intend to emit on all channels, but that observers inevitably interpret brand emissions through all available meaning-processing systems — just as the human visual system processes all incoming light through three cone types regardless of the light source's intent.

For a meaning channel to qualify as a distinct dimension, it must satisfy three criteria: (a) it must be the primary subject of an established academic tradition with its own foundational literature, core constructs, and empirical methods; (b) it must be relevant to brand perception — that is, brands must emit signals that observers process through this channel; and (c) it must not be reducible to another channel — that is, the constructs and methods of one tradition must not subsume those of another. These three criteria parallel Slaney's [-@slaney-2017-validating-psychological-constructs] requirements for construct domain completeness: a construct is validly specified when its scope is theoretically grounded, empirically relevant, and non-redundant with adjacent constructs. We now enumerate the eight channels that satisfy all three criteria.

### Semiotic: The Sign-System Channel

The academic tradition of semiotics, founded by Peirce [-@peirce-1931-1958-collected-papers] and Saussure [-@saussure-1916-course-general-linguistics] and extended to cultural analysis by Barthes [-@barthes-1957-mythologies], studies how signs — icons, indices, and symbols — convey meaning through systems of difference. The core construct is the sign: a relationship between a signifier (the material form) and a signified (the concept evoked). Meaning arises not from individual signs in isolation but from the system of oppositions and associations in which each sign is embedded.

For brands, the semiotic channel encompasses visual identity, logo design, typography, color palettes, packaging architecture, and the broader "design language" through which a brand communicates its nature. Apple's product design is semiotic emission par excellence: the unibody aluminum, the specific radius of corner curves, the absence of visible screws all function as signs within a system that signifies technological refinement and creative discipline. The semiotic channel is what allows an observer to identify a brand from its visual artifacts alone, without reading the name.

The semiotic channel is distinct from all others because it operates through sign systems — formal structures of signification — rather than through stories (narrative), values (ideological), encounters (experiential), group dynamics (social), price signals (economic), cultural codes (cultural), or temporal associations (temporal). A brand can change its semiotic system while holding all other dimensions constant (a visual rebrand that preserves the same narrative, values, and price point), and conversely, two brands can share semiotic similarities while differing on every other dimension.

### Narrative: The Story-Structure Channel

Narratology, rooted in Propp's [-@propp-1928-1968-morphology-folktale] morphology of folk tales, Campbell's [-@campbell-1949-hero-with-thousand] monomyth, and Bruner's [-@bruner-1991-narrative-construction-reality] argument that narrative is a fundamental mode of cognition, studies how sequential, causally connected events are structured to produce meaning. The core construct is the narrative arc: a protagonist encounters obstacles, undergoes transformation, and arrives at a resolution. Bruner [-@bruner-1991-narrative-construction-reality] argued that narrative is not merely a literary form but a primary mode by which humans organize experience and construct reality.

Every brand has a narrative — a founding story, an origin myth, a trajectory of development — and observers process this narrative through the same cognitive structures they apply to any story. Patagonia's narrative (Yvon Chouinard's climbing-equipment-to-environmental-activism arc) is a classic transformation story. Nike's "Just Do It" narrative positions every customer as the hero of an athletic quest. Tesla's narrative is the disruptive visionary challenging an entrenched industry.

The narrative channel is distinct because it processes sequential, causal structure — not static signs (semiotic), not values (ideological), not sensory encounters (experiential). A brand can have a compelling narrative and an unremarkable visual identity, or vice versa. The Dyson narrative (5,127 prototypes before success) is powerful independently of Dyson's product design, and the product design is distinctive independently of the narrative.

### Ideological: The Value-System Channel

Ideology critique, originating with Marx and formalized by Gramsci [-@gramsci-1971-selections-prison-notebooks], Hall [-@hall-1980-encodingdecoding-s-hall], and in brand theory by Holt [-@holt-2004-how-brands-become], studies how value systems, belief structures, and political-moral positions are embedded in cultural production and consumption. The core construct is the ideological position: a brand's stance on contested values — sustainability, individualism, tradition, progress, equality, meritocracy.

Brands are inevitably ideological because they make choices that imply values. The structure of human values is itself cross-culturally robust: Schwartz [-@schwartz-1992-universals-content-structure] identified ten universal value types — power, achievement, hedonism, stimulation, self-direction, universalism, benevolence, tradition, conformity, and security — organized along two bipolar dimensions, demonstrating that the value domain underlying ideological positioning has a stable cross-cultural architecture. Chick-fil-A's public commitment to traditional family values is an explicit ideological emission. Ben & Jerry's political activism is another. Even brands that attempt ideological neutrality (McDonald's, Coca-Cola) emit a position — the position that consumption should be politically uncomplicated, which is itself an ideological stance.

The ideological channel is distinct from narrative (a brand can tell the same story while holding different values), from social (group membership and value commitment are different constructs — one can share values with a group one does not belong to), and from cultural (culture is broader than ideology — cultural codes include aesthetic traditions, cuisine, humor, and other elements that are not primarily value-laden).

### Experiential: The Lived-Encounter Channel

The experience economy literature, formalized by Pine and Gilmore [-@pine-1998-welcome-experience-economy] and extended to marketing by Schmitt [-@schmitt-1999-experiential-marketing-how], studies how direct sensory and cognitive encounters with products and services generate meaning. Phenomenology, from Husserl through Merleau-Ponty, provides the philosophical foundation: meaning is constituted through lived experience, not merely through abstract representation.

For brands, the experiential channel encompasses the tactile quality of materials, the responsiveness of digital interfaces, the ambiance of physical spaces, the taste of food products, and the emotional texture of service encounters. The Ritz-Carlton experience (anticipatory service, personalized recognition) is experiential emission. The IKEA experience (self-navigation through a showroom labyrinth, flat-pack assembly) is a different experiential emission. Both are luxury-adjacent in different ways, but their experiential signatures are unmistakable and distinct.

A natural objection arises from Brakus, Schmitt, and Zarantonello [-@brakus-2009-brand-experience-what], who developed and validated a Brand Experience Scale with four dimensions — sensory, affective, intellectual, and behavioral. If the experiential channel itself contains four sub-dimensions, should SBT replace its single experiential dimension with four? SBT's response is that dimensions are **meaning channels** (at what bandwidth the signal travels between brand and observer), not perceptual **factors** (how the signal is internally processed by the observer). Brakus et al.'s four sub-dimensions describe different modalities within a single channel — different ways an experiential encounter is processed — not different channels of meaning transmission. Sensory, affective, intellectual, and behavioral are all activated through the same pathway: direct encounter between observer and brand. They are internal differentiations of a single channel, analogous to the way color vision decomposes a single visual channel into red, green, and blue cone responses without constituting three separate channels of visual perception. The SBT experiential dimension captures the total experiential signal strength — the degree to which direct encounter contributes to a brand's perceived meaning — while Brakus et al.'s sub-dimensions describe the internal texture of how that signal is experienced.

The experiential channel is distinct because it processes first-person sensory and emotional data from direct encounters — not representations (semiotic), not stories (narrative), not values (ideological). An observer who has never visited an Apple Store processes Apple through semiotic, narrative, and other channels; the experiential channel activates only upon direct encounter. This asymmetry — the experiential channel requires contact while others can operate at a distance — is itself evidence of independence.

### Social: The Group-Membership Channel

Social identity theory, developed by Tajfel and Turner [-@tajfel-1979-integrative-theory-intergroup] and applied to consumer behavior by Berger and Heath [-@berger-2007-where-consumers-diverge], studies how group membership, social comparison, and status signaling generate meaning. The core construct is social identity: the part of an individual's self-concept derived from membership in social groups, together with the value and emotional significance attached to that membership.

Brands function as social signals. Wearing Supreme signals membership in a particular subcultural group. Driving a Porsche signals economic and taste-based positioning. Using Linux signals technical identity. Berger and Heath [-@berger-2007-where-consumers-diverge] demonstrated experimentally that consumers abandon preferences when those preferences become associated with out-groups — a phenomenon that operates entirely through the social channel, independent of any change in the product's semiotic, narrative, or experiential properties.

The social channel is distinct because it processes inter-personal and inter-group dynamics — who else uses this brand, what does using it say about me, which groups does it affiliate me with or distinguish me from. A parallel mechanism within the social channel is self-congruence: Sirgy [-@sirgy-1982-selfconcept-consumer-behavior] demonstrated that consumers' brand preferences are systematically related to the congruence between brand image and self-concept, a process that operates through social identity comparisons rather than through the group-affiliation dynamics Tajfel and Turner formalized. Self-congruence and group signaling are distinct mechanisms within the same channel — both process information about the brand's social meaning relative to the self — just as sensory and affective sub-processes are distinct within the experiential channel. A brand can change its social meaning without changing its product (when a previously exclusive brand becomes mass-market), and two identical products can carry different social meanings (generic versus branded medication).

### Economic: The Price-Signal Channel

Signaling theory, originating with Spence [-@spence-1973-job-market-signaling] and related to conspicuous consumption [@veblen-1899-theory-leisure-class] and Akerlof's [-@akerlof-1970-market-lemons-quality] market for lemons, studies how price, cost, and economic structure convey information about quality, exclusivity, and value. The core construct is the economic signal: price as information rather than merely as cost. Erdem and Swait [-@erdem-1998-brand-equity-as] applied signaling theory specifically to brand equity, modeling brand credibility as a signal that reduces consumer uncertainty about unobservable quality attributes — a direct theoretical precursor to SBT's economic dimension. Their framework formalizes how brand investment in advertising and consistent quality can constitute credible signals precisely because they are costly, connecting Spence's [-@spence-1973-job-market-signaling] labor-market signaling logic to brand-market dynamics.

Brands emit economic signals through pricing strategy, discount patterns, distribution exclusivity, and the economic structure of the transaction. Costco's Kirkland Signature strategy — high quality at low price, minimal marketing — is an economic signal that communicates "we allocate resources to product quality, not to brand theater." Hermès's refusal to discount, its waiting lists, and its destruction of unsold inventory are economic signals that communicate scarcity and permanence. The information content of these signals is processed through economic reasoning (signaling, inference about quality from price) rather than through narrative, semiotic, or social channels.

The economic channel is distinct because it processes quantitative, transactional information — price points, value propositions, cost structures — through the lens of economic inference. A brand can change its price without changing its visual identity, narrative, or social meaning (though the economic channel change may eventually propagate to other channels). Two brands with identical products and identical narratives but different price points occupy different positions in the economic dimension.

### Cultural: The Taste-Code Channel

Cultural sociology, particularly Bourdieu's [-@bourdieu-1984-distinction-social-critique] theory of cultural capital and distinction, and cultural consumption theory as applied to marketing by McCracken [-@mccracken-1986-culture-consumption-theoretical], studies how taste systems, aesthetic traditions, and cultural codes generate meaning. The core construct is cultural capital: the knowledge, dispositions, and competencies that enable participation in particular cultural practices.

Brands embed themselves in cultural codes. Uniqlo's Japanese minimalism references a specific aesthetic tradition (wabi-sabi, ma) that carries cultural meaning independent of the garments' functional properties. Gucci under Alessandro Michele referenced Renaissance maximalism, queer aesthetics, and literary allusion. These cultural codes are processed by observers with varying levels of cultural capital — an observer fluent in Japanese aesthetics reads Uniqlo differently from one who is not.

The cultural channel is distinct from the ideological channel (culture includes aesthetic traditions, humor, cuisine, and artistic references that are not primarily about values), from the social channel (cultural capital and social identity are different constructs — one can possess cultural capital relevant to a group without being a member), and from the semiotic channel (cultural codes are broader than sign systems — they include tacit knowledge, embodied dispositions, and historically situated taste structures that exceed formal semiotics).

### Temporal: The Heritage-and-Horizon Channel

Temporal psychology, formalized by Zimbardo and Boyd [-@zimbardo-1999-putting-time-perspective] in their time perspective theory and extended to organizational contexts by Shipp, Edwards, and Lambert [-@shipp-2009-conceptualization-measurement-temporal], studies how orientation toward past, present, and future generates meaning. The core construct is temporal focus: the degree to which an entity's identity is anchored in heritage, present experience, or future aspiration.

Brands emit temporal signals. Hermès communicates deep heritage: 187 years of craftsmanship, generational continuity, resistance to trend. Tesla communicates future orientation: the brand's meaning is inseparable from its promise of what transportation will become. Erewhon communicates hyper-present temporality: the brand is about the current moment's wellness zeitgeist, with minimal heritage anchoring and uncertain future trajectory. These temporal signals are processed by observers through psychological mechanisms of nostalgia [@wildschut-2006-nostalgia-content-triggers], future orientation, and temporal discounting.

The temporal channel is distinct because it processes information about a brand's relationship to time — its past, its present stance, and its implied future — through temporal-psychological mechanisms that are independent of the brand's signs (semiotic), stories (narrative), values (ideological), encounters (experiential), social dynamics (social), price signals (economic), or cultural codes (cultural). A brand can change its temporal positioning (pivoting from heritage to innovation) without changing any of these other dimensions, and two brands with identical current offerings can differ dramatically in temporal perception based on their histories and implied trajectories.

### Exhaustiveness of the Enumeration

The eight traditions enumerated above — semiotics, narratology, ideology critique, phenomenology of experience, social identity theory, signaling theory, cultural sociology, and temporal psychology — represent a comprehensive survey of established academic fields studying meaning transmission relevant to brand perception. Each has a lineage extending at least several decades, a dedicated body of foundational literature, distinctive core constructs, and empirical methods that do not reduce to those of the other traditions. The present enumeration covers the traditions most prominently represented in the brand and consumer psychology literatures. Adjacent traditions — acknowledged below and argued to reduce to existing channels by the same logic applied to the candidate ninth dimensions — are noted here so that future critiques can engage them directly; exhaustive coverage of all conceivable traditions is not claimed.

Adjacent traditions merit acknowledgment. Rhetoric, as the study of persuasion and argument, overlaps substantially with the narrative and ideological channels but does not, in our assessment, open a distinct meaning channel of its own. Affect theory studies the pre-cognitive, bodily dimensions of emotional response and could be viewed as a distinct processing layer below the experiential channel; we treat affect as a component of experiential processing rather than a separate dimension, though this choice is contestable. Practice theory shifts attention from beliefs and representations to routinized social action, overlapping with both the social and experiential channels. These traditions are noted here so that future critiques can engage them directly rather than treating the enumeration as unaware of their existence.

The exhaustiveness claim is, of course, the most vulnerable part of the argument. It is defended not by logical deduction but by scholarly inventory: we have surveyed the literatures on meaning, communication, and perception across the humanities, social sciences, and cognitive science, and we find no established tradition studying a meaning channel not already covered by one of the eight. The analysis below subjects this claim to a stress test by examining candidate ninth dimensions.

### From Academic Traditions to Perception Channels

A potential objection deserves direct response: academic disciplines are social constructs — products of institutional history, funding structures, and intellectual politics — not maps of cognitive architecture. The fact that separate university departments study semiotics and narratology does not entail that separate neural modules process signs and stories. This objection is well-taken, and it forces a clarification of the mapping's logic.

The argument is not that separate departments prove separate processing channels. Rather, three weaker but jointly sufficient claims underwrite the mapping. First, these traditions developed independently, studying meaning transmission from different entry points, without systematic cross-pollination at their foundational stages. The fact that scholars working independently, without coordination, converged on distinct objects of study — and that those objects have remained stable across decades of peer review within their respective fields — is evidence that the phenomena being studied are genuinely distinct, not merely carved differently by institutional convention. Second, each tradition has survived replication and critique within its own community. Semiotic analysis of brand artifacts has been productively extended by hundreds of researchers; so has social identity theory applied to consumption. Independent scholarly communities developing distinct methods for studying distinct phenomena constitute converging evidence from multiple epistemic perspectives. Third, even if the underlying neural substrates of semiotic and cultural processing overlap significantly, the phenomenological distinctness of the signals is sufficient for a perception-level taxonomy. A consumer experiencing a price signal ("this costs more than I expected") is undergoing a phenomenologically distinct experience from one reading a cultural code ("this design references a tradition I recognize"). Whether those experiences share neural circuitry is a neuroscientific question; whether they constitute distinct inputs to perception is a phenomenological and behavioral one. SBT is a perception-level theory, and the independence it claims is perception-level independence, not neural independence.

## Independence Proof via Counter-Example Brands

### Independence Criterion

Two dimensions $d_i$ and $d_j$ are **independent** if there exist brands whose spectral profiles differ on $d_i$ while remaining approximately matched on all other dimensions. Formally, dimensions $d_i$ and $d_j$ are independent if there exist brands $A$ and $B$ such that $|s_A(d_i) - s_B(d_i)| \gg 0$ while $|s_A(d_k) - s_B(d_k)| \approx 0$ for all $k \neq i$. A complete independence proof for all $\binom{8}{2} = 28$ dimension pairs would require 28 such examples. We provide a more efficient proof by exhibiting eight counter-example pairs, one per dimension, where each pair demonstrates that the focal dimension varies independently of the other seven.

The examples presented here are illustrative, based on informed judgment about brand positioning rather than on measured observer spectral profiles. Formal independence, in the strict psychometric sense, requires empirical verification through observer-rated profile data — a task deferred to future work. The present examples serve the weaker but still valuable purpose of demonstrating that plausible brand pairs exist for each dimension, establishing independence as empirically credible rather than empirically proven.

### Semiotic Independence: Apple vs. Samsung

Apple and Samsung compete in the same product categories (smartphones, tablets, laptops, wearables), target overlapping demographics, occupy similar price tiers for their flagship products, and both position themselves as technology-forward innovators. Their narratives (visionary founder, underdog-to-dominant-player), ideological stances (technology as empowerment), social functions (tech-tribe membership), economic positions (premium pricing), cultural references (Silicon Valley modernity), and temporal orientations (future-focused with recent heritage) are broadly comparable.

What differs is the semiotic system. Apple's design language — the specific material choices, the particular minimalism, the controlled product silhouettes, the typographic identity — is so distinctive that it constitutes a recognizable sign system independent of any individual product. Samsung's design language, while competent, does not achieve this semiotic autonomy: a Samsung product without its logo is harder to identify than an Apple product without its logo. This difference is primarily semiotic — it operates through sign systems — while the other seven dimensions remain approximately matched.

### Narrative Independence: Patagonia vs. The North Face

Patagonia and The North Face are both premium outdoor apparel brands targeting active, environmentally aware consumers. Their products overlap substantially, their price points are comparable, their retail environments are similar, their semiotic identities (outdoor imagery, earth tones, technical materials) operate in the same register, and their social functions (signaling outdoor-active identity) are nearly identical.

What differs is the narrative. Patagonia's founding story — Yvon Chouinard's evolution from climbing-equipment maker to environmental activist, culminating in donating the entire company to a climate trust — is a transformation narrative of rare power. The North Face's founding story (two hiking enthusiasts opening a retail store in San Francisco) is conventional by comparison. The difference in brand perception between these two brands is driven primarily by narrative, with the other dimensions serving as relatively stable background.

### Ideological Independence: Chick-fil-A vs. Popeyes

Chick-fil-A and Popeyes are both fast-food chains specializing in chicken, with comparable price points, broadly similar experiential profiles (counter-service, casual dining), overlapping social functions (accessible fast food), similar economic signals (value pricing), and comparable cultural positioning (mainstream American fast food). Their semiotic identities differ but are not the primary source of brand differentiation.

What differs is ideology. Chick-fil-A's public stance on traditional family values, Sunday closures as a statement of religious commitment, and corporate philanthropy directed toward specific causes place it in a sharply defined ideological position. Popeyes occupies no comparably charged ideological territory. The 2019 "chicken sandwich wars" revealed that consumers' brand convictions about these two chains were driven primarily by ideological alignment or opposition, not by product differences — the sandwiches, by most accounts, were comparable.

### Experiential Independence: Ritz-Carlton vs. Four Seasons

Ritz-Carlton and Four Seasons are both ultra-luxury hotel brands with similar price points, comparable semiotic identities (classic luxury design language), overlapping narratives (heritage of excellence), aligned ideological positions (luxury as earned reward), equivalent social functions (signaling affluent travel), and similar temporal orientations (established heritage brands).

What differs is the experiential signature. Ritz-Carlton's "Ladies and Gentlemen serving Ladies and Gentlemen" philosophy produces a formal, anticipatory, almost theatrical service experience. Four Seasons' approach is warmer, more intuitive, less scripted. Guests who prefer one over the other are responding primarily to the experiential channel — the felt quality of the encounter — while the other seven dimensions remain closely matched.

### Social Independence: Supreme vs. Carhartt

Supreme and Carhartt share several dimensions: both produce streetwear-adjacent apparel, both have simple semiotic identities (bold logos, minimal design), both have straightforward narratives (authentic origins in specific subcultures), both operate in overlapping cultural registers (urban, utilitarian aesthetics), and both have products at comparable base price points (though Supreme's resale market distorts this).

What differs is the social signal. Supreme is exclusivity culture: limited drops, artificial scarcity, queue-based access that sorts consumers by dedication and insider knowledge. Wearing Supreme signals membership in a hype-aware, fashion-forward tribe. Carhartt signals working-class authenticity, durability values, and a deliberate rejection of fashion artifice. An observer's preference between these brands is driven primarily by which social identity they wish to perform, not by differences in product quality, design, or narrative.

### Economic Independence: Costco vs. Sam's Club

Costco and Sam's Club are both membership-based warehouse retailers with nearly identical business models, similar semiotic environments (industrial-warehouse aesthetics), overlapping narratives (democratizing access to bulk purchasing), comparable social functions (practical, middle-class family provisioning), aligned cultural positions (American suburban pragmatism), and similar temporal orientations (established but not heritage-focused).

What differs is the economic signal. Costco's Kirkland Signature private-label strategy communicates a specific economic proposition: "we have invested in product quality to the point where our store brand rivals or exceeds national brands, and we pass the savings to you." Sam's Club, as a Walmart subsidiary, carries a different economic signal: "we provide low prices through supply-chain scale." The distinction is between economic signals of quality investment versus cost efficiency — both valid, but processed differently through observers' economic-inference systems.

A non-Western parallel: **Xiaomi vs. Huawei**. Both are Chinese technology companies competing in smartphones, smart devices, and ecosystem services, with overlapping social functions (tech-identity signaling), comparable cultural codes (Chinese tech nationalism), similar narratives (domestic champions challenging Western dominance), and aligned ideological positions. What differs is the economic signal. Xiaomi's foundational economic proposition — maximum specifications at minimum price, "price-performance ratio" (*xingjiabi*) as a brand value — communicates that economic democratization of technology is itself the brand's mission. Huawei's economic signal, particularly in its premium lines (Mate and P series), communicates that Chinese technology can command luxury-tier prices by virtue of genuine technical superiority. The price-as-information content is fundamentally different: Xiaomi signals "we sacrifice margin for your benefit," while Huawei signals "we command premium because we have earned it." These distinct economic signals are processed through the same observer cognitive architecture that Spence [-@spence-1973-job-market-signaling] formalized, independent of the other dimensions on which the brands closely converge.

### Cultural Independence: Uniqlo vs. H&M

Uniqlo and H&M are both global fast-fashion retailers with comparable price points, similar economic signals (affordable, accessible fashion), overlapping social functions (everyday wardrobe for broad demographics), broadly similar narratives (democratizing good design), and aligned temporal orientations (contemporary, trend-responsive).

What differs is the cultural code. Uniqlo's design philosophy draws on Japanese minimalism — restraint, precision, the beauty of essentials — referencing a cultural tradition that extends from wabi-sabi aesthetics through Muji's "no-brand" philosophy to Issey Miyake's material innovations. H&M's approach is Swedish trend-following: rapid translation of runway fashion into accessible price points, referencing a Scandinavian democratic-design tradition. An observer with fluency in Japanese aesthetic codes reads Uniqlo through a different cultural lens than an observer without that fluency, and this differential processing occurs on the cultural channel independent of the other seven dimensions.

A second illustration sharpens the point with brands drawn from East Asian markets: **Muji vs. Miniso**. Both are Japanese-origin minimalist lifestyle brands with overlapping product categories, comparable price points, simple semiotic identities (restrained design, muted color palettes), similar social functions (accessible everyday lifestyle signaling), and contemporary temporal orientations. The critical difference is cultural: Muji's minimalism is rooted in the *mottainai* ethic of avoiding waste and finding sufficiency in the essential, referencing a deep Japanese philosophical tradition. Miniso's minimalism is a design aesthetic without the same philosophical heritage — it borrows the visual grammar of Japanese minimalism and applies it within a Chinese fast-retail model that prioritizes novelty and turnover. Observers fluent in Japanese design culture perceive this distinction acutely; observers without that cultural fluency may rate the brands as nearly identical. The cultural channel does the differentiating work.

### Temporal Independence: Hermès vs. Gucci

Hermès and Gucci are both European luxury houses with high semiotic distinctiveness, powerful narratives, strong ideological positions (craftsmanship, creativity), rich experiential signatures, high social-signaling functions, premium economic positioning, and deep cultural embeddedness.

What differs is the temporal signal. Hermès trades on continuity: 187 years of unbroken craft tradition, the same stitching techniques, the same leather sources, a deliberate resistance to temporal disruption. Hermès communicates that time is an ally — that value accrues through persistence. Gucci, particularly under Tom Ford and later Alessandro Michele, trades on temporal reinvention: each creative director dramatically reimagines the brand, making Gucci a vehicle for the current moment's aesthetic sensibility. Gucci communicates that time is a medium for transformation. Both are luxury, but their temporal signals are diametrically opposed, and this opposition is perceived by observers through the temporal channel independently of the brands' other shared properties.

A non-Western illustration reinforces the universality of temporal perception as a meaning channel: **Tata vs. Reliance** (India). Both are Indian conglomerates with strong national identities, comparable economic scale, and high social standing. Their semiotic identities are well established, their narratives are powerful, and their ideological positions are broadly aligned with Indian economic nationalism. What differs is the temporal signal. Tata carries deep heritage — founded in 1868, the brand's identity is inseparable from India's industrial modernization and its founding family's multigenerational stewardship. The temporal signal is one of continuity, patience, and institutional trust built across generations. Reliance, founded by Dhirubhai Ambani in 1966 and dramatically expanded under Mukesh Ambani, carries a temporal signal of rapid transformation and future orientation: the brand's meaning is inseparable from its disruptions (Jio in telecom, JioMart in retail) and its promise of what India's economy will become. Indian observers process these two brands through starkly different temporal lenses despite their many shared properties on other dimensions.

## Non-Redundancy

### Dimensional Non-Redundancy

The independence examples presented earlier establish that each dimension varies independently of the others. Non-redundancy is the complementary claim: each dimension is *necessary* — removing it reduces the framework's discriminative power.

**Proposition 1** (Dimensional Non-Redundancy). *For each dimension $d_i$, $i = 1, \ldots, 8$, there exists a pair of brands $(A_i, B_i)$ that are distinguishable in the 8-dimensional taxonomy but become indistinguishable in the 7-dimensional taxonomy obtained by removing $d_i$.*

*Proof sketch.* For each dimension $d_i$, the counter-example pair from the independence examples serves as $(A_i, B_i)$. By construction, these pairs differ primarily on $d_i$ and are approximately matched on all other dimensions. In the full 8-dimensional space, their Euclidean distance is dominated by the $d_i$ component:

$$\|s_{A_i} - s_{B_i}\|^2 = \sum_{k=1}^{8} (s_{A_i}(d_k) - s_{B_i}(d_k))^2 \approx (s_{A_i}(d_i) - s_{B_i}(d_i))^2$$

Removing dimension $d_i$ eliminates the dominant term, collapsing the distance to approximately zero. The brands become indistinguishable in the reduced space. This proof sketch is conditional on the empirical claim that the witness pairs from the independence examples are approximately matched on non-focal dimensions — a claim this paper does not empirically verify and which constitutes the primary target of future factor-analytic work.

For example, removing the temporal dimension from the taxonomy makes Hermès and Gucci indistinguishable — both are high-semiotic, high-narrative, high-social European luxury houses. The dimension that separates them (heritage continuity versus era reinvention) is precisely the temporal dimension. Without it, the framework cannot explain why observers who value heritage strongly prefer Hermès over Gucci, or why observers who value novelty prefer the reverse. $\square$

*Falsification:* Proposition 1 would be falsified if a large-scale observer-rating study found that, for some dimension $d_i$, no brand pair becomes indistinguishable upon its removal — i.e., if the claimed witness pairs from the independence examples are rated by observers as substantially different on multiple non-focal dimensions, such that removing $d_i$ leaves substantial residual distance. This would indicate that the dimension is not doing discriminative work independently of the others, or that the witness pairs were poorly chosen.

### Minimal Completeness

**Proposition 2** (Minimal Completeness). *No proper subset of the 8 dimensions covers all established meaning-transmission channels relevant to brand perception.*

*Proof.* By the meaning-channel enumeration above, each dimension maps to a distinct academic tradition studying a distinct meaning channel. The mapping is injective: no two dimensions map to the same tradition, and no tradition maps to two dimensions. Removing any dimension $d_i$ therefore leaves the meaning channel studied by tradition $T_i$ uncovered — that is, there exists a class of brand signals (those transmitted through channel $T_i$) that the reduced taxonomy cannot represent.

Concretely: removing the temporal dimension leaves the framework unable to represent heritage, nostalgia, and future orientation as brand perception components. These phenomena are empirically documented [@wildschut-2006-nostalgia-content-triggers; @zimbardo-1999-putting-time-perspective] and are the primary subject of a distinct academic tradition. A 7-dimensional taxonomy without the temporal dimension is therefore incomplete — it fails to cover a meaning channel through which brands demonstrably emit and observers demonstrably perceive. The argument holds, mutatis mutandis, for each of the other seven dimensions. $\square$

*Falsification:* Proposition 2 would be falsified if a brand-perception survey with items designed to measure all eight channels yielded a stable exploratory factor-analytic solution with fewer than eight factors — specifically, if two or more of the eight theoretically derived channels consistently loaded on a single empirical factor across culturally diverse samples. Such a result would indicate that the one-tradition-to-one-channel mapping is not empirically supported and that some channels are perceptually redundant.

## Completeness: The Candidate Ninth Dimension Test

### Proof Strategy

The most rigorous test of completeness is to consider every plausible candidate for a ninth dimension and show that each reduces to a component or combination of the existing eight. If no candidate survives this test, the eight-dimensional taxonomy is complete in the sense that it accounts for all established meaning channels.

We examine five candidates that arise naturally from the branding literature and from critiques of existing taxonomies: aesthetic, functional, ethical, digital, and environmental.

### Aesthetic Dimension

**Candidate**: Brand perception includes an aesthetic dimension — the beauty, elegance, or visual pleasure of brand artifacts — that is not captured by the semiotic dimension.

**Reduction**: Aesthetics, in the context of brand perception, decomposes into two components. The first is the formal structure of visual and material signs — which is precisely the semiotic dimension (Peirce's icon, Barthes's denotation). The second is the culturally situated evaluation of those signs as "beautiful" or "elegant" — which is the cultural dimension (Bourdieu's taste, McCracken's cultural meaning transfer). An observer who judges a brand as "aesthetically superior" is processing semiotic information through a cultural lens. No residual meaning remains once both channels are accounted for.

### Functional Dimension

**Candidate**: Brand perception includes a functional dimension — how well the product actually works — that is distinct from all eight SBT dimensions.

**Reduction**: Functional performance is processed through the experiential channel (direct encounter with product capabilities), the economic channel (quality inference from price and value assessment), and the narrative channel (product performance stories, reliability reputation). "This car accelerates well" is experiential. "At this price, it should accelerate well" is economic. "BMW has always been about driving performance" is narrative. The functional is not a separate meaning channel but a content domain that is processed through multiple existing channels. No academic tradition studies "the functional" as a distinct meaning-transmission mechanism independent of experience, economics, and narrative.

### Ethical Dimension

**Candidate**: Brand perception includes an ethical dimension — judgments about the brand's moral conduct — that is separate from the ideological dimension.

**Reduction**: Ethics and ideology are closely related but, in the context of brand perception, the ethical is a subset of the ideological. When an observer judges a brand as "ethical" or "unethical," they are evaluating the brand's actions against a value system — which is precisely the ideological channel. Gramsci's [-@gramsci-1971-selections-prison-notebooks] analysis of hegemony, Hall's [-@hall-1980-encodingdecoding-s-hall] encoding/decoding model, and Holt's [-@holt-2004-how-brands-become] iconic branding framework all treat ethical evaluation as embedded within ideological processing. The ethical dimension does not open a new meaning channel; it specifies a particular content domain within the ideological channel.

### Digital Dimension

**Candidate**: In the contemporary marketplace, brands have a digital dimension — their presence, behavior, and identity in digital environments — that constitutes a new meaning channel.

**Reduction**: Digital presence is a medium, not a meaning channel. A brand's website design is semiotic (visual sign systems in a digital medium). Its social media narrative is narrative (story structure distributed through digital platforms). Its online community is social (group dynamics mediated by digital infrastructure). Its e-commerce experience is experiential (encounter quality in a digital context) and economic (digital pricing signals). The digital environment changes the delivery mechanism for signals but does not create a new type of meaning. By analogy, the transition from print to television did not create a new perceptual dimension; it changed the medium through which existing dimensions were transmitted.

### Environmental Dimension

**Candidate**: Growing environmental awareness has created a distinct environmental dimension of brand perception — how "green" or "sustainable" a brand is perceived to be.

**Reduction**: Environmental perception decomposes into ideological (the value system that prioritizes environmental responsibility), narrative (the brand's sustainability story — its journey toward environmental stewardship), experiential (the tangible experience of recycled materials or carbon-neutral delivery), and economic (the willingness-to-pay premium for sustainability). Environmental perception is high-salience content that is processed through multiple existing channels, not a new channel. Patagonia scores high on the ideological dimension partly because of its environmental stance, but that stance is processed through the ideological meaning channel — it is a specific value position, not a distinct mode of meaning transmission.

### Synthesis

The distinction between a **meaning channel** (a mode of processing through which signals become meaning) and a **content domain** (a topic area that signals may address) is the critical conceptual move underlying all five reduction arguments above. Meaning channels are the rows — the eight independent transmission pathways; content domains are the columns — the semantic fields a brand might address. Any content domain can be transmitted through multiple channels; no content domain constitutes a channel itself. Figure 1 makes this orthogonality explicit.

```{.mermaid width="58%"}
graph LR
  subgraph Domains ["Content Domains"]
    D1[Aesthetic]
    D2[Functional]
    D3[Ethical]
    D4[Digital]
    D5[Environmental]
  end
  subgraph Channels ["Meaning Channels"]
    C1[Semiotic]
    C2[Narrative]
    C3[Ideological]
    C4[Experiential]
    C5[Social]
    C6[Economic]
    C7[Cultural]
    C8[Temporal]
  end
  D1 --> C1
  D1 --> C7
  D2 --> C4
  D2 --> C6
  D2 --> C2
  D3 --> C3
  D4 --> C1
  D4 --> C2
  D4 --> C5
  D4 --> C4
  D5 --> C3
  D5 --> C2
  D5 --> C4
  D5 --> C6
```

**Figure 1.** Content domains (left) each map to multiple meaning channels (right): the eight channels are independent transmission pathways, and any content domain can be conveyed through several of them. Channels and content domains are orthogonal axes — confusing them is the most common source of dimension-counting errors.

None of the five candidates survives the reduction test, as summarized graphically in Figure 2. Each either decomposes into components of existing dimensions or represents a content domain processed through existing meaning channels rather than a new channel of meaning transmission. Environmentalism is a content domain; ideology is a meaning channel. Digital is a medium; experience is a meaning channel. This distinction is what prevents the dimensional taxonomy from inflating indefinitely — new topics and new media do not create new meaning channels.

The completeness claim is therefore: the eight dimensions of SBT correspond to the eight established meaning-transmission channels relevant to brand perception, and no candidate ninth dimension represents a genuinely new channel rather than a content domain, medium, or combination of existing channels.

**Figure 2.** Decomposition Tree — Candidate Ninth Dimensions Reduce to Combinations of Existing Channels.

```{.mermaid width="78%"}
flowchart LR
  Aesthetic[Aesthetic candidate] --> Sem[Semiotic channel]
  Aesthetic --> Cul[Cultural channel]
  Functional[Functional candidate] --> Exp[Experiential channel]
  Functional --> Eco[Economic channel]
  Functional --> Nar[Narrative channel]
  Ethical[Ethical candidate] --> Ide[Ideological channel]
  Digital[Digital candidate] --> Sem
  Digital --> Nar
  Digital --> Soc[Social channel]
  Digital --> Exp
  Digital --> Eco
  Environmental[Environmental candidate] --> Ide
  Environmental --> Nar
  Environmental --> Exp
  Environmental --> Eco
  Sem --> EightCh[Eight meaning channels]
  Nar --> EightCh
  Ide --> EightCh
  Exp --> EightCh
  Soc --> EightCh
  Eco --> EightCh
  Cul --> EightCh
  Tem[Temporal channel] --> EightCh
```

*Notes*: Each candidate ninth dimension on the left decomposes into one or more of the eight established meaning channels on the right. None constitutes a residual channel after reduction. Aesthetic decomposes into formal sign systems (Semiotic) and culturally situated taste evaluation (Cultural). Functional decomposes into direct-encounter performance assessment (Experiential), price-quality inference (Economic), and reliability stories (Narrative). Ethical reduces to value-system alignment (Ideological). Digital is a medium that re-routes existing channels rather than opening a new one. Environmental is a high-salience content domain processed through multiple existing channels.

## Comparison with Alternative Taxonomies

### Mapping Frameworks onto SBT Dimensions

If SBT's eight dimensions are complete, then every dimension proposed by competing frameworks should map onto one or more SBT dimensions. We test this by constructing explicit mappings for four major frameworks.

**J. Aaker [-@aaker-1997-dimensions-brand-personality] Brand Personality.** J. Aaker's five factors were derived from factor analysis of 114 personality-trait ratings applied to 37 brands [@aaker-1997-dimensions-brand-personality]. It is important to distinguish this work from D. Aaker's [-@aaker-1996-building-strong-brands] brand equity framework, which organizes brand knowledge around functional, emotional, and self-expressive benefits rather than personality dimensions. The mapping to SBT dimensions reveals that Brand Personality captures a narrow slice of the full perception space:

| J. Aaker [-@aaker-1997-dimensions-brand-personality] Factor | Primary SBT Dimension(s) | Rationale |
|---|---|---|
| Sincerity | Narrative + Ideological | Honesty and wholesomeness are value judgments (ideological) conveyed through brand stories (narrative) |
| Excitement | Experiential + Temporal | Daring and spirited are experiential qualities with present-temporal orientation |
| Competence | Experiential + Economic | Reliability and success are inferred from product experience and economic signals |
| Sophistication | Cultural + Semiotic | Upper-class and charming are cultural-capital markers expressed through sign systems |
| Ruggedness | Experiential + Narrative | Outdoorsiness and toughness are experiential qualities embedded in brand mythology |

Notably absent from Brand Personality: the social dimension (group membership, status signaling), the economic dimension as a primary channel (price-as-information), and the temporal dimension as heritage or future orientation. Brand Personality was not designed to capture these channels because its input variables (personality traits) do not include items measuring them.

**Keller [-@keller-1993-conceptualizing-measuring-managing] Customer-Based Brand Equity.** Keller's four-level pyramid is hierarchical rather than dimensional — each level builds on the previous one. The mapping is less direct:

| Keller Level | SBT Dimension(s) | Rationale |
|---|---|---|
| Identity (salience) | Semiotic + Narrative | Brand recognition operates through signs and stored stories |
| Meaning (performance + imagery) | Experiential + Social + Cultural | Performance is experiential; imagery is social and cultural |
| Response (judgments + feelings) | Economic + Ideological | Quality judgments involve economic inference; feelings involve value alignment |
| Relationships (resonance) | Social + Temporal | Loyalty and community are social; attachment deepens temporally |

Keller's framework distributes SBT dimensions across hierarchical levels rather than treating them as parallel channels. This architectural choice means that CBBE cannot represent a brand that is strong on social resonance but weak on experiential performance — the hierarchy requires that lower levels support upper ones. SBT's flat (non-hierarchical) dimensional structure avoids this constraint.

**Kapferer [-@kapferer-2008-new-strategic-brand, 4th ed.] Brand Identity Prism.** Kapferer's six facets map onto SBT dimensions with moderate coverage:

| Kapferer Facet | Primary SBT Dimension(s) | Rationale |
|---|---|---|
| Physique | Semiotic + Experiential | Physical characteristics are signs (semiotic) and encounters (experiential) |
| Personality | Narrative + Social | Brand "character" is conveyed through stories and social behavior |
| Culture | Ideological + Cultural | Kapferer's "culture" blends values (ideological) with cultural codes |
| Relationship | Social + Experiential | The brand-consumer relationship is social and encounter-based |
| Reflection | Social | The "typical user" image is a social-identity construct |
| Self-image | Ideological + Social | How the brand makes the consumer feel about themselves involves values and social identity |

Missing from the Prism: the economic dimension (no facet addresses price-as-signal or economic inference) and the temporal dimension (no facet addresses heritage, nostalgia, or future orientation). Kapferer acknowledges time in his broader writing ("brand DNA," "roots") but does not formalize it as a prism facet.

**De Chernatony and McDonald [-@chernatony-2003-creating-powerful-brands] Brand Roles.** De Chernatony catalogs eleven "roles" a brand plays (logo, instrument, shorthand, risk reducer, identity system, image, value system, personality, relationship, added value, evolving entity). Many of these roles map to the same SBT dimensions:

| Brand Role | Primary SBT Dimension |
|---|---|
| Logo | Semiotic |
| Instrument | Experiential |
| Shorthand | Semiotic + Narrative |
| Risk reducer | Economic |
| Identity system | Semiotic |
| Image | Social + Cultural |
| Value system | Ideological |
| Personality | Narrative + Social |
| Relationship | Social + Experiential |
| Added value | Economic + Experiential |
| Evolving entity | Temporal |

The eleven roles show substantial overlap: logo, shorthand, and identity system all map primarily to the semiotic dimension. The taxonomy is not orthogonal — multiple roles describe different aspects of the same meaning channel. Conversely, the cultural dimension receives no dedicated role, and the temporal dimension appears only as a single entry ("evolving entity") rather than as the rich heritage-nostalgia-future complex that Zimbardo and Boyd [-@zimbardo-1999-putting-time-perspective] and Shipp et al. [-@shipp-2009-conceptualization-measurement-temporal] study.

### Holbrook's [-@holbrook-1999-consumer-value-framework] Consumer Value Typology

A framework not yet addressed deserves direct engagement: Holbrook's [-@holbrook-1999-consumer-value-framework] eight-type consumer value typology. Holbrook identifies eight types of consumer value arranged along three axes (extrinsic-intrinsic, self-oriented--other-oriented, active-reactive): efficiency, play, excellence, aesthetics, status, ethics, esteem, and spirituality. The coincidental match in count — eight value types against eight perception dimensions — invites comparison, but the parallelism is superficial because the frameworks address fundamentally different questions.

Holbrook's typology is a taxonomy of **what consumers seek** — the value categories that motivate consumption and define what makes a product or experience satisfying. SBT's taxonomy is a taxonomy of **how meaning is transmitted** — the channels through which brand signals reach and are processed by observers. A consumer seeking "status" (Holbrook) is articulating a motivational orientation; SBT's social dimension describes the processing channel through which status-relevant signals are received and interpreted, regardless of whether any particular observer is motivated by status. The two frameworks operate at different levels of analysis.

That said, the mappings are illuminating precisely because of the independent derivation. Holbrook's status value maps naturally onto SBT's Social dimension (group membership, status signaling). His aesthetics value maps across SBT's Semiotic and Cultural dimensions (formal sign systems plus culturally situated taste evaluation). Ethics maps to SBT's Ideological dimension (value-system alignment). Efficiency maps to SBT's Economic dimension (value-for-money inference). Holbrook's excellence (product quality) and play (hedonic enjoyment) both map to SBT's Experiential dimension (direct encounter quality). Esteem (social approval from others) maps to SBT's Social dimension. Spirituality (transformative, transcendent value) maps most naturally to SBT's Ideological and Narrative dimensions (values and meaning-making stories).

The shared count of eight is not offered here as evidence, and it is worth saying why rather than leaving it as an implication. The mapping just given is many-to-one in both directions: excellence and play both land on Experiential, esteem and status both on Social, aesthetics divides across Semiotic and Cultural, and spirituality across Ideological and Narrative. Two of SBT's channels — Economic and Temporal — receive one value type or none. Frameworks whose elements correspond many-to-one have no reason to share a cardinality, and their doing so is a coincidence of two independent enumeration decisions rather than a convergence on a structure. Nothing about the arbitrariness of eight is settled by it. What the comparison does establish is the complementarity: Holbrook's typology explains what observers are looking for; SBT's framework explains which channels deliver what they find.

### Sheth, Newman, and Gross [-@sheth-1991-why-we-buy] Theory of Consumption Values

Sheth, Newman, and Gross [-@sheth-1991-why-we-buy] proposed a five-value theory of consumption choice: functional value (utilitarian performance), social value (association with demographic, socioeconomic, or cultural-ethnic groups), emotional value (capacity to arouse feelings or affective states), epistemic value (ability to arouse curiosity, provide novelty, or satisfy a desire for knowledge), and conditional value (utility from a specific situation or set of circumstances). This framework is particularly relevant because it was derived from theory rather than from factor analysis of personality traits, making it structurally closer to SBT's derivation methodology than J. Aaker's [-@aaker-1997-dimensions-brand-personality] empirical approach.

The mapping to SBT dimensions is instructive. Functional value maps primarily to SBT's Experiential and Economic dimensions (performance is assessed through direct encounter and economic inference about quality). Social value maps to SBT's Social dimension (group membership and identity signaling). Emotional value maps across SBT's Experiential and Narrative dimensions (feelings are generated both by direct encounters and by story engagement). Epistemic value — the value of novelty and curiosity satisfaction — maps most naturally to SBT's Narrative and Ideological dimensions (novelty-seeking is activated by departure from familiar stories and by ideological challenge). Conditional value, the context-dependency of brand preference, is not a meaning channel but a moderator — it describes when a channel's signal is weighted more heavily, not what kind of signal it is.

Two observations follow from this mapping. First, Sheth et al.'s five values, like Holbrook's eight types, decompose into components of SBT dimensions rather than constituting independent channels. This is consistent with the completeness claim: a framework derived from motivational theory (what consumers seek) maps naturally onto a framework derived from transmission theory (how meaning reaches consumers). Second, the absence of an epistemic value equivalent in SBT's primary dimensions merits attention. SBT's narrative dimension partially covers epistemic stimulation through story engagement, but novelty-seeking as a brand perception driver is also partially ideological (challenging received opinion) and partially temporal (the novelty of the future versus the familiarity of the past). The epistemic value is not a separate meaning channel; it is a functional demand that is satisfied differentially across several SBT channels.

### Assessment

The mapping exercise reveals a consistent pattern. Alternative frameworks each cover some subset of SBT's eight dimensions while missing others. No alternative covers all eight. Conversely, every dimension proposed by every alternative maps onto at least one SBT dimension — no alternative identifies a meaning channel that SBT misses. This is the empirical signature of completeness: the eight-dimensional taxonomy is a superset of all alternatives.

The alternatives also reveal the cost of under-dimensionality. J. Aaker's [-@aaker-1997-dimensions-brand-personality] five-factor model, for all its empirical grounding, cannot distinguish brands that differ primarily on economic or temporal dimensions. Kapferer's prism, for all its elegance, cannot represent price-as-signal or heritage-as-perception. These are not minor omissions — they are entire meaning channels through which brands demonstrably emit and observers demonstrably perceive, left unrepresented by frameworks with fewer than eight dimensions.

Table 1 consolidates the coverage assessment across all five frameworks surveyed in this section.

**Table 1.** Coverage of the eight SBT meaning channels by major brand-perception frameworks.

| SBT Dimension | Aaker BBE [-@aaker-1997-dimensions-brand-personality] | Keller CBBE [-@keller-1993-conceptualizing-measuring-managing] | Kapferer Prism [-@kapferer-2008-new-strategic-brand] | Brakus EBQ [-@brakus-2009-brand-experience-what] | SBT-only |
|---|---|---|---|---|---|
| Semiotic | ~ | ~ | ~ | ~ | |
| Narrative | ~ | ~ | ~ | ~ | |
| Ideological | ~ | ~ | ~ | — | |
| Experiential | ~ | ~ | ~ | yes | |
| Social | — | ~ | yes | — | |
| Economic | — | ~ | — | — | yes |
| Cultural | ~ | ~ | ~ | — | |
| Temporal | — | ~ | — | — | yes |

*Notes*: yes = explicit construct in framework; ~ = partially captured by adjacent construct; — = no equivalent. Aaker BBE per Aaker [-@aaker-1997-dimensions-brand-personality]; Keller CBBE per Keller [-@keller-1993-conceptualizing-measuring-managing]; Kapferer Identity Prism per Kapferer [-@kapferer-2008-new-strategic-brand]; Brakus Experiential Brand Quality per Brakus, Schmitt, and Zarantonello [-@brakus-2009-brand-experience-what]. Economic and Temporal are SBT-only dimensions with no primary equivalent in any of the four frameworks reviewed.

## Why Two to Three Dimensions Appear Sufficient

### The MDS Dimensionality Puzzle

The multidimensional scaling tradition in marketing, from Torgerson [-@torgerson-1952-multidimensional-scaling-i] through Green and Rao [-@green-1972-applied-multidimensional-scaling] to Bijmolt and Wedel [-@bijmolt-1999-comparison-multidimensional-scaling], has consistently found that two to three dimensions explain most of the variance in perceptual similarity data. If brand perception genuinely involves eight dimensions, why do data-driven methods find so few?

This is the strongest empirical challenge to SBT's eight-dimensional claim, and it deserves a precise answer. The answer involves three components: a mathematical explanation (concentration of measure), an information-theoretic explanation (variance dominance versus information content), and a methodological explanation (input variable selection).

### Concentration of Measure

Zharnikov [-@zharnikov-2026-cohort-boundaries-high-dimensional-perception] proved that on the probability simplex $\Delta^{n-1}$, the concentration of measure phenomenon causes distances between random points to converge as $n$ increases. At $n = 8$, the Euclidean distance contrast ratio $\max_d / \min_d$ is approximately 7.46, against a ratio of order $10^4$ at $n = 2$. The low-dimensional figure is quoted as an order of magnitude rather than a point estimate because the ratio there is dominated by the closest pair and has no stable mean. More directly, at least 52.2% of the volume of $\Delta^7$ lies within a tenth of a cell's volume radius of the boundary of its own cohort region — a majority of the space is "near a boundary" in the geometric sense.

The consequence for dimensionality reduction is that low-dimensional projections of high-dimensional distributions capture a surprisingly large fraction of the total variance. The first two or three principal components of an 8-dimensional distribution may explain 60-70% of variance not because the underlying structure is 2-3 dimensional but because concentration of measure ensures that the variance is unevenly distributed across dimensions. The dominant variance axes absorb most of the signal; the remaining axes carry information that is real but small in variance terms.

### Variance Dominance versus Information Content

The critical distinction is between variance explained and information retained. Zharnikov [-@zharnikov-2026-spectral-metamerism-brand-perception-projection] proved that projecting from $\mathbb{R}^8$ to $\mathbb{R}^1$ retains at most 11.6% of the available information (measured in bits). A 2-3 dimensional projection retains more, but still sacrifices substantial discriminative capacity.

The information that is lost under low-dimensional projection is precisely the information that distinguishes coherence types. In SBT's taxonomy, coherence types (ecosystem, signal, identity, experiential asymmetry, incoherent) are distinguished by the pattern of dimensional scores — the shape of the 8-dimensional profile — not by the profile's magnitude or its position along any single axis. Two brands with different coherence types may project to the same point in 2D while being clearly separated in 8D.

**Proposition 3** (Projection Consistency). *The concentration of measure on $\Delta^7$ [@zharnikov-2026-cohort-boundaries-high-dimensional-perception] predicts that a $k$-dimensional projection of 8-dimensional brand profiles, with $k \leq 3$, will capture the majority of between-brand variance while losing the within-profile shape information that distinguishes coherence types.*

*Illustration.* Let $s_1, \ldots, s_m \in \mathbb{R}^8_+$ be brand spectral profiles. A $k$-dimensional projection $\pi_k: \mathbb{R}^8 \to \mathbb{R}^k$ captures the top $k$ principal components of the profile distribution. By the concentration of measure on high-dimensional distributions, the ratio of the $k$th eigenvalue to the first eigenvalue decays, so the top 2-3 components dominate. However, the coherence type of a profile depends on the relative ordering and spacing of all 8 components — information that resides in the lower-variance components. Specifically, two hypothetical profiles $s_A = (9, 8, 7, 8, 8, 2, 8, 9)$ and $s_B = (7, 7, 7, 7, 7, 7, 7, 7)$ may have similar projections onto the first principal component (both have high total signal) while having radically different coherence types (the first is ecosystem coherence with one suppressed dimension; the second is uniform signal coherence).

At $n = 2$, only 10% of the observer weight space on $\Delta^1$ lies near the partition boundary [@zharnikov-2026-cohort-boundaries-high-dimensional-perception]. At $n = 8$, at least 52.2% does. This means that the 2-dimensional model assigns observers to sharp, well-separated regions — creating an illusion of clean cohort separation — while the 8-dimensional model predicts that most observers are near boundaries between cohorts. The "sufficiency" of two dimensions is an artifact of the low-dimensional space's artificially sharp boundaries, not a property of the underlying perceptual reality.

*Falsification:* Proposition 3 would be falsified if a brand survey with dedicated items for all eight meaning channels yielded a factor structure in which the lower-variance factors carried no incremental discriminative information about brand pairs that the first two or three factors already separated — i.e., if coherence types were fully recoverable from low-dimensional projections without information loss. Such a result would indicate that the concentration-of-measure argument does not apply to the actual distribution of real brand profiles, and that low-dimensional MDS solutions are not systematically losing profile-shape information.

### The Input Variable Problem

MDS operates on similarity judgments or attribute ratings provided by respondents. If the input instrument does not include items measuring temporal perception (heritage, nostalgia, future orientation) or economic signaling (price-quality inference, value perception), these channels cannot appear in the output space. The "two to three dimensions" finding may reflect the dimensionality of the measurement instrument as much as the dimensionality of perception. The same limit appears in hedonic price models: Pauwels and D'Aveni [-@pauwels-2016-formation-evolution-replacement] show that the attribute explaining price can be replaced over time; in their framework the replacement is found among the attributes the analyst has coded, and they list omitted variables that hedonic equations should include. A price-relevant dimension outside the coded set would show up only as a weaker fit of the primary dimension and as unexplained price variance.

This is an empirically testable prediction. If SBT is correct, a survey instrument designed to measure all eight meaning channels — with dedicated items for each — should yield eight factors with non-trivial loadings in exploratory factor analysis, even though the first two or three factors explain most variance. The critical test is not whether 2-3 factors explain "enough" variance (by some threshold) but whether the remaining factors carry discriminative information about coherence types that the first 2-3 miss.

### A Resolution

The apparent contradiction between SBT's eight dimensions and MDS's two to three dissolves once the distinction between the map and the territory is made explicit. MDS produces a **map** — a low-dimensional projection optimized for visual interpretability. SBT describes the **territory** — the full-dimensional space in which brand perception operates. The map's low dimensionality is a feature of the projection, not a property of the territory. Just as a 2D map of Earth is useful for navigation while failing to preserve distances, areas, and angles simultaneously (no 2D projection of a sphere can preserve all three), a 2-3 dimensional perceptual map is useful for visualization while failing to preserve the profile-shape information that distinguishes coherence types, the boundary structure that determines cohort fuzziness, and the dimensional independence that SBT's framework requires.

The key claim is not that MDS is wrong but that it is incomplete. Two to three dimensions suffice for the tasks MDS was designed for (visualizing relative brand positions). Eight dimensions are necessary for the tasks SBT was designed for (specifying brand profiles, distinguishing coherence types, predicting observer-specific perception, and modeling non-ergodic trajectory dynamics). The dimensionality question is not "how many dimensions does brand perception have?" but "how many dimensions does this task require?" — and the answer depends on the task.

## Limitations

Several limitations qualify the arguments presented in this paper.

**The completeness argument is theoretical, not empirical.** The claim that eight meaning channels exhaust the relevant channels for brand perception rests on a scholarly inventory of academic traditions, not on factor analysis of perception data. It is possible that empirical investigation will reveal that some SBT dimensions merge under factor analysis — that semiotic and cultural perception, for example, load on a common factor in survey data — or that additional dimensions emerge from items not anticipated by the current taxonomy. An empirical robustness test below partially addresses this limitation using AI observer data: the cross-model ranking survives aggressive perturbation, holding far closer to baseline than a random re-ranking under every single-dimension and pair removal. It does not establish that all eight dimensions carry distinct information — the variance-share decomposition reported there cannot separate that hypothesis from an exchangeable null, and is stated as inconclusive. A definitive test requires human-subject factor analysis, which remains to be conducted.

**The independence examples are illustrative, not measured.** The counter-example brand pairs presented earlier are selected based on the author's informed judgment about brand positioning, not on observer-rated spectral profiles. It is possible that observers rate these pairs as more similar or more different on non-focal dimensions than the argument assumes. Formal independence requires a large-scale study in which observers rate multiple brands across all eight dimensions, followed by analysis of inter-dimensional correlations. Low correlations would confirm independence; high correlations would suggest that some dimensions should be merged.

**The meaning-channel enumeration assumes Western academic traditions.** The eight traditions cited — semiotics, narratology, ideology critique, phenomenology, social identity theory, signaling theory, cultural sociology, temporal psychology — are products of European and North American intellectual history. Non-Western philosophical traditions may carve the meaning space differently. Chinese aesthetics (the integration of form, meaning, and morality in the concept of yi) might argue for a unified aesthetic-ideological channel rather than separate semiotic and ideological channels. Islamic jurisprudence on commerce (muamalat) integrates economic and ethical reasoning in ways that the Western separation of signaling theory and ideology critique does not. Beyond these structural concerns, empirical research on cross-cultural brand perception demonstrates that the structure of brand meaning dimensions is not fully universal: Aaker, Benet-Martínez, and Garolera [-@aaker-2001-consumption-symbols-as] found that brand personality dimensions in Japan and Spain include culture-specific factors (Peacefulness for Japan; Passion for Spain) absent from the U.S. five-factor solution, illustrating the empirical form that cross-cultural variation in meaning-channel structure could take. Similarly, research on cross-cultural cognition demonstrates that Western and East Asian observers differ systematically in holistic versus analytic processing styles [@nisbett-2001-culture-systems-thought], which may affect how different meaning channels are weighted and integrated in brand perception. A culturally universal version of the completeness argument would need to demonstrate that these alternative traditions and processing styles, while offering different internal structures, ultimately address the same set of meaning channels.

**The temporal dimension is the least established in prior brand theory.** While semiotics, narrative, social identity, and cultural sociology have long histories of application to brand and consumption contexts, the temporal dimension — brand perception as a function of the brand's relationship to time — has received less systematic attention. Zimbardo and Boyd's [-@zimbardo-1999-putting-time-perspective] time perspective theory was developed for individual psychology, not for brand perception. The application to brands (heritage, nostalgia, future orientation) is theoretically motivated but empirically underdeveloped relative to the other seven dimensions. A rapidly growing empirical literature on vintage and pre-owned consumption is, however, beginning to close this gap, establishing that observers reliably perceive and assign value to a product's relationship to the past. Vintage has been operationalized as a measurable composite of moderate age, iconicity, and scarcity [@hoff-2026-defining-understanding-vintage]; perceived "consumer pastness" has been shown to raise perceptions of scarcity and purchase intention beyond those for new or second-hand equivalents [@schibik-2022-what-makes-product]; vintage consumption has been demonstrated to forge psychological connections among past, present, and future and to buffer threats to meaning [@sarialabi-2017-stitching-time-vintage]; the purchase of vintage goods is empirically distinguished from ordinary second-hand purchase by nostalgia proneness and the search for uniqueness rather than by frugality [@cervellon-2012-something-old-something]; and pre-owned luxury possessions acquire authenticity and symbolic value precisely from their accumulated histories [@turunen-2015-preloved-luxury-identifying]. This emerging evidence establishes the temporal channel as a genuine, measurable axis of consumer perception rather than a purely theoretical postulate. What it does not yet supply is a brand-level, SBT-specific validation: these findings concern the perception of an object's relationship to the past within particular consumption domains, not a factor-analytic demonstration that temporal perception operates as one of eight orthogonal channels across brands in general. In this respect the temporal dimension is directly analogous to the Honesty-Humility factor in the HEXACO personality model [@ashton-2007-empirical-theoretical-practical]: a theoretically motivated dimension with converging domain evidence that nonetheless preceded large-scale factorial confirmation of its place in the overall structure, having been justified on cross-cultural theoretical grounds beforehand. It remains possible that future work will find temporal perception to be most pronounced for specific brands (those with strong heritage or strong future orientation) rather than operating uniformly as a universal channel that all brands emit on and all observers process through.

**Individual SBT dimensions may themselves be internally multi-dimensional.** Brakus et al. [-@brakus-2009-brand-experience-what] demonstrated that brand experience — the construct SBT captures in its experiential dimension — can be decomposed into four internally distinct sub-dimensions (sensory, affective, intellectual, behavioral). If other SBT dimensions are similarly decomposable, the total number of perceptual factors could exceed eight. SBT's response is that its dimensions are **meaning channels** rather than unitary perceptual factors: each channel describes a mode of meaning transmission between brand and observer, not a unitary psychological construct that must be internally homogeneous. Sub-dimensions of experience describe different modalities within the same channel, not different channels. However, this distinction — between channel-level and factor-level analysis — requires empirical validation. If a large-scale survey produces a solution with more than eight stable factors (for example, if sensory and affective experiential items load on separate factors), the channel-versus-factor distinction must be defended on grounds beyond its theoretical elegance.

**The redundancy test is constructive, not exhaustive.** Proposition 1 shows that for each dimension, a brand pair exists that becomes indistinguishable upon removal. This is a constructive proof — it exhibits witnesses — but does not quantify the frequency or severity of information loss across the full space of possible brand pairs. A quantitative version would require computing the expected information loss (in the sense of Zharnikov, [-@zharnikov-2026-spectral-metamerism-brand-perception-projection]) from removing each dimension across a representative sample of real brand profiles.

**Future work.** The definitive test of SBT's dimensional taxonomy is a large-scale consumer survey measuring brand perception across all eight dimensions for 20 or more brands, followed by exploratory factor analysis. Schmitt [-@schmitt-2012-consumer-psychology-brands] calls for multi-dimensional brand models that integrate empirical constructs into a coherent consumer-psychology framework; SBT's eight-channel taxonomy is designed to provide the theoretical foundation such integration requires. If the analysis recovers eight factors with non-trivial loadings — and if the factors correspond to the eight theoretically derived dimensions — the completeness-and-independence argument receives strong empirical support. If fewer factors emerge, the taxonomy should be revised. This empirical program is the natural successor to the theoretical argument presented here. An important methodological consideration for such a study is the predictive validity of dimensional scores: Khamitov, Wang, and Thomson [-@khamitov-2019-how-well-do], in a meta-analysis of 174 studies on consumer-brand relationships, found that relationship quality predicts brand loyalty robustly across measurement approaches and brand categories. A test of SBT's dimensional validity would benefit from examining whether observer spectral profile scores predict relationship quality and loyalty outcomes as effectively as existing single-construct relationship measures — an ambitious but tractable validation strategy.

## Empirical Robustness Test

The preceding sections establish the eight-dimension taxonomy through theoretical argument: completeness from meaning-channel enumeration, independence via counter-example brand pairs, non-redundancy through constructive proof, and resolution of the MDS dimensionality paradox. This section complements the theoretical argument with an empirical robustness test, using data from the R15 cross-cultural LLM experiment [@zharnikov-2026-dimensional-collapse-ai-mediated-search].

*Research questions.* Three questions operationalize the completeness-and-independence argument empirically:

- **RQ1 (Robustness to reduction):** Does reducing the dimensional space from eight to seven or six dimensions alter the cross-model ranking pattern produced by the Dimensional Collapse Index?
- **RQ2 (Redundancy of expansion):** Does expanding the dimensional space from eight to ten dimensions add discriminative power to the cross-model ranking pattern?
- **RQ3 (Variance contribution):** Does each of the eight dimensions carry non-trivial cross-model variance, or do some dimensions contribute negligible information to inter-model differentiation?

These research questions were specified after the R15 data were collected and are therefore exploratory rather than confirmatory; results should be interpreted as illustrative support for the theoretical argument rather than as pre-registered hypothesis tests. If the eight-dimension framework is the minimal complete set, we expect: (a) robust but not perfect ranking preservation under dimension removal, with the most disruption from removing DCI-component dimensions; (b) no additional discriminative power from dimension expansion; and (c) non-trivial variance contribution from all eight dimensions.

*Data.* The analysis uses R15 Run 5 weight profiles: 22 large language models from 7 training traditions, each providing 8-dimensional weight allocations (summing to 100 points) for 8 cross-cultural brand pairs, with 3 repetitions per pair per model. Total observations: 11,298 API calls. Model-level profiles are computed as the mean weight vector across all brand pairs and repetitions. The Dimensional Collapse Index (DCI) is computed as $(w_{\text{Economic}} + w_{\text{Semiotic}}) / w_{\text{total}}$, capturing the concentration of weight toward the two dimensions that R15 identified as systematically over-weighted. Baseline mean 8D DCI across 22 models: .356 (SD = .029, range [.290, .402]), exceeding the uniform baseline of .250 by .106 (confirming the dimensional collapse documented in Zharnikov, [-@zharnikov-2026-dimensional-collapse-ai-mediated-search]).

*Experiment 1: Dimension reduction (8D to 7D).* Each of the eight dimensions was removed in turn, producing eight 7-dimensional variants. For each variant, the remaining weights were renormalized to sum to 100, DCI was recomputed for each model, and rank stability was measured against the 8D baseline using three metrics: Spearman rho (rank-order preservation), cosine similarity of the 22-element DCI vector (magnitude-sensitive), and mean absolute rank displacement (interpretable effect size in rank positions).

**Table 2.** DCI Ranking Stability Under Single-Dimension Removal (N = 22 Models).

| Dropped dimension | Spearman rho | p | Cosine | Mean rank displacement | Mean DCI delta |
|---|---|---|---|---|---|
| Economic | .720 | < .001 | .994 | 3.55 | -.174 |
| Semiotic | .737 | < .001 | .998 | 3.36 | -.108 |
| Ideological | .943 | < .001 | .9997 | 1.45 | +.035 |
| Cultural | .951 | < .001 | .9997 | 1.27 | +.029 |
| Narrative | .952 | < .001 | .9998 | 1.27 | +.040 |
| Experiential | .973 | < .001 | .9997 | 1.09 | +.080 |
| Temporal | .974 | < .001 | .9999 | 1.00 | +.036 |
| Social | .979 | < .001 | .9999 | .91 | +.041 |

*Notes*: Sorted by cosine similarity (ascending = most disruptive). $\text{DCI} = (w_{\text{Economic}} + w_{\text{Semiotic}}) / \text{total}$. Spearman rho and p computed across 22 model-level mean DCI values. Cosine similarity computed between the 22-element DCI vectors of baseline and reduced variants. Mean rank displacement is the absolute number of rank positions shifted, averaged across all 22 models.

Before reading Table 2, two properties of these statistics need stating, because they set what the numbers can and cannot show.

The cosine cannot miss. The DCI vectors compared are 22 positive numbers with mean .356 and SD .029, and for positive vectors of low relative dispersion the cosine is pinned near 1 whatever the relationship between them. Concretely: two **independent** 22-vectors drawn with DCI's own mean and SD have expected cosine $m^2/(m^2+s^2) = .993$, and exceed .994 in 45% of 200,000 simulated draws. A drop-one cosine of .994 is therefore the value unrelated vectors give, not evidence of preserved structure, and the cosine column is reported descriptively rather than as a test. The same reasoning applies to the drop-pair floor of .993.

The mean absolute rank displacement does discriminate, and it is the column to read. Under a uniformly random re-ranking of 22 models the expected displacement is $(n^2-1)/(3n) = 7.32$, with a 95% interval of $[5.27, 9.27]$ across 100,000 draws. Every observed drop-one displacement falls far below that interval: the most disruptive single removal, Economic at 3.55, has $p < .001$ against the random-re-ranking null, and even the most disruptive computable pair removal (5.00, Table 3) has $p = .014$. The reference distribution depends only on the number of models, so no fitting is involved.

A third property is structural rather than statistical. DCI is $(w_{\text{Economic}} + w_{\text{Semiotic}})/\text{total}$, so six of the eight dimensions appear in the index only through its denominator. Removing one of those six can change DCI only by renormalization, which is why their displacements cluster near 1 and their cosines near .9997; the asymmetry between the two numerator dimensions and the other six is built into the metric before any model is queried.

Three findings address RQ1. First, no single dimension is indispensable: every drop-one removal leaves the ranking far closer to baseline than a random re-ranking would ($p < .001$ in all eight cases), and all Spearman rhos are significant at $p < .001$. Second, the DCI-component dimensions dominate disruption: removing Economic (rho = .720, displacement = 3.55 positions) or Semiotic (rho = .737, displacement = 3.36) causes substantially more disruption than removing any non-DCI dimension (all rho > .94, all displacements < 1.5). Because DCI is defined as $(w_{\text{Economic}} + w_{\text{Semiotic}}) / \text{total}$, removing any non-numerator dimension mechanically increases DCI while removing a numerator dimension decreases it; this structural asymmetry must be borne in mind when interpreting Table 2 results. Tables 4 and 5 are metric-agnostic and provide additional evidence of each dimension's independent contribution. The important finding from Table 2 is that even removing a numerator component leaves the ranking well inside the random-re-ranking null (displacement 3.55 against a null median of 7.32), indicating the ranking pattern is overdetermined by the remaining dimensions. Third, the six non-DCI dimensions displace ranks by no more than 1.5 positions when removed individually, so their individual contributions to DCI ranking are marginal — as the denominator-only structure noted above predicts, and as a consequence of the index's definition rather than a discovery about those dimensions. It does not imply they carry no information (see Table 4 below).

**Figure 3.** Robustness Trajectory — DCI Ranking Stability Under Dimension Removal.

```{.mermaid width="100%"}
flowchart LR
  B["8D baseline<br/>disp 0.00"] --> E["Economic<br/>3.55"]
  E --> S["Semiotic<br/>3.36"]
  S --> I["Ideological<br/>1.45"]
  I --> C["Cultural<br/>1.27"]
  C --> N["Narrative<br/>1.27"]
  N --> X["Experiential<br/>1.09"]
  X --> T["Temporal<br/>1.00"]
  T --> O["Social<br/>.91"]
  O --> F["6D floor<br/>5.00"]
```

*Notes*: Single-dimension drops ordered left to right from most to least disruptive; each node shows the dropped dimension and its mean rank displacement (full per-drop metrics, including cosine similarity, are in Table 2). The trajectory traces how DCI ranking stability degrades as the most informative dimensions are removed first. The steepest single-dimension drop is Economic (a DCI numerator component); all six non-DCI dimensions cluster at displacements near 1.0. The final node represents the most disruptive computable two-dimension removal (Ideological + Economic) from Experiment 2, marking the empirical robustness floor at six dimensions. Rank disp. = mean absolute rank displacement across 22 models.

*Experiment 2: Dimension reduction (8D to 6D).* All 28 pairwise dimension combinations were removed, producing 28 six-dimensional variants. The Semiotic + Economic pair produces undefined DCI (both numerator components removed; $\text{DCI} = 0/\text{total}$ for all models), confirming that both components are structurally necessary for the collapse metric.

**Table 3.** Most and Least Disruptive Dimension-Pair Removals (N = 27 Computable Pairs, 22 Models).

| Dropped pair | Spearman rho | Cosine | Mean rank displacement |
|---|---|---|---|
| *Most disruptive* | | | |
| Ideological + Economic | .513 | .994 | 5.00 |
| Narrative + Economic | .655 | .993 | 4.09 |
| Economic + Cultural | .673 | .994 | 3.91 |
| Semiotic + Cultural | .616 | .997 | 4.55 |
| Social + Economic | .717 | .994 | 4.00 |
| *Most stable* | | | |
| Narrative + Social | .960 | .9998 | 1.09 |
| Experiential + Cultural | .958 | .9997 | 1.45 |
| Social + Temporal | .949 | .9997 | 1.55 |
| Ideological + Temporal | .948 | .9996 | 1.27 |
| Narrative + Experiential | .939 | .9996 | 1.55 |

*Notes*: Semiotic + Economic pair excluded (DCI undefined). Summary across 27 computable pairs: Spearman rho range [.513, .960], mean = .819; cosine range [.993, .9998], mean = .998. All cosines above .993.

Even at six dimensions, the ranking pattern remains highly stable. The lowest computable rho (.513, Ideological + Economic) reflects the removal of a DCI component plus the highest-variance non-DCI dimension. The most disruptive non-trivial removals all include either Economic or Semiotic. Removing any pair of soft dimensions preserves rho above .89, and the largest displacement over all 27 computable pairs (5.00) still falls below the random-re-ranking reference of 7.32; the accompanying cosines above .999 are again at the level unrelated vectors reach and are not read as evidence. The DCI ranking is structurally anchored by the hard-soft dimension boundary.

*Experiment 3: Dimension expansion (8D to 10D).* Experiential was split into Functional and Hedonic sub-dimensions, and Economic into Price and Accessibility, using noise-perturbed 50/50 splits to simulate a ten-dimension taxonomy. For each model and each splittable dimension independently, a split ratio was drawn from a Gaussian centered at .50 with SD = .10 of the split (i.e., `split_ratio = 0.5 + N(0, 0.1)`), then clipped to `[0.20, 0.80]`. The two new sub-dimensions received `weight * split_ratio` and `weight * (1 - split_ratio)` respectively, preserving the original total weight. The procedure is deterministic given the fixed random seed (`SEED = 42`) declared in the companion script (Companion Computation Script subsection below). DCI was recomputed using the two Economic sub-dimensions in the numerator.

Result: Spearman rho = .9997 (p < .001), cosine = 1.000, mean rank displacement = .09.

That result is an algebraic identity, and reporting it as a finding would overstate it. The split preserves each parent dimension's total weight, so the denominator of DCI is unchanged; and both Economic halves are returned to the DCI numerator, so the numerator is unchanged as well. Every model's DCI is therefore the same number before and after the augmentation — verified to machine precision on a simulated 22-model panel, with a maximum absolute difference of $5.6 \times 10^{-17}$. No configuration of the split ratios, and no draw of the perturbation noise, could have produced any other outcome. The residual departure of rho from exactly 1.000 is a tie-handling artifact of the rank transform, not a change in any DCI value.

What Experiment 3 therefore establishes is that the augmentation code preserves weight, which is a worthwhile check on the implementation and is how it should be read. It does not address RQ2 as posed. Answering that question requires a genuinely new dimension carrying information absent from the eight — not a subdivision, which by construction re-partitions information already present — and no such dimension is tested here. RQ2 is accordingly recorded as unanswered rather than answered in the negative.

*Variance decomposition.* To address RQ3, the cross-model variance of each dimension was computed across the 22 model-level mean weight profiles.

**Table 4.** Cross-Model Variance by Dimension (N = 22 Models).

| Dimension | Mean weight | SD | Variance | % of total variance |
|---|---|---|---|---|
| Economic | 21.23 | 2.59 | 6.415 | 18.7% |
| Cultural | 7.56 | 2.50 | 5.943 | 17.3% |
| Ideological | 8.97 | 2.45 | 5.732 | 16.7% |
| Semiotic | 14.41 | 2.36 | 5.295 | 15.4% |
| Experiential | 18.30 | 2.03 | 3.927 | 11.4% |
| Narrative | 10.12 | 1.82 | 3.160 | 9.2% |
| Social | 10.33 | 1.46 | 2.040 | 5.9% |
| Temporal | 9.08 | 1.39 | 1.841 | 5.4% |

*Notes*: Variance computed across 22 model-level mean weight profiles. Total cross-model variance = 34.35. Percentages are shares of total. Weight units are points allocated out of 100 per model per observation; variance computed across 22 model-level mean weight profiles in weight-point units. Percentages do not sum to 100% due to rounding.

The share column cannot answer RQ3 on its own, and the reason is arithmetic. The eight percentages are shares of their own sum, so they necessarily total 100% and average 12.5%; a set of shares "all between 5% and 19%, none below 5.4%" is therefore not a finding about the dimensions but a statement that none of the eight is extreme relative to the other seven. To see whether the observed spread means anything, it has to be compared against what equally informative dimensions would produce. Simulating an exchangeable reference null — 22 models, eight dimensions of equal true variance, 100,000 draws — gives a median max/min share ratio of 2.40 with a 95% interval of $[1.55, 4.39]$, and a median spread between largest and smallest share of 10.6 percentage points. The observed ratio of 3.46 sits inside that interval ($p = .105$) and the observed spread of 13.3 points likewise ($p = .209$). The observed minimum share of 5.4% is, if anything, slightly below what the null typically produces ($p = .067$ in the lower tail).

RQ3 is therefore recorded as **not answered** by this decomposition rather than answered in the affirmative. The shares are consistent with all eight dimensions carrying comparable cross-model variance, and equally consistent with none of them carrying distinctive information; the statistic does not separate the two. A test that would separate them needs the raw per-model profile matrix and a within-model label permutation, which is left to the companion script at its next revision. What follows below does not depend on the share magnitudes. The six non-DCI dimensions (Cultural, Ideological, Narrative, Social, Experiential, Temporal — those not in the DCI numerator) collectively account for 49.2% of total cross-model variance. The dimensions that matter least for DCI ranking stability (Cultural 17.3%, Ideological 16.7%) carry the highest variance after Economic. Models agree on suppressing soft dimensions uniformly (the R15 H4 finding), but they disagree on *how much* to suppress Cultural and Ideological specifically. This variance does not appear in DCI because DCI aggregates only Economic and Semiotic — but it represents genuine inter-model perceptual heterogeneity that a reduced-dimension framework would lose.

*Profile shape stability.* As a supplementary analysis, mean pairwise cosine similarity of full spectral profiles (not just DCI) was computed across all 231 model pairs under each 7D variant.

**Table 5.** Mean Pairwise Profile Cosine Under Dimension Removal (N = 22 Models, 231 Pairs).

| Dropped dimension | 8D cosine | 7D cosine | Delta |
|---|---|---|---|
| Economic | .976 | .972 | -.004 |
| Experiential | .976 | .972 | -.004 |
| Social | .976 | .976 | .000 |
| Temporal | .976 | .976 | .000 |
| Narrative | .976 | .977 | +.001 |
| Semiotic | .976 | .977 | +.001 |
| Ideological | .976 | .980 | +.004 |
| Cultural | .976 | .980 | +.004 |

*Notes*: Baseline 8D cosine (.976) matches R15's reported cross-model convergence. Removing Ideological or Cultural increases mean pairwise cosine; removing Economic or Experiential decreases it.

Removing Ideological or Cultural *increases* mean pairwise cosine (from .976 to .980), revealing these dimensions as the primary sources of inter-model disagreement. Models agree most on Economic and Experiential weight assignments; removing this shared signal slightly reduces overall agreement. This analysis complements the variance decomposition: Cultural and Ideological contribute the most to *differentiating* models from each other (Table 4), while Economic and Experiential contribute the most to *aligning* models with each other (Table 5). A six-dimension framework omitting any two dimensions would therefore lose either differentiation power or alignment signal.

*Summary.* One of the three experiments answers its research question; the other two answer a narrower one than they were posed, and the summary says which is which. **RQ1** is answered: the DCI ranking is robust to dimension reduction, with every drop-one removal and every computable pair removal leaving rank displacement well below the random-re-ranking reference of 7.32 ($p < .001$ for all eight single drops; $p = .014$ for the worst pair), while each removal still sacrifices some information. The cosine floors of .994 and .993 are reported for completeness but carry no weight, being the values unrelated positive vectors of this dispersion already reach. **RQ2** is not answered: the ten-dimension expansion leaves DCI invariant as a matter of arithmetic, so the experiment functions as a check that the augmentation preserves weight, and a genuinely orthogonal dimension would be needed to test whether a richer taxonomy resolves more. **RQ3** is not answered either: the variance shares are shares of their own sum, and their observed dispersion is what eight exchangeable dimensions produce at this sample size.

What the three experiments do jointly support is narrower than a resolution limit and worth stating in its own terms: the cross-model DCI ranking is anchored by the hard-soft boundary, it is not an artifact of any single dimension, and the soft dimensions that matter least to it are the ones on which the models most disagree. The claim that eight is the resolution limit — that fewer sacrifices variance and more introduces redundancy — remains a conjecture motivated by the theoretical argument above rather than a result of these experiments, and the human-subject factor study named in the limitations is what would settle it.

*Companion Computation Script.* The full analysis in this section is reproducible from a single script. The analysis script `gap5_dimension_robustness.py` and the complete structured results `gap5_dimension_robustness_results.json` are archived at <https://github.com/spectralbranding/sbt-papers/tree/main/r11-dimension-justification/robustness-analysis>. The script uses fixed random seed `SEED = 42` (set via `np.random.seed(42)` immediately before the Experiment 3 augmentation step) so the noise-perturbed 50/50 splits in the 10D expansion are deterministic. With Python 3.12 and the `numpy` and `scipy` packages installed, the script reproduces Tables 2-5 of this section by running:

```
uv run --with numpy,scipy python gap5_dimension_robustness.py
```

The source data are R15 Run 5 weight profiles archived as the dataset of record on HuggingFace at <https://doi.org/10.57967/hf/8284>. Two of the 24 models in the full R15 panel are absent from Run 5; the script silently skips models with insufficient observations (`len(common) < 3` for any brand-pair-level statistics), so the analysis runs over the 22 models for which Run 5 data are complete. The DCI baseline mean (.356), the dimension-drop cosines and Spearman rhos in Table 2, the dimension-pair statistics in Table 3, the augmented-10D rho (.9997), the variance decomposition in Table 4, and the profile-cosine values in Table 5 are all produced in a single deterministic run. A standalone methodology template documenting the DCI formula, the 22-vs-24 model exclusion logic, and the dimension-volatility ranking is available at <https://github.com/spectralbranding/sbt-papers/tree/main/r11-dimension-justification/code/dimension_volatility.py>; this template is self-contained and runs without the R15 source data, printing the published Table 4 values as reference output.

The three reference nulls introduced in this section are separate from that pipeline and are deliberately data-free, so that they can be checked without the source profiles. The random-re-ranking reference for mean absolute rank displacement is closed-form, $(n^2-1)/(3n) = 7.32$ at $n = 22$, with its interval obtained from 100,000 uniform permutations at seed 42. The cosine reference is the analytic expectation $m^2/(m^2+s^2) = .993$ for two independent positive vectors carrying DCI's own mean and standard deviation, confirmed over 200,000 simulated pairs. The exchangeable variance-share reference draws 22 observations on eight dimensions of equal variance, 100,000 times, and reports the resulting distribution of the max/min share ratio. The within-model label permutation that would test RQ3 directly needs the raw per-model profile matrix and is owed to the analysis script at its next revision; it is not reported here.

## Conclusion

The eight meaning channels identified here — semiotic, narrative, ideological, experiential, social, economic, cultural, and temporal — represent the minimal complete set of pathways through which brands transmit and consumers construct meaning. By deriving dimensionality from the independent scholarly traditions that have studied these pathways, the framework achieves a theoretical warrant that purely factor-analytic approaches cannot supply. It simultaneously explains why competing taxonomies disagree (each samples a different subset of channels) and why MDS routinely recovers only two or three dimensions (concentration of measure ensures that low-dimensional projections capture most variance while discarding profile-shape information critical to coherence types).

Theoretically, the taxonomy advances consumer research by offering a common language for phenomena previously studied in isolation: cultural meaning transfer [@mccracken-1986-culture-consumption-theoretical], iconic branding [@holt-2004-how-brands-become], experiential marketing [@schmitt-1999-experiential-marketing-how], and temporal aspects of brand heritage. It predicts, for example, that brands attempting ideological repositioning without narrative support will suffer coherence failure, and that temporal repositioning (heritage-to-innovation pivots) will be most disruptive for consumers high in nostalgia proneness. These predictions are now testable.

Practically, the framework enables new forms of brand tracking that capture not only overall equity but the specific channels driving it. Managers can diagnose whether a brand's weakness lies in semiotic clarity, experiential delivery, or cultural resonance — distinctions obscured by unidimensional or low-dimensional instruments. For global brands, the taxonomy highlights channels likely to vary cross-culturally (cultural, temporal, ideological) versus those expected to be more universal (semiotic, economic).

The argument proceeds in five steps. First, eight established academic traditions are enumerated — semiotics, narratology, ideology critique, phenomenology of experience, social identity theory, signaling theory, cultural sociology, and temporal psychology — each studying a distinct meaning-transmission channel relevant to brand perception. Second, dimensional independence is established by exhibiting, for each dimension, a pair of brands that differs primarily on that dimension while remaining approximately matched on the remaining seven. Third, non-redundancy and minimal completeness are demonstrated: five candidate ninth dimensions — aesthetic, functional, ethical, digital, and environmental — each reduce to components or combinations of existing dimensions rather than representing new meaning channels. Fourth, the apparent contradiction between SBT's eight dimensions and the two to three dimensions found by MDS is resolved: low-dimensional projections capture most variance (as concentration of measure predicts) while losing the profile-shape information that distinguishes coherence types. Fifth, an empirical robustness test using R15 cross-cultural LLM experiment data (22 models, 11,298 API calls) shows that every single-dimension removal, and every computable pair removal, leaves the cross-model DCI ranking far closer to baseline than a random re-ranking of the same 22 models would; the accompanying variance-share decomposition is reported as inconclusive, and the ten-dimension augmentation as the weight-preservation check it is.

Limitations remain. The current argument is primarily theoretical: while individual channels such as the temporal dimension now draw on converging domain-specific empirical evidence, large-scale human factor-analytic studies are still required to test whether the eight channels emerge as stable factors and whether they predict consumer outcomes beyond existing scales [@khamitov-2019-how-well-do]. The brand-pair illustrations, while illustrative, must be replaced by measured spectral profiles. Non-Western meaning systems may suggest alternative carvings that future work should incorporate.

Nevertheless, by providing an exhaustive, non-redundant, and psychometrically defensible taxonomy, this paper supplies the conceptual foundation long missing from brand perception research. The eight channels do not merely describe how brands differ; they explain why meaning itself is irreducibly multi-dimensional. Consumer researchers now have both the map and the theoretical justification for exploring the full territory of brand meaning.

## Data Availability

The empirical robustness analysis reported above is fully reproducible. The analysis script (`gap5_dimension_robustness.py`) and complete structured results (`gap5_dimension_robustness_results.json`) are archived at https://github.com/spectralbranding/sbt-papers/tree/main/r11-dimension-justification/robustness-analysis. The source data (R15 Run 5 weight profiles, 22 models, 11,298 API calls) are archived as the dataset of record on HuggingFace at https://doi.org/10.57967/hf/8284.

## Acknowledgments

AI assistants (Claude Opus 4.8, Grok 4.20, Gemini 2.5 Pro) were used for initial literature search, for software development — implementing and running the companion computation script that reproduces the paper's reported numerical and simulation results — and for editorial refinement; all theoretical claims, propositions, and interpretations are the author's sole responsibility.

## Author Contributions (CRediT)

Dmitry Zharnikov: Conceptualization, Data curation, Formal analysis, Investigation, Methodology, Project administration, Software, Validation, Writing — original draft, Writing — review and editing.

## References

::: {#refs}
:::
