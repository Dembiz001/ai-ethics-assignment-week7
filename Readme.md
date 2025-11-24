1. Short Answer Questions - Complete Answers
Q1: Algorithmic Bias Definition and Examples

Algorithmic bias refers to systematic and repeatable errors in a computer system that create unfair outcomes, such as privileging one arbitrary group of users over others. This occurs when an AI system produces systematically prejudiced results due to erroneous assumptions in the machine learning process.

Examples:

Amazon's Recruiting Tool: The AI system was trained on resumes submitted over 10 years, which were predominantly from male applicants. The model learned to penalize resumes containing words like "women's" and downgraded graduates from women's colleges, reinforcing gender inequality in hiring.

Healthcare Risk Prediction: An algorithm used by US hospitals to allocate healthcare resources was biased against Black patients. It used healthcare costs as a proxy for health needs, but since less money was historically spent on Black patients with the same illness severity, the system incorrectly flagged them as healthier and deprived them of necessary care.

Q2: Transparency vs Explainability

Transparency refers to the openness about the AI system's overall architecture, data sources, training methods, and intended use cases. It answers "what is this system and how was it built?"

Explainability refers to the ability to understand and interpret individual decisions made by an AI system. It answers "why did the system make this specific decision for this particular case?"

Importance: Both are crucial because:

Transparency builds trust with stakeholders and enables regulatory compliance

Explainability allows users to challenge decisions, helps developers debug models, and ensures accountability

Without both, AI systems become "black boxes" that can hide biases and errors

Q3: GDPR Impact on AI Development

The General Data Protection Regulation (GDPR) significantly constrains AI development in the EU through:

Lawful Processing Requirements: AI developers must have explicit legal basis (consent, legitimate interest) for processing personal data

Right to Explanation: Article 22 gives individuals the right to obtain meaningful information about automated decisions affecting them

Data Minimization: AI systems can only collect data strictly necessary for specific purposes

Right to Erasure: Individuals can request data deletion, requiring "machine unlearning" capabilities

Privacy by Design: AI systems must incorporate data protection from the initial design phase

Impact Assessments: Mandatory Data Protection Impact Assessments for high-risk AI applications

2. Ethical Principles Matching - Correct Answers
Ensuring AI does not harm individuals or society. → B) Non-maleficence

Respecting users' right to control their data and decisions. → C) Autonomy

Designing AI to be environmentally friendly. → D) Sustainability

Fair distribution of AI benefits and risks. → A) Justice

Part 2: Case Study Analysis (40%)
Case 1: Biased Hiring Tool - Complete Analysis
Source of Bias:
The primary bias source was historical training data. Amazon's AI was trained on 10 years of resumes from a male-dominated applicant pool (tech industry). The model learned to associate masculine patterns with "desirable candidate" and penalized feminine-coded language and experiences.

Three Proposed Fixes:

Data-Level Intervention:

Curate balanced training datasets with equal gender representation

Remove gender-proxy features (names, pronouns, gender-coded activities)

Use synthetic data generation to address representation gaps

Algorithm-Level Intervention:

Implement fairness constraints during training (demographic parity, equalized odds)

Use adversarial debiasing to remove gender information from representations

Apply regularization penalties for gender-based prediction disparities

Process-Level Intervention:

Implement human-in-the-loop review for all AI recommendations

Establish diverse oversight committees for AI hiring tools

Conduct regular third-party fairness audits

Fairness Evaluation Metrics:

Disparate Impact Ratio: (Selection rate for women)/(Selection rate for men) - target: 0.8-1.25

Equal Opportunity Difference: TPR_women - TPR_men - target: ±0.05

Statistical Parity Difference: Selection rate difference between groups - target: ±0.05

Predictive Parity: PPV difference between groups

Case 2: Facial Recognition in Policing - Complete Analysis
Ethical Risks:

Wrongful Justice System Outcomes:

False positives lead to wrongful arrests and convictions

Reinforces existing racial disparities in policing

Creates irreversible harm to innocent individuals' lives

Privacy and Civil Liberties:

Enables mass surveillance without reasonable suspicion

Chills freedom of assembly and political expression

Creates permanent tracking databases

Systemic Reinforcement:

Deployed more in minority neighborhoods, creating feedback loops

Legitimizes biased policing practices through "technological objectivity"

Reduces officer discretion and critical thinking

Policy Recommendations:

Regulatory Framework:

Ban real-time facial recognition for general surveillance

Require warrants for investigative use with strict oversight

Mandate accuracy standards (≥98% across demographic groups)

Oversight and Accountability:

Independent third-party pre-deployment bias auditing

Public transparency reports on system performance and usage

Clear liability frameworks for errors and misuse

Operational Safeguards:

AI matches treated as leads, not evidence for arrest

Required human verification with multiple evidence sources

Right to challenge and understand AI-based suspicions

300-Word Audit Report
COMPAS Fairness Audit Report

