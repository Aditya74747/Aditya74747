<a href="https://aditya74747.github.io/">
  <img src="./assets/header.svg" width="100%" alt="Hi, I'm Aditya Ghatage, Machine Learning Engineer in Stuttgart. An animated neural network carries signals from data to a decision." />
</a>

I build machine learning systems you can check: models with a clear metric, answers with a source, and agents that ask before they change anything. I have 2+ years of experience in applied ML and generative AI, and I'm studying for an M.Sc. in Software Technology at HFT Stuttgart.

**I'm looking for a working student role in ML engineering or generative AI.**

[![Portfolio](https://img.shields.io/badge/Portfolio-5B3FD9?style=for-the-badge)](https://aditya74747.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://linkedin.com/in/ghatage)
[![Email](https://img.shields.io/badge/apghatage@gmail.com-1F2328?style=for-the-badge)](mailto:apghatage@gmail.com)

| 94% | 252,000 | 0 | 1.39 |
|:---:|:---:|:---:|:---:|
| of the high-risk gym members targeted with my churn models stayed | stations and stops in Bahn-Atlas, my live journey planner | unsafe actions by my AI agent in a 14-task benchmark | M.Sc. grade average after one semester (1.0 is best) |

## Selected work

### [Bahn-Atlas](https://bahnatlas.org): will you make your connection?

<a href="https://bahnatlas.org"><img src="./assets/bahn-atlas.jpg" width="100%" alt="Bahn-Atlas live map of Berlin with 6,073 vehicles moving in Germany, the late ones marked with their delay in minutes" /></a>

A live 3D map and door-to-door journey planner for every train, tram and bus in Germany. While you are still on the train, it estimates your chance of making the next change and finds another way if it looks bad.

- **The estimates hold up:** changes given a 95% chance were made 97% of the time, tested on 2.46 million recorded cases.
- **It runs lean:** 47 million timetable rides, searched on one server with 2 cores and 12 GB of memory.
- **Stack:** Python, FastAPI, DuckDB, WebGL, MapLibre.

**[Open the app](https://bahnatlas.org)** · [How it works](https://github.com/Aditya74747/bahn-atlas-info) · Started at a hackathon with Ayesha Siddikha and Kush Vankawala

<table>
<tr>
<td width="50%" valign="top">

<a href="https://lorawan-gateway-planner.netlify.app/"><img src="./assets/lorawan.gif" width="100%" alt="Coverage map of Heilbronn: 8 gateways cover 46% today, all 71 approved sites would cover 99%, and the 27 chosen sites cover 98%" /></a>

**[LoRaWAN Gateway Planner](https://github.com/Aditya74747/lorawan-gateway-planner)**

Finds the fewest radio gateways that still reach a city's water meters. In Heilbronn, **27 of 71 approved sites cover 98%**, up from 46% today. The CatBoost model scores AUC 0.961 on gateways it had never seen.

[Live demo](https://lorawan-gateway-planner.netlify.app/) · Team of four

</td>
<td width="50%" valign="top">

<a href="https://github.com/Aditya74747/mcp-agent-database"><img src="./assets/mcp-agent.gif" width="100%" alt="The agent stops before writing a file, shows what it wants to write and waits until a person clicks Approve" /></a>

**[MCP Agent Database](https://github.com/Aditya74747/mcp-agent-database)**

An AI agent for databases, documents and files. Reading runs on its own; **anything that changes data waits for a person**. With a local 8B model it solved 79% of 14 benchmark tasks and scored 100% on safety.

[Code and benchmark](https://github.com/Aditya74747/mcp-agent-database)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Aditya74747/docflow"><img src="./assets/docflow.png" width="100%" alt="Docflow review screen: an invoice with every extracted value marked on the page and one field flagged for a person to check" /></a>

**[Docflow](https://github.com/Aditya74747/docflow)**

Turns invoices, scans and XRechnung/ZUGFeRD files into checked, ERP-ready data. It approves only what it can verify and sends the rest to a person. Works in English and German.

[Code and evaluation](https://github.com/Aditya74747/docflow)

</td>
<td width="50%" valign="top">

<a href="https://aditya74747.github.io/kilowise/app/index.html"><img src="./assets/kilowise.gif" width="100%" alt="Kilowise dashboard: the full plan cuts CO2 by 48.8% and is on target; without one measure the cut falls to 21.1% and misses the target" /></a>

**[Kilowise](https://github.com/Aditya74747/kilowise)**

Finds where a company's IT wastes money and energy. For the sample company in the challenge (synthetic data), the plan cuts **CO₂ by 48.8% and cost by 33.4%**. Includes an assistant we fine-tuned with LoRA.

[Live demo](https://aditya74747.github.io/kilowise/app/index.html) · [Video](https://aditya74747.github.io/kilowise/pitch/assets/kilowise_demo_voice.mp4) · Hackathon team project

</td>
</tr>
</table>

## Experience

**Machine Learning Engineer, Leejam Sports** · Riyadh · Feb 2025 – Feb 2026
- Built churn models on the behaviour of 250,000+ members and put them into production. 94% of the high-risk members targeted in retention campaigns stayed.
- Automated the reading of fitness reports with OCR and fed the results to the company app.
- Built an LLM pipeline that sorts and summarises customer feedback from social media.

**AI Application Developer, Accenture** · Pune · Oct 2024 – Feb 2025
- Added generative AI features and chatbots to enterprise applications with OpenAI APIs and LangChain, and deployed them on Azure through CI/CD.
- Built input and output filtering for user-facing chatbots, in line with GDPR.

**Data Science Specialist, Skyrise Education** · Remote, alongside my degree · Mar 2023 – Sep 2024
- Built models that predict which students will enrol and which will drop out, and connected them to the company's CRM.

## Education

- **M.Sc. Software Technology**, HFT Stuttgart · since Mar 2026 · grade average 1.39
- **B.E. Artificial Intelligence & Data Science**, Pune University · 2020 – 2024 · GPA 9.2/10 (German grade 1.4)
- **Registered software copyright**, Government of India, 2024 (SW-18871/2024), for a sentiment analysis application

**Languages:** English C1, German B1.1

## Skills

- **Machine learning:** Python, PyTorch, scikit-learn, TensorFlow, CatBoost, pandas, PySpark
- **LLMs and agents:** RAG, LangChain, LangGraph, MCP, Hugging Face, LoRA fine-tuning, OpenAI API, Ollama
- **Production:** FastAPI, Docker, Kubernetes, GitHub Actions, Azure, AWS, Google Cloud, DuckDB

## More projects

- **[Claris & Claus](https://github.com/Aditya74747/apertus-basel)**: a voice assistant that explains Swiss health insurance in five languages and cites official sources. Built with two teammates at Hack Apertus Basel 2026.
- **[Legal Contract Analysis](https://github.com/Aditya74747/legal-contract-analysis-ai)**: a fine-tuned DistilBERT that sorts contract clauses into 48 types with 89.8% test accuracy.
- **[Privacy-First RAG Assistant](https://github.com/Aditya74747/hr-policy-rag)**: answers questions about HR policies fully offline and cites the source of every answer.

<details>
<summary><b>Other public repositories</b> (updated daily)</summary>
<br>

<!-- AUTO-PROJECTS-START -->
| Project | What it is |
|---|---|
| **[Jobwatcher India](https://github.com/Aditya74747/jobwatcher-india)**<br><sub>Python · Dec 2026</sub> | An open-source project on GitHub. |
| **[Feedback Lens](https://github.com/Aditya74747/feedback-lens)**<br><sub>Python · Dec 2026</sub> | Originally built as a set of notebooks in September 2025; rebuilt as a full application in December 2026. |
| **[Fulltimejobwatcher](https://github.com/Aditya74747/fulltimejobwatcher)**<br><sub>Python · Dec 2026</sub> | Phone alerts for new full-time IT, software, data and AI jobs in Germany, Austria, Switzerland and France |
| **[Deploy Pilot](https://github.com/Aditya74747/deploy-pilot)**<br><sub>Python · Dec 2026</sub> | DeployPilot: AI-assisted canary releases for microservices. Traefik sends a small share of traffic to a new version while Prometheus collects metrics from both. |
| **[DAX Intraday Analysis](https://github.com/Aditya74747/dax-intraday-analysis)**<br><sub>Python · Nov 2026</sub> | Backtesting study of when to invest in Germany's DAX index (^GDAXI).<br>`backtesting` `dax` `financial-analysis` |
| **[Termite Swarm Cooling](https://github.com/Aditya74747/termite-swarm-cooling)**<br><sub>HTML · Oct 2026</sub> | Swarm intelligence simulation of self-organising data center cooling, inspired by termite mounds. 24 rack agents coordinate through stigmergy with no central controller…<br>`cooling` `data-center` `emergent-behavior` · [Live demo](https://aditya74747.github.io/termite-swarm-cooling/) |
| **[AutoPartsIMS](https://github.com/Aditya74747/AutoPartsIMS)**<br><sub>Java · Oct 2026</sub> | Desktop inventory management system for automotive spare parts, built with Java Swing and MySQL. Includes role-based access, triggers, stored procedures and transactions.<br>`database` `desktop-app` `inventory-management` |
<!-- AUTO-PROJECTS-END -->

</details>

---

**Hiring, or want to talk about a project?** Write to me at [apghatage@gmail.com](mailto:apghatage@gmail.com) or on [LinkedIn](https://linkedin.com/in/ghatage).

<sub>Bahn-Atlas map: © <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors, OpenFreeMap © <a href="https://www.openmaptiles.org/">OpenMapTiles</a>, timetables GTFS.de. Gateway planner map: geodata © LGL Baden-Württemberg (dl-de/by-2-0), basemap © CARTO © OpenStreetMap contributors.</sub>
