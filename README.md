# container-security-lab

A hands-on environment designed to simulate, exploit, and remediate security vulnerabilities within containerized applications and orchestration platforms. This lab focuses on Docker and local Kubernetes configurations to help security engineers understand the mechanics of container escapes, misconfigurations, and defensive hardening.

---

## 🎯 Purpose & Learning Objectives

This repository acts as a controlled sandbox to safely explore container vulnerabilities and implement cloud-native security controls. By deploying these labs, you will learn to:

* **Identify Container Misconfigurations:** Spot dangerous runtime flags, overly permissive capabilities, and insecure base images.
* **Execute Escape Techniques:** Understand how attackers break out of containers to gain root access on the host system.
* **Implement Defensive Controls:** Configure security profiles, rootless execution, and image scanning tools to mitigate modern container risks.

---

## 🚀 Lab Modules

The lab is split into progressively challenging scenarios:

### 1. Host Escape via Privileged Container (`/labs/01-privileged-escape`)
* **Vulnerability:** A container running with the `--privileged` flag or high-risk capabilities (`CAP_SYS_ADMIN`).
* **Exploitation:** Accessing host devices from within the container to mount the host file system and write a reverse shell.
* **Remediation:** Dropping capabilities, enforcing non-root users, and applying AppArmor/Seccomp profiles.

### 2. Exposed Docker Socket (`/labs/02-docker-socket-abuse`)
* **Vulnerability:** Mounting the host's Docker socket (`/var/run/docker.sock`) inside a container.
* **Exploitation:** Using the internal socket to spin up a malicious container that has full root access to the host machine.
* **Remediation:** Utilizing Docker context, TLS authentication, or structural alternatives like Podman.

### 3. Image Vulnerability Scanning (`/labs/03-supply-chain-security`)
* **Vulnerability:** Utilizing outdated, unpatched base images containing known CVEs.
* **Exploitation:** Triggering an RCE vulnerability in an outdated application dependency inside the container.
* **Remediation:** Integrating static image analysis tools, minimal base images (Distroless/Alpine), and multi-stage builds.

---

## 📂 Project Structure

```text
container-security-lab/
├── labs/
│   ├── 01-privileged-escape/     # Vulnerable Dockerfiles & escape walkthroughs
│   ├── 02-docker-socket-abuse/   # Socket exposure scripts and exploit guides
│   └── 03-supply-chain-security/ # Intentionally vulnerable web applications
├── config/
│   ├── apparmor/                 # Custom AppArmor profiles for containment
│   └── seccomp/                  # Seccomp security profiles (JSON)
├── scripts/                      # Setup and teardown automation scripts
└── README.md                     # Lab overview and safety documentation
