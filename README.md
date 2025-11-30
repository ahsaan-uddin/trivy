# 🔍 Trivy – Complete DevOps Guide

## 📌 Table of Contents

1. [Introduction](https://github.com/ahsaan-uddin/trivy#-introduction)
2. [Key Features](https://github.com/ahsaan-uddin/trivy#-key-features)
3. [How Trivy Works](https://github.com/ahsaan-uddin/trivy#-how-trivy-works)
4. [System Requirements](https://github.com/ahsaan-uddin/trivy#-system-requirements)
5. [Installation](https://github.com/ahsaan-uddin/trivy#-installation)
    - [Linux](https://github.com/ahsaan-uddin/trivy#linux)
    - [macOS](https://github.com/ahsaan-uddin/trivy#macos)
    - [Windows](https://github.com/ahsaan-uddin/trivy#windows-chocolatey)
    - [Docker](https://github.com/ahsaan-uddin/trivy#docker)
    - [Kubernetes Plugin](https://github.com/ahsaan-uddin/trivy#kubernetes-plugin)
6. [Basic Usage](https://github.com/ahsaan-uddin/trivy#-basic-usage)
7. [Advanced Usage](https://github.com/ahsaan-uddin/trivy#-advanced-usage)
    - [Scanning Container Images](https://github.com/ahsaan-uddin/trivy#scanning-container-images)
    - [Scanning Filesystem](https://github.com/ahsaan-uddin/trivy#scanning-filesystem)
    - [Scanning Git Repositories](https://github.com/ahsaan-uddin/trivy#scanning-git-repositories)
    - [Scanning SBOM Files](https://github.com/ahsaan-uddin/trivy#scanning-sbom-files)
    - [Scanning Kubernetes Clusters](https://github.com/ahsaan-uddin/trivy#scanning-kubernetes-clusters)
    - [Scanning AWS ECR](https://github.com/ahsaan-uddin/trivy?tab=readme-ov-file#scanning-aws-ecr)
8. [Integration with CI/CD](https://github.com/ahsaan-uddin/trivy?tab=readme-ov-file#-integration-with-cicd)
    - [Jenkins Pipeline Example](https://github.com/ahsaan-uddin/trivy?tab=readme-ov-file#jenkins-pipeline-example)
    - [GitHub Actions Example](https://github.com/ahsaan-uddin/trivy?tab=readme-ov-file#github-actions-example)
9. [Report Formats](https://github.com/ahsaan-uddin/trivy?tab=readme-ov-file#-report-formats)
10. [Best Practices](https://github.com/ahsaan-uddin/trivy?tab=readme-ov-file#-best-practices)
11. [Troubleshooting](https://github.com/ahsaan-uddin/trivy?tab=readme-ov-file#-troubleshooting)
12. [References](https://github.com/ahsaan-uddin/trivy?tab=readme-ov-file#-references)

---

## 📖 Introduction

[Trivy](https://aquasecurity.github.io/trivy/) is an **open-source vulnerability scanner** developed by Aqua Security.

It scans for:

- OS package vulnerabilities
- Language-specific library vulnerabilities
- IaC misconfigurations
- Secrets in code
- Software Bill of Materials (SBOM)

---

## 🚀 Key Features

- **All-in-One**: Scans containers, file systems, repos, IaC, SBOM.
- **Fast & Easy**: Single binary, minimal setup.
- **Wide Ecosystem Support**: Docker, Podman, Kubernetes, AWS, GCP, Azure.
- **Multiple Output Formats**: Table, JSON, SARIF, SPDX.
- **CI/CD Friendly**: Integrates with Jenkins, GitHub Actions, GitLab CI/CD.

---

## 🔍 How Trivy Works

1. **Collects software metadata** (packages, dependencies).
2. **Checks vulnerability databases** (NVD, GitHub Advisory DB, etc.).
3. **Detects vulnerabilities** based on CVE IDs and severity.
4. **Generates report** in chosen format.

---

## 💻 System Requirements

| Component | Requirement |
| --- | --- |
| OS | Linux, macOS, Windows |
| CPU | 1 vCPU+ |
| RAM | 512 MB+ |
| Go Version | Not required for binaries |

---

## ⚙ Installation

### Linux

```bash
sudo apt-get install wget apt-transport-https gnupg lsb-release -y
wget -qO - <https://aquasecurity.github.io/trivy-repo/deb/public.key> | sudo apt-key add -
echo deb <https://aquasecurity.github.io/trivy-repo/deb> $(lsb_release -sc) main | sudo tee -a /etc/apt/sources.list.d/trivy.list
sudo apt-get update
sudo apt-get install trivy -y
```

### macOS

```bash
brew install aquasecurity/trivy/trivy
```

---

### Windows (Chocolatey)

```powershell
choco install trivy
```

---

### Docker

```bash
docker run --rm aquasec/trivy:latest --help
```

---

### Kubernetes Plugin

```bash
kubectl krew install trivy
```

---

## ▶ Basic Usage

```bash
trivy --help
```

Scan a File System:

```bash
trivy fs --format table -o trivy-fs-report.html . 
```

Scan a Docker image:

```bash
trivy image nginx:latest
```

---

## ⚡ Advanced Usage

### Scanning Container Images

```bash
trivy image --severity HIGH,CRITICAL nginx:1.23
```

### Scanning Filesystem

```bash
trivy fs --severity HIGH,CRITICAL /path/to/project
```

### Scanning Git Repositories

```bash
trivy repo https://github.com/example/repo
```

### Scanning SBOM Files

```bash
trivy sbom --input sbom.spdx.json
```

### Scanning Kubernetes Clusters

```bash
trivy k8s --report summary cluster
```

### Scanning AWS ECR

```bash
trivy aws ecr
```

---

## 🔗 Integration with CI/CD

### Jenkins Pipeline Example

```groovy
pipeline {
    agent any
    stages {
        stage('Trivy Scan') {
            steps {
                sh 'trivy image --exit-code 1 --severity HIGH,CRITICAL myapp:latest'
            }
        }
    }
}
```

---

### GitHub Actions Example

```yaml
name: Trivy Scan
on: [push]
jobs:
  trivy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run Trivy
        run: |
          curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh
          ./trivy image --exit-code 1 --severity HIGH,CRITICAL myapp:latest
```

---

## 📊 Report Formats

- **Table** (default, human-readable)
- **JSON**
- **SARIF** (for GitHub code scanning)
- **SPDX & CycloneDX SBOM**

Example:

```bash
trivy image --format json --output results.json myapp:latest
```

---

## ✅ Best Practices

- Run Trivy in every CI/CD build.
- Fail builds for high/critical vulnerabilities (`-exit-code 1`).
- Use `-ignore-unfixed` to skip vulnerabilities without fixes.
- Cache DB updates for faster scans: `trivy image --download-db-only`.
- Integrate with **GitHub Security Alerts** for automated tracking.

---

## 🐞 Troubleshooting

| Issue | Cause | Solution |
| --- | --- | --- |
| Slow scan | No cached DB | Run `trivy image --download-db-only` before scans |
| DB update fails | No internet or firewall block | Use `--skip-db-update` for offline scans |
| False positives | Outdated DB | Run `trivy image --download-db-only` |

---

## 📚 References

- [Trivy Official Docs](https://trivy.dev/docs/latest/guide/)
- [Trivy GitHub Repo](https://github.com/aquasecurity/trivy)
- CVE Details
