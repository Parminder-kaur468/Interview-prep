# IT Portfolio Interview Preparation Guide

This guide contains two interview-ready explanations for each of the seven portfolio projects:
- A concise answer designed to take about one minute when spoken naturally.
- A detailed technical walkthrough with purpose, architecture, workflow, tools, value, and likely follow-up questions.

## How to use this guide

Practise the one-minute version aloud, then use the detailed section to prepare for follow-up questions. Be ready to explain one configuration file, command, design decision, risk, and next step for every project.

> **Be accurate about implementation status.** These repositories contain documentation, starter configurations, scripts, and templates. Do not claim a production deployment, successful patch cycle, generated Phoenix ISO, completed recovery test, running monitoring stack, or cloud resource deployment unless you have personally performed it and can show evidence. Use “I designed,” “I documented,” or “I created a starter configuration” where appropriate, and update these answers as you gain real lab experience.

---

# 1. Red Hat Satellite, RHEL patching and Ansible automation

Repository: https://github.com/Parminder-kaur468/redhat-satellite-rhel-upgrade-automation

## One-minute answer

“I created a project that demonstrates how I would plan an enterprise Red Hat Linux patch-management lifecycle using Red Hat Satellite, Capsules, and Ansible. The proposed architecture has a central Satellite Server, two Capsules for distributed content delivery, and RHEL hosts organized into DEV, QA, and PROD lifecycle environments. Satellite manages repository synchronization, Content Views, activation keys, host registration, and errata. Ansible provides supplementary pre-change health checks and post-change validation, with scripts and report templates to collect evidence. I also documented the difference between routine patching and major-version upgrades using Leapp. The repository currently contains the architecture, runbooks, and automation templates. I would validate them against a supported lab environment before describing the workflow as deployed.”

## Detailed explanation

**Problem:** Enterprise Linux systems need regular security and package updates. Manual patching across many servers can create inconsistent versions, missed updates, outages, and weak audit evidence.

**Objective:** Document a controlled, repeatable patch lifecycle with centralized content management and automated validation.

**Architecture and components**
- **Satellite Server:** Central management for subscriptions, repositories, host registration, Content Views, lifecycle environments, and errata.
- **Capsules:** Provide distributed content and Satellite services to remote sites or network zones.
- **RHEL clients:** Register with Satellite and consume approved software content.
- **Content Views:** Curated, versioned selections of repository content that can be promoted.
- **Lifecycle environments:** A promotion path such as Library → DEV → QA → PROD.
- **Activation Keys:** Help register hosts with the intended organization, content view, and lifecycle environment.
- **Ansible:** Runs supplementary readiness checks, post-change validation, and evidence collection.

**Typical workflow**
1. Prepare and size Satellite and Capsule infrastructure.
2. Configure subscriptions, certificates, repositories, and synchronization.
3. Create Content Views and lifecycle environments.
4. Create activation keys and register RHEL clients.
5. Review errata and test updates in DEV.
6. Promote approved content to QA and validate application health.
7. Obtain change approval and schedule production patching in a maintenance window.
8. Run post-patch checks and retain logs, reports, and change records.

**Repository contents:** Ansible configuration, inventory and group variables, pre-upgrade and post-upgrade playbooks, Satellite client health checks, reusable roles, shell/Python reporting utilities, sample report material, runbooks, and a GitHub Actions validation workflow.

**Why it matters:** The design aims to make patching controlled, repeatable, auditable, and safer by testing in lower environments before production. Ansible complements Satellite; it does not replace Satellite's content-management role.

**Likely follow-up questions**
- **Satellite vs Ansible?** Satellite manages subscriptions, repositories, content views, host registration, and content lifecycle. Ansible automates tasks and checks on hosts. They complement each other.
- **Why DEV, QA, PROD?** To validate updates in progressively more critical environments before production.
- **What is a Content View?** A curated and versioned set of repository content that can be promoted through lifecycle environments.
- **Patching vs major upgrade?** Routine patching updates packages within a supported major release. A major-version upgrade changes the OS major release and requires a separately validated supported path; Leapp may be used where applicable.
- **What would you test first?** Ansible syntax, inventory connectivity, read-only checks, report generation, then controlled testing on a non-production RHEL host.

---

# 2. Nutanix Phoenix disaster-recovery media readiness

Repository: https://github.com/Parminder-kaur468/Nutanix-Phoenix-Doomsday-Backup

## One-minute answer

