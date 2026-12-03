# Chapter 6: How Existing Laws Intersect with AI

- **Reading date:** 12/2/2026
- **Source edition:** AI Governance: From Strategy to Execution (IAPP)
- **Status:** Completed

## Summary
There is a wide range of existing laws that be applied to AI such as Copyright, Patent, Privacy, Anti-Discrimination, Consumer Production, Competition and Product Liability. These were formulated long before the wide-spread use of AI with the result that their application to this new domain can be very technically complex. AI, unlike physical or deterministic products, is statistical and non-deterministic in nature, is comprised of numerous data sources, layers and actions, any one of which or, some combination of, could be the root cause of harm. In some cases, the existing laws can be directly applied to AI scenarios whilst in others, the complexity and opacity of AI makes apply existing doctrines exceptionally challenging. Even the existing definitions of a what constitutes a product or liability require reconsideration. There are two examples of legal frameworks that can be applied to AI and these are the GDPR and the EU Product Liability Directive.

### Product Liability
Product Liability laws are premised on tangile personal goods where the definition of a product is usually self-evident. Assessing what constitutes a defect is relatively simple and, responsibility, at least from a design, manufacturing and supply chain perspective can be reasonably established. It's worth noting that, the definition of software as a product varies greatly across both different states and international jurisdictions.

In this traditional paradigm product labiality law recognizes three types of defects at the point sale.
 - Manufacturing (Deviates from its specification)
 - Design (Meets the specification but is still unreasonabily dangerous)
 - Failure to warn (a foreseeable risk could have been avoided or mitigated through instrutions or notifications)

These doctrines, whilst still very much applicable to physical goods, become very challenging when applied to AI due to the difficulty isolating the precise source. For example:
 -  A defect could arise from flawed training, fine tuning, deployment controls, the lack of monitoring or risk detection and management policies.
 -  Harm could emanate from based model training, design choices, downstream integration, fine-tuning, deployment, operational misuse or lack of oversight.
 -  Responsibility is difficult to establish given the diffuse inputs and stages that breathe life into a useable AI solution.

The EU Product Liability Directive [PLD] (2024/2853) establishes covers physical/software products an AI systems using a broader concept of a defect:
 -  A product is defective if it fails to provide a reasonable level of safety that a person is entitled to expect taking into account characteristics such as a product's learning capacity, interconnectivity, autonomy or cybersecurity and, safety is assessed from availabilty in the marketplace and throughout its entire lifecycle.
 - Liability includes operators such as developers, deployers, integrators, importers and online platforms.

**Liability** is analyzed using two legal theories: strict and negligence with the key distinction being fault. 
- Strict: a claimant must prove they suffered damage or injury due to a product being defective and establish a causal link between both. In an AI context, it's not always clear why the system failed, where the fault lies, which actors made specific decisions and what evidence constitutes the source of the defect. The PLD addressed this eases the burden of proof using rebuttable presumptions where the existence of a defect maybe inferred where the product does comply with mandatory safety requirements, the claimant shows a causal link between defect and damage, but, full proof is technically difficult to establish, a product malfunction under normal conditions suggests the existance of a defect.
- Negligence: A claimant must prove they exercised reasonable care. AI complicates this because the probabilistic nature means that it's difficult to determine if the harm is from a design flaw, statistical anomaly, user input or some combination of these. Additionally models adapt over time and foreseeability into how they will function in the future is difficult to assess.

**Duty to warn** a product is deemed defective when reasonably foreseeable risks could be reduced or avoided through warning or instructions available at the point of sale or post-sale. These make sense in the context of a traditional product where risks can be anticipated but, for an AI system, communication risks and limitations of complex LLM will be difficult for a user to interpret.

**Notions of Harm, Damages and Remedies**

### Competition
Competition law focuses on agreements that limit competition, abuse of market power by dominate players and avoiding excessive concentration through mergers and acquisitions. Specific to AI, the focus is on preventing tech incumbents from monopolizing foundational AI inputs and stopping algorithms from autonomously colluding on prices.

**Structural & Market Power**
Prevent a small number of dominant tech firms from locking up the generative AI ecosystem.
 - Control of key inputs and preventing bottlenecks in specialized compute (GPUs), cloud infrastructure, proprietary training data, and top engineering talent.
 - Strategic partnerships and "acqui-hires." Multi-billion-dollar investments and cloud-compute deals between tech giants and AI startups can function as de facto mergers that evade traditional antitrust review
 - Tying and self-preferencing. Dominant digital platforms face scrutiny over bundling their own AI assistants into existing software suites or favoring their own AI models in search and cloud marketplaces
 - Data scraping and market foreclosure. Content publishers are raising antitrust questions alongside copyright claims, arguing that AI scrapers extract value and drain web traffic without compensation, threatening the survival of independent content markets

**Algorithmic Collusion & Pricing Risks**
Using AI tools to set prices or make business decisions creates major compliance risks under traditional anti-cartel laws
 - Shared pricing algorithms (Hub-and-Spoke). When competing businesses use the same third-party AI pricing software—which relies on pooled, non-public competitor data to recommend prices—regulators treat this as illegal price-fixing (seen in major enforcement actions like the RealPage litigation).
 - Autonomous collusion ("Ghost Cartels"). Self-learning pricing algorithms can independently discover that matching a competitor's high prices maximizes profits, leading to tacit price coordination without human executives ever communicating.
 - Personalized pricing and steering. Firms with strong market positions risk violating abuse-of-dominance rules if they use AI to engage in exploitative dynamic pricing or subtly steer consumers away from rival offerings
 - Delegating pricing decisions to an AI system does not eliminate competition risk.
 - Such AI systems should not become a conduit for competitor coordination or improper information exchange. 

**Global Regulatory Enforcement**
 - United States. The Federal Trade Commission (FTC) and Department of Justice (DOJ) have issued joint statements warning against AI monopolies, published reports on cloud-AI partnerships, and aggressively prosecuted algorithmic price-fixing in housing and hospitality.
 - European Union & UK. The European Commission and the UK's Competition and Markets Authority (CMA) apply both traditional antitrust rules (Articles 101 and 102 TFEU) and newer digital gatekeeper laws (like the EU Digital Markets Act) to audit AI foundation model partnerships and prevent market tipping.


## Key Terminology

## Principal Learnings & Reflections

## Practical Implications

## Relevant Exam Objectives

## Self-Assessment & Next Review Date
