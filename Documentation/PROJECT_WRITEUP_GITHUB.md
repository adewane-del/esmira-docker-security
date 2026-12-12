
# Containerized Deployment and Security Assessment of ESMira

**Author:** Ahmed Dewane  
**Course:** IA 462 – Advanced Operating Systems Security & Administration  
**Instructor:** Ryan Weber  
**Institution:** Eastern Michigan University  
**Semester:** Fall 2026  

> Portfolio edition: selected screenshots are included below, preserving the original figure numbers. Raw research data, the fictional response export, and unnecessary setup screenshots are not distributed with this repository. The original academic report remains unchanged.

---

## 1. Project Overview

### 1.1 Introduction

This project focuses on building, deploying, administering, and evaluating the security of ESMira, an open-source psychological research platform, using Docker within a Linux environment.

ESMira supports ecological momentary assessment (EMA), a research methodology that involves repeatedly collecting information about participants' experiences, behaviors, and psychological states in their everyday environments.

The project demonstrates the deployment of a functional research platform while examining security considerations associated with the storage, accessibility, integrity, and management of psychological research data.

### 1.2 Project Selection

I selected ESMira because it allowed me to combine my academic background in cybersecurity with my interests in psychology, behavioral assessment, and quantitative research.

Psychological research platforms may process sensitive participant information, making secure system administration an important consideration. This project provided an opportunity to examine how containerization, Linux permissions, network configuration, and dependency management can contribute to protecting research data.

Beyond deploying the application, I conducted a secondary analysis of an existing occupational stress dataset and developed a demonstration EMA questionnaire to evaluate the platform's data collection and management capabilities.

### 1.3 Repository Information