“I created a disaster-recovery readiness project focused on Nutanix Phoenix recovery media. The goal is to make sure compatible recovery media can be prepared, retained outside the primary datacentre, retrieved during an incident, and validated through a documented process. The runbook describes two possible preparation approaches: using a suitable Nutanix CVM with Foundation tooling or using a temporary Foundation appliance. It emphasizes confirming the AOS release, hypervisor, hardware compatibility, and Foundation version before generating media. I included a media manifest, execution checklist, architecture documentation, and a SHA-256 verification helper. I also separated file-integrity checks from actual boot and recovery tests. This repository is currently a documented procedure and validation framework; it does not claim that an ISO has been generated or a recovery has been tested.”

## Detailed explanation

**Problem:** Recovery can be delayed if compatible media is unavailable, stored only at the affected site, or cannot be retrieved.

**Objective:** Document how to prepare, retain, retrieve, and validate Phoenix recovery media.

**Components**
- **Nutanix CVM:** May be used as a preparation location if its Foundation tooling and the supported procedure allow it.
- **Foundation VM/appliance:** An alternative preparation environment, depending on the applicable release and workflow.
- **AOS and hypervisor packages:** Inputs must match the intended recovery target and compatibility requirements.
- **Phoenix ISO:** Recovery media produced using the release-supported procedure.
- **External storage:** An approved independent location outside the primary datacentre.
- **Media manifest:** Tracks release, hypervisor variant, package details, checksum, retention location, and test status.
- **SHA-256 helper:** Checks file integrity against a recorded checksum.

**Typical workflow**
1. Confirm target platform, hardware model, firmware, AOS release, hypervisor, and Foundation version.
2. Review current authenticated Nutanix documentation and compatibility information.
3. Select an approved preparation environment.
4. Obtain required Foundation and platform packages from authorized sources.
5. Follow the exact release-specific Phoenix generation procedure.
6. Verify the output file exists, is readable, and has an expected size.
7. Calculate and record its SHA-256 checksum.
8. Copy the media to approved external storage.
9. Retrieve the external copy and compare checksums.
10. Arrange an approved boot test and recovery exercise on compatible test hardware.
11. Record approvals, evidence, outcomes, and limitations.

**Validation levels**
1. File validation confirms the file exists and can be read.
2. Checksum validation confirms the retrieved copy matches the recorded source.
3. Boot validation confirms the media starts on compatible approved hardware.
4. Recovery validation confirms the documented recovery procedure works in a representative test.

A checksum match does not prove that media is bootable or that recovery will succeed.

**Safety:** Phoenix generation options vary by release. Follow current authenticated Nutanix documentation, compatibility guidance, and change controls. Do not blindly kill Foundation processes or perform destructive installation actions on production systems. Phoenix media does not replace VM/application backups, configuration backups, network documentation, or encryption-key recovery.

**Likely follow-up questions**
- **What does a checksum prove?** It helps confirm that a retrieved file matches the original file whose checksum was recorded. It does not prove bootability or recovery success.
- **Why retain media outside the datacentre?** It can remain accessible if the primary site is unavailable.
- **Is Phoenix a complete backup solution?** No. It is one recovery-media component and must be combined with data, application, configuration, and key backups.
- **What proves readiness?** File integrity, external retrieval, boot compatibility, and an approved recovery workflow test.

---

# 3. AWS cloud infrastructure discovery

Repository: https://github.com/Parminder-kaur468/AWS-Cloud-Infrastructure

## One-minute answer

“I created an AWS learning project to demonstrate the initial steps of working with cloud infrastructure through the AWS CLI and Terraform. The focus is on safely discovering the AWS account identity, checking the active CLI configuration, and listing available regions before making infrastructure changes. I documented a basic cloud architecture and included a read-only discovery script using commands such as get-caller-identity, configure list, and describe-regions. This helps confirm which account and configuration are active before deployment activity. The repository also contains an implementation guide and portfolio overview. The current script is intentionally read-only and does not create EC2 instances or other billable resources. My next step would be to use a controlled sandbox account to practise deploying and removing a small resource with cost and security safeguards.”

## Detailed explanation

**Problem:** Before changing cloud infrastructure, an engineer must know which account, identity, region, and CLI configuration are active. Running commands against the wrong account can cause security and cost issues.

**Tools and concepts**
- **AWS CLI:** Command-line interface for interacting with AWS services.
- **IAM identity:** The user or role associated with the active credentials.
- **AWS Regions:** Geographic areas where AWS resources can be deployed.
- **Terraform:** Infrastructure-as-Code tool for describing and managing infrastructure.
- **Read-only discovery:** Commands that inspect account and configuration information without creating resources.

