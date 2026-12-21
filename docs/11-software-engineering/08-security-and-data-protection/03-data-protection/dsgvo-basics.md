# GDPR Basics

The General Data Protection Regulation (GDPR), known as *Datenschutz-Grundverordnung (DSGVO)* in German, is the central data protection framework of the European Union. It regulates how organizations collect, store, use, share, and otherwise process personal data.

For software development, data engineering, and machine learning, the GDPR is particularly relevant because personal data is often processed throughout the entire data lifecycle — from collection and storage to analysis, model training, and deployment.

## Personal Data

Personal data is any information relating to an identified or identifiable natural person (Article 4 GDPR).

A person can be identified directly or indirectly. This includes not only obvious identifiers but also combinations of information that make identification possible.

Examples include:

- Names, addresses, email addresses, and phone numbers
- Customer IDs, employee IDs, and account numbers
- IP addresses and device identifiers
- Location data
- Health records and biometric information
- Online behavior and usage patterns

Data does not have to contain a person's name to qualify as personal data. For example, a dataset containing pseudonymous customer IDs may still be personal data if the IDs can be linked to individuals.

### Special Categories of Personal Data

Article 9 GDPR defines certain types of personal data as special categories because their processing can create particularly significant risks for individuals.

These include:

- Racial or ethnic origin
- Political opinions
- Religious or philosophical beliefs
- Trade union membership
- Genetic data
- Biometric data used for uniquely identifying a person
- Health data
- Data concerning a person's sex life or sexual orientation

Processing these data is generally prohibited unless a specific exception under Article 9 applies. A legal basis under Article 6 alone is not sufficient.

## Principles of Data Processing

Article 5 GDPR establishes fundamental principles that must be followed whenever personal data is processed.

| Principle | Description |
|---|---|
| Lawfulness, fairness and transparency | Processing must have a valid legal basis and be understandable to the data subject. |
| Purpose limitation | Data must be collected for specified, explicit, and legitimate purposes. |
| Data minimization | Only data necessary for the intended purpose should be collected and processed. |
| Accuracy | Personal data must be accurate and kept up to date where necessary. |
| Storage limitation | Data must not be stored in identifiable form longer than necessary. |
| Integrity and confidentiality | Data must be protected against unauthorized access, loss, or damage. |
| Accountability | Organizations must be able to demonstrate compliance with these principles. |

These principles influence technical decisions throughout a system's lifecycle.

For example, data minimization can mean excluding unnecessary columns from a training dataset, while storage limitation can require automated deletion of expired records.

## Legal Bases for Processing

Personal data may only be processed if at least one of the legal bases defined in Article 6 GDPR applies.

The six legal bases are:

1. **Consent:** The data subject has freely given consent for a specific purpose.
2. **Contract:** Processing is necessary to perform a contract or take requested pre-contractual steps.
3. **Legal obligation:** Processing is necessary to comply with a legal obligation.
4. **Vital interests:** Processing is necessary to protect someone's vital interests.
5. **Public task:** Processing is necessary to perform a task in the public interest or exercise official authority.
6. **Legitimate interests:** Processing is necessary for a legitimate interest, provided that the interests or fundamental rights of the data subject do not override it.

Consent is therefore only one possible legal basis. It is not automatically required for every processing activity.

The appropriate legal basis depends on the purpose and context of the processing. It should be determined before processing begins and documented.

For special categories of personal data, an additional condition under Article 9 is required.

## Roles and Responsibilities

The GDPR distinguishes between different roles involved in processing personal data.

### Data Controller

The controller determines the purposes and means of processing personal data.

For example, a company deciding to collect customer information and use it to provide a service is generally the controller for that processing.

The controller is responsible for ensuring that processing complies with the GDPR.

### Data Processor

A processor handles personal data on behalf of a controller and follows the controller's instructions.

Examples include:

- Cloud hosting providers
- External data processing services
- Software providers operating systems on behalf of customers
- External analytics providers

A processor must provide sufficient guarantees regarding appropriate technical and organizational measures. Processing by a processor generally requires a data processing agreement (*Auftragsverarbeitungsvertrag*, AVV) under Article 28.

### Data Protection Officer

A Data Protection Officer (DPO) advises and monitors an organization regarding data protection obligations. The DPO also acts as a contact point for supervisory authorities and data subjects.

Under Article 37 GDPR, certain organizations are required to appoint a DPO. This includes cases where core activities involve large-scale regular and systematic monitoring or large-scale processing of special categories of personal data. National law may establish additional requirements.

## Rights of Data Subjects

The GDPR grants individuals several rights regarding their personal data.

| Right | GDPR Article | Description |
|---|---|---|
| Right to information | 13–14 | Individuals must be informed about how their data is processed. |
| Right of access | 15 | Individuals can request access to their personal data and information about its processing. |
| Right to rectification | 16 | Incorrect or incomplete data can be corrected. |
| Right to erasure | 17 | Individuals can request deletion of their data under certain conditions. |
| Right to restriction | 18 | Processing can be restricted in certain situations. |
| Right to data portability | 20 | Individuals can receive certain data in a structured, commonly used, machine-readable format. |
| Right to object | 21 | Individuals can object to certain types of processing. |
| Rights related to automated decision-making | 22 | Individuals have protections against certain solely automated decisions with legal or similarly significant effects. |

These rights have practical implications for software systems.

For example, a system should be designed so that personal data belonging to an individual can be located, corrected, exported, or deleted where required.

The right to erasure is not absolute. Exceptions exist, for example where processing is necessary to comply with a legal obligation or to establish, exercise, or defend legal claims.

