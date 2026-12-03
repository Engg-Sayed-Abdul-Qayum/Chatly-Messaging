<div align="center">

<img src="docs/assets/chatly-hero-4k.jpg" alt="Chatly real-time messaging, containers and DevOps architecture" width="100%" />

# Chatly / Chatterly

**Real-Time Messaging Application · Staged Feature Releases · Jenkins CI/CD · Docker · AWS ECR**

![React](https://img.shields.io/badge/React-18-149ECA?style=flat-square&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-22-339933?style=flat-square&logo=node.js&logoColor=white) ![Socket.IO](https://img.shields.io/badge/Socket.IO-Realtime-010101?style=flat-square&logo=socketdotio&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?style=flat-square&logo=docker&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?style=flat-square&logo=jenkins&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-ECR-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)

[Overview](#-project-overview) · [Architecture](#-application-architecture) · [Features](#-features--release-roadmap) · [CI/CD](#-devops--delivery-workflow) · [Run locally](#-quick-start) · [Repository structure](#-repository-structure)

</div>

## ✨ Project Overview

- **What:** A React + Express messaging demo with real-time communication through Socket.IO.
- **Why:** Demonstrates application development, containerization and automated software delivery in one repository.
- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, Lucide icons.
- **Backend:** Node.js 22, Express, Socket.IO, Multer.
- **Delivery:** Jenkins validates the source, builds a Docker image and publishes it to **Amazon ECR** through separate CI/CD jobs.
- **Current release:** **v1** is enabled; v2–v6 are opt-in feature stages.

## 🧩 Application Architecture

<img src="docs/assets/application-architecture-4k.png" alt="Full-width browser, Socket.IO, Express and storage architecture" width="100%" />

- **Browser → Server:** Socket.IO connection handles live events and presence.
- **Messages:** `message:send` is forwarded as `message:new` to the recipient's user room.
- **Contacts, messages and appearance:** Persist in the browser using `localStorage`.
- **Uploads:** `POST /upload` accepts image, audio or video; uploaded files are exposed under `/uploads`.
- **Stories:** Server shares updates and reactions through Socket.IO; server-side story data is held in memory.
- **HTTP:** `GET /health` reports status, online-user count and release version.

## 💬 Features & Release Roadmap

| Release | Feature | Current state |
|:--|:--|:--|
| **v1** | Text messages, emoji picker, contact add/edit/delete | **Enabled** |
| v2 | Image, audio and video attachments | Feature code present; disabled |
| v3 | Text and photo stories | Feature code present; disabled |
| v4 | Voice/video calling UI | **Simulation only**; disabled |
| v5 | Story emoji reactions | Feature code present; disabled |
| v6 | Light / gaming-dark appearance | Feature code present; disabled |

- **Activate releases:** Edit [`client/src/App.tsx`](client/src/App.tsx) and uncomment the appropriate `releases.push(n)` lines in order.
- **Demo communication:** In two browser sessions, set different user IDs and add each other's IDs as contacts.
- **Important:** This is a learning/demo application, not a production-secure messaging platform.

## 🔁 DevOps & Delivery Workflow

<img src="docs/assets/delivery-workflow.gif" alt="Animated GitHub push to Jenkins CI to Jenkins CD and AWS ECR flow; conditional handoff" width="100%" />

- **GitHub:** Push changes to `main`; Jenkins CI can detect them using a webhook or SCM polling.
- **Jenkins CI:** Server checks → Git checkout → AWS identity → project validation → `npm ci` → optional tests → frontend build.
- **CI → CD:** The current Jenkinsfiles **do not define** the downstream trigger; configure the success-only handoff in Jenkins.
- **Jenkins CD:** Re-clone `main` → validate Dockerfile → build Docker image → AWS/ECR login → tag → push → verify image.
- **ECR output:** `<aws-account>.dkr.ecr.us-east-1.amazonaws.com/chatly-ecr-repo:latest`.
- **Scope:** Image publication is included; a Kubernetes deployment pipeline is **not** included in this repository.

**Detailed documentation:** [Jenkins overview](Jenkins/README.md) · [CI workflow](Jenkins/CI/README.md) · [CD workflow](Jenkins/CD/README.md)

**Pipeline files:** [CI Jenkinsfile](Jenkins/CI/Jenkinsfile) · [CD Jenkinsfile](Jenkins/CD/Jenkinsfile)

## 🐳 Containers & Infrastructure

- **`Dockerfile`:** Multi-stage Node.js build; creates the Vite frontend and runs Express on port **4000**.
- **`docker-compose.yml`:** Builds the service, exposes `4000:4000` and mounts a named volume for `/app/uploads`.
- **`nginx.conf`:** Optional standalone Nginx reverse proxy example for Socket.IO, uploads and HTTP paths; **not started by Docker Compose**.
- **ECR:** Jenkins CD uploads the image tagged `latest`; the tag is mutable, not a numbered release history.

## 🚀 Quick Start

**Requirements:** Node.js 22 recommended, npm; Docker for the container option.

### Local development

```bash
 git clone https://github.com/Engg-Sayed-Abdul-Qayum/Chatly-Messaging.git
 cd Chatly-Messaging
 npm install
 npm run dev
```

- **Frontend:** `http://localhost:5173`
- **Backend:** `http://localhost:4000`
- **Health:** `http://localhost:4000/health`

### Docker Compose

```bash
 docker compose up --build
```

- **Application:** `http://localhost:4000`
- **Stop:** `docker compose down`
- **Uploads:** Named Docker volume `chatflow_uploads` (preserved unless volumes are removed).

## 🧪 Development & Security Notes

- **Tests:** The root `package.json` has no `test` script; the CI job uses `npm run test --if-present` and may skip testing.
- **Messaging state:** The server maintains transient user presence and in-memory history; durable message storage is **not** implemented.
- **Authentication:** User IDs are selected locally; there is no real login, authorization, or end-to-end encryption.
- **Uploads:** Limited to image/audio/video MIME types and **25 MB per file** by Multer.
- **Jenkins handoff:** A separate success-only downstream trigger is needed; CD re-clones `main`, so it may build a newer commit than CI validated.
- **Deployment:** Nginx configuration exists, but this repository does not contain Kubernetes YAML manifests.
- **Usage:** Run in a trusted environment for learning and development.

---

## 👨‍💻 Author

**Engg. Sayed Abdul Qayum** — DevOps Engineer | Cloud Infrastructure | CI/CD Automation

Focused on **DevOps, CI/CD, cloud infrastructure and reliable software delivery**.

<p align="left">
<a href="https://www.linkedin.com/in/sayed-abdul-qayum/"><img src="https://cdn-icons-png.flaticon.com/512/145/145807.png" alt="LinkedIn" width="40" height="40" /></a>&nbsp;&nbsp;
<a href="https://github.com/Engg-Sayed-Abdul-Qayum"><img src="https://cdn-icons-png.flaticon.com/512/733/733553.png" alt="GitHub" width="40" height="40" /></a>&nbsp;&nbsp;
<a href="https://mail.google.com/mail/?view=cm&amp;fs=1&amp;to=Engg.syedabdulqayum@gmail.com"><img src="https://cdn-icons-png.flaticon.com/512/5968/5968534.png" alt="Gmail" width="40" height="40" /></a>
</p>

**Status:** Active development · Educational / prototype project

**Learn. Automate. Improve. Repeat. 🚀**

---

## 📂 Repository Structure

<details open>
<summary><b>Browse the complete tracked folder and file layout</b></summary>

```text
Chatly-Messaging/
├── .env.example                        # PORT / frontend API URL guidance
├── .gitignore                          # Local files and build exclusions
├── Dockerfile                          # Multi-stage app image
├── docker-compose.yml                  # Local container + uploads volume
├── nginx.conf                          # Optional standalone reverse proxy
├── package.json                        # npm workspaces / dev / build / start
├── package-lock.json                   # Locked npm dependencies
├── README.md                           # Project entry documentation
├── client/                             # React + TypeScript + Vite UI
│   ├── index.html                      # Browser HTML entry point
│   ├── package.json                    # Frontend scripts / dependencies
│   ├── tsconfig.json                   # TypeScript options
│   ├── vite.config.ts                  # Vite / React / Tailwind configuration
│   ├── public/
│   │   ├── chat-pattern.svg            # UI background asset
│   │   └── logo.svg                    # App logo
│   └── src/
│       ├── App.tsx                     # Main UI, sockets and release flags
│       ├── main.tsx                    # React application mount
│       ├── style.css                   # UI styling
│       └── env.d.ts                    # Vite environment types
├── server/                             # Express + Socket.IO backend
│   ├── .gitkeep
│   ├── package.json                    # Backend start and dependencies
│   ├── src/
│   │   └── index.js                    # API, sockets, presence, uploads
│   └── uploads/                        # Three tracked demo PNG files
├── uploads/
│   └── .gitkeep                        # Placeholder for runtime uploads
├── Images/                             # Four tracked screenshots
└── Jenkins/
    ├── README.md                       # Jenkins CI/CD overview
    ├── docs/gifs/                      # Existing CI→CD animated overview
    │   ├── ci-cd-handoff.gif
    │   └── ci-cd-overview-preview.png
    ├── CI/
    │   ├── Jenkinsfile                 # Validate, install, check, build
    │   ├── README.md                   # CI stage documentation
    │   └── docs/gifs/                  # 11 CI illustrations and GIFs
    └── CD/
        ├── Jenkinsfile                 # Build and publish image to ECR
        ├── README.md                   # CD stage documentation
        ├── Chatly-CD-Animated-README.zip
        └── docs/cd-gifs/              # 10 CD illustrations and GIFs
```

</details>

### Folder responsibilities

- **`client/`** — UI, browser state, user interactions and version-based features.
- **`server/`** — WebSocket messaging, file uploads, health checks and frontend serving.
- **`Jenkins/CI/`** — Source checks, dependencies, optional tests and build verification.
- **`Jenkins/CD/`** — Docker image creation, ECR authentication, publishing and verification.
- **`Images/`** — Existing application/project screenshots.
- **`uploads/` / `server/uploads/`** — Upload-related placeholders and committed example files; runtime `/uploads` depends on the process working directory.
- **Root configuration** — npm workspace scripts, Docker Compose, Dockerfile, Nginx example and environment guidance.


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