**Example commands**
```bash
aws --version
aws sts get-caller-identity
aws configure list
aws ec2 describe-regions --output table
```

- `aws sts get-caller-identity` reports the identity associated with current credentials.
- `aws configure list` shows active CLI configuration sources.
- `aws ec2 describe-regions` lists available AWS regions.

**Workflow:** Install the CLI; configure credentials through an approved method; confirm identity; inspect region and output configuration; discover regions; review architecture and security requirements; then plan a controlled deployment with cost limits and cleanup steps.

**Likely follow-up questions**
- **Why check caller identity first?** To confirm the account and identity before running commands that change resources.
- **What is a Region?** A geographic AWS area. Service availability can vary by region.
- **Does this script deploy infrastructure?** No, it performs read-only discovery.
- **How protect credentials?** Use roles or short-lived credentials where possible, apply least privilege, avoid committing secrets, and revoke exposed credentials.

---

# 4. Docker and Kubernetes application deployment

Repository: https://github.com/Parminder-kaur468/Docker-Kubernetes-Projects

## One-minute answer

“I created a containerization and Kubernetes project to demonstrate how an application can be packaged and described for deployment in a cluster. The Kubernetes manifest uses an unprivileged NGINX container image and includes operational and security settings such as readiness and liveness probes, CPU and memory requests and limits, a read-only root filesystem, dropped Linux capabilities, and writable temporary volumes where needed. I documented the architecture and implementation steps to explain the difference between running a container and orchestrating containers with Kubernetes. The manifest is a starter configuration and has not been deployed to a live cluster. My next step is to validate it with kubectl and deploy it to a local or managed test cluster, then verify pod health and service access.”

## Detailed explanation

**Problem:** Applications need a consistent runtime environment. Containers package applications and dependencies, while Kubernetes orchestrates containerized workloads across a cluster.

**Docker concepts**
- **Image:** Packaged template used to create containers.
- **Container:** A running instance of an image.
- **Registry:** Location where images are stored.
- **Port mapping:** Makes a container service reachable through a host port.
- **Volumes:** Provide storage mounted into containers.

**Kubernetes concepts**
- **Pod:** Smallest deployable Kubernetes unit.
- **Deployment:** Maintains the desired pod replicas and manages rollout.
- **Service:** Provides a stable network endpoint for selected pods.
- **Readiness probe:** Determines whether a pod should receive traffic.
- **Liveness probe:** Helps detect a container that needs restarting.
- **Requests and limits:** Define scheduling requests and resource ceilings.
- **Security context:** Controls user privileges, capabilities, and filesystem access.

**Security choices:** The starter deployment uses the NGINX unprivileged image, a non-root execution approach, probes, resource requests/limits, a read-only root filesystem, dropped capabilities, and temporary writable mounts. These settings still need validation against the selected image and cluster policy.

**Example validation commands**
```bash
docker --version
docker run --rm hello-world
kubectl version --client
kubectl apply --dry-run=client -f k8s/deployment.yaml
```

A client-side dry run validates the manifest locally; it does not prove that the workload runs successfully in a cluster.

**Likely follow-up questions**
- **Docker vs Kubernetes?** Docker is commonly used to build and run containers; Kubernetes orchestrates containerized workloads across a cluster.
- **Readiness vs liveness?** Readiness controls traffic eligibility; liveness detects a container that may need restarting.
- **Why non-root?** It reduces the impact of a compromised process by avoiding unnecessary root privileges.
- **Requests vs limits?** Requests help scheduling; limits cap resource use such as CPU and memory.

---

# 5. Terraform Infrastructure as Code

Repository: https://github.com/Parminder-kaur468/Terraform-Infrastructure-as-Code

## One-minute answer

“I created a Terraform project to demonstrate the foundations of Infrastructure as Code for AWS. The configuration declares Terraform and AWS provider version requirements, defines an AWS region variable, configures the provider, and uses the AWS caller identity data source to read information about the configured credentials. It exposes the account identity as an output. I chose a read-only data source for the starter project so I could learn Terraform initialization, provider configuration, formatting, validation, data sources, and outputs without creating billable infrastructure. I also documented state-file and secret-handling considerations. The current configuration does not provision AWS resources. My next step would be to add a small resource in a sandbox account, review the plan, apply it with approval, and destroy it after validation.”

## Detailed explanation

