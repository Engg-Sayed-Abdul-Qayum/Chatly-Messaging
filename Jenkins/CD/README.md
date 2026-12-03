# Chatly — Jenkins Docker Build & ECR Publishing Pipeline

![Jenkins](https://img.shields.io/badge/CI%2FCD-Jenkins-D24939?logo=jenkins&logoColor=white) ![Docker](https://img.shields.io/badge/Container-Docker-2496ED?logo=docker&logoColor=white) ![AWS](https://img.shields.io/badge/Registry-Amazon_ECR-FF9900) ![GitHub](https://img.shields.io/badge/SCM-GitHub-181717?logo=github)

## 1. Complete pipeline architecture

![Animated delivery architecture](docs/cd-gifs/architecture.gif)

<details>
<summary>View static diagram</summary>

```mermaid
flowchart TD
    N0["Jenkins job starts"] --> N1
    N1["Clone repository"] --> N2
    N2["Validate Dockerfile"] --> N3
    N3["Build Docker image"] --> N4
    N4["AWS authentication"] --> N5
    N5["Tag Docker image"] --> N6
    N6["Push to ECR"] --> N7
    N7["Verify ECR image"] --> N8
    N8["Post-build reporting"]
```

</details>

- Jenkins checks out the `main` branch and validates project files.
- Docker builds and tags the Chatly application image.
- AWS credentials authenticate Docker to Amazon ECR.
- Jenkins pushes the image, verifies its tag and reports the result.
- Trigger: manual or externally configured upstream job; no trigger is defined here.

## 2. Pipeline configuration

- **Agent:** `agent any` — available Jenkins executor with Git, Docker and AWS CLI.
- **Options:** `skipDefaultCheckout(true)` and `timestamps()`.
- **Source:** [Chatly-Messaging](https://github.com/Engg-Sayed-Abdul-Qayum/Chatly-Messaging), branch `main`.
- **Image:** `chatly-messaging:latest`.
- **Registry:** `chatly-ecr-repo`, region `us-east-1`.
- **Prerequisites:** Existing ECR repository, Docker daemon access, network and AWS IAM permissions.

## 3. Stage-by-stage workflow

### Stage 1 — Clone Repository

![Clone Repository](docs/cd-gifs/clone.gif)

<details>
<summary>View static diagram</summary>

```mermaid
flowchart TD
    N0["Clean app workspace"] --> N1
    N1["Clone main branch"] --> N2
    N2["Source ready"]
```

</details>

- **Purpose:** Fetch a fresh copy of the application.
- **Where:** Jenkins agent, inside `app/`.
- **Tools:** `deleteDir()`, Git and GitHub.
- **How:** `git clone --branch "$BRANCH" "$REPO_URL" .`
- **Result:** Clean checkout; private repositories need configured authentication.

### Stage 2 — Validate Dockerfile

![Validate Dockerfile](docs/cd-gifs/validate.gif)

<details>
<summary>View static diagram</summary>

```mermaid
flowchart TD
    N0["Check required files"] --> N1
    N1["Check Dockerfile text"] --> N2
    N2["Validation passed"]
```

</details>

- **Purpose:** Detect missing files and expected Dockerfile instructions before building.
- **Where:** `app/` on the Jenkins agent.
- **Files:** `Dockerfile`, `package.json`, `package-lock.json`.
- **How:** `test -f` and `grep -q` for `npm install`, `npm run build`, `EXPOSE 4000`.
- **Limit:** Text checks do not validate Dockerfile syntax or application behavior.

### Stage 3 — Build Docker Image

![Build Docker Image](docs/cd-gifs/build.gif)

<details>
<summary>View static diagram</summary>

```mermaid
flowchart TD
    N0["Dockerfile + source"] --> N1
    N1["docker build"] --> N2
    N2["chatly-messaging:latest"]
```

</details>

- **Purpose:** Package the application into a Docker image.
- **Where:** Jenkins agent Docker daemon, using `app/` as build context.
- **How:** `docker build -t "$DOCKER_IMAGE:$IMAGE_TAG" .`
- **Output:** `chatly-messaging:latest`; `docker images` lists local images.
- **Result:** Build failure stops delivery; no container runtime test is performed.

### Stage 4 — Publish to Amazon ECR

![ECR publishing workflow](docs/cd-gifs/publish.gif)

<details>
<summary>View static diagram</summary>

```mermaid
flowchart TD
    N0["AWS Authentication"] --> N1
    N1["Tag Docker Image"] --> N2
    N2["Push Image to Amazon ECR"] --> N3
    N3["Verify ECR Image"]
```

</details>

- Parent stage scopes AWS credentials to four sequential publishing stages.
- Credentials IDs: `aws-access-key-id` and `aws-secret-access-key`.

#### Stage 4.1 — AWS Authentication

![AWS Authentication](docs/cd-gifs/auth.gif)

<details>
<summary>View static diagram</summary>

```mermaid
flowchart TD
    N0["Jenkins AWS credentials"] --> N1
    N1["STS account lookup"] --> N2
    N2["Check ECR repository"] --> N3
    N3["ECR password + Docker login"]
```

</details>

- **Purpose:** Identify the AWS account and authenticate Docker to ECR.
- **Tools:** Jenkins Credentials, AWS CLI, STS and Docker.
- **How:** `aws sts get-caller-identity` obtains the account ID.
- **Check:** `aws ecr describe-repositories` confirms repository access.
- **Login:** `aws ecr get-login-password` pipes a token to `docker login --password-stdin`.

#### Stage 4.2 — Tag Docker Image

![Tag Docker Image](docs/cd-gifs/tag.gif)

<details>
<summary>View static diagram</summary>

```mermaid
flowchart TD
    N0["Local Docker image"] --> N1
    N1["Construct ECR URI"] --> N2
    N2["Assign ECR image tag"]
```

</details>

- **Purpose:** Assign the registry-qualified image name before publishing.
- **How:** `docker tag` adds the ECR reference to the existing local image.
- **Target:** `<account>.dkr.ecr.us-east-1.amazonaws.com/chatly-ecr-repo:latest`.
- **Result:** No rebuild or upload occurs in this stage.

#### Stage 4.3 — Push Image to Amazon ECR

![Push Image to Amazon ECR](docs/cd-gifs/push.gif)

<details>
<summary>View static diagram</summary>

```mermaid
flowchart TD
    N0["Tagged local image"] --> N1
    N1["docker push"] --> N2
    N2["Amazon ECR registry"]
```

</details>

- **Purpose:** Publish the built image to the private ECR repository.
- **Where:** Docker daemon → Amazon ECR (`us-east-1`).
- **How:** `docker push "$ECR_URI/$ECR_REPOSITORY:$IMAGE_TAG"`.
- **Result:** Registry stores image layers and manifest; `latest` can move if tag mutability allows it.

#### Stage 4.4 — Verify ECR Image

![Verify ECR Image](docs/cd-gifs/verify.gif)

<details>
<summary>View static diagram</summary>

```mermaid
flowchart TD
    N0["Query ECR image tag"] --> N1
    N1["Read image metadata"] --> N2
    N2["Image presence confirmed"]
```

</details>

- **Purpose:** Confirm the image tag exists in ECR after publishing.
- **How:** `aws ecr describe-images --repository-name "$ECR_REPOSITORY" --image-ids imageTag="$IMAGE_TAG" --region "$AWS_REGION"`.
- **Output:** Image metadata, including digest and tags.
- **Limit:** Does not compare the remote digest with the pushed digest or test the running application.

### Post-build — Post-build Actions

![Post-build Actions](docs/cd-gifs/post.gif)

<details>
<summary>View static diagram</summary>

```mermaid
flowchart TD
    N0["Pipeline result"] --> N1
    N1["Report success or failure"] --> N2
    N2["Always report status"]
```

</details>

- **Purpose:** Report delivery outcome in Jenkins console logs.
- **Success:** Prints the published ECR image URI.
- **Failure:** Prints the failure message, including failures before image push.
- **Always:** Prints `currentBuild.currentResult`.

## 4. Reliability and scope

- **Failure handling:** `set -eu` stops most shell failures; login pipe can mask an upstream error without pipefail.
- **Versioning:** `latest` is mutable unless registry policy prevents overwrites; use commit SHA or build-number tags for traceability.
- **Promotion:** Pin the CI-tested commit instead of recloning a potentially newer `main`.
- **Concurrency:** Consider `disableConcurrentBuilds()` to avoid competing `latest` pushes.
- **Next:** Image scanning, container smoke tests, digest verification and Kubernetes deployment.
- **Scope:** Image publishing only; no deployment or downstream trigger in this Jenkinsfile.
- **Note:** GIFs illustrate execution; live Jenkins and ECR were not tested.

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
  <a href="https://mail.google.com/mail/?view=cm&amp;fs=1&amp;to=Engg.syedabdulqayum@gmail.com"><img src="https://cdn-icons-png.flaticon.com/512/5968/5968534.png" alt="Gmail" width="45" height="45"/></a>
</p>

---

## 📌 Repository Status

![Status](https://img.shields.io/badge/Status-Active_Development-2ea44f?style=flat-square)

- Focus: Docker image automation and ECR publishing.
- Next: Image scanning, versioned tags and deployment verification.
- ⭐ Stars, feedback and contributions are welcome.

---
---

## ⭐ Support & Feedback

If you find this repository useful, consider giving it a star. Suggestions, technical feedback and ideas for improvement are welcome.

<div align="center">

**Learn. Automate. Improve. Repeat. 🚀**

*Building reliable software delivery workflows, one pipeline at a time.*

</div>