## Privacy by Design and by Default

Article 25 GDPR requires data protection to be considered when designing systems and processing activities.

**Privacy by Design** means integrating data protection into the architecture and development process from the beginning rather than adding it afterwards.

Examples include:

- Collecting only the data required for a specific purpose
- Using pseudonymization where appropriate
- Separating identifying information from analytical datasets
- Implementing access controls
- Encrypting sensitive information
- Defining deletion and retention mechanisms

**Privacy by Default** means that the default settings of a system should ensure that only personal data necessary for each specific purpose is processed.

For example, a newly created user account should not automatically make personal information publicly accessible.

## Technical and Organizational Measures (TOMs)

Article 32 GDPR requires controllers and processors to implement appropriate technical and organizational measures to ensure a level of security appropriate to the risks.

The required measures depend on factors such as the nature and sensitivity of the data, the processing context, available technology, and potential consequences for individuals.

Common measures include:

| Measure | Purpose |
|---|---|
| Encryption | Protects data at rest and in transit. |
| Pseudonymization | Reduces the ability to directly identify individuals. |
| Access control | Restricts access to authorized users. |
| Authentication | Verifies the identity of users and services. |
| Logging and monitoring | Supports detection and investigation of unauthorized access. |
| Backups | Help restore data after loss or technical incidents. |
| Network segmentation | Limits the impact of security incidents. |
| Regular security testing | Identifies vulnerabilities and verifies protective measures. |

Security measures should be selected based on a risk assessment and reviewed regularly.

## Data Protection Impact Assessment (DPIA)

A Data Protection Impact Assessment (DPIA) is a structured assessment of the risks that a processing activity may pose to the rights and freedoms of individuals.

Under Article 35 GDPR, a DPIA is required when processing is likely to result in a high risk to individuals.

This can include, for example:

- Large-scale processing of special categories of personal data
- Systematic and extensive evaluation of individuals based on automated processing, including profiling, where decisions have significant effects
- Large-scale systematic monitoring of publicly accessible areas

A DPIA typically includes:

1. A description of the processing activities and their purposes
2. An assessment of whether the processing is necessary and proportionate
3. An assessment of risks to the rights and freedoms of individuals
4. Measures to address and mitigate those risks

A DPIA should be carried out before the relevant processing begins.

## GDPR and Machine Learning

Machine learning projects often involve multiple stages of personal data processing, including data collection, preprocessing, training, evaluation, deployment, and monitoring.

Several GDPR principles are particularly relevant:

### Training Data

Personal data used for model training must have an appropriate legal basis and a clearly defined purpose.

Data minimization also applies: a dataset should not contain personal attributes merely because they might improve model performance.

### Data Retention

Personal data should not be retained indefinitely. Retention periods should be defined according to the purpose of processing and applicable legal obligations.

This can be challenging for machine learning systems because training datasets, feature stores, experiment logs, model artifacts, and backups may all contain or reproduce personal information.

### Model Outputs and Profiling

Predictions and classifications can themselves constitute personal data when they relate to an identifiable individual.

For example, a model that predicts an individual's risk category or likelihood of an event may process personal data even if the output does not contain any direct identifier.

Profiling is defined in Article 4 GDPR as automated processing of personal data used to evaluate personal aspects of an individual.

### Automated Decision-Making

Article 22 GDPR addresses decisions based solely on automated processing, including profiling, that produce legal effects or similarly significantly affect an individual.

There are specific exceptions, including certain contract-related cases, authorization by law, and explicit consent. Where applicable, safeguards must be implemented, including the possibility of human intervention and contesting the decision.

Not every machine learning prediction falls under Article 22. The actual decision-making process and its effects on individuals matter.

### Anonymization and Pseudonymization

Anonymization and pseudonymization can reduce privacy risks in machine learning workflows.

Truly anonymized data falls outside the scope of the GDPR because individuals can no longer be identified by means reasonably likely to be used.

Pseudonymized data remains personal data and is still subject to the GDPR.

See [Anonymization and Pseudonymization](anonymization-and-pseudonomysation.md) for more details.

## Data Breaches

A personal data breach is a security incident that leads to the accidental or unlawful destruction, loss, alteration, unauthorized disclosure of, or access to personal data.

Examples include:

- A database containing personal information becomes publicly accessible.
- An employee sends a file containing personal data to the wrong recipient.
- An attacker gains unauthorized access to a system.
- Personal data is lost due to an incident affecting storage infrastructure.

Under Article 33 GDPR, a controller must notify the competent supervisory authority without undue delay and, where feasible, within 72 hours after becoming aware of a personal data breach, unless the breach is unlikely to result in a risk to individuals' rights and freedoms.

If the breach is likely to result in a high risk to individuals, the affected data subjects must also be informed without undue delay, subject to the exceptions in Article 34.

Processors must notify the controller without undue delay after becoming aware of a personal data breach.

## Practical Checklist for Software and Data Projects

The following questions provide a starting point for considering GDPR requirements during system design and implementation:

- [ ] Is personal data being processed?
- [ ] What is the specific purpose of processing?
- [ ] What legal basis applies?
- [ ] Are special categories of personal data involved?
- [ ] Is only the data necessary for the purpose being collected?
- [ ] Are retention periods and deletion procedures defined?
- [ ] Are access controls and appropriate security measures implemented?
- [ ] Are controller and processor responsibilities documented?
- [ ] Can data subject requests be handled?
- [ ] Is a DPIA required?
- [ ] Are data transfers to countries outside the EEA appropriately covered?
- [ ] Is the processing documented so that compliance can be demonstrated?
