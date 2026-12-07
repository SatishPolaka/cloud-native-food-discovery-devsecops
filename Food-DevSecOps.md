# Food Discovery DevSecOps Project on AWS

A hands-on DevSecOps implementation of a food discovery application on AWS. This README records the infrastructure, tools, configurations, pipeline progress, deployment, issues encountered, and current status.

> **Implementation approach:** First reproduce the existing project and pipeline as closely as possible without skipping original stages. After the baseline is stable, develop improvements as **Version 2 in a separate Git branch**.

## 1. Project Overview

The application is built and deployed through a Jenkins CI/CD pipeline integrating GitHub, SonarQube, dependency and filesystem scanning, Docker image creation, Docker Hub publishing, Docker Scout analysis, and container deployment.

The application was confirmed accessible directly through the EC2 public IP on port `3000`:

- Direct URL: `http://18.215.16.216:3000/`
- Planned domain: `http://food.satish.sbs`
- Application port: `3000`

The direct URL was tested by the project owner and confirmed working. Route 53 and Nginx configuration for the domain have been created, but final domain access still needs verification.

## 2. Technology Stack

| Area | Technology | Purpose |
|---|---|---|
| Cloud | AWS EC2 | Hosts DevSecOps tools and application |
| DNS | Amazon Route 53 | Maps application subdomain to EC2 Elastic IP |
| Reverse proxy | Nginx | Routes HTTP requests to application port 3000 |
| OS | Amazon Linux 2023 | EC2 operating system |
| Source control | Git, GitHub | Stores application and pipeline code |
| CI/CD | Jenkins | Executes pipeline stages |
| Code quality | SonarQube Community Edition | Static analysis and quality gate |
| Dependency scan | OWASP Dependency-Check | Checks dependencies for known vulnerabilities |
| Filesystem scan | Trivy | Scans checked-out project files |
| Containerization | Docker | Builds and runs application image |
| Registry | Docker Hub | Stores image |
| Image security | Docker Scout | Reports image vulnerabilities and policy findings |
| Notifications | Jenkins Email Extension | Sends pipeline notifications |

## 3. AWS EC2 Infrastructure

| Setting | Configuration |
|---|---|
| Instance type | `m7i-flex.xlarge` |
| vCPU | 4 |
| Memory | 16 GiB |
| OS | Amazon Linux 2023, x86_64 |
| Root volume | 40 GB |
| Public IP used for app test | `18.215.16.216` |
| Root domain | `satish.sbs` |
| App subdomain | `food.satish.sbs` |

### Hostnames in the environment

| Hostname | Purpose |
|---|---|
| `jenkins.satish.sbs` | Jenkins |
| `sonar.satish.sbs` | SonarQube |
| `nexus.satish.sbs` | Nexus |
| `food.satish.sbs` | Application |

HTTP port `80` is used for Nginx. HTTPS port `443` is planned for later. Jenkins (`8080`), SonarQube (`9000`), and Nexus (`8081`) are intended to be reached through Nginx rather than exposing their service ports publicly. The app currently works on port `3000`; keep that path available until the domain is verified, then review whether public access to `3000` can be removed.

## 4. Base EC2 Setup

Base utilities installed on Amazon Linux 2023:

```bash
dnf update -y
dnf install -y git wget curl unzip tar vim jq
```

AWS CLI v2 was installed and verified with:

```bash
aws --version
```

Java 21 and Java 17 were installed. Java 21 is the system default. Java 17 is configured separately in Jenkins:

```text
/usr/lib/jvm/java-17-amazon-corretto.x86_64
```

## 5. Jenkins Setup

Jenkins was installed from the official stable Red Hat package repository.

- Version observed: `2.580.3`
- Service: enabled and running
- Internal port: `8080`
- Nginx hostname: `jenkins.satish.sbs`

### Plugins installed

