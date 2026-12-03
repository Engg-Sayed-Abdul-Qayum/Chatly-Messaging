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

> The animations illustrate the normal execution sequence, not live Jenkins activity. Failure branches and external dependencies are shown in the expandable static diagrams.

### Architecture overview

- A developer pushes changes to the GitHub repository. A configured webhook notifies Jenkins; SCM polling provides a fallback for detecting changes.
- Jenkins executes the pipeline on its built-in node, using a dedicated workspace.
- Source code is checked out from `main` using stored Git credentials.
- AWS identity and project prerequisites are verified before installing application dependencies.
- Backend syntax is checked, configured tests are executed if available, and the frontend is built.
- Jenkins verifies the expected build output and reports the final result.
- A successful CI run can enable a separately configured CD job. This Jenkinsfile does not itself build or push a Docker image or trigger CD.

## 2. Technology stack and prerequisites

| Technology | Role |
|---|---|
| Jenkins Declarative Pipeline | Orchestrates stages and reports results |
| Linux / Shell | Executes diagnostics and validation commands |
| Git / GitHub | Source control and change detection |
| Jenkins Git and GitHub plugins | Checkout and webhook integration |
| Jenkins Credentials | Stores Git and AWS credentials |
| AWS CLI / STS | Verifies AWS identity |
| Node.js | JavaScript runtime and syntax checking |
| npm | Dependency installation and script execution |
| React / Vite | Chatly frontend and expected production build tooling |
| Express / Socket.io | Chatly backend and real-time messaging |

**Prerequisites:** Jenkins with the required pipeline, Git, GitHub and credentials functionality; an available built-in executor; Git, AWS CLI, Node.js and npm already installed; network access to GitHub, AWS and the configured npm registry; valid credentials; a committed lockfile and build script. The Jenkins user needs write access to the workspace. The application stack and output paths are based on the described Chatly project; confirm them against the current repository.

## 3. Pipeline configuration and triggers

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

| Configuration | Why it is used |
|---|---|
| `agent` / `label 'built-in'` | Selects the Jenkins built-in node for execution |
| `customWorkspace` | Uses `/var/lib/jenkins/workspace/CI-Pipeline-WorkFlow-Test` |
| `skipDefaultCheckout(true)` | Avoids duplicate checkout; Stage 2 performs it explicitly |
| `timestamps()` | Adds timestamps to console output for troubleshooting |
| `disableConcurrentBuilds()` | Prevents overlapping executions of this job |
| `githubPush()` | Enables GitHub webhook-triggered SCM checking |
| `pollSCM('H/2 * * * *')` | Schedules SCM checks approximately every two minutes; builds when changes are detected |
| `REPO_URL`, `BRANCH` | Select the Chatly repository and `main` branch |
| `GIT_CREDENTIALS_ID` | References `github-credentials` in Jenkins |

