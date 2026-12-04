<a href="https://snehansiuuu.github.io/snehansiuuu/#risk"><img src="assets/portfolio-banner.svg" alt="Snehansu Nag — OT security, applied AI and software engineering. Open the risk calculator."><br><strong>Try the risk calculator ↗</strong></a>

<details>
<summary><strong>What changes if I switch off Telnet?</strong></summary>

In this simulated assessment, Telnet contributes **20 points**. Removing it leaves port 80 (7.5) and FTP (16).

| | With Telnet | Without Telnet |
| --- | --- | --- |
| Overall score | **43.5 / 100 · Medium** | **23.5 / 100 · Low** |
| Highest service finding | Critical · Telnet | High · FTP |

The overall score drops to Low, but FTP still merits attention. [Change the inputs yourself ↗](https://snehansiuuu.github.io/snehansiuuu/#risk)

</details>

[Explore the interactive portfolio ↗](https://snehansiuuu.github.io/snehansiuuu/) · [LinkedIn ↗](https://www.linkedin.com/in/snehansunag/)

I build software that helps people investigate changes and decide what needs attention. In **CARA-OT**, that means tracing a configuration change to the pump it affects. At **Reflow**, it meant connecting operational questions to internal procedures and PostgreSQL records.

**[Cybersecurity & OT/ICS](https://snehansiuuu.github.io/snehansiuuu/#skill-security)** · Vulnerability assessment · PLC/HMI analysis · Wireshark · Nmap  
**[Generative AI & automation](https://snehansiuuu.github.io/snehansiuuu/#skill-ai)** · RAG · LangChain · Ollama · prompt engineering · Copilot Studio  
**[Machine learning foundations](https://snehansiuuu.github.io/snehansiuuu/#skill-ml)** · PyTorch · TensorFlow/Keras · scikit-learn · NLP · model evaluation  
**[Data engineering & analysis](https://snehansiuuu.github.io/snehansiuuu/#skill-data)** · Python · SQL · PostgreSQL · preprocessing · pandas · NumPy  
**[Full-stack engineering](https://snehansiuuu.github.io/snehansiuuu/#skill-software)** · TypeScript · React · Angular · Express · FastAPI · OpenAPI  

## Selected projects

| [![CARA-OT change analysis](assets/cara.png)](https://github.com/snehansiuuu/CARA-OT-showcase) | [![Vulnerability assessment dashboard](assets/risk.png)](https://github.com/snehansiuuu/hybrid-vulnerability-assessment) |
| --- | --- |
| **CARA-OT** · A read-only Python tool traces related changes across industrial equipment and checks whether a verified backup exists. Evaluated on 12 labelled scenarios across two simulated OT environments. | **Vulnerability Assessment Dashboard** · A React and Express application turns simulated service data into findings, weighted risk scores and alerts. A critical finding stays visible even when the overall risk is medium. |
| [Explore an OT case](https://snehansiuuu.github.io/snehansiuuu/#cara) · [Project showcase](https://github.com/snehansiuuu/CARA-OT-showcase) | [Try the scoring demo](https://snehansiuuu.github.io/snehansiuuu/#risk) · [Source code](https://github.com/snehansiuuu/hybrid-vulnerability-assessment) |

## Skills in practice

<details>
<summary><strong>Cybersecurity &amp; OT/ICS</strong></summary>

**CARA-OT** · Python, NetworkX, PLC/HMI configuration analysis, firewall rule review, dependency mapping, backup integrity checks. I compared PLC, HMI and firewall exports, then traced each change through a dependency graph to the affected equipment. I checked maintenance approvals and backup coverage across 12 labelled scenarios in two simulated OT environments.

**Vulnerability Assessment Dashboard** · Security rules, CVE references, risk scoring. I mapped simulated ports and services to rule-based findings and tracked the severity of each finding separately from the overall weighted risk score. A critical issue can trigger an alert even when the overall assessment is medium.

**Additional tools and skills** · TCP/IP, network traffic analysis, Wireshark, Nmap, OWASP ZAP, Kali Linux, Windows.

</details>

<details>
<summary><strong>Generative AI &amp; automation</strong></summary>

**Reflow Technologies** · Python, LangChain, Ollama, PostgreSQL, RAG, intent-based routing. I routed operational questions to a database lookup, a troubleshooting workflow or an analysis workflow. The deployed Python services used company records and internal procedures to ground the answers.

**Siemens** · Copilot Studio, prompt engineering, structured outputs, human-in-the-loop review. I built an agent that classified IT/OT proposal requirements, retrieved approved answers and flagged uncertain drafts for expert review. Manual research and drafting time fell by an estimated 50–60%.

**CARA-OT** · Local LLM inference, evidence grounding, output validation. I used a local language model to explain change findings. The application checked the identifiers and measured values in each explanation against the underlying evidence.

</details>

<details>
<summary><strong>Machine learning foundations</strong></summary>

**Methods and frameworks** · Deep learning, natural language processing (NLP), computer vision, transformers, transfer learning, feature engineering, model evaluation, PyTorch, TensorFlow/Keras, scikit-learn.

</details>

<details>
<summary><strong>Data engineering &amp; analysis</strong></summary>

**Praeferre** · Python, document preprocessing, LLM integration. I refined the preprocessing pipeline for a UK GDPR document scanner so the language model received more consistent inputs for regulatory review.

**Reflow Technologies** · SQL, PostgreSQL, Python APIs, cloud deployment. I connected operational records to a custom API and deployed the retrieval services to the company cloud so staff could query those records alongside internal procedures.

**Additional tools and skills** · pandas, NumPy, Jupyter.

</details>

<details>
<summary><strong>Full-stack engineering</strong></summary>

**Vulnerability Assessment Dashboard** · React, TypeScript, Express, PostgreSQL, Drizzle ORM, OpenAPI, Tailwind CSS, Zod, React Query. I connected a React dashboard to an Express API and persisted assessments, findings and alerts in PostgreSQL. A shared OpenAPI contract generated request validation and typed client hooks.

**ProVerne Solutions** · Angular, REST APIs, PostgreSQL. I improved the airline employee benefits portal and connected its Angular interface to PostgreSQL-backed APIs so users could access benefits data through the portal.

**CARA-OT** · FastAPI, Python, functional testing. I designed 32 functional test cases for the read-only service and evaluated its findings across two simulated OT environments.

**Additional tools and skills** · JavaScript, Java, Bash, HTML, CSS, Flask, Next.js, Git.

</details>

## Internship work

| Team | Contribution |
| --- | --- |
| **Siemens** · OT Cybersecurity Analyst Intern | Classified IT/OT proposal requirements, matched approved answers to services and routed exceptions to expert reviewers. [Explore an illustrative workflow](https://snehansiuuu.github.io/snehansiuuu/#proposal) |
| **Praeferre** · AI & Data Science | Refined Python preprocessing and integrated LLM components into a UK GDPR document scanner. |
| **Reflow Technologies** · Software Development | Connected local language models to PostgreSQL and internal operating procedures through Python services. |
| **ProVerne Solutions** · Frontend Development | Improved an airline employee benefits portal and integrated its Angular interface with database-backed APIs. |