**Problem:** Manual infrastructure creation can be inconsistent and difficult to reproduce. Infrastructure as Code describes infrastructure in version-controlled files that can be reviewed and applied repeatably.

**Terraform concepts**
- **Provider:** Plugin that lets Terraform interact with a platform such as AWS.
- **Version constraint:** Controls which provider versions are acceptable.
- **Variable:** Input value such as an AWS region.
- **Data source:** Reads information about existing infrastructure or the current environment.
- **Output:** Displays selected information after Terraform evaluates configuration.
- **State:** Records Terraform's mapping between configuration and managed objects. It may contain sensitive information and must be protected.

**Current workflow**
1. Install Terraform.
2. Review Terraform and provider version requirements.
3. Run `terraform init` to initialize the directory and download provider plugins.
4. Run `terraform fmt -check` to check formatting.
5. Run `terraform validate` to validate configuration structure.
6. Configure AWS credentials through an approved method if evaluating the AWS data source.
7. Run `terraform plan` to review proposed actions.

The current configuration reads AWS caller identity; it does not create EC2, VPC, or other cloud resources.

**Example commands**
```bash
terraform version
terraform init
terraform fmt -check
terraform validate
terraform plan
```

**State and security:** Do not commit Terraform state files, credentials, private keys, or secret variable files to a public repository. Team environments should use a secured remote backend with access controls, encryption, and state locking where supported.

**Likely follow-up questions**
- **What is IaC?** Managing infrastructure through version-controlled configuration rather than only manual console steps.
- **What is terraform plan?** A preview of the changes Terraform intends to make.
- **Resource vs data source?** A resource manages an object; a data source reads information about an existing object or environment.
- **Why is state sensitive?** It can contain infrastructure metadata and sometimes sensitive values, so storage and access must be protected.

---

# 6. CI/CD pipeline automation with GitHub Actions

Repository: https://github.com/Parminder-kaur468/CI-CD-Pipeline-Automation

## One-minute answer

“I created a CI/CD learning project using GitHub Actions to demonstrate how automated checks can run when code is pushed or a pull request is opened. The workflow is stored under the GitHub Actions workflows directory and checks that important project documentation files are present. It uses limited repository permissions rather than broad write access. This is a deliberately simple pipeline demonstrating workflow triggers, jobs, steps, permissions, and run logs without deploying an application or changing production infrastructure. I documented how to trigger it with a small commit or pull request and inspect the result in the Actions tab. My next step would be to add application-specific linting, unit tests, build steps, and artifact publishing, with deployment gates and protected environments if deployment is introduced.”

## Detailed explanation

**Problem:** Manual checks can be forgotten and results can vary between contributors. Continuous Integration automates repeatable checks when changes are proposed or committed.

**GitHub Actions concepts**
- **Workflow:** Automation definition stored as a YAML file.
- **Trigger:** Event such as a push or pull request.
- **Job:** Group of steps executed on a runner.
- **Runner:** Environment that executes the workflow.
- **Step:** Individual command or action in a job.
- **Permissions:** Controls what the workflow token can access.
- **Logs:** Output and result of each step.

**Current workflow:** The starter workflow runs on pushes to main and pull requests. It has read-only contents permission and checks for required documentation files. It is a repository validation workflow, not a full application build or production deployment pipeline.

**How to demonstrate it**
1. Open the repository on GitHub and select Actions.
2. Open the configured workflow.
3. Make a small documentation change.
4. Commit it or open a pull request.
5. Inspect the workflow run, job, steps, and logs.
6. If a check fails, review the log, correct the issue, and rerun it.

**Future improvements:** Add YAML and application linting, unit/integration tests, container image builds, dependency and image scanning, secure artifact storage, protected environments, deployment approvals, and pin third-party actions to immutable commit SHAs in production workflows.

**Likely follow-up questions**
- **CI vs CD?** CI automatically builds and tests changes. CD extends the pipeline toward release or deployment, with different levels of automation and approval.
- **What triggers this workflow?** Pushes to main and pull requests, as configured in the workflow file.
- **Why least-privilege permissions?** They limit what a workflow token can do if a workflow or dependency is compromised.
- **Does this deploy an application?** No. The current workflow validates repository contents.

---

# 7. Linux monitoring and logging with Prometheus

Repository: https://github.com/Parminder-kaur468/Linux-Monitoring-and-Logging

## One-minute answer

