# Awesome Clinical AI Safety [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources for building, evaluating, and deploying AI systems in regulated healthcare settings.

<p><img src="media/header.svg" alt="Awesome Clinical AI Safety banner" width="800"></p>

Clinical AI safety sits at the intersection of machine learning and regulated healthcare workflows. The promise (faster triage, fewer missed diagnoses, better access) only pays out when models are evaluated against the same bar we hold drugs and devices to: pre-specified endpoints, external validation, prospective monitoring, and honest reporting of failures. This list collects the regulatory texts, evaluation frameworks, datasets, reporting standards, deployment post-mortems, and tooling that practitioners actually use. Entries are restricted to primary sources or established secondary sources; marketing material and unverifiable claims are excluded.

Maintained by [Max Gorbuk](https://github.com/mkzung) - sibling list to [clinical-llm-evals](https://github.com/mkzung/clinical-llm-evals).

## Contents

- [Regulatory and Standards](#regulatory-and-standards)
- [Evaluation Frameworks and Benchmarks](#evaluation-frameworks-and-benchmarks)
- [Datasets](#datasets)
- [Model Cards and Documentation Standards](#model-cards-and-documentation-standards)
- [Real-World Deployment Lessons](#real-world-deployment-lessons)
- [Implementation Case Studies](#implementation-case-studies)
- [Safety, Bias and Fairness](#safety-bias-and-fairness)
- [Open-Source Tooling](#open-source-tooling)
- [Tutorials and Notebooks](#tutorials-and-notebooks)
- [Reading and Courses](#reading-and-courses)
- [Conferences and Annual Reports](#conferences-and-annual-reports)
- [Organizations and Communities](#organizations-and-communities)
- [Newsletters and Podcasts](#newsletters-and-podcasts)

## Regulatory and Standards

- [FDA Digital Health Center of Excellence](https://www.fda.gov/medical-devices/digital-health-center-excellence) - Central hub for U.S. SaMD guidance, AI/ML action plans, and clinical evaluation documents.
- [FDA Artificial Intelligence and Medical Products](https://www.fda.gov/science-research/science-and-research-special-topics/artificial-intelligence-and-medical-products) - Cross-center hub covering AI/ML SaMD policy, GMLP principles, and predetermined change control plans.
- [FDA Good Machine Learning Practice Guiding Principles (PDF)](https://www.fda.gov/media/153486/download) - Joint FDA, Health Canada, and MHRA principles for GMLP across the ML lifecycle.
- [EU AI Act Regulation 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng) - Horizontal AI law; medical AI generally falls under the high-risk regime via the MDR/IVDR route.
- [EU Medical Device Regulation 2017/745](https://eur-lex.europa.eu/eli/reg/2017/745/oj/eng) - The CE-marking regime that software-as-a-medical-device in Europe must clear.
- [European Health Data Space](https://digital-strategy.ec.europa.eu/en/policies/european-health-data-space) - EU framework for secondary use of health data and cross-border interoperability of EHRs.
- [WHO Ethics and Governance of AI for Health](https://www.who.int/publications/i/item/9789240029200) - WHO 2021 global guidance establishing six core ethical principles for health AI.
- [WHO Guidance on Large Multi-Modal Models](https://www.who.int/publications/i/item/9789240084759) - 2024 follow-up covering generative AI and large multi-modal models in health contexts.
- [ISO/IEC 42001:2023 AI Management Systems](https://www.iso.org/standard/42001) - First international, certifiable management-system standard for AI governance.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) - Voluntary U.S. framework structured around Govern, Map, Measure, Manage functions.

## Evaluation Frameworks and Benchmarks

- [HealthBench (OpenAI)](https://openai.com/index/healthbench/) - 5,000 multi-turn conversations with rubrics written by 262 physicians across emergencies, global health, and clinical data tasks.
- [MedQA](https://github.com/jind11/MedQA) - USMLE-style questions in English, Mandarin, and Taiwanese; de facto baseline for clinical reasoning.
- [MedMCQA](https://github.com/medmcqa/medmcqa) - 194k multiple-choice questions from AIIMS and NEET PG exams across 21 medical subjects.
- [PubMedQA](https://github.com/pubmedqa/pubmedqa) - Yes/no/maybe QA grounded in PubMed abstracts; 1k expert-labelled plus ~211k generated instances.
- [MultiMedQA (Med-PaLM)](https://www.nature.com/articles/s41586-023-06291-2) - Composite benchmark combining MedQA, MedMCQA, PubMedQA, LiveQA, MedicationQA, MMLU clinical topics, and HealthSearchQA.
- [Stanford HELM](https://crfm.stanford.edu/helm/) - Open framework for holistic LLM evaluation with reproducible scenarios and leaderboards.
- [MedHELM](https://crfm.stanford.edu/helm/medhelm/latest/) - Clinician-validated extension covering 35 medical benchmarks across 5 task categories.
- [MedPerf](https://www.medperf.org/) - MLCommons benchmarking platform for federated evaluation of medical models on real hospital data.
- [MedFailBench](https://github.com/goktugozkanmd/MedFailBench) — Clinician-authored benchmark of 160 failure-mode cases (diagnostic, pharmacovigilance, escalation, triage) for evaluating clinical safety failures in LLMs, with structured rubrics and scoring.
- [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) — UK AISI open-source evaluation framework for AI safety, supporting custom scorers, solvers, and sandboxed execution.

## Datasets

- [MIMIC-IV (PhysioNet)](https://physionet.org/content/mimiciv/3.1/) - Credentialed-access EHR data from Beth Israel Deaconess; the workhorse of clinical ML research.
- [MIMIC-IV-Note](https://physionet.org/content/mimic-iv-note/2.2/) - Deidentified free-text clinical notes paired with MIMIC-IV structured data.
- [MIMIC-CXR](https://physionet.org/content/mimic-cxr/1.0.0/) - 371k chest radiographs with free-text reports from Beth Israel Deaconess.
- [CheXpert](https://stanfordmlgroup.github.io/competitions/chexpert/) - 224k Stanford chest radiographs labelled across 14 observations including uncertainty.
- [eICU Collaborative Research Database](https://physionet.org/content/eicu-crd/2.0/) - Multi-center critical care data from 200k+ admissions across U.S. ICUs.
- [PMC-Patients](https://github.com/pmc-patients/pmc-patients) - 167k patient summaries extracted from PubMed Central case reports.
- [UK Biobank](https://www.ukbiobank.ac.uk/use-our-data/apply-for-access/) - Access-controlled genetic, lifestyle, and health data from 500k UK participants via the UKB-RAP.
- [Stanford AIMI Shared Datasets](https://stanfordaimi.azurewebsites.net/) - Stanford portal for 20+ AI-ready clinical datasets across radiology, pathology, and EHR.

## Model Cards and Documentation Standards

- [Model Cards for Model Reporting (Mitchell et al., 2018)](https://arxiv.org/abs/1810.03993) - Foundational proposal for documenting intended use, training data, and performance across subgroups.
- [Datasheets for Datasets (Gebru et al., 2018)](https://arxiv.org/abs/1803.09010) - Companion standard for documenting motivation, composition, and recommended uses of training data.
- [CONSORT-AI](https://www.equator-network.org/reporting-guidelines/consort-artificial-intelligence/) - 14 new items extending CONSORT for AI clinical trial reports (Nature Medicine, 2020).
- [SPIRIT-AI](https://www.equator-network.org/reporting-guidelines/spirit-artificial-intelligence/) - 15 new items extending SPIRIT for AI clinical trial protocols.
- [DECIDE-AI](https://www.equator-network.org/reporting-guidelines/reporting-guideline-for-the-early-stage-clinical-evaluation-of-decision-support-systems-driven-by-artificial-intelligence-decide-ai/) - Reporting guideline for early-stage clinical evaluation of AI decision-support, filling the gap before large RCTs.
- [TRIPOD+AI](https://www.equator-network.org/reporting-guidelines/tripod-statement/) - 2024 BMJ update of TRIPOD covering both regression and ML prediction models with a 27-item checklist.

## Real-World Deployment Lessons

- [External Validation of the Epic Sepsis Model (Wong et al., JAMA Intern Med, 2021)](https://jamanetwork.com/journals/jamainternalmedicine/fullarticle/2781307) - AUC of 0.63 in 38k Michigan Medicine hospitalizations; missed two-thirds of sepsis cases and generated 109 alerts per true positive.
- [The Epic Sepsis Model Falls Short editorial](https://jamanetwork.com/journals/jamainternalmedicine/fullarticle/2781313) - Companion commentary on why external validation should be table stakes for proprietary clinical models.
- [STAT investigation on IBM Watson unsafe treatments](https://www.statnews.com/2018/07/25/ibm-watson-recommended-unsafe-incorrect-treatments/) - Internal IBM documents on training Watson with synthetic cases instead of real patient data.
- [The Stakes of Uncertainty (Elish and Watkins)](https://datasociety.net/wp-content/uploads/2020/09/Repairing-Innovation-DataSociety-20200930-1.pdf) - Data and Society ethnography of how clinicians, engineers, and the model negotiate care in Sepsis Watch.
- [The Human Body Is a Black Box (Sendak et al., FAccT 2020)](https://arxiv.org/abs/1911.08089) - First-person account of supporting clinical workflows with ML at Duke.
- [Machine Learning for Healthcare Proceedings on PMLR](https://proceedings.mlr.press/v252/) - Open-access proceedings of the annual conference; the canonical venue for deployment-grounded clinical ML research.

## Implementation Case Studies

- [Sepsis Watch at Duke (DIHI)](https://dihi.org/project/sepsiswatch/) - Project page for the Duke deep-learning sepsis early-warning system deployed in the ED.
- [Mayo Clinic Platform](https://www.mayoclinicplatform.org/) - Mayo Clinic deployment platform for AI partners with de-identified data and federated validation.
- [Deploying a Mortality Model at Stanford (npj Digital Medicine 2020)](https://www.nature.com/articles/s41746-020-0221-y) - Write-up of integrating a mortality prediction model into palliative-care referral workflows.
- [Diabetic Retinopathy AI in Thai Clinics (Beede et al., 2020)](https://www.nature.com/articles/s41591-019-0548-6) - Google Health field study of why a screening model with strong lab metrics underperformed in deployed clinics.
- [Prospective Validation of a Sepsis Algorithm (Adams et al., Nature Medicine 2022)](https://www.nature.com/articles/s41591-022-01981-2) - Multi-site evaluation showing how alert design and integration affect sepsis bundle adherence.

## Safety, Bias and Fairness

- [Dissecting Racial Bias in an Algorithm (Obermeyer et al., Science 2019)](https://www.science.org/doi/10.1126/science.aax2342) - Predicting cost instead of need produced large racial disparities; the canonical case study.
- [Underdiagnosis Bias in Chest Radiograph Classifiers (Seyyed-Kalantari et al., 2021)](https://www.nature.com/articles/s41591-021-01595-0) - State-of-the-art CXR models systematically underdiagnose Black, Hispanic, and female patients.
- [Sources of Harm Throughout the ML Lifecycle (Suresh and Guttag)](https://arxiv.org/abs/1901.10002) - Seven-bias taxonomy used in clinical ML to reason about historical, representation, measurement, and deployment harms.
- [Fairness in Machine Learning for Health Equity (Rajkomar et al., 2018)](https://pubmed.ncbi.nlm.nih.gov/30508424/) - Practical principles for clinicians on when to prioritize which fairness criterion.
- [Ethical Challenges in Clinical ML (Char, Shah and Magnus, NEJM 2018)](https://www.nejm.org/doi/abs/10.1056/NEJMp1714229) - Concise framing of the ethical surface area clinicians and developers face together.

## Open-Source Tooling

- [HAPI FHIR](https://hapifhir.io/) - Apache-licensed Java implementation of the HL7 FHIR standard, including the reference validator.
- [org.hl7.fhir.core](https://github.com/hapifhir/org.hl7.fhir.core) - Codebase behind the official FHIR validator CLI.
- [Inferno ONC g(10) Test Kit](https://inferno.healthit.gov/) - ONC-approved automated conformance testing for FHIR APIs.
- [Inferno Framework](https://inferno-framework.github.io/docs/) - MITRE-maintained Ruby framework for authoring FHIR conformance test kits.
- [OpenMRS](https://openmrs.org/) - Open-source EMR platform in active use across 80+ countries; led by Regenstrief and Partners In Health.
- [Microsoft HI-ML](https://github.com/microsoft/hi-ml) - MIT-licensed toolbox for deep learning on medical imaging with Azure integration.

## Tutorials and Notebooks

- [MIT-LCP mimic-code](https://github.com/MIT-LCP/mimic-code) - Canonical SQL and notebook examples for working with MIMIC-III and MIMIC-IV.
- [MIMIC_Extract](https://github.com/MLforHealth/MIMIC_Extract) - End-to-end pipeline for turning raw MIMIC tables into reproducible cohorts and feature matrices.
- [Microsoft Azure FHIR Quickstart](https://learn.microsoft.com/en-us/azure/healthcare-apis/fhir/get-started-with-fhir) - Step-by-step tutorial for deploying a FHIR service and ingesting clinical data.
- [Google Cloud Healthcare API FHIR Tutorials](https://cloud.google.com/healthcare-api/docs/tutorials) - Hands-on guides for FHIR store provisioning, BigQuery streaming, and de-identification.
- [MIT 6.S897 Course Notebooks](https://mlhc19mit.github.io/) - Companion notebooks for the MIT Machine Learning for Healthcare course covering risk stratification and survival models.

## Reading and Courses

- [MIT 6.S897 Machine Learning for Healthcare](https://ocw.mit.edu/courses/6-s897-machine-learning-for-healthcare-spring-2019/) - Szolovits and Sontag graduate course with full video lectures and notes on OCW.
- [DeepLearning.AI AI for Medicine Specialization](https://www.coursera.org/specializations/ai-for-medicine) - Three-course Coursera sequence on diagnosis, prognosis, and treatment with Pranav Rajpurkar.
- [Stanford CRFM](https://crfm.stanford.edu/) - Publications and resources on evaluating foundation models, including medical applications.
- [Eric Topol Deep Medicine](https://www.hachettebookgroup.com/titles/eric-topol/deep-medicine/9781541644649/) - Accessible overview of how AI can return time to the clinical encounter.

## Conferences and Annual Reports

- [Machine Learning for Healthcare (MLHC)](https://www.mlforhc.org/) - Annual conference focused on deployable clinical ML, with archived proceedings since 2016.
- [Conference on Health, Inference, and Learning (CHIL)](https://chilconference.org/) - ACM venue for ML methods that target real clinical and public health questions.
- [ML4H NeurIPS Workshop](https://ml4health.github.io/) - Long-running NeurIPS workshop with annual proceedings; a key preprint venue for the field.
- [WHO Global Initiative on AI for Health Reports](https://www.who.int/publications/i/item/9789240098718) - WHO recurring monitoring reports on digital and AI health adoption worldwide.

## Organizations and Communities

- [Coalition for Health AI](https://www.chai.org/) - Member coalition developing consensus guidelines for responsible health AI.
- [HIMSS](https://www.himss.org/) - Global professional society for health IT; hosts the largest health tech conference and the EMR Adoption Model.
- [HL7 FHIR Foundation](https://www.fhir.org/) - Implementer community for the FHIR interoperability standard.
- [HL7 FHIR Specification](https://hl7.org/fhir/) - Canonical specification site published by HL7 International.
- [Stanford AIMI](https://aimi.stanford.edu/) - Stanford Center for Artificial Intelligence in Medicine and Imaging.
- [OHDSI](https://www.ohdsi.org/) - Open community behind the OMOP common data model and large-scale observational research methods.
- [Duke Institute for Health Innovation](https://dihi.org/) - Home of Sepsis Watch and the algorithm journey map work.

## Newsletters and Podcasts

- [STAT News Health Tech](https://www.statnews.com/category/health-tech/) - Reported journalism on clinical AI deployment, regulation, and industry; the source for the IBM Watson investigation.
- [NEJM AI](https://ai.nejm.org/) - New England Journal of Medicine dedicated journal for clinical AI research and commentary.
- [npj Digital Medicine](https://www.nature.com/npjdigitalmed/) - Nature open-access journal for digital health and clinical AI research.

## Contributing

See [contributing.md](contributing.md) for submission criteria. By participating you agree to abide by the [code of conduct](code-of-conduct.md).