Repository: [Chatly-Messaging](https://github.com/Engg-Sayed-Abdul-Qayum/Chatly-Messaging). The webhook must be configured in GitHub and able to reach Jenkins. Polling does not mean a new build every two minutes. The built-in node is suitable for this learning setup; dedicated agents are preferable in production. A shared custom workspace should not be used concurrently by other jobs.

## 4. Stage-by-stage implementation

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

- **What:** Collects server and execution environment information.
- **Why:** Helps identify incorrect execution nodes, paths or missing Git installation before checkout.
- **When / where:** First stage, on the built-in Jenkins node in the custom workspace.
- **How / tools:** Linux shell commands; no installation is performed.

| Command | Function |
|---|---|
| `whoami` | Current execution user |
| `hostname` | Server hostname |
| `pwd` | Current working directory |
| `uname -a` | Kernel and system information |
| `date` | Server date and time |
| `git --version` | Git availability and version |

**Result:** Diagnostic logs; command failures normally stop the stage. This is not a comprehensive server health check.

**Interview explanation:** I use Linux shell commands to verify the Jenkins execution environment and Git availability before fetching code.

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

- **What:** Retrieves the application source code from the configured GitHub branch.
- **Why:** Ensures the pipeline works on the selected source revision and provides traceability.
- **When / where:** After diagnostics, inside `app/` under the Jenkins workspace.
- **How / tools:** Jenkins `git` step, Git, GitHub and stored credentials. The step clones or updates the checkout; `poll: true` enables SCM polling and `changelog: true` records changes.

| Command / setting | Function |
|---|---|
| `git branch: ...` | Jenkins Git step selecting the branch, URL and credentials |
| `git log -1 --oneline` | Displays the checked-out commit summary |
| `git rev-parse HEAD` | Prints the exact commit SHA |
| `git status` | Reports working-tree status |

**Result:** Source files available locally. Authentication, network or checkout errors fail the stage. `git status` reports changes but does not enforce a clean workspace.

**Interview explanation:** Jenkins uses the Git plugin and stored credentials to fetch the source code from the main branch and record the commit being built.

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

- **What:** Verifies AWS CLI availability and AWS authentication.
- **Why:** Detects missing tooling or invalid AWS credentials early, ahead of AWS-related delivery workflows.
- **When / where:** After checkout, on the Jenkins execution node; credentials are scoped to this stage.
- **How / tools:** AWS CLI, AWS Security Token Service (STS), IAM identity and Jenkins Credentials.

```bash
aws --version
aws sts get-caller-identity
```

The Jenkins credential IDs are `aws-access-key-id` and `aws-secret-access-key`. The STS response identifies the caller account, ARN and user ID. No AWS CLI installation, ECR login or ECR permission check is performed. AWS is not needed for the later local npm build itself; this is a readiness check for the broader delivery workflow.

**Result:** Verified AWS identity, or stage failure if the command cannot complete.

**Interview explanation:** I verify AWS CLI and authenticate the Jenkins AWS identity using STS and securely stored credentials.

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

- **What:** Validates project prerequisites and basic build configuration, not the entire source code.
- **Why:** Fails early before spending time installing dependencies or building an incorrectly configured project.
- **When / where:** Before dependency installation, inside `app/`.
- **How / tools:** Shell file checks, Node.js, npm and JavaScript.

| Command | Function |
|---|---|
| `test -f package.json` | Checks the package manifest exists |
| `test -f package-lock.json` | Checks the dependency lockfile exists |
| `node --version` | Checks Node.js is executable |
| `npm --version` | Checks npm is executable |
| `node -e ...` | Parses the manifest and checks `scripts.build` is present and truthy |

**Result:** Basic prerequisites verified. It does not install Node.js, enforce a specific runtime version, perform linting, scan vulnerabilities or verify business logic.

**Interview explanation:** I use shell checks and Node.js to validate required files, runtime availability and the build script before installing dependencies.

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

- **What:** Installs the application packages required by Chatly.
- **Why:** Provides consistent dependency versions across CI environments and avoids accidental lockfile changes.
- **When / where:** After prerequisite validation, inside `app/`.
- **How / tools:** npm, the package manifest, lockfile and configured package registry/cache.

```bash
npm ci
```

`npm ci` performs a clean installation using the lockfile and fails if the manifest and lockfile are inconsistent. Packages such as React, Express, Socket.io and Vite are installed if declared by the project. Development dependencies are normally installed unless npm configuration omits them.

**Result:** Application dependencies installed. Node.js, npm, Docker and AWS CLI are not installed by this command.

**Interview explanation:** I use npm ci rather than npm install to obtain a clean, reproducible dependency installation based on the committed lockfile.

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

- **What:** Checks backend JavaScript syntax, runs optional tests, builds the application and checks the expected frontend output.
- **Why:** Detects build-related defects before delivery and verifies that the expected artifact exists.
- **When / where:** After dependencies are installed, inside `app/` on the Jenkins node.
- **How / tools:** Linux `find`, Node.js, npm, the configured test runner and application build tool (expected Vite for Chatly).

#### 6.1 Backend syntax validation

```bash
find server -type f -name "*.js" \
    -not -path "*/node_modules/*" \
    -exec node --check {} \;
```

Finds `.js` files under `server/`, excludes dependency files and invokes Node.js syntax checking without executing application logic. This can detect malformed JavaScript, but cannot prove that messaging works.

> **Reliability note:** This is the shell-level command in the supplied pipeline. With `find -exec ... \;`, a failed individual syntax check does not necessarily make `find` exit nonzero. See Section 8 for a fail-fast replacement. In a Groovy Jenkinsfile, shell backslashes must be escaped appropriately.

#### 6.2 Automated testing

```bash
npm run test --if-present
```

Runs the root `package.json` test script if present. If it is absent, npm skips testing successfully. A configured test script that returns a nonzero status fails the stage. The Jenkinsfile does not define test cases or identify the actual test framework.

#### 6.3 Production build

```bash
npm run build
```

npm reads the build script from `package.json` and executes it. In a Vite frontend build, source modules are transformed, imports resolved, assets bundled and output optimized for production. The exact build command depends on the repository configuration.

#### 6.4 Build output verification

```bash
test -f client/dist/index.html
```

Checks that the expected frontend entry file exists. A missing file fails the stage. This does not verify browser rendering, server startup, messaging or artifact freshness in a reused workspace.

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

**Database configuration:** Chatly does not require MongoDB according to the project description. No MongoDB URI, database name or previous hospital-project JWT configuration is included in this pipeline.

**Interview explanation:** I validate backend syntax using Node.js, execute automated tests if configured, build the frontend using npm and the configured build tool, and verify the generated output. Build verification is not a substitute for functional testing.

### Stage 7 — Declarative Post Actions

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

- **What:** Reports the final result and build metadata.
- **Why:** Improves traceability and troubleshooting.
- **When / where:** After pipeline execution, in Jenkins console logs.
- **How / tools:** Jenkins Declarative Pipeline `post` conditions. This is a post section, not a seventh user-defined stage; Jenkins may display it as a separate stage.

| Condition / variable | Purpose |
|---|---|
| `success` | Reports successful CI execution |
| `failure` | Reports failed CI execution |
| `aborted` | Reports cancellation |
| `always` | Runs regardless of the result |
| `BUILD_NUMBER` | Identifies the build |
| `JOB_NAME` | Identifies the Jenkins job |
| `BUILD_URL` | Links to build details |
| `currentBuild.currentResult` | Reports the current result |

**Interview explanation:** I use declarative post actions to report build status and metadata so that every execution can be traced and investigated.

## 5. End-to-end execution sequence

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

The diagram shows the successful webhook path; polling can initiate the same workflow. A detected command failure normally stops subsequent stages and invokes failure reporting.

## 6. CI vs. testing vs. CD

| Operation | Current implementation |
|---|---|
| Source checkout and prerequisites | Implemented |
| AWS identity check | Implemented |
| Reproducible dependency installation | Implemented |
| Backend syntax check | Implemented, with failure propagation limitation |
| Unit / integration tests | Conditional on the root test script; actual coverage unverified |
| Frontend build and output existence check | Implemented |
| ESLint / SonarQube / security scanning | Not explicitly implemented |
| Application startup / health / messaging tests | Not explicitly implemented |
| Docker image build / ECR push / Kubernetes deployment | Outside this Jenkinsfile |
| Artifact archiving / downstream CD trigger | Not explicitly implemented |

A syntax check answers **Is the code grammatically valid?** A build answers **Can the configured application build complete?** A functional test answers **Does the application behave as expected?** For example, a function that subtracts instead of adding can build successfully but fail a unit test.

## 7. Troubleshooting guide

| Failure | What to investigate |
|---|---|
| No automatic build | GitHub webhook deliveries, Jenkins reachability, trigger configuration and polling logs |
| Git checkout fails | Repository URL, branch, credential type and permissions |
| AWS identity fails | AWS CLI installation, credentials, network and token validity |
| Basic validation fails | Missing files, runtime installation or missing build script |
| npm ci fails | Lockfile consistency, Node compatibility, registry access and package errors |
| Tests fail | Test runner output and failed assertions |
| Build fails | Build script, imports, dependencies and required build environment |
| Output missing | Configured output directory and actual build result |

## 8. Recommended reliability improvements

The following are proposed improvements, not claims about the current implementation.

Replace the syntax check with this Jenkins-compatible block to propagate individual syntax failures. Clean the expected build directory before building to avoid accepting stale output, and make skipped tests visible.

```groovy
stage('Code Testing and Build') {
    steps {
        dir('app') {
            sh '''
                set -e
                echo "===== BACKEND SYNTAX VALIDATION ====="
                find server -type f -name "*.js" -not -path "*/node_modules/*" -exec sh -c '
                    for file do
                        node --check "$file" || exit 1
                    done
                ' sh {} +

                echo "===== AUTOMATED TESTING ====="
                if node -e "process.exit(require('./package.json').scripts?.test ? 0 : 1)"; then
                    npm test
                else
                    echo "WARNING: No root test script configured; tests skipped."
                fi

                echo "===== PRODUCTION BUILD ====="
                rm -rf client/dist
                npm run build
                test -f client/dist/index.html
            '''
        }
    }
}
```

This assumes `client/dist` is generated output only and the project uses a modern Node.js runtime. Once real tests exist, make `npm test` mandatory rather than allowing a skip. Add ESLint or SonarQube for static analysis, Vitest/Jest for unit tests, Supertest for Express APIs and Socket.io client integration tests for message delivery. Add a startup and `/health` smoke test, artifact archiving and explicit downstream promotion using the same verified revision. Prefer dedicated build agents and short-lived AWS role credentials where practical.

## 9. Interview preparation

| Question | Short answer |
|---|---|
| Why CI? | To automatically validate changes and detect failures before delivery. |
| Why webhook and polling? | Webhook enables prompt change detection; polling provides a fallback. |
| Why separate checkout? | To control checkout location, branch and credentials explicitly. |
| Why AWS STS? | To verify which AWS identity Jenkins is using, not all service permissions. |
| Why basic validation? | To detect missing prerequisites before expensive build operations. |
| Why npm ci? | To install reproducible dependency versions from the lockfile. |
| Does npm ci install Node.js? | No; Node.js and npm must already be available. |
| What does node --check do? | Checks JavaScript syntax without executing application logic. |
| Does npm run build test functionality? | Not necessarily; dedicated tests are required. |
| What if no test script exists? | The current optional test command skips testing successfully. |
| What is the build output? | Expected Vite frontend output under client/dist, verified by index.html existence. |
| What happens if a stage fails? | Detected failures normally stop later stages and invoke failure reporting. |
| Does this CI deploy to Kubernetes? | No; image delivery and deployment are separate workflows. |

### 60-second project explanation

> I implemented a Jenkins declarative CI pipeline for Chatly. GitHub webhooks and SCM polling detect source changes. Jenkins first checks the execution environment, then retrieves the source code from the main branch and verifies AWS identity using STS. Next, I validate the Node.js project prerequisites and install locked dependencies using npm ci. I check backend JavaScript syntax, execute automated tests if configured, build the frontend and verify the expected output. Finally, Jenkins reports the build status and metadata. The CI job validates build readiness; Docker image delivery and Kubernetes deployment are handled separately. I distinguish successful builds from functional test coverage and can strengthen the pipeline with mandatory tests and static analysis.

---

**Documentation scope:** Based on the supplied Jenkinsfile and described Chatly architecture. The current repository, package scripts, test coverage and live Jenkins configuration have not been independently inspected or executed.

---

## 👨‍💻 Author

### Engg. Sayed Abdul Qayum

**DevOps Engineer | Cloud Infrastructure | CI/CD Automation**

Focused on building practical skills in automated software delivery, cloud infrastructure, containerization and infrastructure as code.

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Bash](https://img.shields.io/badge/Shell_Scripting-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

[LinkedIn](https://www.linkedin.com/in/sayed-abdul-qayum/) · [GitHub](https://github.com/Engg-Sayed-Abdul-Qayum)

---

## 📌 Repository Status

![Status](https://img.shields.io/badge/Status-Active_Development-2ea44f?style=flat-square)

This repository documents the practical implementation of the Chatly CI pipeline, with an emphasis on reproducible builds, automated validation and reliable software delivery.

Future improvements include expanded automated testing, static code analysis, security scanning and deployment verification.

---

## ⭐ Support & Feedback

If you find this repository useful, consider giving it a star. Suggestions, technical feedback and ideas for improvement are welcome.

<div align="center">

**Learn. Automate. Improve. Repeat. 🚀**

*Building reliable software delivery workflows, one pipeline at a time.*

</div>