“I created a Linux monitoring project to learn how infrastructure metrics can be collected and used to identify operational problems. The repository includes a Prometheus configuration with a scrape job for Prometheus itself and a placeholder target for Node Exporter, which exposes Linux host metrics. I documented the monitoring architecture and the steps required to install and configure the components. The intended workflow is for Prometheus to scrape metrics from monitored endpoints, store time-series data, and allow queries into trends such as CPU, memory, disk, and system availability. Monitoring endpoints should be restricted to trusted networks. The repository currently contains the configuration starter and documentation; I have not claimed that a live monitoring stack is running. My next step would be to install Prometheus and Node Exporter in a suitable lab, confirm target health, and create useful queries and alerts.”

## Detailed explanation

**Problem:** Administrators need visibility into server health to detect resource pressure and service problems before they cause outages.

**Components**
- **Prometheus:** Collects and stores time-series metrics by scraping configured endpoints.
- **Node Exporter:** Exposes Linux host metrics such as CPU, memory, disk, and network statistics.
- **Scrape configuration:** Defines targets and intervals for metric collection.
- **PromQL:** Query language used to select and calculate metrics.
- **Alerting:** Can notify operators when defined conditions occur.

**Current configuration:** The starter configuration includes a Prometheus self-monitoring target on port 9090 and a Node Exporter placeholder target on port 9100. The placeholder must be changed to the actual reachable address of the Node Exporter host. Endpoints should not be exposed publicly without appropriate network restrictions and security controls.

**Typical workflow**
1. Prepare a suitable Linux host.
2. Install Prometheus using official release instructions.
3. Install Node Exporter on the host to be monitored.
4. Configure Prometheus with the correct target address.
5. Start services and verify their status.
6. Open the Prometheus targets view and confirm the target is healthy.
7. Query metrics and investigate resource trends.
8. Add alert rules and notification routing as a separate enhancement.

**Metric examples:** CPU utilization can be estimated from CPU time counters; memory availability from available and total memory metrics; disk utilization from filesystem size and available space. Exact queries depend on the metric names and labels exposed by the installed exporter version.

**Likely follow-up questions**
- **What is Prometheus?** An open-source monitoring and alerting toolkit that collects time-series metrics, commonly using a pull-based scrape model.
- **What does Node Exporter do?** Exposes hardware and OS metrics from Linux hosts for Prometheus to scrape.
- **What does target UP mean?** Prometheus successfully scraped the target at the last collection attempt; it does not prove the application itself is healthy.
- **What is PromQL?** Prometheus Query Language, used to select, aggregate, and calculate metrics.

---

# 8. How the projects fit together

These projects cover connected areas of infrastructure and operations engineering:

1. **Linux administration** provides the operating-system foundation.
2. **Satellite and Ansible** manage and automate server maintenance.
3. **AWS** introduces cloud accounts, regions, and service discovery.
4. **Terraform** describes infrastructure as code.
5. **Docker and Kubernetes** package and orchestrate applications.
6. **CI/CD** automates validation and delivery workflows.
7. **Prometheus** provides operational visibility.
8. **Nutanix Phoenix** documents one recovery-media component of infrastructure resilience.

## Overall portfolio introduction

“My portfolio focuses on infrastructure operations and automation. I have documented projects across Linux administration, Red Hat patch lifecycle management, Ansible, AWS, Terraform, Docker, Kubernetes, GitHub Actions, Prometheus monitoring, and Nutanix recovery planning. I am building them incrementally, starting with configuration validation and safe lab exercises, then adding implementation evidence and test results. My goal is to understand not only how to configure the tools, but also how to operate them safely, troubleshoot them, and document the results.”

---

# 9. Interview preparation checklist

Before an interview, make sure you can:
- [ ] Explain the business or operational problem each project addresses.
- [ ] Draw or explain the architecture without reading the README.
- [ ] Name the key tools and explain why each is used.
- [ ] Walk through the workflow from preparation to validation.
- [ ] Explain one important configuration file or command.
- [ ] Describe security, access, backup, and rollback considerations.
- [ ] State clearly what you personally implemented and tested.
- [ ] Explain one challenge, one lesson learned, and the next improvement.
- [ ] Avoid claiming production experience based only on a design or starter repository.

## Answering “Was this deployed?”

Use an honest answer that matches your actual progress:

“The repository currently contains the architecture, implementation runbook, and starter automation/configuration. I have validated [state only the checks you actually ran]. I have not represented it as a production deployment. My next step is to implement it in a controlled lab and add command output and screenshots as evidence.”

Replace the bracketed text only with checks you have genuinely completed.
