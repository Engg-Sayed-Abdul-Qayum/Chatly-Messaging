# Chatly — Jenkins CI/CD Workflow

> Automated code validation with Jenkins CI, followed by Docker image publishing to Amazon ECR through CD.

## 📁 Jenkins Folder Structure

```text
Jenkins/
├── README.md                       # This overview (add this file)
├── docs/gifs/ci-cd-handoff.gif      # Full-width animated CI → CD handoff
├── CI/
│   ├── Jenkinsfile                 # CI pipeline definition
│   ├── README.md                   # Detailed CI documentation
│   └── docs/gifs/                  # CI animations
│       ├── architecture.gif
│       ├── triggers.gif
│       ├── stage-01.gif ... stage-06.gif
│       ├── build-output.gif
│       ├── post-actions.gif
│       └── execution.gif
└── CD/
    ├── Jenkinsfile                 # CD pipeline definition
    ├── README.md                   # Detailed CD documentation
    ├── Chatly-CD-Animated-README.zip
    └── docs/cd-gifs/              # CD animations
        ├── architecture.gif
        ├── clone.gif / validate.gif / build.gif
        ├── publish.gif / auth.gif / tag.gif
        ├── push.gif / verify.gif
        └── post.gif
```

## 🔄 Overall Workflow

<p align="center">
  <img src="docs/gifs/ci-cd-handoff.gif" alt="Animated Jenkins CI to CD workflow — GitHub to Jenkins CI to Jenkins CD to Amazon ECR" width="100%" />
</p>

- **GitHub push → CI:** Jenkins checks, tests and builds Chatly.
- **CI passes → CD:** Starts **only if a downstream trigger is configured in Jenkins**.
- **CD → ECR:** Builds, tags, pushes and verifies the Docker image.
- **CI fails:** CD is not launched through a success-only trigger.

```mermaid
flowchart TD
    A[Developer pushes code to GitHub] --> B[Jenkins CI Pipeline]
    B --> C{CI result}
    C -->|Passed| D[Trigger CD if downstream job is configured]
    C -->|Failed| E[Stop and review logs]
    D --> F[Jenkins CD Pipeline]
    F --> G[Build Docker image]
    G --> H[Push and verify image in Amazon ECR]
```

**Scope:** The CD Jenkinsfile publishes images to ECR, not Kubernetes. The CI → CD handoff requires a separately configured downstream trigger.

## ✅ CI Pipeline — Code Validation & Build

**Jenkinsfile:** [`Jenkins/CI/Jenkinsfile`](CI/Jenkinsfile)

![Animated CI workflow](CI/docs/gifs/architecture.gif)

- **Trigger:** GitHub webhook or SCM polling checks for new commits.
- **Stage 1:** Server and Git diagnostics.
- **Stage 2:** Checkout `main` branch.
- **Stage 3:** Verify AWS CLI and AWS identity.
- **Stage 4:** Validate Node.js, npm, and project files.
- **Stage 5:** Install dependencies with `npm ci`.
- **Stage 6:** Check backend syntax, run optional tests, build, and verify output.
- **Result:** Report CI success or failure.

📖 **[View complete CI workflow →](CI/README.md)** · **[View CI Jenkinsfile →](CI/Jenkinsfile)**

## 🐳 CD Pipeline — Docker Build & ECR Publishing

**Jenkinsfile:** [`Jenkins/CD/Jenkinsfile`](CD/Jenkinsfile)

![Animated CD workflow](CD/docs/cd-gifs/architecture.gif)

- **Stage 1:** Clone Chatly source from `main`.
- **Stage 2:** Validate Dockerfile and required project files.
- **Stage 3:** Build local Docker image (`chatly-messaging:latest`).
- **Stage 4:** Authenticate to AWS and Amazon ECR.
- **Stage 5:** Tag and push image to ECR.
- **Stage 6:** Verify the published image in ECR.
- **Result:** Report CD success or failure.

📖 **[View complete CD workflow →](CD/README.md)** · **[View CD Jenkinsfile →](CD/Jenkinsfile)**

---

**Note:** The source Jenkinsfiles contain no explicit CI-to-CD trigger. Configure a Jenkins downstream **Build other projects** post-build action or a `build job: '...'` step after successful CI before describing the handoff as automatic. The CD job independently clones `main`, so it is not guaranteed to build the exact commit tested by CI.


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
  <a href="https://www.linkedin.com/in/sayed-abdul-qayum/"><img src="https://cdn-icons-png.flaticon.com/512/145/145807.png" alt="LinkedIn" width="45" height="45"/></a>
  &nbsp;&nbsp;
  <a href="https://github.com/Engg-Sayed-Abdul-Qayum"><img src="https://cdn-icons-png.flaticon.com/512/733/733553.png" alt="GitHub" width="45" height="45"/></a>
  &nbsp;&nbsp;
  <a href="https://mail.google.com/mail/?view=cm&fs=1&to=Engg.syedabdulqayum@gmail.com"><img src="https://cdn-icons-png.flaticon.com/512/5968/5968534.png" alt="Gmail" width="45" height="45"/></a>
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