- Pipeline
- Git
- SonarQube Scanner
- NodeJS
- OWASP Dependency-Check
- Docker Pipeline
- Email Extension
- Workspace Cleanup
- Pipeline: Stage View
- Credentials Binding
- SSH Agent

### Global tools

| Jenkins tool name | Tool | Configuration |
|---|---|---|
| `jdk17` | JDK | Existing Java 17; auto-install disabled |
| `node23` | NodeJS | NodeJS `23.11.1`; auto-install enabled |
| `sonar-scanner` | SonarQube Scanner | `8.5.0.16571`; auto-install enabled |
| `DP-Check` | OWASP Dependency-Check | Jenkins-managed installation |

### SonarQube integration in Jenkins

| Setting | Value |
|---|---|
| Jenkins server name | `sonar-server` |
| SonarQube URL | `http://sonar.satish.sbs` |
| Token credential ID | `Sonar-token` |

SonarQube webhook configured to notify Jenkins:

```text
http://jenkins.satish.sbs/sonarqube-webhook/
```

### Docker Hub credential

A Jenkins username/password credential was created:

- Credential ID: `docker`
- Username: `satishpolaka`
- Password: Docker Hub access token stored securely in Jenkins Credentials

Do not put tokens or passwords in GitHub or this README.

### Gmail SMTP configuration

| Setting | Value |
|---|---|
| SMTP server | `smtp.gmail.com` |
| Port | `465` |
| SSL | Enabled |
| TLS | Disabled |
| Authentication | Enabled |
| Account | `satishpolaka@gmail.com` |
| Jenkins credential ID | `gmail-jenkins` |

The SMTP connectivity test succeeded and a test email was received. The Gmail app password remains stored in Jenkins Credentials. An actual pipeline notification should still be verified.

## 6. SonarQube Setup

SonarQube Community Edition was deployed in Docker.

| Setting | Value |
|---|---|
| Image | `sonarqube:lts-community` |
| Version observed | `9.9.8.100196` |
| Container | `sonarqube` |
| Local port | `9000` |
| Hostname | `sonar.satish.sbs` |
| Data directory | `/opt/sonarqube/data` |
| Extensions directory | `/opt/sonarqube/extensions` |
| Logs directory | `/opt/sonarqube/logs` |

Persistent directories were created and assigned to `ec2-user`. The required kernel setting was applied:

```bash
sysctl -w vm.max_map_count=524288
```

It was made persistent in:

```text
/etc/sysctl.d/99-sonarqube.conf
```

Nginx proxies `sonar.satish.sbs` to `127.0.0.1:9000`.

## 7. Nexus Setup

Nexus Repository Manager 3 was started as a Docker container.

| Setting | Value |
|---|---|
| Image | `sonatype/nexus3:latest` |
| Container | `nexus` |
| Local port | `8081` |
| Persistent directory | `/opt/nexus-data` |

The container was observed running and the Nexus login page was reached. Verify the Nginx hostname and repository operations before marking Nexus fully validated. The initial admin password is inside the container and must not be published.

## 8. Docker, Trivy, and Docker Scout

Docker was installed with the Amazon Linux package manager and enabled as a service.

Versions observed:

- Docker client: `25.0.14`
- Docker server: `25.0.18`
- Docker Scout CLI: `1.30.0`

Trivy was installed and used in the pipeline:

```bash
trivy fs .
```

Docker Scout uses a space in its command syntax:

```bash
docker scout quickview IMAGE
docker scout cves IMAGE
docker scout recommendations IMAGE
```

## 9. Jenkins CI/CD Pipeline

The recorded Jenkins execution checked out:

```text
https://github.com/SatishPolaka/cloud-native-food-discovery-devsecops.git
```

Workspace:

```text
/var/lib/jenkins/workspace/cloud-native-food-discovery-devsecops
```

Branch: `main`

Commit observed:

```text
f12ae1baea302fe8c51b640ee57765396a59f4ee
```

### Pipeline stages and recorded status

