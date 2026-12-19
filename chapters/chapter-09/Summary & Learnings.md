# Chapter 9: Best Practices for Designing AI

- **Reading date:** 12/17
- **Source edition:** AI Governance: From Strategy to Execution (IAPP)
- **Status:** In Progress

## Summary
The design phase of an AI system provides, which is pre-development, a critical opportunity to apply governance principles that will positively influence early decisions, constrain later activities, potentially save costs down the road and provide a number of advantages such as **Accountability at the outset**, **Align AI system objectives with org. risk tolerance** and **Traceability and defensibility**. There are four core activities:

### System Proposal
This phase has two stages problem definition and use case definition. The Problem definition defines why an organization us considering the use of an AI system, aligns stakeholders and needs a well framed problem statement clearly explaining the gap between the current and expected state, evaluates multiple paths or tools for solving the problem and, if use of AI is the optimum solution, describes how that fits into workflows and, where human judgement will be required. The use cases define how the system will operate including a description which provides a high-level overview including what it will do and how it will work, state the intended uses, who may use, for what purpose and from where, how the system may be used beyond its intended purpose, foreseeable misuse and restricted uses. The categories enable the designers to translate needs into scenarios for evaluation. 

### System Analysis
The focus is on examining the potential consequences (intend uses versus benefits or harms to stakeholders) of decisions made during the design phase and what mitigations can be put in place. There are two phases Impact Assessment and Legal Review. 
The  Impact Assessment begins with the system description, purpose and use cases which forms a baseline examining categories such as the stakeholders who may or may not be impacted, potential benefits and harms (positive and negative to each stakeholder group including Fairness, privacy and security, health safety and psychological well-being and societal/environmental effects), technical integrity, transparency and human oversight. Organizations should create a single governance entry point for all AI system proposals ensuring consistent intake, evaluation criteria to identify risks, decision making and documentation process. This is critical to ensure normalized accountability, strengthen institutional learning and support proportional governance creating a reliable mechanism for differentiating treatment based on risk and context. The timing of assessments can be challenging, two early on the system proposal does not provide sufficient information, too late and the proposal may have already entered implementation. The in the latter, case an assessment may result in findings that cause rework and additional costs. Assessments should be considered living documents which are subject to re-review when a system accounts for new use cases, deploys to different geographies, add new functionalities or capabilities, uses new data sets and encounters unanticipated outcomes or misuse. 

The Legal Review 

### Control Framework
This framework creates the mechanisms to mitigate identified risks to achieve the goals of prevention, detection and response (mitigate). Controls have both a functional role (what the control is meant to accomplish) and the implementation layer which is where the control operates (within the system or organization).  Prevention are controls built into the system to reduce harm including input validation, response constraints, architectural separation of components and RBAC. Detection identifies risk as they emerge enabling investigation and containment and needs to include traceability, monitoring and automated early warning indicators. Response limits harm once a risk has occurred and needs to include human escalation pathways and model/configuration rollbacks. The Implementation Layer determines where a control resides with three options Technical Controls which are part of system or its infrastructure, Procedural which manifest in workflows and human processes, and finally Governance, which is at the organizational oversight level with formal risk acceptance and documented approval. Organizations should use a holistic approach based on: Mapping each risk to one or more controls (prevent, detect and response), triage risks, balance adequacy with feasibility, document residual risk and assign clear ownership.

### Development Readiness
This phase is a pre-cursor to training and is comprised of Requirements Gathering, Success Criteria, Architecture Design, Model Strategy, Data Strategy, Human Oversight, Contestability and Documentation.

- Requirements create the link between the conceptual and practical implementation translating the system's defined purpose into operational context and specific requirements. These determine the capabilities the system is intended to provide. Requirements span functional (intended behavior) and non-functional (performance or legal).
- Success criteria are risk adjusted and define what adequate performance looks like and should include accuracy thresholds, error tolerances, operational performance (latency, etc.), robustness and safety (thresholds for harmful output).
- Architectural Design defines how the system is structured, component relationships, integration points, data flows, logging, safeguard placement and should include how inputs are validation processed, outputs filtered and generated, where safeguards and embedded, how fallback and sail safe mechanisms will operate, logging and monitoring are implemented, how components can be updated, isolated or replaced and how the system integrates with the orgs. systems.
- Model Strategy decisions around built internally, fine tune existing or purchase 3rd-party including performance expectations, error sensitivity, data availability and quality, explainability levels, regulatory expectations, 3p dependencies and control of model behaviour and updates.
- Data Strategy what data is required, why, what's available, permitted uses, provenance expectations, access control and senstive data obligations.
- Human Oversight which decisions require review, reviewer authority and expertise, high risk escalation pathways, override mechanisms, documentation and training support.
- Contestability is the ability of a person to question or seek an explanation for an output and, should include access mechanisms (how to submit a challenge), human review authority (who intervenes and their authoring to override or reverse a decision) and explanation capacity (can the system provide sufficient information to support a review).
- Documentation provides visibility throughout the lifecycle and includes requirements, success criteria, risks mapped to controls, architecture diagrams, model strategy rationales, data strategy parameters, oversight expectations and pathways, assumptions, constraints, open questions, residual risk and acceptance criteria.  

## Key Terminology
 - **Refusal**: A response in which the model declines to generate content because it fails safety, legal or policy constraints.
 - **Document residual risk**: map each risk to its control, explain the rational, describe any residual exposure and state the next reassessment date.
   
## Principal Learnings & Reflections

## Practical Implications

## Relevant Exam Objectives

## Self-Assessment & Next Review Date
