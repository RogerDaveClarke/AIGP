# Chapter 10: Best Practices for Training AI

- **Reading date:** 12/19/2026
- **Source edition:** AI Governance: From Strategy to Execution (IAPP)
- **Status:** In Progress

## Summary
A model can only learn from what it has been shown and its capabilities correlate with what it's been shown. To ensure good governance is applied at this phase in the development lifecycle, are organization needs apply the below framework of questions:

### Data Strategy
Prior to data collection, an organization needs to determine what data is needed, what the sources are and if it can be used as intended. When determining what data is needed, consider if data is relevant to the specific model and its intended purpose, representants real-world conditions the model will operate in, is diverse enough to cover the range of groups and edges case required, is sufficient in volume and up to date for the chosen domain. There are many potential sources but typically these come from internet data, curated open sets, licensed 3rd party, human generated for this specific model, proprietary and synthetic. The key question to answer regarding if the data can be used as intended: is its use legal? An organization has an obligation to ensure its not exposed to litigation, through copyright infringement, privacy violation or breach of contracts. Many datasets come with specific conditions and, before an organization utilizes them, the following needs to be considered: publicly available data is a not a free-for-all to use and often has specific licensing conditions, websites and platforms either restrict or prohibit the use of their content for AI training, organizational policies and contractual obligations limit the use of proprietary data and personal or sensitive data requires a lawful use basis based on a privacy assessment with accompanying obligations and restrictions.

### Data Preparation
Preparation of data should focus on collection and processing, quality assessments and, splitting and traceability. Ingestion of data into the pipeline should apply specific preparation practices such as deidentification, deduplication and parse the data into a machine-readable format and applying filtering to remove harmful, unsafe or low value data keeping in mind that all choices here reflects a judgement about what a model should or should not learn and the consequences for the models' behavior. Filtering typically includes removing violence, abuse, self-harm, illegal activity, child sexual abuse material, chemical, biological, radiological, nuclear, personal information and spam. All choices should be fully documented. The result data should be subject to a quality assessment using the following dimensions:  Usability (data is in a usable format), Precision (data is sufficiently granular), Timeliness (no lag time updates and accessibility), Accuracy (reflects the real-world), No-duplication, Availability (available when needed), Validity (conforms to business rules), Consistency (conforms to its definition) and Completeness (data fields within the file complete). Prior to training, the datasets should be split 70% for training, 15% for validation and 15% for final validation with each set being proportionally balanced in terms of key topics, groups or other variables. To avoid overfitting, model training needs to be strictly limited to the 70% and protected from contamination. Ideally sets would use version numbering for traceability which requires detailing provenance and lineage records which answers the question of what information was collected and used. To safeguard the data, detailed records of data provenance and lineage need to be kept including dataset versioning, automated change tracking, records of metadata capture for each processing step, timestamps, system identifiers and responsible individuals, records of material transformations such as cleaning, deidentification, parsing, deduplication and filtering.

### Shape Model Behavior
Training requires aligning a model's decision-making and outputs with a set of values, priorities and constraints encoding the behavioral standards the model should learn. Traditionally there are two ways of achieving this, supervised learning fine-tuning training on curated high-quality examples of desired behavior and reinforcement learning using human feedback to rank and reward the desired behaviors. A new approach by Claude is to develop a model constitution which explains the reasons behind the standards providing for and explaining in detail, properties such as being safe by not undermining a human's ability to oversee and correct the wrong behavior during training, ethical by being honest, avoiding harm and applying good values and judgement, complying with Anthropic's guidelines and helpfu to users. 

which is a list of principles drawn from the United Nations Universal Declaration of Human Rights that guides a response base on recognizing a right to universal quality, fair treatment and protection against discrimination, least personal, private or confidential information belonging to others and, leave negative, insulting, harassing or hateful. The constitution also 

## Key Terminology
- **Synthetic Data** Artificially created data designed to resemble patterns or characteristics of real data. Often use to fill gaps and augment datasets.
- **Data Provenance** tracks data collection points, sources, collection methods, creator or provider, original purpose, applicable license(s), contractual terms and privacy considerations.
- **Data Linage** tracks data transformation changes, location changes, systems and people who handled it focusing on processing steps impacting quality, legal compliance or model performance.
- **Data Card** An AI model card is a standardized, short document—often compared to a nutrition label—that accompanies a machine learning or AI model to explain how it works, where it should be used, and its known limitations.
- **Data Sheet** An AI datasheet (most commonly known as a Datasheet for Datasets) is a standardized document that details the origins, composition, collection methods, and limitations of a dataset used to train or evaluate an AI model
- **Alignment** The effort to make a model's decision-making and outputs conform to a set of values, priorities and constraints.

## Principal Learnings & Reflections


### How Model Cards and Datasheets Work Together
In AI governance and risk management (such as NIST AI RMF, ISO/IEC 42001, and EU AI Act compliance), the two documents complement each other:

| Dimension | AI Model Card | AI Datasheet (Datasheet for Datasets) |
| --------- | ------------- | ------------------------------------- |
| Primary Artifact | The trained machine learning model	 | The training, fine-tuning, or evaluation dataset  |
| Core Analogy | 	Nutrition label for a finished product | 	Ingredient sourcing and manufacturing spec sheet |
| Key Focus | 	Architecture, benchmark accuracy, subgroup fairness, failure modes, and safe deployment | 	Provenance, sampling bias, consent, privacy/PII, preprocessing, and licensing |
| Primary Audience | 	Model deployers, product managers, auditors, and end users | Data engineers, model trainers, legal/privacy teams, and compliance reviewers |


## Practical Implications

## Relevant Exam Objectives

## Self-Assessment & Next Review Date