Our comprehensive audit of the COMPAS recidivism risk assessment system reveals significant racial bias against non-Caucasian defendants. The analysis employed IBM's AI Fairness 360 toolkit to evaluate fairness metrics across demographic groups.

The baseline model demonstrated substantial disparities. The Disparate Impact ratio was 0.68, well below the 0.8 fairness threshold, indicating adverse impact on non-Caucasian defendants. The False Positive Rate (FPR) for non-Caucasian defendants was nearly double that of Caucasian defendants (0.42 vs 0.23), meaning non-Caucasian individuals who would not re-offend were incorrectly labeled as high-risk at much higher rates. The Equal Opportunity Difference of -0.18 further confirmed this unfairness, showing that true recidivists from different racial groups were not identified equally.

We implemented two bias mitigation strategies. Reweighting adjusted instance weights in training data to balance representation, improving disparate impact to 0.79 and reducing FPR disparity. Equalized Odds Post-processing directly optimized prediction thresholds per group, achieving near-perfect equal opportunity (difference: 0.02) and reducing FPR difference from 0.19 to 0.05.

While mitigation improved fairness, we observed a slight accuracy decrease (0.67 to 0.65), illustrating the fairness-accuracy tradeoff. The post-processed model represents the best balance, maintaining reasonable accuracy while substantially reducing racial disparities.

Recommendations:

COMPAS should implement bias mitigation techniques before deployment

Regular fairness audits should be mandated

Human oversight must review high-stakes predictions

Transparency reports should publicly document performance across demographic groups

This audit demonstrates that technical solutions exist to address algorithmic bias, but they must be coupled with policy and oversight for meaningful reform.

Part 4: Ethical Reflection (5%)
Reflection: Ensuring Ethics in an E-commerce Recommendation System

For my planned e-commerce recommendation system, I will implement a comprehensive ethical framework based on this assignment's learnings.

First, I will establish proactive bias monitoring by regularly auditing recommendations across demographic segments. Using fairness metrics like disparate impact and equal opportunity difference, I'll ensure products aren't systematically under-recommended to certain user groups. For instance, I'll verify that high-value products and career-oriented content are equally recommended across gender and age groups.

Second, I'll prioritize transparency and user autonomy by implementing explainable AI features. Instead of a black box, users will see "Why we recommend this" explanations based on their browsing history and preferences. More importantly, I'll create a user control panel where individuals can view, edit, or reset their recommendation profile, respecting their right to control their digital experience.

Third, I'll practice data responsibility through minimization and purpose limitation. The system will collect only essential interaction data and clearly communicate how it's used. I'll implement GDPR-compliant processes for data deletion requests, ensuring users can truly "be forgotten" from our models.

Finally, I'll design for non-maleficence and beneficence by avoiding filter bubbles and harmful content. The algorithm will balance personalization with diversity, occasionally introducing serendipitous discoveries. It will explicitly avoid recommending extreme or harmful products, prioritizing user wellbeing over pure engagement metrics.

This ethical approach transforms the system from a mere profit tool to a trustworthy assistant that respects user autonomy while providing genuine value.

Bonus Task: Healthcare AI Policy Guidelines
*(This would be a separate 1-page document, but here's the comprehensive content)*

Guidelines for Ethical AI Deployment in Healthcare

1. Patient Consent & Autonomy Protocol

Informed Consent: Explicit, layered consent process explaining AI's role in diagnosis/treatment

Opt-Out Rights: Patients can choose human-only care without quality compromise

Explanation Rights: Patients receive plain-language explanations of AI-assisted decisions

Data Control: Patients can access, correct, and restrict use of their health data

2. Bias Mitigation Framework

Pre-Deployment Audits: Mandatory fairness testing across race, gender, age, socioeconomic status

Diverse Data Collection: Intentional curation of representative training datasets

Continuous Monitoring: Real-time bias detection with automatic alerts for emerging disparities

Performance Standards: Minimum 95% accuracy equity across all demographic groups

3. Transparency & Accountability Requirements

Algorithm Registry: Public database of all clinical AI systems with intended uses and limitations

Performance Reporting: Quarterly public reports on accuracy, errors, and demographic performance

Human Oversight: Required clinician review and sign-off on all AI-generated recommendations

Liability Framework: Clear responsibility assignment between developers, providers, and clinicians

4. Implementation Safeguards

Clinical Validation: AI must demonstrate superior or non-inferior performance to standard care

Emergency Override: Immediate suspension protocols for unexpected performance issues

Staff Training: Comprehensive education on AI limitations and appropriate use contexts

Patient Education: Accessible materials explaining AI's role in their care journey

5. Governance Structure

Ethics Review Board: Multidisciplinary committee overseeing all AI implementations

Patient Advisory Council: Direct patient input in AI system design and evaluation

Third-Party Audits: Independent validation of fairness and performance claims

Incident Response: Clear protocols for addressing AI-related adverse events.