| # | Stage | Purpose | Observed status |
|---:|---|---|---|
| 1 | Clean Workspace | Clears previous workspace files | Successful |
| 2 | Git Checkout | Checks out application repository | Successful |
| 3 | SonarQube Analysis | Static code analysis | Successful |
| 4 | Code Quality Gate | Waits for SonarQube result | Successful; `OK` |
| 5 | Install NPM Dependencies | Installs Node.js packages | Successful, but vulnerabilities reported |
| 6 | OWASP FS Scan | Scans project dependencies | Failed: database missing and auto-update disabled |
| 7 | Trivy File Scan | Scans checked-out files | Started; final result needs full-log verification |
| 8 | Build Docker Image | Builds app image | Successful |
| 9 | Tag & Push to DockerHub | Publishes image | Successful |
| 10 | Docker Scout Image | Inspects image vulnerabilities and policies | Executed and returned findings |
| 11 | Deploy to Container | Runs application container | App confirmed reachable on port `3000`; verify latest deployment log |
| 12 | Email Notification | Sends pipeline notification | SMTP test succeeded; pipeline notification needs verification |

### SonarQube scan details

| Setting | Value |
|---|---|
| Project name | `cloud-native-food-discovery` |
| Project key | `cloud-native-food-discovery` |
| SonarQube URL | `http://sonar.satish.sbs` |
| Files indexed | 49 |
| Quality gate | `OK` |

The scanner warned that Node.js 23 is not recommended by the installed JavaScript analyzer and suggested Node.js 16 or 18. Despite this warning, analysis completed successfully.

### Docker image build and push

Build command:

```bash
docker build -t cloud-native-food-discovery .
```

Published image:

```text
satishpolaka/cloud-native-food-discovery:v1
```

Recorded digest:

```text
sha256:859cd49d98ceb941d5f5a5d57d16aa8a27ec71de0cb4f0d2b18ae3a75be32956
```

The Docker build used `node:16-slim`. The React application build completed successfully.

## 10. Application Deployment, Route 53, and Nginx

The application was confirmed accessible at:

```text
http://18.215.16.216:3000/
```

This verifies that the application was serving HTTP traffic on port `3000` when tested.

### Route 53 record

The application DNS record was reported as created. Intended values:

| Setting | Value |
|---|---|
| Record name | `food` in the `satish.sbs` hosted zone (`food.satish.sbs`) |
| Type | `A` |
| Value | EC2 Elastic IP address |
| TTL | `300` seconds |

Confirm the record points to the EC2 Elastic IP rather than a changing public IP.

### Nginx reverse-proxy file

File created:

```text
/etc/nginx/conf.d/food.conf
```

Configuration:

```nginx
server {
    listen 80;
    server_name food.satish.sbs;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

The command below was run by the user, but its output was not shared. Therefore, a successful syntax check is not confirmed in this record:

```bash
nginx -t
```

The next command supplied was:

```bash
systemctl reload nginx
```

The reload and final domain test have not yet been confirmed.

### Remaining domain validation

1. Confirm `nginx -t` reports `syntax is ok` and `test is successful`.
2. Reload Nginx:

   ```bash
   systemctl reload nginx
   ```

3. Open `http://food.satish.sbs` and confirm the app loads.
4. After the domain works, review whether public access to port `3000` can be removed from the EC2 security group.
5. Configure HTTPS later. HTTPS has not yet been configured for this application domain.

## 11. Issues Encountered and Troubleshooting

### Issue 1 — OWASP Dependency-Check database missing

Observed error:

```text
[ERROR] One or more fatal errors occurred
[ERROR] Autoupdate is disabled and the database does not exist
ERROR: Mark build as failed because of exit code 13
```

The publisher also reported:

```text
Unable to find Dependency-Check reports to parse
```

**Cause indicated by the log:** The Dependency-Check invocation disabled automatic database updates, but the vulnerability database was not present locally.

