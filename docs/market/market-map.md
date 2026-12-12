# Market and Business-Model Map

“AI training-data licensing” describes several different businesses. They should not be treated as one market because buyers, margins, rights, and moats differ.

| Model | What is sold | Likely suppliers | Likely buyers | Possible moat | Primary risk |
|---|---|---|---|---|---|
| Clinical real-world-data licensing | Governed access or licenses to de-identified records, images, reports, and outcomes | Hospitals, imaging centres, labs | Medical-AI firms, pharma, data platforms, some model developers | Rights, provenance, longitudinal refresh, integrations, cohort curation, trust | Privacy, authority, long sales cycles |
| Clinician expert data and evaluations | Prospective annotations, preference data, cases, benchmarks, safety reviews, and red-teaming | Doctors, nurses, specialists | Frontier labs, medical-AI teams, evaluation vendors | Expert network, QA, specialty coverage, turnaround | Quality variance and buyer concentration |
| Data preparation and annotation | De-identification, normalization, labeling, and QA services | Providers or dataset owners | Dataset owners and AI developers | Workflow, QA, domain expertise, integration | Services commoditization |
| Secure data collaboration | Controlled compute, federated analysis, or data clean-room access | Institutions with restricted data | AI developers and researchers | Infrastructure plus institutional trust | Capital and security burden |
| Physical-AI data collection | Sensor, video, trajectory, and interaction data from real environments | Factories, fleets, hospitals, restaurants | Robotics and embodied-AI companies | Exclusive sites, repeatable deployments, rare tasks, collection ops | Surveillance, consent, hardware costs, unclear demand |

## Evaluation logic

Do not begin with “what data can we collect?” Begin with a buyer's expensive, specific model failure and work backward to the minimum lawful dataset or expert task needed to solve it.

Healthcare may be a sensible first domain because the founder has network access and clinical trust. That advantage is meaningful only if it converts into organizational authority, usable rights, quality data, and repeatable economics.

Factories, nurses, waiters, and drivers can be valid supply sources, but installing sensors before a buyer supplies a specification creates a costly inventory bet. Treat each vertical as a separate hypothesis with its own buyer, rights, consent, safety, and deployment model.

## Potential initial wedges

1. Buyer-specified imaging cohort with linked radiology reports.
2. Prospective specialist evaluation and red-teaming.
3. Clinician-authored or reviewed medical cases and benchmarks.
4. Narrow annotation or quality-assurance project.
5. Only after demand is written: controlled physical-AI collection in one environment.
