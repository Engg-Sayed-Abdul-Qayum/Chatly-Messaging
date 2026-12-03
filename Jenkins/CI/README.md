# Chatly — Jenkins Continuous Integration Pipeline

> Automated source checkout, environment verification, dependency installation, code validation and production build verification for the Chatly messaging application.

![Jenkins](https://img.shields.io/badge/CI-Jenkins-D24939?logo=jenkins&logoColor=white) ![Node.js](https://img.shields.io/badge/Runtime-Node.js-339933?logo=node.js&logoColor=white) ![GitHub](https://img.shields.io/badge/SCM-GitHub-181717?logo=github) ![AWS](https://img.shields.io/badge/Cloud-AWS-FF9900) ![Vite](https://img.shields.io/badge/Build-Vite-646CFF?logo=vite&logoColor=white)

## 1. Complete CI pipeline architecture

![Animated CI pipeline architecture](docs/gifs/architecture.gif)

<details>
<summary>View detailed static diagram</summary>

```mermaid
flowchart TD
    A[Developer pushes code] --> B[GitHub repository: main branch]
    B --> C[GitHub webhook]
    B --> D[SCM polling: approximately every 2 minutes]
    C --> E[Jenkins CI job]
    D --> E
    E --> F[Built-in node / custom workspace]
    F --> S1[1. Jenkins Shell Diagnostic]
    S1 --> S2[2. Git Checkout]
    S2 --> S3[3. AWS CLI Access-Info]
    S3 --> S4[4. Basic Code Validation]
    S4 --> S5[5. Install Dependencies]
    S5 --> S6[6. Code Testing and Build]
    G[Jenkins Credentials Manager] -. Git credentials .-> S2
    G -. AWS credentials .-> S3
    S3 <--> H[AWS STS]
    S5 <--> I[npm registry or cache]
    S6 --> J[Backend syntax check]
    J --> K[Run configured tests if present]
    K --> L[Production build]
    L --> M[Verify client/dist/index.html]
    M --> N[Post actions: success]
    S1 & S2 & S3 & S4 & S5 & S6 -. detected failure .-> O[Post actions: failure]
    E -. cancellation .-> P[Post actions: aborted]
    N & O & P --> Q[Always report build metadata]
    N -. separately configured downstream trigger .-> R[CD pipeline]
```

</details>

- GitHub push or SCM polling triggers Jenkins.
- Jenkins checks out `main` and verifies server, AWS and project prerequisites.
- Installs locked dependencies, checks syntax, runs optional tests and builds the frontend.
- Verifies build output and reports CI status.
- CD requires a separate trigger; this pipeline does not build or push Docker images.

## 2. Pipeline configuration and triggers

![Animated Pipeline configuration](docs/gifs/triggers.gif)

<details>
<summary>View detailed static diagram</summary>

```mermaid
flowchart LR
    A[GitHub push] --> B[Webhook]
    C[SCM polling schedule] --> D[Detect new revision]
    B --> E[Jenkins job queue]
    D --> E
    E --> F[One active build per job]
    F --> G[Built-in executor]
    G --> H[Custom workspace]
```

</details>

- **Agent:** `built-in` node; dedicated custom workspace.
- **Triggers:** `githubPush()` and `pollSCM('H/2 * * * *')` detect changes.
- **Options:** explicit checkout, timestamped logs and no concurrent builds of this job.
- **Credentials:** Jenkins-managed Git and AWS credentials.
- **Prerequisites:** Git, AWS CLI, Node.js and npm must already be installed.

## 3. Stage-by-stage implementation

### Stage 1 — Jenkins Shell Diagnostic

![Animated 01 / Server diagnostics](docs/gifs/stage-01.gif)

<details>
<summary>View detailed static diagram</summary>

```mermaid
flowchart LR
    A[Jenkins executor] --> B[Linux shell]
    B --> C[User and hostname]
    B --> D[Workspace and OS]
    B --> E[Date and Git version]
    C & D & E --> F[Console diagnostics]
```

</details>

- **Purpose:** Verify the execution environment before checkout.
- **Where:** Jenkins node and custom workspace.
- **Tools:** Linux shell, Git.
- **Commands:** `whoami`, `hostname`, `pwd`, `uname -a`, `date`, `git --version`.
- **Result:** Server diagnostics in Jenkins logs; no software installation.

### Stage 2 — Git Checkout

![Animated 02 / Git checkout](docs/gifs/stage-02.gif)

<details>
<summary>View detailed static diagram</summary>

```mermaid
flowchart LR
    A[GitHub main branch] --> B[Jenkins Git plugin]
    C[Git credentials] --> B
    B --> D{Local checkout exists?}
    D -->|No| E[Clone repository]
    D -->|Yes| F[Fetch and checkout revision]
    E & F --> G[Workspace/app]
    G --> H[Commit ID and Git status]
```

</details>

- **Purpose:** Retrieve the selected source revision from GitHub.
- **Where:** `app/` in the Jenkins workspace, after diagnostics.
- **Tools:** Git, Jenkins Git plugin and stored credentials.
- **Process:** Clone or fetch and checkout the `main` branch.
- **Verification:** `git log -1 --oneline`, `git rev-parse HEAD`, `git status`.

### Stage 3 — AWS CLI Access-Info

![Animated 03 / AWS identity](docs/gifs/stage-03.gif)

<details>
<summary>View detailed static diagram</summary>

```mermaid
flowchart LR
    A[Jenkins Credentials] --> B[Temporary AWS environment variables]
    C[aws --version] --> D[AWS CLI available]
    B & D --> E[aws sts get-caller-identity]
    E --> F{AWS identity verified?}
    F -->|Yes| G[Continue CI]
    F -->|No| H[Fail stage]
```

</details>

- **Purpose:** Verify AWS tooling and identity before delivery operations.
- **Where:** Jenkins node, after checkout; credentials scoped to this stage.
- **Tools:** AWS CLI, STS and Jenkins Credentials.
- **Commands:** `aws --version`, `aws sts get-caller-identity`.
- **Limit:** No AWS CLI installation, ECR login or ECR permission verification.

### Stage 4 — Basic Code Validation

![Animated 04 / Basic validation](docs/gifs/stage-04.gif)

<details>
<summary>View detailed static diagram</summary>

```mermaid
flowchart TD
    A[Checked-out source] --> B{package.json and lockfile exist?}
    B -->|Yes| C{Node.js and npm executable?}
    C -->|Yes| D[Node.js reads package.json]
    D --> E{Build script defined?}
    E -->|Yes| F[Ready to install dependencies]
    B & C & E -->|No| G[Fail validation]
```

</details>

- **Purpose:** Detect missing project prerequisites before dependency installation.
- **Where:** `app/` on Jenkins.
- **Tools:** Linux shell, Node.js and npm.
- **Checks:** `package.json`, `package-lock.json`, `node --version`, `npm --version`.
- **Configuration:** `node -e` reads the manifest and checks `scripts.build`.
- **Limit:** No source quality analysis, functional testing or runtime installation.

### Stage 5 — Install Dependencies

![Animated 05 / Dependencies](docs/gifs/stage-05.gif)

<details>
<summary>View detailed static diagram</summary>

```mermaid
flowchart TD
    A[package.json] --> C[npm ci]
    B[package-lock.json] --> C
    C --> D[Clean existing node_modules]
    D --> E[Retrieve locked dependencies from registry or cache]
    E --> F[Install application packages]
    F --> G[node_modules and workspace dependencies]
```

</details>

- **Purpose:** Install reproducible application dependencies before building.
- **Where:** `app/` on Jenkins.
- **Tools:** npm, package manifest, lockfile and registry/cache.
- **Command:** `npm ci` performs a clean installation using locked versions.
- **Result:** Application packages installed; Node.js and npm must already exist.

### Stage 6 — Code Testing and Build

![Animated 06 / Testing and build](docs/gifs/stage-06.gif)

<details>
<summary>View detailed static diagram</summary>

```mermaid
flowchart TD
    A[Source and installed dependencies] --> B[Find backend JavaScript files]
    B --> C[node --check: syntax validation]
    C --> D{Root test script exists?}
    D -->|Yes| E[Execute configured tests]
    D -->|No| F[Skip automated tests]
    E -->|Pass| G[npm run build]
    F --> G
    E -->|Fail| X[Fail CI]
    G -->|Build succeeds| H{client/dist/index.html exists?}
    G -->|Build fails| X
    H -->|Yes| I[Build verification successful]
    H -->|No| X
    C -. syntax failure propagation limitation .-> J[See reliability note below]
```

</details>

- **Purpose:** Validate backend syntax and verify production build readiness.
- **Where:** `app/`, after dependency installation.
- **Syntax:** `find` and `node --check` check backend `.js` files, excluding `node_modules`.
- **Tests:** `npm run test --if-present` runs configured tests or skips if absent.
- **Build:** `npm run build` invokes the configured build tool (Vite for the described frontend).
- **Limit:** `find -exec ... \;` may report syntax errors without failing CI; use a fail-fast check.

#### Build output verification

![Animated Build output verification](docs/gifs/build-output.gif)

<details>
<summary>View detailed static diagram</summary>

```mermaid
flowchart LR
    A[React / JS / CSS] --> B[npm run build]
    C[package.json build script] --> B
    B --> D[Configured build tool: Vite]
    D --> E[client/dist/index.html]
    D --> F[Bundled JS and CSS assets]
    E --> G[Shell file existence check]
```

</details>

- **Command:** `test -f client/dist/index.html` checks the expected frontend entry file.
- **Result:** Missing output fails the stage; existence alone does not prove freshness or functionality.
- **Database:** No MongoDB configuration is required for the described Chatly application.

### Post Actions — Declarative Reporting

![Animated Post-build reporting](docs/gifs/post-actions.gif)

<details>
<summary>View detailed static diagram</summary>

```mermaid
flowchart TD
    A[Pipeline completes] --> B{Final status}
    B -->|Success| C[Success message]
    B -->|Failure| D[Failure message]
    B -->|Aborted| E[Aborted message]
    C & D & E --> F[Always report metadata]
    F --> G[Jenkins console logs]
```

</details>

- **Purpose:** Report the final result for troubleshooting and traceability.
- **When:** After pipeline execution.
- **Conditions:** `success`, `failure`, `aborted`, `always`.
- **Metadata:** `BUILD_NUMBER`, `JOB_NAME`, `BUILD_URL`, `currentBuild.currentResult`.
- **Note:** This is a Jenkins post section, not a seventh user-defined stage.

## 4. End-to-end execution

![Animated End-to-end execution](docs/gifs/execution.gif)

<details>
<summary>View detailed static diagram</summary>

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant GH as GitHub
    participant J as Jenkins
    participant AWS as AWS STS
    participant N as npm registry/cache
    Dev->>GH: Push code to main
    GH->>J: Webhook notification
    J->>J: Server diagnostics
    J->>GH: Checkout source
    GH-->>J: Selected revision
    J->>AWS: Get caller identity
    AWS-->>J: Identity or error
    J->>J: Validate project prerequisites
    J->>N: Install locked dependencies
    N-->>J: Packages
    J->>J: Syntax check and optional tests
    J->>J: Build and verify output
    J->>J: Report final status
```

</details>

- Webhook or polling starts the CI workflow.
- Detected command failures normally stop subsequent stages.
- Successful builds are ready for separately configured delivery workflows.

## 5. Scope and improvements

- **Implemented:** Checkout, prerequisites, AWS identity, dependencies, syntax checks and build verification.
- **Conditional:** Automated tests; actual test coverage is unverified.
- **Next:** Fail-fast syntax checks, clean build output, ESLint/SonarQube, unit and messaging integration tests.
- **Separate workflows:** Docker image build, ECR push and Kubernetes deployment.
- **Troubleshooting:** Review Jenkins console logs, credentials, runtime versions and lockfile consistency.
- **Scope:** Based on the supplied Jenkinsfile; live repository and test execution not independently verified.

---

## 👨‍💻 Author

### Engg. Sayed Abdul Qayum

**DevOps Engineer | Cloud Infrastructure | CI/CD Automation**

Focused on DevOps, CI/CD, Cloud Infrastructure, and Automation for scalable and reliable software delivery.

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Bash](https://img.shields.io/badge/Shell_Scripting-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

<p align="left">
  <a href="https://www.linkedin.com/in/sayed-abdul-qayum/">
    <img src="https://cdn-icons-png.flaticon.com/512/145/145807.png" alt="LinkedIn" width="45" height="45"/>
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/Engg-Sayed-Abdul-Qayum">
    <img src="https://cdn-icons-png.flaticon.com/512/733/733553.png" alt="GitHub" width="45" height="45"/>
  </a>
  &nbsp;&nbsp;
  <a href="https://mail.google.com/mail/?view=cm&fs=1&to=Engg.syedabdulqayum@gmail.com">
    <img src="https://cdn-icons-png.flaticon.com/512/5968/5968534.png" alt="Gmail" width="45" height="45"/>
  </a>
</p>

---

## 📌 Repository Status

![Status](https://img.shields.io/badge/Status-Active_Development-2ea44f?style=flat-square)

- Focus: CI automation and reproducible builds.
- Next: Testing, security scanning and deployment verification.
- ⭐ Stars, feedback and contributions are welcome.

---
---

## ⭐ Support & Feedback

If you find this repository useful, consider giving it a star. Suggestions, technical feedback and ideas for improvement are welcome.

<div align="center">

**Learn. Automate. Improve. Repeat. 🚀**

*Building reliable software delivery workflows, one pipeline at a time.*

</div>
