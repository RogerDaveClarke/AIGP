# Chapter 11: Identifying and Managing AI Risks

- **Reading date:** 12/20/26
- **Source edition:** AI Governance: From Strategy to Execution (IAPP)
- **Status:** In Progress

## Summary
There are several risk taxonomies with each having distinct features, sharing commonalities, and serving different purposes. Specific to this chapter is the academic based MSI Risk Taxonomy which categorizes risks across the following domains: Discrimination and toxicity, Privacy and security, Misinformation, Malicious actors, Human-computer interaction, Socioeconomic and environmental harms, System safety and failures and limitations. On broader note, we also need to consider Power Centralization and unfair distribution of benefits, Increased inequality and decline in employment quality, Economic and cultural devaluation of human effort, Competitive dynamics and Governance failures. There is no one size fits all taxonomy for enterprises, and, unlike the EU AI Act, where an organization's obligations are dictated strictly by the statutory risk tier of its use case, the MIT framework allows organizations to be flexible focusing on:

 - Technical Risks
    - Model behavior failures
    - Data quality failures
    - Infrastructure failures (misconfiguration, insecure APIs, weak identity or IAM controls
    - Evaluation failures (testing metrics or conditions don't reflect real-world operational enviroment)
 - Systemic and organizational
    -  Accountability, operational, dependency and usage
 - Ethical and societal
 	- Fairness and bias, Transparency and explainability and privacy
  

  

## Key Terminology
 - **Concept Drift** the relationship between inputs and outputs changes over time.
 - **Data Drift** the distribution of input data changes.
 - **Model Overfitting** happens when a model becomes overly complex or trains too long, causing it to memorize noise rather than capture true underlying relationships. This leads to low training error but high test error, indicating poor generalization
 - **Model Brittleness** A “brittle” model is one that performs well in controlled, training conditions but fails or degrades sharply when exposed to even minor variations in real‑world data. This can happen because the model has overfit to the training dataset and lacks the ability to generalize to new, evolving conditions
 - **Social-technical** In AI governance and risk management, a sociotechnical approach evaluates how an AI model's technical design interacts with real-world users, workflows, cultural norms, and institutional incentives.

## Principal Learnings & Reflections

## Practical Implications

## Relevant Exam Objectives

## Self-Assessment & Next Review Date

## Master AI Risk Governance Crosswalk: MIT × NIST AI RMF × EU AI Act
The MIT, EU, and NIST AI risk taxonomies all aim to categorize and mitigate AI harms, they serve fundamentally different functions: MIT is an academic empirical catalog of what can go wrong, the EU AI Act is a binding legal framework based on regulatory severity, and NIST AI RMF is a voluntary engineering standard focused on operational trustworthiness.


### Core Overlaps (Where They Align)
Despite different structures, all three frameworks converge on five foundational risk pillars:

 - Fairness & Bias: MIT (Discrimination & Toxicity), EU (High-Risk data governance & non-discrimination), and NIST (Fair – with harmful bias managed, including systemic, statistical, and human-cognitive biases).
 - Safety, Robustness & Cybersecurity: MIT (AI System Safety, Failures & Limitations and Privacy & Security), EU (High-Risk accuracy/robustness/cybersecurity & GPAI systemic risk red-teaming), and NIST (Valid & Reliable, Safe, and Secure & Resilient).
 - Transparency & Explainability: MIT (Misinformation & Human-Computer Interaction provenance), EU (Limited Risk Art. 50 disclosures & High-Risk Art. 13 transparency), and NIST (Accountable & Transparent and Explainable & Interpretable).
 - Human Agency & Oversight: MIT (Human-Computer Interaction: over-reliance and loss of agency), EU (High-Risk Art. 14 human oversight & Art. 5 manipulation bans), and NIST (Human-AI configurations and cognitive bias mitigation).
 - Privacy & Data Protection: MIT (Privacy compromise & sensitive data leakage), EU (Biometric bans & GDPR-aligned data governance), and NIST (Privacy-Enhanced).


### Key Differences (Where They Diverge)
 - Unit of Analysis (Use Case vs. Hazard vs. Lifecycle):
    - EU classifies the application context (e.g., an AI used in HR is High Risk; the exact same model used for spam filtering is Minimal Risk).
	- MIT classifies the underlying hazard mechanism regardless of industry, separating how a risk happens (Causal: Human vs. AI, Intentional vs. Unintentional, Pre- vs. Post-deployment) from where it lands (Domain).
	- NIST evaluates system properties across the development lifecycle—treating trustworthiness as a balancing act of trade-offs (e.g., increasing privacy may reduce predictive accuracy).
 - Macro-Societal & Existential Risks:
   - MIT explicitly tracks broad systemic harms that fall outside standard enterprise or product compliance, including Socioeconomic & Environmental Harms (job displacement, cultural devaluation, data center carbon footprint), Competitive Dynamics ("AI race" corner-cutting), and  - Loss of Control / Dangerous Capabilities.
   - EU addresses frontier existential threats narrowly through its GPAI with Systemic Risk tier (models >10²⁵ FLOPs), while largely omitting labor displacement or environmental compute limits from its core prohibitions.
   - NIST keeps its core taxonomy tightly scoped to organizational and socio-technical system risk, leaving macroeconomic labor or competitive race dynamics outside its 7 core characteristics.
 - Causal Attribution (Intent & Malicious Actors):
   - MIT dedicates an entire domain to Malicious Actors & Misuse (cyberweapons, scams, disinformation at scale) and explicitly tags every risk by Intentionality.
   - NIST addresses malicious abuse primarily through a defensive security lens (Secure & Resilient against adversarial attacks or data poisoning).
   - EU focuses on prohibiting harmful deployments by providers/deployers rather than modeling third-party threat actor intent (except in systemic risk evaluations for frontier models).
 
 This governance crosswalk maps the **7 domains of the MIT AI Risk Repository** to the core trustworthy characteristics and functions of **NIST AI RMF 1.0**, alongside the binding legal articles of the **EU AI Act** (including the 2026 Digital Omnibus amendments).

| MIT Domain & Subdomains | NIST AI RMF 1.0 (Characteristics & Core Functions) | EU AI Act (Articles & Legal Obligations) |
| :--- | :--- | :--- |
| **1. Discrimination & Toxicity**<br>• 1.1 Unfair discrimination & misrepresentation<br>• 1.2 Exposure to toxic content<br>• 1.3 Unequal performance across groups | **Characteristic:** *Fair – with Harmful Bias Managed*<br>• **MAP 2.3:** Identify scientific integrity and TEVV considerations for bias.<br>• **MEASURE 2.11:** Evaluate fairness, bias, and disparate group performance.<br>• **MANAGE 2.2:** Mitigate identified bias and toxic output risks. | • **Art. 5(1)(c), (f), (g) & Omnibus CSAM/NCII bans:** Prohibits discriminatory social scoring, biometric categorization of sensitive traits, and non-consensual intimate imagery/CSAM.<br>• **Art. 10 (Data Governance):** Mandates bias examination and mitigation in training/validation datasets for High-Risk AI.<br>• **Art. 53 & 55:** GPAI copyright/content policies and systemic risk mitigation for harmful/toxic generation. |
| **2. Privacy & Security**<br>• 2.1 Compromise of privacy (memorization, leakage, inference)<br>• 2.2 AI system security vulnerabilities & attacks | **Characteristics:** *Privacy-Enhanced* & *Secure and Resilient*<br>• **MEASURE 2.7:** Evaluate system security and resilience against adversarial attacks/exfiltration.<br>• **MEASURE 2.10:** Assess privacy risks, PII leakage, and data minimization.<br>• **MANAGE 4.1:** Maintain post-deployment monitoring and incident response. | • **Art. 5(1)(e):** Bans untargeted scraping of facial images for biometric databases.<br>• **Art. 10(5):** Strict safeguards for processing special-category personal data for bias detection.<br>• **Art. 15 (Accuracy, Robustness & Cybersecurity):** Requires resilience against data poisoning, model evasion, and unauthorized access for High-Risk systems.<br>• **Art. 55(1)(d):** Mandates strict cybersecurity protection for Systemic-Risk GPAI models. |
| **3. Misinformation**<br>• 3.1 False or misleading information (hallucinations)<br>• 3.2 Pollution of information ecosystem & loss of consensus reality | **Characteristics:** *Valid and Reliable* & *Accountable and Transparent*<br>• **MEASURE 2.5:** Validate operational reliability, accuracy, and hallucination rates.<br>• **MEASURE 2.8:** Ensure transparency and provenance disclosure to end users.<br>• **NIST AI 600-1 (GenAI Profile):** Specifically addresses confabulation and information integrity. | • **Art. 13 (Transparency & Information):** Requires High-Risk providers to document accuracy metrics and known system limitations.<br>• **Art. 15:** Mandates appropriate accuracy levels for High-Risk outputs.<br>• **Art. 50 (Transparency Obligations):** Requires machine-readable watermarking/labeling of AI-generated text, audio, image, and video content. |
| **4. Malicious Actors & Misuse**<br>• 4.1 Disinformation, surveillance & influence at scale<br>• 4.2 Cyberattacks, weapon development & mass harm (CBRN)<br>• 4.3 Fraud, scams & targeted manipulation | **Characteristic:** *Secure and Resilient*<br>• **GOVERN 1.1 & 1.2:** Align acceptable-use policies with legal/regulatory risk tolerances.<br>• **MAP 5.1:** Assess likelihood and magnitude of malicious third-party misuse.<br>• **MEASURE 2.7:** Conduct red-teaming and adversarial robustness testing. | • **Art. 5(1)(a), (b), (h):** Bans subliminal manipulation, exploitation of vulnerabilities, and unauthorized real-time public biometric surveillance.<br>• **Art. 55(1)(a)-(c):** Requires frontier GPAI providers to perform adversarial red-teaming, mitigate systemic risks (CBRN, cyber offense), and report serious incidents to the EU AI Office. |
| **5. Human-Computer Interaction (HCI)**<br>• 5.1 Over-reliance & unsafe use (automation bias)<br>• 5.2 Loss of human agency & autonomy | **Characteristics:** *Explainable and Interpretable* & *Accountable and Transparent*<br>• **MAP 3.5:** Define human oversight roles, responsibilities, and operator competencies.<br>• **MEASURE 2.8 & 2.9:** Verify user-facing transparency and contextual interpretability of outputs.<br>• **Section 5.3:** Measure human-AI configuration metrics and cognitive bias risks. | • **Art. 4 (AI Literacy):** Requires organizations to ensure staff operating AI have sufficient technical and risk literacy.<br>• **Art. 14 (Human Oversight):** Mandates UI/system controls enabling humans to interpret outputs, resist automation bias, and override/stop High-Risk systems.<br>• **Art. 50(1):** Mandates explicit disclosure when users interact with a conversational AI/chatbot. |
| **6. Socioeconomic & Environmental**<br>• 6.1 Power centralization & unfair distribution of benefits<br>• 6.2 Increased inequality & labor displacement<br>• 6.3 Environmental harm (compute energy/water)<br>• 6.4 Governance failure & regulatory arbitrage | **Characteristic:** *Accountable and Transparent*<br>• **GOVERN 4.1 & 4.2:** Foster organizational risk culture and broad stakeholder engagement.<br>• **MAP 1.5 & 5.2:** Evaluate broader societal, organizational, and downstream impacts.<br>• *(Note: Macroeconomic labor and environmental impacts sit largely outside NIST's core operational metrics).* | • **Art. 27 (Fundamental Rights Impact Assessment - FRIA):** Requires certain High-Risk deployers to assess systemic impacts on affected populations.<br>• **Art. 53(1)(a) & Annex XI:** Requires GPAI technical documentation to disclose computational resources and energy consumption used for training.<br>• **Art. 95:** Encourages voluntary Codes of Conduct addressing environmental sustainability and accessibility. |
| **7. AI System Safety, Failures & Limitations**<br>• 7.1 AI possessing dangerous capabilities<br>• 7.2 Lack of capability or robustness<br>• 7.3 Lack of transparency or interpretability<br>• 7.4 AI welfare & moral patienthood<br>• 7.5 Multi-agent risks & loss of control | **Characteristics:** *Safe* & *Valid and Reliable*<br>• **MEASURE 2.5 & 2.6:** Test performance under out-of-distribution conditions and verify fail-safe boundaries.<br>• **MANAGE 2.4:** Establish decommissioning, rollback, and kill-switch mechanisms for out-of-spec behavior.<br>• **MANAGE 4.2:** Track continuous performance drift and post-market anomalies. | • **Art. 9 (Risk Management System):** Requires continuous lifecycle risk identification, testing, and mitigation for High-Risk AI.<br>• **Art. 11 & 12 (Documentation & Logging):** Mandates automatic event logging and traceability across the system lifecycle.<br>• **Art. 15 & Art. 55:** Enforces fail-safe accuracy/robustness for High-Risk AI and existential/loss-of-control safeguards for Systemic-Risk GPAI. |

---

### Operationalizing This Crosswalk
* **Use MIT for Discovery (MAP):** Pull from MIT's 24 subdomains during threat modeling and brainstorming to ensure your risk register captures edge-case failure modes (such as multi-agent collusion or sycophancy).
* **Use NIST for Engineering Controls (MEASURE & MANAGE):** Translate identified hazards into concrete testing protocols, telemetry thresholds, and human-AI interface safeguards using NIST's subcategories.
* **Use the EU AI Act for Compliance Gating (GOVERN):** Filter mapped use cases against Articles 5, 6, 50, and 51–55 to identify requirements for formal conformity assessments, statutory documentation, and compliance deadlines (such as the **August 2, 2026** Article 50 transparency rules and the **December 2, 2027** Annex III High-Risk deadline).