**Impact:** The OWASP stage failed and Jenkins had no XML report to publish.

**Next action:** Inspect the exact Dependency-Check arguments in the Jenkinsfile and the plugin/tool configuration. Allow the database to initialize/update, rerun the stage, and confirm the XML report is generated and published. Do not mark this as fixed until the report is present.

### Issue 2 — NPM dependency vulnerabilities

`npm install` succeeded, but npm reported:

```text
107 vulnerabilities
9 low, 58 moderate, 33 high, 7 critical
```

**Impact:** Dependency installation completed, but the dependency tree contains reported security findings.

**Next action:** Preserve the original application for the baseline implementation. Review dependency relationships before upgrading. Do not blindly run `npm audit fix --force`, as it can introduce breaking changes. Handle controlled remediation in the planned Version 2 branch.

### Issue 3 — Trivy scan final result not established

The log shows Trivy started scanning the checked-out project and detected an npm dependency file. The supplied excerpt does not show the complete final result.

**Next action:** Review the full Jenkins console output and confirm the scan exit status and report handling.

### Issue 4 — Docker Scout cache permission error

An earlier run reported:

```text
failed to create cache directory:
mkdir /tmp/docker-scout/sha256/...: permission denied
```

A Jenkins-owned cache directory was prepared and the pipeline was configured to use:

```text
DOCKER_SCOUT_CACHE_DIR=/var/lib/jenkins/.docker-scout
```

The later pipeline log shows Scout successfully indexed the image and evaluated its policies. The earlier cache problem therefore appears resolved in the later run.

### Issue 5 — Docker Scout image vulnerabilities and policy failures

The recorded quickview reported:

- Health score: `D` (50%)
- 9 critical vulnerabilities
- 120 high vulnerabilities
- 71 medium vulnerabilities
- 25 low vulnerabilities
- Policy status: `FAILED` (3 of 7 policies met)

Policy findings included:

- Image runs as root.
- Copyleft-licensed packages were detected.
- Fixable critical/high vulnerabilities were present.
- Required supply-chain attestations were missing.

Other policy checks passed, including checks for high-profile vulnerabilities, outdated base images, and unapproved base images.

**Impact:** The image was built and pushed, but the scan identified issues that need review before production use.

**Next action:** Preserve the baseline image and scan output. In Version 2, review the base image, dependency upgrades, non-root runtime, and build attestations. Do not describe the image as vulnerability-free.

### Issue 6 — Docker login CLI warnings

Docker login and push succeeded, but the log warned that passing a password on the command line is insecure and that credentials may be stored unencrypted in a temporary Docker configuration.

**Next action:** Continue storing credentials in Jenkins Credentials and use safer credential handling where possible. Never expose the token in logs.

### Issue 7 — SonarQube Node.js compatibility warning

The scanner reported:

```text
Node.js version 23 is not recommended,
you might experience issues.
Please use a recommended version of Node.js [16, 18]
```

The scan nevertheless completed and the quality gate returned `OK`.

**Next action:** Check the supported Node.js version for the installed analyzer before changing the Jenkins NodeJS tool.

### Issue 8 — Route 53/Nginx domain not yet verified

The DNS record was reported created and the Nginx configuration file was written. The direct IP URL works, but the actual `nginx -t` output, Nginx reload, and final subdomain test have not been confirmed.

**Next action:** Complete the syntax test, reload Nginx, and test `http://food.satish.sbs`.

## 12. Current Progress Checklist

### Confirmed working or completed

- [x] EC2 instance provisioned with Amazon Linux 2023
- [x] Base packages installed
- [x] AWS CLI installed
- [x] Java 17 and Java 21 installed
- [x] Jenkins installed and running
- [x] Jenkins plugins installed
- [x] Jenkins global tools configured
- [x] SonarQube deployed and connected to Jenkins
- [x] SonarQube webhook configured
- [x] SonarQube analysis completed
- [x] SonarQube quality gate returned `OK`
- [x] Docker installed
- [x] Docker Hub credential configured in Jenkins
- [x] Docker image built
- [x] Docker image pushed to Docker Hub
- [x] Docker Scout cache issue resolved in a later run
- [x] Docker Scout image analysis executed
- [x] Gmail SMTP test email received
- [x] Application confirmed accessible at `http://18.215.16.216:3000/`
- [x] Route 53 application record reported created
- [x] Nginx application configuration file created

