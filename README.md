# Containerized Deployment and Security Assessment of ESMira

**Ahmed Dewane | IA 462 — Advanced Operating Systems Security & Administration | Eastern Michigan University | Fall 2026**

## Overview

This academic project explores how Linux administration and container security can support psychological research infrastructure. I built and deployed ESMira-web, an existing open-source ecological momentary assessment (EMA) platform, and evaluated selected controls for protecting research data. I also built a separate containerized Python environment for exploratory statistical analysis and tested a demonstration questionnaire end to end.

## Technologies

Docker · Ubuntu/WSL2 · Linux permissions · Apache · PHP · Node.js/npm · Python · pandas · pyreadstat · SciPy · Matplotlib

## Architecture

```mermaid
flowchart LR
    B[Local browser] -->|127.0.0.1:8080| W[ESMira web container]
    W --> A[(Application and configuration volumes)]
    D[(Separate research dataset volume)] -->|Read-only mount| P[Python analysis container]
```

The external SPSS dataset was maintained separately from ESMira's application data. Selected analytical and file-access tests used disabled container networking and dropped Linux capabilities.

## My contributions

- Reviewed the upstream repository, Dockerfile, Compose configuration, dependencies, and initialization script.
- Compiled ESMira-web 3.7.3 from source, built a local image, and deployed the application with named Docker volumes and a loopback-only port binding.
- Resolved WSL command availability, APT package index, and Windows-to-Linux shell-script line-ending issues.
- Evaluated Linux file permissions, SHA-256 integrity, persistent storage, selected HTTP access restrictions, and npm dependency vulnerabilities.
- Built an independent Python analysis container and performed descriptive statistics and exploratory Pearson and Spearman correlations on a public occupational stress dataset.
- Configured a nine-item demonstration EMA questionnaire and verified fictional response submission, storage, authenticated retrieval, and CSV export.

## Local deployment

The original ESMira source is available from the [upstream ESMira-web repository](https://github.com/KL-Psychological-Methodology/ESMira-web). My academic deployment used version 3.7.3, Node.js/npm, and Docker within Ubuntu/WSL2. The following command sequence records the procedure used in the project; use the corresponding upstream version and its build prerequisites rather than assuming it works unchanged on current releases.

From the upstream source directory:

```bash
npm install
npm run prod

# Normalize shell-script line endings if Windows CRLF characters are present.
sed -i 's/\r$//' docker-entrypoint.sh

docker build -t esmira-local:3.7.3 .

docker run -d \
  --name esmira-local \
  -p 127.0.0.1:8080:80 \
  -v esmira-data:/var/www/html/esmira_data \
  -v esmira-config:/var/www/html/backend/config \
  -v esmira-apache:/etc/apache2/sites-enabled \
  esmira-local:3.7.3

docker ps -a
docker logs esmira-local
```

Open `http://localhost:8080` and complete local administrator setup with unique credentials. This is a local academic deployment, not a production configuration.

## Security assessment results

| Test | Observed result |
| --- | --- |
| Restrictive dataset permissions (`400`) | Owner read access only |
| Unprivileged `www-data` read attempt | Permission denied |
| SHA-256 verification | Original and copied dataset hashes matched |
| Docker persistent storage | Data remained available across temporary container instances |
| Application homepage | HTTP 200 |
| Direct unauthenticated requests to tested internal data resources | HTTP 403 |
| Direct unauthenticated request to stored test response | HTTP 403 |
| npm dependency audit | 48 reported vulnerabilities: 1 low, 30 moderate, 17 high |

Audit findings were documented, not remediated. They do not establish that every reported vulnerability was exploitable in the deployed environment. These historical results apply only to the tested configuration.

## Research demonstration

The separate Python environment processed a public SPSS dataset containing 30 software developers and 35 variables. I analyzed workload, fatigue, distraction, and occupational stress using descriptive statistics, normality tests, and correlation analyses. No raw dataset was imported into ESMira.

Within ESMira, I configured a demonstration questionnaire covering occupational stress, behavioral responses, and coping. A fictional participant (TEST001) completed the questionnaire, and all nine values were preserved through server-side storage, administrator retrieval, and CSV export. No real participants were recruited. Scheduled notification delivery was not independently tested.

## Limitations and future work

This environment is **not production-ready** for confidential clinical or psychological research. Additional work would include dependency remediation and image scanning, HTTPS, encryption at rest, stronger authentication, backup and recovery testing, broader security testing, and independent network exposure verification. The demonstration questionnaire was not clinically validated.

## Attribution and references

- ESMira is developed by KL Psychological Methodology. The original ESMira-web source is distributed under the GNU Affero General Public License v3.0. This repository documents my academic deployment, security assessment, and research demonstration; I do not claim authorship of the upstream application.
- [ESMira web source](https://github.com/KL-Psychological-Methodology/ESMira-web)
- [ESMira project](https://github.com/KL-Psychological-Methodology/ESMira)
- Lewetz, D., & Stieger, S. (2024). ESMira: A decentralized open-source application for collecting experience sampling data. *Behavior Research Methods, 56*, 4421–4434. [DOI](https://doi.org/10.3758/s13428-023-02194-2)
- Palacio, R., Borrego, G., & Castro, L. A. (2022). *Software developers and stress data* (Version 1). Mendeley Data. [DOI](https://doi.org/10.17632/mfrcwxg75h.1)

No credentials, raw participant data, server configuration secrets, or upstream application source are included in this portfolio documentation.
## Project Documentation

[Read the full technical project report](Documentation/PROJECT_WRITEUP_GITHUB.md) for detailed deployment procedures, security testing, statistical analysis, and supporting screenshots.