| Attribute | Details |
|---|---|
| Project | ESMira-web |
| Version | 3.7.3 |
| License | GNU Affero General Public License v3.0 |
| Primary Technologies | PHP, TypeScript, Apache |
| Deployment Method | Docker |
| Repository | [ESMira-web on GitHub](https://github.com/KL-Psychological-Methodology/ESMira-web) |


### 1.4 Project Objectives

- Review the open-source repository, application dependencies, and Docker configuration.
- Build and deploy ESMira locally using Docker.
- Identify, document, and resolve technical implementation issues.
- Evaluate file permissions, data integrity, persistent storage, and network exposure.
- Identify reported vulnerabilities in application dependencies.
- Conduct an exploratory statistical analysis of an existing psychological research dataset.
- Design and configure a demonstration ecological momentary assessment study.
- Verify questionnaire submission, server-side storage, administrator retrieval, and CSV export.
- Reflect on the relationship between secure system administration and psychological research data management.

---

## 2. Technical Environment

### 2.1 System Configuration

The project was implemented on a Windows host using Windows Subsystem for Linux 2 (WSL2). Ubuntu provided the Linux environment necessary for application compilation, Docker deployment, command-line administration, and security testing.

Visual Studio Code was used to review source code, execute terminal commands, and maintain project documentation.

| Component | Configuration |
|---|---|
| Host Operating System | Windows |
| Linux Environment | Ubuntu 26.04 through WSL2 |
| Architecture | x86_64 |
| Development Environment | Visual Studio Code |
| Version Control | Git and GitHub Desktop |
| Docker Engine | 29.9.2 |
| Docker Compose | 5.6.1 |
| Node.js | 22.22.1 |
| npm | 9.2.0 |
| PHP | 8.5.12 |
| Apache | 2.4.69 |
| Python | 3.12 |
| Local Application Port | 8080 |

### 2.2 Technology Roles

- **WSL2:** Provided the Linux environment for application deployment and system administration.
- **Docker:** Enabled containerized application deployment, isolated processes, and persistent storage.
- **Node.js and npm:** Managed frontend dependencies and application compilation.
- **PHP and Apache:** Provided the backend runtime and web server.
- **Python:** Supported statistical analysis of psychological research data.
- **GitHub Desktop:** Facilitated cloning the open-source repository.

### 2.3 Environment Verification

The following commands were used to verify the availability and versions of the required technologies:

```bash
docker --version
docker compose version
node --version
npm --version
```


### 2.4 Project Directory Structure

The project was organized into separate directories to distinguish application source code, research data, documentation, and technical evidence.

```text
IA462-ESMira-Project/
├── ESMira-web/
├── Documentation/
│   ├── Graphs/
│   ├── PROJECT_WRITEUP.md
│   ├── ESMira_TEST001_Response.csv
│   ├── npm-audit.txt
│   ├── npm-audit-production.txt
│   ├── stress-correlations.txt
│   └── stress-descriptive.txt
├── Research_Data/
├── Screenshots/
└── Recordings/
```

This organizational structure supported reproducibility, troubleshooting, and documentation while keeping the original application repository separate from project-specific research materials.

---

## 3. Repository and Application Architecture

### 3.1 Repository Review

Before deploying ESMira, I reviewed its GitHub repository to understand the application's structure, installation requirements, licensing, and deployment configuration.

The following files were examined:

| File | Purpose |
|---|---|
| README.md | Project overview and installation information |
| LICENSE | Open-source licensing requirements |
| Dockerfile | Container image build instructions |
| docker-compose.yml | Container deployment configuration |
| package.json | Application dependencies and build scripts |
| docker-entrypoint.sh | Container initialization and startup |
| .dockerignore | Files excluded from the Docker build context |


### 3.2 Repository Cloning

The repository was cloned using GitHub Desktop and stored in the ESMira-web directory within the main project folder.


### 3.3 Dockerfile Analysis

The existing Dockerfile was reviewed to determine how ESMira's container image was constructed.

The Dockerfile performs several important functions:

- Uses php:8.5.12-apache as the base image.
- Installs required PHP extensions and supporting dependencies.
- Copies the compiled application files into /var/www/html.
- Configures application ownership and Apache modules.
- Defines persistent storage locations.
- Executes an initialization script before starting Apache.


### 3.4 Docker Compose Analysis

The original Docker Compose configuration was also reviewed. It referenced a prebuilt ESMira image and defined network ports and persistent storage locations.

Rather than deploying the prebuilt image, I chose to compile the application and build a local Docker image directly from its source code. This approach allowed me to demonstrate the complete build process and exercise greater control over the deployment configuration.


### 3.5 Application Dependencies

The package.json file was examined to identify frontend dependencies and available build scripts.

Node.js and npm were required to install these dependencies and compile the application before constructing the Docker image.


### 3.6 Application Architecture

The deployed environment consisted of two separate Docker images: one for hosting the ESMira application and another for performing statistical analysis of the external research dataset.

The ESMira application handled questionnaire configuration, participant submissions, data storage, and administrator access. The separate Python environment performed statistical analysis without modifying the original research dataset.

This separation reduced unnecessary interaction between the web application and the external research data.

The external dataset was not imported into ESMira. It was maintained separately and accessed through a dedicated Docker volume.

---

## 4. Application Build and Docker Deployment

### 4.1 Installation of Required Dependencies

Before building the application, Node.js and npm were installed within the Ubuntu environment.

```bash
sudo apt update
sudo apt install nodejs npm
```

The installed versions were verified using:

```bash
node --version
npm --version
```

Node.js version 22.22.1 and npm version 9.2.0 were successfully installed.


### 4.2 Frontend Dependency Installation

From the ESMira-web repository directory, the following command was executed:

```bash
npm install
```

The installation added 394 packages required by the application.

However, npm identified 48 dependency vulnerabilities:

| Severity | Number |
|---|---:|
| Low | 1 |
| Moderate | 30 |
| High | 17 |
| Total | 48 |

These findings were documented for further investigation in the security assessment section.


### 4.3 Production Application Build

ESMira's frontend application was compiled using the production build script defined in package.json.

```bash
npm run prod
```

Webpack successfully compiled the application and generated the distribution files within the dist directory.

The compilation produced performance-related warnings concerning asset and entry-point sizes. These warnings did not prevent the application from building successfully.


### 4.4 Docker Image Construction

After compiling the application, the Docker image was constructed from the existing Dockerfile.

```bash
docker build -t esmira-local:3.7.3 .
```

The image was assigned the name esmira-local and the version tag 3.7.3 to distinguish it from the publicly distributed ESMira image.


The image was subsequently rebuilt after correcting a Windows-style line-ending issue in the container initialization script. This correction is discussed in Section 5.

### 4.5 Container Deployment

The application was deployed using the following Docker command:

```bash
docker run -d \
  --name esmira-local \
  -p 127.0.0.1:8080:80 \
  -v esmira-data:/var/www/html/esmira_data \
  -v esmira-config:/var/www/html/backend/config \
  -v esmira-apache:/etc/apache2/sites-enabled \
  esmira-local:3.7.3
```

Each deployment parameter served a specific administrative or security purpose.

| Parameter | Purpose |
|---|---|
| -d | Runs the container in detached mode |
| --name esmira-local | Assigns an identifiable container name |
| -p 127.0.0.1:8080:80 | Maps the container's HTTP service to the host's loopback interface |
| esmira-data | Preserves application and research data |
| esmira-config | Preserves backend configuration |
| esmira-apache | Preserves Apache site configuration |
| esmira-local:3.7.3 | Specifies the locally constructed image |

Binding the application to 127.0.0.1 rather than all host interfaces was intended to limit direct network exposure during local development and testing.

The named Docker volumes allowed application data and configuration to persist independently of the container's writable filesystem.

### 4.6 Container Status and Log Verification

The container's operational status and startup logs were examined using:

```bash
docker ps -a
docker logs esmira-local
```

The container successfully started Apache and remained operational.

The logs identified the following runtime components:

- Apache 2.4.69
- PHP 8.5.12
- OpenSSL 3.5.9

Apache generated a warning concerning the absence of a fully qualified server name. However, this warning did not prevent the web server from operating.

![Successful container startup](../Screenshots/19_ESMira_Container_Startup.png)

*Figure 12. Verification of container execution and Apache startup logs.*

### 4.7 Initial Application Configuration

Following successful deployment, ESMira was accessed through a web browser at:

http://localhost:8080

The initial configuration process was completed, including the creation of an administrator account and configuration of the application's server directory.

Administrator credentials are intentionally excluded from this documentation.


### 4.8 Container Lifecycle Management

The following commands were used to stop and restart the application without rebuilding its image:

```bash
docker stop esmira-local
docker start esmira-local
```

Persistent Docker volumes allowed application configuration and stored data to remain available between sessions.

### 4.9 Deployment Results

The application was successfully compiled, packaged into a Docker image, deployed within a Linux environment, and accessed through a local web browser.

The deployment established a functional environment for subsequent security testing, questionnaire development, and psychological research demonstrations.

---

## 5. Technical Troubleshooting

Several technical issues were encountered during the installation, compilation, and deployment of ESMira. Each issue was investigated and documented to demonstrate practical troubleshooting and system administration skills.

### 5.1 Docker Command Not Recognized in PowerShell

#### Issue

After installing Docker Desktop on Windows, the Docker command was not recognized when executed through PowerShell.

This prevented Docker commands from being executed within the initial terminal environment.


#### Resolution

Rather than continuing deployment through PowerShell, I switched to the Ubuntu environment through Windows Subsystem for Linux.

The following commands confirmed that Docker was available within WSL:

```bash
docker --version
docker compose version
```

Docker Engine and Docker Compose were successfully recognized, allowing the project to continue within the Linux environment.

#### Lesson Learned

Software installation does not necessarily guarantee that its command-line tools are accessible from every terminal environment. Verifying executable availability and understanding the differences between Windows and Linux environments are important administrative practices.

### 5.2 APT Package Download Failure

#### Issue

During the installation of Node.js and npm, the APT package manager encountered an HTTP 404 error while attempting to download a required linux-libc-dev package.


#### Investigation

The error suggested that the local package index referenced a package version that was no longer available from the configured repository.

#### Resolution

The local package index was refreshed, and the installation was attempted again.

```bash
sudo apt update
sudo apt install nodejs npm
```

The installation completed successfully, and both Node.js and npm were verified.

```bash
node --version
npm --version
```

#### Lesson Learned

Maintaining current package indexes is essential for reliable dependency installation. Package installation failures should be investigated before attempting unnecessary system modifications or software reinstallation.

### 5.3 Windows and Linux Line-Ending Compatibility

#### Issue

Following the initial Docker image build, I inspected the application's docker-entrypoint.sh script to verify its startup behavior.

The inspection identified Windows-style carriage return and line feed (CRLF) characters within the shell script.

Linux shell scripts generally use line feed (LF) characters. CRLF characters can cause interpreter errors or unexpected behavior when scripts are executed within Linux containers.

#### Investigation

The following commands were used to inspect the script:

```bash
file docker-entrypoint.sh
tail -n 5 docker-entrypoint.sh | cat -A
```

The output revealed carriage return characters represented as ^M.

![CRLF line-ending issue](../Screenshots/16_CRLF_Line_Ending_Issue.png)

*Figure 16. Identification of Windows-style line endings in the container initialization script.*

#### Resolution

The carriage return characters were removed using the sed command:

```bash
sed -i 's/\r$//' docker-entrypoint.sh
```

The script was then inspected again:

```bash
file docker-entrypoint.sh
tail -n 5 docker-entrypoint.sh | cat -A
```

The verification confirmed that the Windows-style carriage return characters had been removed.

![Corrected line endings](../Screenshots/17_CRLF_Issue_Resolved.png)

*Figure 17. Verification of corrected Linux-compatible line endings.*

The Docker image was subsequently rebuilt:

```bash
docker build -t esmira-local:3.7.3 .
```


This was a preventive correction performed before container deployment. An actual container startup failure caused by the line endings was not observed.

#### Lesson Learned

Cross-platform development can introduce file-format compatibility issues. Inspecting initialization scripts before deployment can prevent avoidable runtime errors and improve deployment reliability.

### 5.4 Application Build Warnings

The production compilation process generated warnings related to JavaScript asset sizes, entry-point sizes, and outdated browser compatibility information.

These warnings were reviewed but did not prevent successful compilation or deployment.

Although no immediate correction was required for this demonstration, application performance and dependency maintenance should be considered before production deployment.

### 5.5 Apache Server Name Warning

The Apache startup logs included an AH00558 warning indicating that the web server could not reliably determine its fully qualified domain name.

The warning was identified through:

```bash
docker logs esmira-local
```

The container remained operational, and the ESMira application was successfully accessed through the local browser.

Because the application was deployed as a local demonstration rather than a publicly hosted service, the warning did not require immediate remediation.

### 5.6 Troubleshooting Summary

| Issue | Corrective Action | Outcome |
|---|---|---|
| Docker not recognized in PowerShell | Switched to the WSL environment | Docker operational |
| APT package download failure | Refreshed package indexes and retried installation | Dependencies installed |
| CRLF line endings | Converted shell script to LF and rebuilt image | Compatibility issue corrected |
| Webpack build warnings | Reviewed compilation output | Build successful |
| Apache server name warning | Reviewed logs and verified application availability | Application operational |

The troubleshooting process demonstrated the importance of inspecting error messages, verifying environmental assumptions, applying targeted corrections, and confirming successful outcomes before proceeding.

Not every warning represented a deployment failure. Distinguishing critical errors from non-blocking warnings was an important part of the troubleshooting process.

---

## 6. Security Assessment

The security assessment examined several aspects of the containerized environment, including network exposure, file permissions, data integrity, persistent storage, application access protection, and dependency vulnerabilities.

All security tests were conducted locally within the authorized project environment.

### 6.1 Network Exposure

The ESMira container was deployed using the following port configuration:

```bash
-p 127.0.0.1:8080:80
```

This configuration bound the application to the host's loopback interface rather than exposing it through all network interfaces.

Because the project involved psychological research data and administrator functionality, limiting unnecessary network exposure was an important preventive security measure.

The application was accessed locally through http://localhost:8080. External network accessibility was not independently tested.

### 6.2 Research Data Storage

A separate Docker volume was created to store the external psychological research dataset.

```bash
docker volume create esmira-research-data
docker volume inspect esmira-research-data
```

The dataset was transferred into the dedicated volume using a temporary container.

```bash
docker run --rm --network none \
  --entrypoint /bin/sh \
  -v esmira-research-data:/research \
  -v "$(realpath ../Research_Data):/source:ro" \
  esmira-local:3.7.3 \
  -c 'cp "/source/Developers stress data.sav" /research/developers-stress.sav && chmod 400 /research/developers-stress.sav && ls -lh /research && sha256sum /research/developers-stress.sav'
```

The original dataset directory was mounted as read-only to prevent accidental modification during the transfer.

The temporary container was also configured with no network connectivity through the `--network none` parameter.

### 6.3 Linux File Permissions

The copied research dataset was assigned the following permissions:

```bash
chmod 400 /research/developers-stress.sav
```

The resulting file permissions were:

```text
-r-------- root root
```

These permissions provided read access to the file owner while denying ordinary group and other-user access.

This configuration demonstrated the principle of least privilege by restricting unnecessary access to the research dataset.

![Research data permissions and integrity](../Screenshots/22_Research_Data_Permissions_and_Integrity.png)

*Figure 19. Research dataset ownership, permissions, and integrity verification.*

### 6.4 SHA-256 Data Integrity Verification

The original dataset and its containerized copy were examined using SHA-256 cryptographic hashing.

Both files produced the following hash:

```text
efa9e3213a2aed519fb941cf56b330227bf92f47ef6ded18917d30d7891c9add
```

The matching hashes provided evidence that the dataset remained unchanged during the transfer process.

This is particularly important in quantitative research because unintended modifications to raw data can affect statistical results, reproducibility, and research conclusions.

Hash verification demonstrated file integrity but did not provide encryption or independently establish the authenticity of the original dataset.

### 6.5 Unauthorized File Access Test

To evaluate whether the configured file permissions restricted access, a temporary container was executed using the www-data account.

```bash
docker run --rm --network none \
  --user www-data \
  --cap-drop ALL \
  --entrypoint /bin/sh \
  -v esmira-research-data:/research:ro \
  esmira-local:3.7.3 \
  -c 'id; sha256sum /research/developers-stress.sav'
```

The container executed the command using UID 33, corresponding to the www-data account.

The attempt to read the dataset returned:

```text
Permission denied
```

The result demonstrated that an account without the required file permissions could not read the dataset under the tested configuration.

![Unauthorized research data access test](../Screenshots/23_Research_Data_Access_Control_Test.png)

*Figure 20. Research dataset access denied to the www-data account.*

The test was limited to the configured account and permissions. It did not establish protection against privileged administrators or compromised Docker access.

### 6.6 Persistent Storage and Authorized Access

A second temporary container was created to verify that the dataset remained available after the previous container had been removed.

```bash
docker run --rm --network none \
  --user 0:0 \
  --cap-drop ALL \
  --entrypoint /bin/sh \
  -v esmira-research-data:/research:ro \
  esmira-local:3.7.3 \
  -c 'id; ls -lh /research; sha256sum /research/developers-stress.sav'
```

The dataset remained accessible to its owner, and the SHA-256 hash remained unchanged.

This demonstrated two important properties:

- The Docker volume preserved the dataset independently of temporary container instances.
- The authorized file owner retained read access without requiring write access.

![Persistent research data verification](../Screenshots/24_Research_Data_Persistence_Test.png)

*Figure 21. Verification of persistent storage and unchanged dataset integrity.*

Persistent storage contributes to data availability but does not replace a dedicated backup and recovery strategy.

### 6.7 Web Application Access Protection

The ESMira application was tested using unauthenticated HTTP requests to determine whether its internal data directory could be accessed directly through the web server.

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  http://localhost:8080/

curl -s -o /dev/null -w "%{http_code}\n" \
  http://localhost:8080/esmira_data/

curl -s -o /dev/null -w "%{http_code}\n" \
  http://localhost:8080/esmira_data/VERSION
```

The following results were observed:

| Requested Resource | HTTP Status | Interpretation |
|---|---:|---|
| Application homepage | 200 | Application accessible |
| Internal data directory | 403 | Access forbidden |
| Internal VERSION file | 403 | Access forbidden |

![ESMira web access protection](../Screenshots/25_ESMira_Web_Access_Protection.png)

*Figure 22. HTTP verification of application accessibility and internal data protection.*

These results indicated that the tested internal resources were protected against direct, unauthenticated HTTP requests.

An additional test involving an actual questionnaire response file was conducted during the demonstration study described in Section 8.

### 6.8 Dependency Vulnerability Assessment

During dependency installation, npm reported 48 vulnerabilities within the application's dependency tree.

To investigate these findings further, the following commands were executed from the ESMira-web repository:

```bash
npm audit
npm audit --omit=dev
```

The audit results were preserved in separate documentation files:

- [Complete npm audit](npm-audit.txt)
- [Production dependency audit](npm-audit-production.txt)

The two saved audit reports contain identical output.

Both assessments reported the following vulnerability distribution:

| Severity | Count | Percentage |
|---|---:|---:|
| Low | 1 | 2.1% |
| Moderate | 30 | 62.5% |
| High | 17 | 35.4% |
| Critical | 0 | 0.0% |
| **Total** | **48** | **100%** |

Several dependencies were associated with reported security concerns.

| Dependency | Reported Security Concern |
|---|---|
| lodash | Code injection and prototype pollution |
| serialize-javascript | Remote code execution and cross-site scripting |
| prosemirror-view | Cross-site scripting |
| fast-uri | Server-side request forgery and path traversal |
| markdown-it | Denial of service |
| postcss | Information disclosure and cross-site scripting |
| minimatch | High-severity vulnerability findings |

![Dependency vulnerability assessment](../Screenshots/26_Dependency_Vulnerability_Assessment.png)

*Figure 23. Vulnerability findings identified through npm audit.*

The identified vulnerabilities were not automatically remediated because forced dependency upgrades could introduce compatibility issues or disrupt the application's functionality.

In particular, the following command was not executed:

```bash
npm audit fix --force
```

Instead, the findings were documented as unresolved security concerns requiring further investigation.

The audit results represent reported vulnerabilities within the dependency tree. Their presence does not independently establish that every vulnerability is exploitable within the deployed application.

Furthermore, npm audit does not constitute a comprehensive vulnerability assessment of the Docker image, PHP runtime, Apache server, or underlying operating system.

### 6.9 Confidentiality, Integrity, and Availability

The security measures implemented throughout the project were evaluated in relation to the CIA triad.

| Security Principle | Demonstrated Measure | Result |
|---|---|---|
| Confidentiality | Restricted Linux file permissions | Unauthorized account denied access |
| Confidentiality | HTTP access protection | Internal resources returned HTTP 403 |
| Confidentiality | Loopback-only port binding | Reduced intended network exposure |
| Integrity | SHA-256 hash verification | Original and copied dataset hashes matched |
| Integrity | Read-only volume mounts | Reduced risk of accidental modification |
| Availability | Persistent Docker volumes | Dataset remained available across temporary container instances |
| Availability | Container lifecycle management | Application could be stopped and restarted |

These measures demonstrated how operating system security concepts can be applied to a psychological research environment.

### 6.10 Security Assessment Limitations

Although the implemented controls produced successful results within the tested environment, several limitations remain:

- The identified dependency vulnerabilities remain unresolved.
- HTTPS and encryption at rest were not implemented.
- A comprehensive container image vulnerability scan was not performed.
- External network accessibility was not independently evaluated.
- The application was not subjected to comprehensive penetration testing.
- Protection against privileged administrators or Docker daemon compromise was not evaluated.
- Persistent storage was demonstrated, but disaster recovery procedures were not tested.

Therefore, the deployment should be considered a functional local academic demonstration rather than a production-ready platform for collecting confidential clinical or psychological research data.

### 6.11 Security Assessment Summary

| Security Test | Observed Result |
|---|---|
| Dataset ownership and permissions | Successfully configured |
| SHA-256 integrity verification | Matching hashes |
| Unauthorized Linux file access | Permission denied |
| Authorized file access | Successful |
| Persistent dataset storage | Verified |
| Application homepage accessibility | HTTP 200 |
| Direct internal data access | HTTP 403 |
| Dependency vulnerability assessment | 48 reported vulnerabilities |
| Dependency remediation | Not performed |

The security assessment demonstrated successful implementation of several preventive controls while identifying unresolved risks that would require attention before production deployment.

---

## 7. Psychological Research Data Analysis

### 7.1 Research Objective

Beyond deploying and evaluating the security of ESMira, this project explored how containerized environments can support quantitative psychological research.

An existing occupational stress dataset was selected to investigate relationships between psychological stress and several work-related factors among software developers.

The primary research question was:

> What relationships exist between workload, mental fatigue, distraction, and psychological stress among software developers?

This analysis was exploratory and intended to demonstrate the integration of psychological research, statistical computing, and secure data administration.

### 7.2 Dataset Information

The dataset was obtained from Mendeley Data and originally published by Palacio, Borrego, and Castro (2022).

| Attribute | Description |
|---|---|
| Dataset | Software developers and stress data |
| Publication Year | 2022 |
| Participants | 30 |
| Variables | 35 |
| File Format | SPSS (.sav) |
| Population | Novice software developers in Northwest Mexico |
| Research Design | Cross-sectional |
| License | Creative Commons Attribution 4.0 |
| Source | [Mendeley Data](https://data.mendeley.com/datasets/mfrcwxg75h/1) |
| DOI | 10.17632/mfrcwxg75h.1 |

The dataset contained occupational stress measurements, work-related variables, and physiological measurements.

Only selected quantitative variables were included in the present analysis.

### 7.3 Variable Selection

Several variables were originally labeled in Spanish. Their corresponding English descriptions are presented below.

| Original Variable | English Description | Analytical Role |
|---|---|---|
| Total | Occupational stress score | Outcome variable |
| Carga | Workload | Correlate of interest |
| Fátiga | Mental fatigue | Correlate of interest |
| Distracción | Work-related distraction | Correlate of interest |
| Resultado | Stress classification | Descriptive variable |

Occupational stress was treated as the primary outcome of interest. Workload, fatigue, and distraction were examined for statistical associations with occupational stress.

### 7.4 Containerized Statistical Environment

A separate Docker image was constructed to perform statistical analysis without installing additional analytical dependencies within the ESMira web application container.

The following command was used to construct the analytical environment:

```bash
docker build -t esmira-analysis:local - <<'EOF'
FROM python:3.12-slim
RUN pip install --no-cache-dir pandas pyreadstat scipy matplotlib
WORKDIR /analysis
EOF
```

The analytical environment included the following Python libraries:

| Library | Purpose |
|---|---|
| pandas | Data manipulation and descriptive statistics |
| pyreadstat | Reading SPSS dataset files |
| scipy | Statistical hypothesis testing and correlation analysis |
| matplotlib | Statistical visualization |

The analysis container was operated separately from the ESMira application.

Its configuration included:

- A read-only mount of the research data volume.
- Disabled container networking.
- Removal of Linux capabilities.
- Temporary container execution.
- Preservation of the original research dataset.

The following command structure was used to execute Python analysis scripts:

```bash
docker run --rm -i \
  --network none \
  --cap-drop ALL \
  -v esmira-research-data:/research:ro \
  esmira-analysis:local python -
```

This approach demonstrated how statistical analysis could be performed within an isolated and reproducible computational environment.

The external research dataset was not uploaded to ESMira or combined with the demonstration questionnaire responses.

### 7.5 Data Inspection and Preparation

The SPSS dataset was loaded using the pyreadstat library.

The dataset contained 30 observations and 35 variables.

Initial inspection identified the relevant variable names, numerical measurements, and stress classification labels.

No pandas-recognized missing values were identified during the initial inspection. However, a comprehensive investigation of special missing-value codes and all original dataset fields was outside the scope of this project.

The original dataset remained unchanged throughout the analysis.

### 7.6 Descriptive Statistics

Descriptive statistics were calculated to summarize the distribution of occupational stress and the selected work-related variables.

| Variable | N | Mean | SD | Minimum | Median | Maximum |
|---|---:|---:|---:|---:|---:|---:|
| Occupational stress | 30 | 34.30 | 10.54 | 17 | 31.50 | 60 |
| Workload | 30 | 58.00 | 21.62 | 24 | 54.00 | 100 |
| Mental fatigue | 30 | 23.50 | 10.18 | 0 | 25.00 | 40 |
| Distraction | 30 | 23.67 | 20.38 | 0 | 20.00 | 60 |

The mean occupational stress score was 34.30, with a standard deviation of 10.54.

The observed scores ranged from 17 to 60, indicating variation in occupational stress across the participants.

Workload and distraction demonstrated considerable variability within the sample. However, direct comparisons between the numerical means of different variables should be interpreted cautiously because the variables may use different measurement scales.


The complete descriptive statistical output is available in:

[Descriptive Statistics Output](stress-descriptive.txt)

### 7.7 Occupational Stress Classification

Participants were classified according to the stress categories provided within the original dataset.

| Stress Classification | Frequency | Percentage |
|---|---:|---:|
| No stress | 3 | 10.0% |
| Light stress | 16 | 53.3% |
| Regular stress | 9 | 30.0% |
| Severe stress | 2 | 6.7% |
| **Total** | **30** | **100.0%** |

The term "Regular stress" follows the original SPSS value label. The dataset's published documentation refers to this category as moderate stress.

Within this sample:

- 90% of participants were classified as experiencing some degree of occupational stress.
- 53.3% were classified as experiencing light stress.
- 36.7% were classified as experiencing regular or severe stress.

These percentages describe the sampled participants and should not be interpreted as population-level prevalence estimates for software developers.

![Occupational stress distribution](Graphs/stress_distribution.png)

*Figure 25. Distribution of occupational stress classifications among the sampled software developers.*

### 7.8 Statistical Hypotheses

Three exploratory relationships were examined.

For each work-related variable, the null hypothesis stated that no population-level association existed between the selected variable and occupational stress.

The alternative hypothesis stated that an association existed.

The following relationships were evaluated:

1. Workload and occupational stress.
2. Mental fatigue and occupational stress.
3. Distraction and occupational stress.

All statistical tests were interpreted using a nominal significance level of alpha = .05.

Because this was an exploratory secondary analysis, no causal relationships were hypothesized or established.

### 7.9 Normality Assessment

The Shapiro-Wilk test was used to investigate whether the selected variables demonstrated statistically detectable departures from normality.

| Variable | Shapiro-Wilk W | p-value |
|---|---:|---:|
| Occupational stress | .953 | .2075 |
| Workload | .933 | .0586 |
| Mental fatigue | .950 | .1689 |
| Distraction | .885 | .0037 |

Occupational stress, workload, and mental fatigue did not demonstrate statistically significant departures from normality at the .05 significance level.

However, failure to reject the normality hypothesis does not establish that a distribution is perfectly normal.

Distraction demonstrated a statistically significant departure from normality, W = .885, p = .0037.

Both Pearson and Spearman correlations were calculated to compare linear and rank-based associations.

The normality tests alone did not establish that all assumptions of Pearson correlation were satisfied.

### 7.10 Pearson Correlation Analysis

Pearson correlation coefficients were calculated to examine linear relationships between occupational stress and the selected work-related variables.

| Relationship | Pearson r | p-value | Significant at .05 |
|---|---:|---:|---|
| Workload and stress | -.177 | .3493 | No |
| Mental fatigue and stress | .096 | .6141 | No |
| Distraction and stress | .267 | .1540 | No |

None of the Pearson correlations reached statistical significance.

Workload demonstrated a weak negative association with occupational stress.

Mental fatigue demonstrated a negligible positive association with occupational stress.

Distraction demonstrated a weak positive association with occupational stress.

These results did not provide sufficient statistical evidence to reject the corresponding null hypotheses.

### 7.11 Spearman Correlation Analysis

Spearman rank-order correlations were calculated as an additional exploratory analysis.

| Relationship | Spearman rho | p-value | Significant at .05 |
|---|---:|---:|---|
| Workload and stress | -.191 | .3125 | No |
| Mental fatigue and stress | .049 | .7970 | No |
| Distraction and stress | .367 | .0458 | Yes, unadjusted |

Distraction demonstrated a positive rank-based association with occupational stress, rho = .367, p = .0458.

This finding suggested that higher distraction measurements tended to correspond with higher occupational stress scores within the sample.

However, the result was only statistically significant at the unadjusted .05 significance level.

Applying a Bonferroni correction across the three Spearman correlation tests would produce an adjusted significance threshold of approximately .0167.

The distraction finding would not remain statistically significant under this correction.

Therefore, the observed association should be interpreted as preliminary and exploratory rather than conclusive.

![Correlation analysis results](../Screenshots/28_Psychological_Data_Correlation_Analysis.png)

*Figure 26. Pearson and Spearman correlation results generated within the isolated Python environment.*

The complete statistical output is available in:

[Correlation Analysis Output](stress-correlations.txt)

### 7.12 Statistical Visualization

Matplotlib was used to generate visual representations of the research findings.

#### Workload and Occupational Stress

![Workload and occupational stress](Graphs/workload_vs_stress.png)

*Figure 27. Relationship between workload and occupational stress.*

The observed correlation was weak and negative. Neither the Pearson nor Spearman correlation reached statistical significance.

#### Mental Fatigue and Occupational Stress

![Mental fatigue and occupational stress](Graphs/fatigue_vs_stress.png)

*Figure 28. Relationship between mental fatigue and occupational stress.*

The correlation coefficients indicated little evidence of an association between mental fatigue and occupational stress within this sample.

#### Distraction and Occupational Stress

![Distraction and occupational stress](Graphs/distraction_vs_stress.png)

*Figure 29. Relationship between distraction and occupational stress.*

Distraction demonstrated a positive association with occupational stress. The rank-based relationship was nominally significant before adjustment for multiple comparisons.

These visualizations provided an additional method for examining the distribution and relationships of the selected variables.

### 7.13 Psychological Interpretation

The exploratory findings suggested that work-related distraction may warrant further investigation as a potential correlate of occupational stress among software developers.

Repeated interruptions, difficulties maintaining attention, and competing work demands may contribute to experiences of occupational distress. However, these possible explanations were not directly established by the present analysis.

The absence of statistically significant relationships involving workload and fatigue should not be interpreted as evidence that these factors are unrelated to occupational stress in all populations.

Psychological experiences may vary considerably across individuals, occupational environments, coping strategies, and contextual circumstances.

The original cross-sectional dataset provided a limited representation of these experiences.

These considerations motivated the development of a demonstration ecological momentary assessment study, which could illustrate how repeated measurements might capture changes in psychological functioning over time.

### 7.14 Research Limitations

Several limitations should be considered when interpreting the findings:

- The sample contained only 30 participants.
- The dataset represented a specific occupational and geographical population.
- The original research design was cross-sectional.
- Correlation does not establish causation.
- Potential confounding variables were not statistically controlled.
- Multiple statistical comparisons increased the possibility of Type I error.
- The distraction finding did not survive Bonferroni correction.
- The analysis did not incorporate all 35 available variables.
- No independent replication was conducted.
- No clinical diagnoses or treatment outcomes were assessed.

The analysis was conducted as an educational demonstration of quantitative research methods within a containerized environment.

It was not intended to establish new clinical conclusions or generalizable occupational health recommendations.

### 7.15 Security and Research Integration

The statistical analysis demonstrated how operating system security principles can support psychological research.

Read-only data access reduced the risk of accidental modification to the original dataset.

SHA-256 verification provided evidence of file integrity, while Docker volumes supported persistent storage.

Separating the analytical environment from the web application reduced unnecessary interaction between application services and research data.

The analysis therefore illustrated how cybersecurity and system administration can contribute to responsible and reproducible psychological research.

---

## 8. Ecological Momentary Assessment Study Implementation

### 8.1 Demonstration Study Objective

Following the exploratory analysis of the occupational stress dataset, a demonstration ecological momentary assessment study was developed using the deployed ESMira application.

The purpose was to evaluate ESMira's practical research functionality rather than merely demonstrate that its web interface could be accessed.

Ecological momentary assessment involves repeatedly collecting information about experiences and behaviors within participants' everyday environments.

This approach may provide information about changes in psychological functioning that are difficult to capture through a single retrospective assessment.

ESMira was developed specifically to support experience sampling and related repeated-measurement research designs (Lewetz & Stieger, 2024).

### 8.2 Study Configuration

The following demonstration study was created through the ESMira administrator interface.

| Attribute | Configuration |
|---|---|
| Study Title | Occupational Stress and Behavioral Functioning Among Technology Professionals |
| Study ID | 8490 |
| Questionnaire | Daily Occupational Stress and Behavioral Assessment |
| Questionnaire ID | 69683 |
| Study Design | Repeated-measurement demonstration |
| Assessment Frequency | Three times daily |
| Research Platform | Locally deployed ESMira |
| Participant Recruitment | None |
| Test Participant | TEST001 |

The study was designed to demonstrate the collection of information concerning occupational stress, mental fatigue, work-related rumination, coping responses, repetitive checking, and functional impairment.

No actual participants were recruited.

### 8.3 Questionnaire Development

A nine-item questionnaire was developed to demonstrate the assessment of psychological experiences and behavioral responses associated with occupational stress.

The questionnaire was organized into two pages.

| Variable | Construct | Response Format |
|---|---|---|
| workload | Perceived mental workload | 0-10 rating scale |
| distraction | Frequency of work-related distraction | 0-10 rating scale |
| distress | Work-related psychological distress | 0-10 rating scale |
| fatigue | Perceived mental exhaustion | 0-10 rating scale |
| rumination | Difficulty disengaging from work-related thoughts | 0-10 rating scale |
| repetitive_checking | Repeated checking of completed work | 0-10 rating scale |
| coping_behavior | Primary response to work-related distress | Single-choice response |
| relief | Immediate relief following the coping response | 0-10 rating scale |
| functional_impairment | Interference with activities outside work | 0-10 rating scale |

The questionnaire incorporated both psychological and behavioral measurements.

Rather than exclusively assessing distress intensity, the questionnaire also examined how an individual responded to distress and whether the selected response produced immediate relief.

This structure was inspired by behavioral assessment principles, which emphasize examining behavior in relation to its context and consequences.

However, the questionnaire was developed solely for demonstration purposes and was not a validated psychological assessment instrument.

### 8.4 Questionnaire Preview

The questionnaire was reviewed using ESMira's preview functionality before enabling participant access.

This allowed the response formats, item wording, numerical scales, and questionnaire organization to be inspected.

![Questionnaire preview page one](../Screenshots/29A_Questionnaire_Preview.png)

*Figure 30. First page of the occupational stress questionnaire.*


The coping behavior item was configured as a single-choice response to identify the participant's primary response to work-related distress.

Available responses included taking a break, continuing to work, seeking assistance or reassurance, repeatedly checking work, engaging in an unrelated activity, and other applicable responses.

### 8.5 Ecological Momentary Assessment Scheduling

The questionnaire was configured to repeat daily at three predetermined times.

| Assessment | Scheduled Time |
|---|---|
| Morning | 10:00 AM |
| Afternoon | 2:00 PM |
| Evening | 7:00 PM |

The scheduled assessments were intended to demonstrate how repeated measurements could capture changes in occupational stress and behavioral functioning throughout the day.

![EMA assessment scheduling](../Screenshots/30_EMA_Assessment_Schedule.png)

*Figure 32. Configuration of repeated daily assessment invitations.*

The scheduling configuration was successfully created and inspected.

Actual delivery of scheduled notifications to participant devices was not independently tested.

### 8.6 Server-Side Study Data Structure

After configuring the study, its corresponding data directory was examined through Docker.

The study was stored under the following application directory:

```text
/var/www/html/esmira_data/studies/8490/
```

The questionnaire response file was located at:

```text
/var/www/html/esmira_data/studies/8490/responses/69683.csv
```

The response file initially contained column headers without participant observations.

The headers included questionnaire variables and administrative metadata associated with participant submissions.


This demonstrated that ESMira generated structured storage locations for configured studies and questionnaires.

### 8.7 Test Participant Submission

To evaluate the complete data collection process, the study was temporarily published within the locally deployed ESMira environment.

A separate browser session was opened to access the participant interface.

A fictional participant identifier, TEST001, was used to complete the questionnaire.

The following test responses were submitted:

| Variable | Submitted Response |
|---|---|
| Workload | 7 |
| Distraction | 8 |
| Distress | 6 |
| Fatigue | 5 |
| Rumination | 7 |
| Repetitive checking | 4 |
| Coping behavior | Took a break |
| Immediate relief | 6 |
| Functional impairment | 4 |

These responses were intentionally selected for functional testing and did not represent actual psychological measurements.

Following submission, the application displayed a successful completion message.

![Successful questionnaire submission](../Screenshots/32_ESMira_Test_Response_Submission.png)

*Figure 34. Successful submission of the fictional participant's questionnaire.*

### 8.8 Server-Side Response Verification

After submitting the questionnaire, the response file was examined directly through the Docker container.

The following command was used to determine the number of lines within the CSV file:

```bash
docker exec esmira-local awk 'END {print "Total lines:", NR}' \
  /var/www/html/esmira_data/studies/8490/responses/69683.csv
```

The command returned:

```text
Total lines: 2
```

This indicated that the file contained one header row and one participant response.

The most recent response was inspected using:

```bash
docker exec esmira-local tail -n 1 \
  /var/www/html/esmira_data/studies/8490/responses/69683.csv
```

The stored record contained the fictional participant identifier, submission metadata, questionnaire information, and all nine submitted responses.

Every stored questionnaire response matched its corresponding submitted value.

This confirmed successful transmission and storage of the demonstration data.

### 8.9 Questionnaire Response Access Protection

After verifying the existence of the participant response file, an unauthenticated HTTP request was performed to determine whether the file could be retrieved directly through the web server.

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  http://localhost:8080/esmira_data/studies/8490/responses/69683.csv
```

The request returned:

```text
403
```

The HTTP 403 response indicated that the web server denied the tested direct-access request.

![Response storage and access protection](../Screenshots/33_ESMira_Response_Storage_and_Access_Protection.png)

*Figure 35. Verification of successful response storage and denial of direct unauthenticated HTTP access.*

This test was particularly relevant because it involved an actual stored questionnaire response rather than an empty directory or application configuration file.

The result demonstrated protection against the specific access attempt performed. It did not establish that all possible unauthorized access methods would be prevented.

### 8.10 Authorized Administrator Data Retrieval

The ESMira administrator interface was subsequently used to retrieve the stored participant response.

The administrator navigated to the application's data management section and opened the questionnaire data table.

The TEST001 record was successfully displayed, including:

- Participant identifier.
- Entry identifier.
- Submission timestamp.
- Application metadata.
- Questionnaire responses.
- Selected coping behavior.



This demonstrated that an authenticated administrator could retrieve the data through the application, while the tested unauthenticated direct HTTP request was denied.

### 8.11 CSV Data Export

The questionnaire response was exported using ESMira's built-in download functionality.

The resulting CSV file was saved within the project documentation directory:

`ESMira_TEST001_Response.csv` (local demonstration export; not included in public portfolio)

The exported file contained the fictional participant's response and associated administrative metadata.

The exported questionnaire values were compared with the original submitted responses and the server-side CSV record.

All nine questionnaire responses were preserved accurately.

This demonstrated successful data portability and the ability to retrieve structured research data for subsequent statistical analysis.

### 8.12 End-to-End Research Data Lifecycle

The demonstration successfully established the following workflow:

```text
Administrator creates study
             |
             v
Questionnaire and schedule configured
             |
             v
Participant accesses questionnaire
             |
             v
Questionnaire response submitted
             |
             v
Response stored within Docker volume
             |
             v
Direct unauthenticated HTTP access denied
             |
             v
Administrator retrieves stored response
             |
             v
Questionnaire data exported as CSV
```

| Functionality Test | Result |
|---|---|
| Study creation | Successful |
| Questionnaire development | Successful |
| Repeated assessment configuration | Successful |
| Participant questionnaire access | Successful |
| Test response submission | Successful |
| Server-side data storage | Verified |
| Response accuracy | Verified |
| Direct unauthenticated file access | HTTP 403 |
| Administrator data retrieval | Successful |
| CSV data export | Successful |
| Scheduled notification delivery | Not independently tested |

### 8.13 Ethical Considerations

The demonstration study was developed exclusively for academic and technical evaluation.

No actual participants were recruited, and no confidential clinical or personally identifiable participant information was collected.

The TEST001 record represented fictional responses created solely to verify application functionality.

The external occupational stress dataset analyzed in Section 7 was obtained from a publicly available research repository.

The external dataset and the fictional questionnaire response were maintained separately.

The demonstration questionnaire was not clinically validated and should not be used for diagnosis, treatment recommendations, or actual psychological assessment without further development and appropriate evaluation.

Any future research involving actual human participants would require consideration of institutional review requirements, informed consent, confidentiality, secure data management, and applicable research regulations.

---

## 9. Security and System Administration Reflection

### 9.1 Relationship to Operating System Security

This project provided an opportunity to apply operating system security and administration concepts within an interdisciplinary research environment.

Although ESMira primarily serves psychological and behavioral research purposes, its functionality depends on reliable system configuration, secure storage, application availability, and appropriate access restrictions.

The project demonstrated that psychological research platforms are also information systems that require responsible administration.

A functioning application alone does not guarantee that the information processed by the application is adequately protected.

### 9.2 Docker and Containerization

Docker supported the deployment of ESMira by packaging its application runtime and dependencies within a containerized environment.

Containerization simplified the management of application services and allowed the web application and statistical environment to operate separately.

The use of dedicated Docker images also established a more reproducible environment for subsequent deployment and research analysis.

However, containerization should not be interpreted as a complete security solution.

Container security depends on appropriate configuration, image maintenance, privilege management, dependency security, network exposure, and protection of the underlying host.

### 9.3 Principle of Least Privilege

The principle of least privilege was demonstrated through restrictive file permissions, read-only volume mounts, and removal of unnecessary Linux capabilities during selected container operations.

The external dataset was configured so that its owner retained read access while the tested unprivileged account was denied access.

This illustrated how operating system permissions can contribute to protecting research data from unnecessary access or modification.

Nevertheless, the controls were limited to the tested configuration and did not establish protection against privileged Docker administrators or host compromise.

### 9.4 Data Integrity and Research Reproducibility

Data integrity is particularly important in psychological research because statistical findings depend on the accuracy and consistency of the underlying observations.

The use of SHA-256 hashing demonstrated that the external dataset remained unchanged during transfer into the Docker volume.

Read-only mounts further reduced the possibility of accidental modification during statistical analysis.

These controls supported the preservation of raw research data and contributed to analytical reproducibility.

The project demonstrated that cybersecurity practices can support research quality in addition to protecting information.

### 9.5 Vulnerability Management

One of the most significant security findings was the identification of 48 reported vulnerabilities within the application's npm dependency tree.

This finding illustrated an important distinction between successful application deployment and application security.

The application compiled and operated successfully despite the reported dependency vulnerabilities.

However, successful functionality did not eliminate the potential risks associated with vulnerable software components.

Automatically forcing dependency upgrades could have introduced compatibility problems, so the findings were documented rather than indiscriminately remediated.

In a production environment, these findings would require further investigation, prioritization, compatibility testing, remediation, and subsequent verification.

### 9.6 Application Access Control

The HTTP access tests demonstrated that the application homepage was accessible while direct requests to selected internal resources were denied.

The questionnaire demonstration extended this evaluation by testing direct access to an actual stored response file.

The administrator interface successfully retrieved the same record through the authenticated application workflow.

This illustrated the importance of distinguishing between authorized application functionality and unrestricted access to underlying data files.

Additional authentication, authorization, session management, and application security testing would be necessary before concluding that the system provides comprehensive access protection.

### 9.7 Persistent Storage and Availability

Docker volumes allowed application configuration and research data to remain available independently of temporary container instances.

Persistent storage is particularly important in research environments because losing collected observations could compromise an entire study.

The project also demonstrated basic container lifecycle management through stopping and restarting the application.

However, persistent volumes alone do not provide comprehensive backup, disaster recovery, or protection against storage failure.

These considerations would require additional administrative planning in a production environment.

### 9.8 Recommended Production Security Improvements

Although the local deployment was functional, several improvements would be necessary before considering its use for actual psychological research.

| Recommended Improvement | Security Purpose |
|---|---|
| Implement HTTPS | Protect data transmitted between clients and the server |
| Remediate dependency vulnerabilities | Reduce risks associated with vulnerable software |
| Perform container image scanning | Identify vulnerabilities beyond npm dependencies |
| Apply regular security updates | Address newly identified security issues |
| Implement stronger authentication | Reduce unauthorized administrator access |
| Review user roles and permissions | Restrict access according to research responsibilities |
| Implement encryption at rest | Protect stored research information |
| Establish secure backups | Reduce the risk of permanent data loss |
| Test disaster recovery | Verify the ability to restore research operations |
| Configure security logging and monitoring | Support incident detection and investigation |
| Conduct comprehensive security testing | Evaluate application and infrastructure security |
| Establish data retention policies | Limit unnecessary storage of sensitive information |
| Pin and document dependency versions | Improve build reproducibility and supply-chain control |

The current deployment should therefore remain a local academic demonstration rather than a production service processing confidential research information.

### 9.9 Personal Reflection

I selected this project because I wanted to explore the relationship between cybersecurity and psychology rather than deploy an application unrelated to my academic interests.

Throughout the project, I gained practical experience with Linux administration, Docker image construction, dependency management, troubleshooting, file permissions, persistent storage, and security evaluation.

The project also allowed me to apply my background in quantitative psychological research through descriptive statistics, correlation analysis, statistical hypothesis testing, and behavioral questionnaire development.

One of the most important lessons was recognizing how the quality of a psychological research platform depends on more than its ability to collect information.

Researchers must also consider how participant information is transmitted, stored, accessed, preserved, and retrieved.

My interests in behavioral assessment and individualized psychological functioning influenced the development of the demonstration questionnaire. Rather than measuring distress alone, I also included behavioral responses, perceived relief, and functional impairment.

Although the questionnaire was not clinically validated, its implementation demonstrated how psychological research questions could be translated into structured data collection procedures.

This project helped me recognize that cybersecurity and system administration can contribute directly to psychological research by supporting confidentiality, data integrity, reproducibility, and responsible information management.

---

## 10. Conclusion

The objective of this project was to build, deploy, administer, and evaluate an open-source application using Docker within a Linux environment.

ESMira was successfully compiled from its source code, packaged into a Docker image, and deployed through Windows Subsystem for Linux.

Several implementation challenges were investigated, including Docker command availability, package installation errors, and cross-platform shell script compatibility.

The security assessment demonstrated restrictive file permissions, SHA-256 integrity verification, persistent storage, network isolation during selected operations, and protection against tested direct unauthenticated HTTP requests.

The project also identified 48 reported npm dependency vulnerabilities, emphasizing the importance of continued security evaluation even when an application operates successfully.

Beyond the technical deployment, a separate Python container was constructed to perform exploratory statistical analysis on an existing occupational stress dataset containing 30 software developers.

Descriptive statistics, normality assessments, correlation analyses, and statistical visualizations were successfully generated without modifying the original dataset.

A demonstration ecological momentary assessment study was subsequently developed within ESMira.

The complete workflow was verified through questionnaire configuration, assessment scheduling, fictional participant submission, server-side storage, administrator data retrieval, HTTP access testing, and CSV export.

All submitted test responses were preserved accurately throughout the demonstrated data collection and retrieval process.

The project successfully integrated operating system security, container administration, psychological research methodology, and quantitative data analysis.

However, unresolved dependency vulnerabilities, limited security testing, the absence of production-level protections, and the unvalidated nature of the questionnaire prevent the current deployment from being considered suitable for actual confidential clinical research.

Overall, this project demonstrated how secure system administration can support the development, operation, and evaluation of psychological research infrastructure.

---

## 11. References

### 11.1 Academic and Research Sources

Lewetz, D., & Stieger, S. (2024). ESMira: A decentralized open-source application for collecting experience sampling data. *Behavior Research Methods, 56*, 4421-4434.

https://doi.org/10.3758/s13428-023-02194-2

Palacio, R., Borrego, G., & Castro, L. A. (2022). *Software developers and stress data* (Version 1) [Data set]. Mendeley Data.

https://doi.org/10.17632/mfrcwxg75h.1

Palacio, R., Cordova, G., Castro, L. A., & Borrego, G. (2022). Profession-centric measures and indicators for occupational stress: An empirical study with novice software developers in Mexico. *IET Software, 16*(4), 405-421.

https://doi.org/10.1049/sfw2.12059

### 11.2 Application and Technical Documentation

- ESMira Web Repository: https://github.com/KL-Psychological-Methodology/ESMira-web

- ESMira Main Repository: https://github.com/KL-Psychological-Methodology/ESMira

- ESMira Wiki: https://github.com/KL-Psychological-Methodology/ESMira/wiki

- Docker Documentation: https://docs.docker.com/

- Docker Volumes: https://docs.docker.com/engine/storage/volumes/

- Docker CLI Reference: https://docs.docker.com/reference/cli/docker/

- npm Audit Documentation: https://docs.npmjs.com/cli/commands/npm-audit

- Python Documentation: https://docs.python.org/3/

- pandas Documentation: https://pandas.pydata.org/docs/

- SciPy Documentation: https://docs.scipy.org/doc/scipy/

- Matplotlib Documentation: https://matplotlib.org/stable/

- pyreadstat Repository: https://github.com/Roche/pyreadstat

### 11.3 Supporting Project Files

The following locally generated files provide additional evidence of the project's technical and statistical results.

| File | Description |
|---|---|
| [npm-audit.txt](npm-audit.txt) | Complete npm vulnerability assessment |
| [npm-audit-production.txt](npm-audit-production.txt) | Production dependency vulnerability assessment |
| [stress-descriptive.txt](stress-descriptive.txt) | Descriptive statistical output |
| [stress-correlations.txt](stress-correlations.txt) | Normality and correlation analysis output |
| `ESMira_TEST001_Response.csv` (local demonstration export; not included in public portfolio) | Exported fictional questionnaire response |
| [Original SPSS Dataset](https://doi.org/10.17632/mfrcwxg75h.1) | External occupational stress research dataset |
| [Stress Distribution](Graphs/stress_distribution.png) | Occupational stress visualization |
| [Workload and Stress](Graphs/workload_vs_stress.png) | Workload correlation visualization |
| [Fatigue and Stress](Graphs/fatigue_vs_stress.png) | Mental fatigue correlation visualization |
| [Distraction and Stress](Graphs/distraction_vs_stress.png) | Distraction correlation visualization |

---

**End of Project Documentation**

IA 462 - Advanced Operating Systems Security & Administration

Eastern Michigan University | Fall 2026