### Pending verification or remediation

- [ ] Fix OWASP Dependency-Check database initialization/update and publish its report
- [ ] Verify final Trivy scan result
- [ ] Review NPM dependency vulnerabilities
- [ ] Review Docker Scout security findings
- [ ] Verify `nginx -t` output
- [ ] Reload Nginx
- [ ] Verify `http://food.satish.sbs`
- [ ] Verify an actual Jenkins pipeline email notification
- [ ] Verify Nexus reverse-proxy access if required
- [ ] Configure HTTPS after HTTP domain access works
- [ ] Review and restrict unnecessary public application-port access after domain validation

## 13. Version 2 Plan

Do not mix these improvements into the original implementation. Create a separate branch after the baseline is completed and documented.

Possible Version 2 improvements:

1. Resolve OWASP Dependency-Check database handling and make its report reliable.
2. Review and remediate vulnerable npm dependencies with controlled upgrades and testing.
3. Use a maintained and supported Node.js base image.
4. Run the application container as a non-root user.
5. Reduce Docker image size and consider a multi-stage build.
6. Improve Docker Scout policy compliance.
7. Add image provenance and supply-chain attestations.
8. Add HTTPS for the application domain.
9. Restrict direct public access to the application container port.
10. Improve pipeline failure handling, report archiving, and email notifications.

## 14. Security Notes

- Never store passwords, API tokens, private keys, or app passwords in Git.
- Use Jenkins Credentials for Docker Hub, SonarQube, and SMTP secrets.
- Do not paste secret values into issue reports or README files.
- Restrict EC2 inbound rules to required ports only.
- Keep the application port private after Nginx reverse-proxy access is verified.
- Use HTTPS for public-facing services before production use.
- Treat scanner results as findings to investigate, not proof that an application is completely secure or compromised.

## 15. Project Scope and Responsibilities

The work documented here focuses on DevOps/DevSecOps responsibilities:

- Provisioning and configuring AWS infrastructure.
- Installing and integrating Jenkins, SonarQube, Nexus, Docker, Trivy, and Docker Scout.
- Creating and troubleshooting the CI/CD pipeline.
- Building and publishing Docker images.
- Deploying and exposing the application.
- Configuring DNS and Nginx reverse proxy.
- Reviewing security scan results and improving the delivery workflow.

The application source is the workload used by this project. This README describes the infrastructure, integration, automation, deployment, and security work performed around it.

## 16. Useful Commands

Check services:

```bash
systemctl status jenkins
systemctl status nginx
systemctl status docker
```

Validate and reload Nginx:

```bash
nginx -t
systemctl reload nginx
```

Check containers and images:

```bash
docker ps
docker images
```

Check the application locally from EC2:

```bash
curl -I http://127.0.0.1:3000/
```

Check the application domain from EC2:

```bash
curl -I http://food.satish.sbs/
```

Run Docker Scout:

```bash
docker scout quickview satishpolaka/cloud-native-food-discovery:v1
docker scout cves satishpolaka/cloud-native-food-discovery:v1
docker scout recommendations satishpolaka/cloud-native-food-discovery:v1
```

## 17. Final Status

This README is a progress record based on the configurations and console output observed so far. It deliberately distinguishes completed work from items that still need verification.

**Current milestone:** The application is running and directly accessible on EC2 port `3000`. The Route 53 record and Nginx configuration have been created. The next validation is to confirm the Nginx syntax test, reload Nginx, and verify the application through `http://food.satish.sbs`.
