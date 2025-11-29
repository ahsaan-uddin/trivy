# Trivy

# 🔍 Trivy – Complete DevOps Guide

## 📌 Table of Contents

1. [Introduction](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
2. [Key Features](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
3. [How Trivy Works](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
4. [System Requirements](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
5. [Installation](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
    - [Linux](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
    - [macOS](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
    - [Windows](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
    - [Docker](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
    - [Kubernetes Plugin](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
6. [Basic Usage](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
7. [Advanced Usage](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
    - [Scanning Container Images](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
    - [Scanning Filesystem](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
    - [Scanning Git Repositories](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
    - [Scanning SBOM Files](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
    - [Scanning Kubernetes Clusters](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
    - [Scanning AWS ECR](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
8. [Integration with CI/CD](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
    - [Jenkins Pipeline Example](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
    - [GitHub Actions Example](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
9. [Report Formats](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
10. [Best Practices](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
11. [Troubleshooting](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)
12. [References](https://www.notion.so/Trivy-24af1deca66580d2a424fdec55dec2be?pvs=21)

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

- Trivy Official Docs
- [Trivy GitHub Repo](https://github.com/aquasecurity/trivy)
- CVE Details