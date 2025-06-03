# OECD Framework for the Classification of AI Systems

More information: [https://www.oecd.ai/classification ](https://www.oecd.ai/classification)

## PEOPLE & PLANET
> <details><summary>What is the level of competency of users who interact with the system?</summary><br>
> - <b>Targeted towards entry-level users but scaling to developer competency </b></details>
> <details><summary>Who is impacted by the system (e.g. consumers, workers, government agencies)?</summary><br>
> - <b>Consumers, Creatives, Cloud corporations, Open-source Community</b></details>
> <details><summary>Can users opt out, e.g. switch systems? Can users challenge or correct the output?</summary><br>
> - <b>System enables diverse model selection, API compatibility and multiple ways direct output, and is designed to remove itself.</b></details>
> <details><summary>Can the system’s outputs impact fundamental human rights (e.g. human dignity, privacy, freedom of expression, non-discrimination, fair trial, remedy, safety)?</summary><br>
> - <b>Preventative measures depend on the model design. No models are included. The system enables whatever downloaded models are capable of. it would take a great deal of directed effort to accomplish these infringements with our software.</b></details>
## WELL-BEING & ENVIRONMENT

> <details><summary>Can the system’s outputs impact areas of life related to well-being (e.g. job quality, the environment, health, social interactions, civic engagement, education)?</summary><br>
> - <b>The system allows for free access to advanced technology in a private, local-first way.</b></details>
> <details><summary>Could the system automate tasks that are or were being executed by humans?</summary><br>
> - <b>This depends on the model, but in most practical use it can.</b></details>


## ECONOMIC CONTEXT
> <details><summary>Which industrial sector is the system deployed in (e.g. finance, agriculture)?</summary><br>
> - <b>Arts & Entertainment, Scientific Research, Consumer Software</b></details>
> <details><summary>What business function(s) is the system employed in (e.g. sales, customer service)?</summary><br>
> - <b>There are no business functions involved.</b></details>
> <details><summary>Is the system a for-profit use, non-profit use or public service system?</summary><br>
> - <b>Non-profit & public service.</b></details>
> <details><summary>Would a disruption of the system’s function / activity affect essential services?</summary><br>
> - <b>Nothing built into the source would be capable of this.</b></details>
> <details><summary>Is the AI system deployment a pilot, narrow, broad or widespread?</summary><br>
> - <b>Pilot.</b></details>
> <details><summary>How technically mature is the system (Technology Readiness Level –TRL)</summary><br>
> - <b>TRL 6</b></details>

## DATA & INPUT 

> <details><summary>Are the data and input collected by humans, automated sensors or both?</summary><br>
> - <b>If logged, operations data is saved to a local folder in the project and excludes all human prompting.</b></details>
> <details><summary>Provenance of data and input Are the data and input from experts; provided, observed, synthetic or derived?</summary><br>
> - <b>System design is observed and derived by experts. What little data exists is synthetic validation for model identification.</b></details>
> <details><summary>Are the data dynamic, static, dynamic updated from time to time or real-time?</summary><br>
> - <b>The validation data is dynamic and can only updated by community effort from the user or explicit user-consented update.</b></details>
> <details><summary>Are the data proprietary, public or personal data (related to identifiable individual)?</summary><br>
> - <b>Users may choose to join a public forum from a third-party where they have the option to upload their logs. The software includes public model parameters gathered from the internet to serve to users. We do not collect and actively refuse personal data.<br></b></details>
> <details><summary>If personal data, are they anonymised; pseudonymised?</summary><br>
> - <b>The system itself only stores public data and data of its own operation.</b></details>
> <details><summary>Are the data structured, semi-structured, complex structured or unstructured?</summary><br>
> - <b>Model data is structured, standardized and indexed.</b></details>
> <details><summary>Is the format of the data and metadata standardised or non-standardised?</summary><br>
> - <b>Yes.</b></details>
> <details><summary>What is the dataset’s scale?</summary><br>
> - <b>Currently 4 kilobytes, or 10^-6 (0.000004) of a gigabyte</b></details>
> <details><summary>Is the dataset fit for purpose? Is the sample size adequate? Is it representative and complete enough? How noisy are the data?</summary><br>
> - <b>Fit for purpose. Model parameters are concentrated in a single file curated by a human, by hand.</b></details>


## AI MODEL
> <details><summary>Model information availability Is any information available about the system’s model?</summary><br>
> - <b>System doesn't include models, and only publicly available models are supported. Source is provided with open discussion of system construction on several public online forums.</b></details>
> <details><summary>AI model type Is the model symbolic (human-generated rules), statistical (uses data) or hybrid?</summary><br>
> - <b>No models, so this depends on user choice.</b></details>
> <details><summary>Is the model open-source or proprietary, self or third-party managed?</summary><br>
> - <b>We are 100% open source self-managed.</b></details>
> <details><summary>Is the model generative, discriminative or both?</summary><br>
> - <b>We do not include but do support both model types, with particular emphasis on generative models.</b></details>
> <details><summary>Is the system composed of one model or several interlinked models?</summary><br>
> - <b>The system is designed specifically to run several interlinked models</b></details>
> <details><summary>Does the system learn based on human-written rules, from data, through supervised learning, through reinforcement learning?</summary><br>
> - <b> The system is a platform that does not learn. Our software does not train.</b></details>
> <details><summary>Does the model evolve and / or acquire abilities from interacting with data in the field?</summary><br>
> - <b>Our system is made of traditional, static, and highly scrutinized code.</b></details>
> <details><summary>Is the model trained centrally or in a number of local servers or “edge” devices?</summary><br>
> - <b>User chooses model to run. The software does not make any distinction.</b></details>
> <details><summary>Is the model universal, customisable or tailored to the AI actor’s data?</summary><br>
> - <b>Depends on user choice.The software includes no models, and development focus has been on universal/foundational models.</b></details>
> <details><summary>Is the model used in a deterministic or probabilistic manner?</summary><br>
> - <b>Models can be used both ways in the system.</b></details>
> <details><summary>If information available to users to allow them to understand model outputs?</summary><br>
> - <b>Software has thorough logging and explainability hooks for inspection, and our code is open source and available to evaluate.</b></details>
> <details><summary>What tasks does the system perform (e.g. recognition, event detection, forecasting)?</summary><br>
> - <b>Synthetic content generation, multimedia conversion, and reference information. The system performs AI tasks provided by models located directly on the user's system.</b></details>
> <details><summary>Does the system combine several tasks and actions (e.g. content generation systems, autonomous systems, control systems)?</summary><br>
> - <b>The system allows user-directed setup of a chain to combine tasks that only run on explicit demand of the user.</b></details>
> <details><summary>How autonomous are the system’s actions and what role do humans play?</summary><br>
> - <b>Users are provided the choice of which models should be directed to take which conversion actions, and can immediately start or stop the process at any time.</b></details>
> <details><summary>Does the system belong to a core application area such as human language technologies, computer vision, automation and / or optimisation or robotics?</summary><br>
> - <b>Computer vision, automation, language processing, audio generation, and inference-optimization</b></details>
> <details><summary>Are standards or methods available for evaluating system output?</summary><br>
> - <b>Software includes an open source package expressly designed for this purpose</b></details>
