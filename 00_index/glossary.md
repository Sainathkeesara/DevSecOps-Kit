# Glossary

## Terms

**dry-run**: A mode where operations are simulated without making actual changes. Used for validation and safety before executing potentially destructive actions.

**AIDE (Advanced Intrusion Detection Environment)**: File integrity monitoring tool that detects unauthorized changes to files using cryptographic hashes.

**File integrity monitoring**: Security process that verifies files have not been altered by comparing current checksums against known baseline values.

**guardrails**: Safety checks and constraints built into scripts to prevent unintended modifications or destructive operations.

**kubectl**: Command-line interface for running commands against Kubernetes clusters.

**OCI registry**: Open Container Initiative compliant container registry (e.g., Docker Hub, GitHub Container Registry, private registries).

**SRE**: Site Reliability Engineering - discipline that applies software engineering practices to infrastructure and operations.

**toolkit**: A curated collection of scripts, documentation, and templates focused on a specific domain (e.g., k8s_toolkit).

**Consumer lag (Kafka)**: Difference between the latest offset and consumer's committed offset.

**Drain (Kubernetes)**: Mark a node unschedulable and evict all pods from it.

**KRaft**: Kafka's ZooKeeper-less mode using Kafka Raft consensus protocol for metadata management.

**Static membership (Kafka)**: Kafka consumer feature that maintains consistent group membership across restarts using group.instance.id.

**JAAS**: Java Authentication and Authorization Service - used for Kafka Connect SASL authentication.

**bound_principal_iam (Vault)**: IAM principal associated with Vault AWS auth method for authentication.

**Chart.yaml**: Helm chart manifest file containing chart metadata and dependencies.

**Model Runner (Docker)**: Docker feature for running local AI models with the docker model command.

**no_log (Ansible)**: Ansible directive that prevents task output from being logged for security.

**become (Ansible)**: Ansible directive that escalates privileges for a task or play (e.g., `become: true` to run as root via sudo). Requires `--ask-become-pass` or a NOPASSWD sudoers entry on the target.

**ansible.cfg**: Ansible's configuration file, which controls defaults such as `host_key_checking`, inventory path, and remote user. Searched for in the current directory, then `~/.ansible.cfg`, then `/etc/ansible/ansible.cfg`.

**group_vars / host_vars (Ansible)**: Directories holding variable files automatically loaded by Ansible for groups (`group_vars/`) or individual hosts (`host_vars/`). A file named `all.yml` inside `group_vars/` applies to every host.

**serial (Ansible)**: A play keyword that limits how many hosts run the task at once (e.g., `serial: 1` for a rolling update, one host at a time).

**throttle (Ansible)**: A task-level keyword that caps concurrent execution on a per-task basis, useful for limiting simultaneous SSH connections or API calls.

**Shamir key (Vault)**: Vault's default seal mechanism that splits the unseal key into multiple shares using Shamir's secret sharing algorithm.

**Auto-unseal (Vault)**: Vault feature that automatically unseals using a trusted cloud KMS (AWS KMS, Azure Key Vault, GCP Cloud KMS) or HSM.

**HSM (Hardware Security Module)**: Physical device that provides secure key storage and cryptographic operations.

**PKCS#11**: Standard interface for communicating with cryptographic devices like HSMs.

**Recovery mode (Vault)**: Vault operation mode used for recovery when standard unseal is not possible.

**Dynamic secrets (Vault)**: Short-lived credentials generated on demand by Vault for a specific lease duration. Unlike static secrets stored in the KV store, dynamic secrets are created when read and automatically revoked when the lease expires, minimizing the blast radius of a leaked credential.

**Trivy**: Open-source vulnerability scanner for containers and Kubernetes.

**Trivy offline scan**: Running Trivy with `--offline-scan` so it never reaches the network, using a pre-populated local vulnerability database cache. Used in air-gapped pipelines or to make scans fast and deterministic.

**Trivy cache**: The local store of vulnerability databases and scan metadata. Reused across runs and pruned (`trivy cache clean`) to bound disk usage and control when DB refresh happens.

**Parallel scanning (Trivy)**: Splitting a scan workload across multiple targets or raised-internal parallelism to cut wall-clock time on large repositories, at the cost of more memory and CPU.

**Multi-arch scanning (Trivy)**: Scanning images and manifests for multiple CPU architectures (e.g. amd64, arm64) through a single registry reference. Trivy resolves the per-architecture manifest list so each platform's packages are checked against the vulnerability database.

**Manifest list (container registry)**: A registry object that points a single image tag to platform-specific image manifests. Tools like Trivy read it to discover every architecture behind one tag.

**Trivy ignorefile (`.trivyignore`)**: A file listing vulnerabilities to suppress from a Trivy scan, referenced via the `--ignorefile` flag. Kept separate from scan config so temporary suppressions live with the project rather than in the scanner config.

**Kubescape**: Kubernetes security platform for scanning clusters and manifests.

**Checkov**: Infrastructure as Code security scanner that checks Terraform, CloudFormation, and Kubernetes manifests.

**Falco**: Cloud-native runtime security tool that detects anomalous activity in containers and Kubernetes.

**GitOps**: A DevOps workflow where Git is the single source of truth for infrastructure and application deployments, enabling automated, auditable, and reversible changes.

**CVE (Common Vulnerabilities and Exposures)**: Standardized identifier for publicly known cybersecurity vulnerabilities, providing a unified reference for security issues and their remediation.

**Hardening**: The process of securing a system by reducing its attack surface, removing unnecessary components, and implementing security controls to resist attacks.

**Supply chain attack**: An attack that compromises software dependencies, build systems, or distribution channels to inject malicious code into trusted software.

**IaC (Infrastructure as Code)**: Managing infrastructure through code-based definitions that are versioned, reviewed, and automated for consistent, repeatable deployments.

**Seal (Vault)**: The action of encrypting Vault's data store, making all stored information inaccessible until the vault is unsealed with the appropriate keys or mechanism.

- **PKI (Vault)** — Vault's PKI secrets engine that functions as an internal certificate authority, issuing, rotating, and revoking TLS certificates. Used for service-to-service authentication.
- **CRL (Vault)** — Certificate Revocation List published by Vault's PKI engine containing serial numbers of certificates that have been revoked before their expiration. Clients check the CRL to verify a certificate hasn't been revoked.
- **Leaf certificate** — An end-entity TLS certificate issued by a CA for a specific hostname or service, as opposed to intermediate or root CA certificates.

**go-getter (Vault)**: A Go-based utility used by Vault's Terraform provider to download remote configuration files, vulnerable to arbitrary file read when fetching untrusted sources.

**Flatted**: A JavaScript library for serializing and deserializing circular JSON structures, vulnerable to prototype pollution when processing untrusted input (CVE-2026-33228).

**Geo-replication (ACR)**: Azure Container Registry feature that replicates container images across multiple Azure regions for low-latency access and redundancy.

**KRaft (Kafka)**: Kafka's internal consensus protocol that replaces ZooKeeper for metadata management, enabling simpler cluster operations and improved scalability.

**Semgrep**: Static analysis tool for finding code patterns and security vulnerabilities using customizable rules, supporting multiple languages.

**pattern-inside (Semgrep)**: A Semgrep combinator that restricts matches to code within a specific surrounding structure, reducing false positives by requiring context. Example: matching SQL injection only inside Django view functions.

**pattern-either (Semgrep)**: A Semgrep combinator that matches any one of several alternative code patterns. Example: detecting either `subprocess.call` or `os.system` with a single rule.

**pattern combinators (Semgrep)**: Semgrep features (`pattern-inside`, `pattern-either`, `pattern-not`, etc.) that combine multiple patterns to narrow scan scope and reduce noise in large codebases.

**SAST (Static Application Security Testing)**: Security testing methodology that analyzes source code for vulnerabilities without executing the program.

**Checkov**: Infrastructure as Code security scanner that checks Terraform, CloudFormation, Kubernetes, and other IaC frameworks for misconfigurations.

**tfsec**: Static analysis tool for scanning Terraform code for security misconfigurations using HCL parsing, before infrastructure is deployed. Uses Rego-based custom checks and supports SARIF output for CI integration.

**Atlantis**: Terraform CI/CD tool that automates plan/apply workflows triggered by pull request comments.

**Flux**: GitOps operator for Kubernetes that reconciles cluster state with configuration stored in Git repositories.

**GitOps reconciliation**: Continuous process where a GitOps operator (e.g., Flux, ArgoCD) ensures the live cluster state matches the desired state defined in a Git repository.

**ArgoCD**: Declarative GitOps continuous delivery tool for Kubernetes that automates application deployment and synchronization.

**Repository Secret (ArgoCD)**: A Kubernetes Secret labelled `argocd.argoproj.io/secret-type: repository` that ArgoCD auto-discovers to register a private Git repository — no `argocd repo add` needed. Credentials must still be kept out of Git.

**policy.csv (ArgoCD RBAC)**: ArgoCD's CSV-based RBAC policy. `p` lines grant a subject a resource+action on a project-scoped object; `g` lines bind users to roles. First-match-wins, so named roles can be scoped tighter than `policy.default`.

**Vulnerability database**: A curated collection of known security vulnerabilities (e.g., Trivy's vulnerability database) used by scanners to identify affected software versions.

**Alertmanager HA clustering**: Running multiple Alertmanager instances that use a gossip protocol to share alert state, providing high availability and alert deduplication across instances.

**Promtail**: Grafana Loki's log collection agent that watches local logs and forwards them to Loki for centralized log aggregation and querying.

**OTel Collector**: OpenTelemetry Collector - a vendor-neutral proxy that receives, processes, and exports telemetry data (metrics, traces, logs) to backends like Prometheus, Jaeger, or Loki.

**Gossip protocol (Alertmanager)**: Peer-to-peer communication mechanism used by Alertmanager HA cluster to share silences, notifications, and state without requiring a central coordinator.

**Jaeger**: Open-source distributed tracing system for monitoring and troubleshooting microservices-based distributed systems.

**CircleCI Runner**: Self-hosted agent that executes CI/CD jobs on user-managed infrastructure, providing more control compared to CircleCI's cloud executors.

**Buildkite Agent**: Self-hosted CI agent that polls Buildkite for jobs and executes them on your own infrastructure, supporting Docker, Kubernetes, and bare-metal environments.

**Syft**: Open-source tool for generating SBOMs (Software Bill of Materials) from container images and filesystems.

**TruffleHog**: Open-source secret scanning tool that detects exposed credentials, API keys, and sensitive data in git repositories using regex patterns and entropy analysis.

**Gitleaks**: Open-source secret scanner that detects exposed credentials and API keys in git repositories using configurable pattern-matching rules (TOML-defined), with pre-commit, pre-push, and CI scan modes.

**SBOM (Software Bill of Materials)**: A machine-readable inventory of software components and dependencies used in an application, commonly generated in CycloneDX or SPDX formats by tools like Syft.

**Multi-arch image** — A container image that ships platform-specific manifests for multiple CPU architectures, referenced through a single image tag via a manifest list. Scanning without selecting a specific architecture gives a misleading package list.

**CycloneDX**: OWASP standard lightweight SBOM format for software component identification and dependency analysis, commonly used for supply chain security.

**SPDX (Software Package Data Exchange)**: ISO standard format for exchanging SBOM information, developed by the Linux Foundation for license compliance and security use cases.

**Rule pack (Semgrep)**: A collection of Semgrep rules combined with logical operators (AND, OR, NOT) to create composable scanning patterns for complex code analysis.

**Custom detector (TruffleHog)**: A user-defined YAML-based rule that extends TruffleHog's secret detection to match proprietary or organization-specific secret patterns using regex and entropy thresholds.

**Plan scanning (Checkov)**: Analyzing a Terraform plan output (not just source code) with Checkov to catch misconfigurations that only become visible after variable interpolation and resource resolution.

**SARIF (Static Analysis Results Interchange Format)**: OASIS standard JSON format for exchanging static analysis results, enabling scanners like Semgrep to integrate with platforms such as GitHub Code Scanning.

**ZAP (Zed Attack Proxy)**: OWASP's open-source DAST tool for finding security vulnerabilities in web applications during dynamic testing.

**Nuclei**: Template-based vulnerability scanner from ProjectDiscovery that runs YAML-defined checks against web applications, network services, and cloud APIs, with severity-based filtering and rate limiting for CI and continuous monitoring.

**DAST (Dynamic Application Security Testing)**: Security testing methodology that analyzes running applications by simulating attacks, complementing SAST by finding runtime vulnerabilities.

**Baseline scan (ZAP)**: A non-intrusive ZAP spider and passive scan mode that identifies common vulnerabilities without active attack payloads.

**ZAP context**: A ZAP configuration that defines URL patterns, authentication methods, and session handling for targeted scanning of specific web applications.

**CodeQL**: GitHub's semantic code analysis engine that treats code as data, enabling custom vulnerability queries using QL query language.

**QL**: CodeQL's declarative query language for expressing code patterns and security vulnerabilities across multiple programming languages.

**Grype**: Open-source vulnerability scanner for container images and filesystems, focused on CVE matching against multiple upstream databases.

**CPE (Common Platform Enumeration)**: Standardized naming scheme for identifying software platforms and versions used by vulnerability databases for matching.

**Vulnerability matching**: The process of comparing software inventory (from SBOM or filesystem scan) against known CVE databases to identify affected packages.

**Cosign**: Open-source tool for container image signing and verification using cryptographic signatures, part of the Sigstore project, enabling supply chain security through signed artifact provenance.

**Ratify**: Sigstore policy engine that verifies artifacts (container images, SBOMs) against trust policies before admission or deployment; used with Cosign to confirm an image was signed by an approved identity before it runs.

**OPA (Open Policy Agent)**: Open-source policy engine that uses Rego language to define and enforce policies across cloud-native stacks, including Kubernetes admission control, Terraform plan validation, and CI/CD gate decisions.

**Rego**: OPA's declarative policy language for defining rules that query and transform structured data (JSON, YAML) to make policy decisions.

**Snyk**: Developer security platform for finding and fixing vulnerabilities in open-source dependencies, container images, and infrastructure as code configurations.

**reachability** — Snyk's signal indicating whether code in a project actually calls a vulnerable function. A finding marked `reachable` is in scope; `no-path` means the vulnerable code is not exercised and can be deprioritized.

**Fix PR (Snyk)** — An automated pull request opened by Snyk that bumps a dependency to a non-vulnerable version, reducing the manual effort required to remediate SCA findings.

**EPSS** — Exploit Prediction Scoring System, a probability score (0–1) estimating the likelihood that a CVE will be exploited in the wild. Used alongside CVSS to prioritize remediation.

**ASPM** — Application Security Posture Management, a discipline that aggregates and correlates security findings across SAST, DAST, SCA, and secret scanners to provide a unified risk view.

**GitGuardian**: Security platform for detecting secrets and sensitive data in source code repositories, known for its custom policy engine and ggshield CLI for pre-commit scanning.

**ggshield**: GitGuardian's CLI tool for scanning git repositories, files, and CI/CD pipelines for exposed secrets and sensitive data.

**Dependabot**: GitHub's automated dependency update tool that monitors dependencies for known vulnerabilities and creates pull requests to update them.

**Terrascan**: Static code analysis tool for Infrastructure as Code that detects security violations and compliance issues in Terraform, Kubernetes, and other IaC templates.

**HCL (HashiCorp Configuration Language)**: Domain-specific language used by Terraform, Vault, and other HashiCorp tools for defining infrastructure and policy configurations in a human-readable format.

**OIDC (OpenID Connect)** — Authentication protocol used by Cosign for keyless container image signing, delegating identity to a trusted issuer like GitHub Actions or a cloud provider.

**Attestation (Cosign)** — A signed statement about a container artifact (often containing an SBOM or build provenance), verified alongside the image signature to establish supply chain provenance.

**Severity gating**: A CI/CD practice where pipeline stages are blocked or allowed based on the severity level of security findings, typically failing builds on CRITICAL or HIGH vulnerabilities.

**SCA (Software Composition Analysis)**: Security testing methodology that analyzes open-source dependencies and third-party libraries for known vulnerabilities, license violations, and outdated packages.

**IAST (Interactive Application Security Testing)**: Security testing methodology that instruments running applications to identify vulnerabilities in real time during functional testing, combining aspects of SAST and DAST.

**Secrets scanning**: Automated process of detecting hardcoded credentials, API keys, tokens, and passwords in source code, configuration files, and git history before they reach production.

**Detection**: The act of scanning code, commits, or runtime environments for secret patterns. Example: a scanner reviewing Git history for high-entropy strings that resemble generated tokens.

**Entropy**: A measure of randomness in a string. High-entropy strings often indicate generated secrets rather than natural language. Example: `xQ7kP9mR2vL5` has higher entropy than `password123`.

**Remediation**: The process of invalidating a compromised secret and replacing it with a new one. Example: rotating an AWS access key after a leak is detected.

**Incident response**: A structured process for detecting, containing, investigating, and remediating security incidents. In the secrets context it moves from alert (a scanner flags a leaked key) to verified remediation (the credential is revoked and access is confirmed cut) without leaving loose ends.

**Blast radius**: The scope of systems or data exposed by a single compromised secret. Example: a leaked database password may expose all schemas, while a leaked read-only token may expose only metadata.

**Dashboard (Grafana)** — A named collection of panels on a single screen, usually sharing a time range. Example: a "Web API Overview" dashboard with panels for request rate, error rate, p99 latency, and active connections.

**Panel (Grafana)** — A single visualization unit inside a dashboard — graph, stat/gauge, table, heatmap, or bar gauge. Example: a stat panel showing current request rate as a big number with a sparkline.

**Data source (Grafana)** — The backend Grafana queries — Prometheus, Loki, InfluxDB, etc. Each data source has its own query language. Example: Prometheus data source uses PromQL.

**Variable (Grafana)** — A dashboard-level placeholder that lets you parameterize queries. Example: a `$namespace` dropdown that filters all panels to a specific Kubernetes namespace.

**Row (Grafana)** — A visual grouping of panels within a dashboard. Example: grouping all latency panels under a "Latency" row and all volume panels under "Throughput."

**Alert (Grafana)** — A condition evaluated against a query result that triggers a notification channel when true. Example: alert when `up{job="api"} == 0` for 60 seconds.

**Notification channel (Grafana)** — The endpoint Grafana sends alert payloads to — Slack, webhook, PagerDuty, email, etc.

**Annotation (Grafana)** — A vertical marker or region overlay on a panel timeline, usually tied to deployment events. Example: a marker at each deployment time so you can correlate latency changes with code releases.

**Explore (Grafana)** — An ad-hoc query mode for investigating metrics and logs without building a dashboard panel first.

**Logs (Observability)** — Timestamped text records of discrete events. Example: an application writing `2026-07-13T14:02:01Z WARN connection pool exhausted` to stdout.

**Metrics (Observability)** — Numeric values measured at regular intervals. Example: `http_requests_total{method="POST",code="500"} 42` scraped every 15 seconds.

**Traces (Observability)** — Records of a single request's journey across service boundaries, broken into spans. Example: a POST /checkout trace showing spans for auth-service (12ms), inventory-service (34ms), and payment-service (890ms).

**Distributed tracing** — Traces collected across multiple services in a microservice architecture, linked by a shared trace ID injected at the edge.

**Structured logging** — Logging in a parseable format (usually JSON) instead of freeform text. Example: `{"ts":"...","level":"warn","msg":"pool exhausted","pool":"checkout","active":50,"waiting":120}`.

**Metric (Prometheus)** — A named numeric measurement with labels. Example: `http_requests_total{method="POST",endpoint="/api/checkout",code="200"} 1042`.

**Labels (Prometheus)** — Key-value pairs attached to a metric that let you distinguish time-series with the same name. Example: `method`, `endpoint`, `code` on `http_requests_total`.

**Scrape (Prometheus)** — A single pull of a metrics endpoint. Example: Prometheus GETs `http://myapp:8080/metrics` every 15 seconds and stores the result.

**Scrape interval (Prometheus)** — How often Prometheus pulls each target. Example: `15s` (scrape every 15 seconds) is the default; sensitive metrics may use `5s`.

**Exporter (Prometheus)** — An agent that translates an existing system's metrics into the Prometheus format. Example: `node_exporter` exposes CPU, memory, disk, and network metrics from a Linux host as `/metrics`.

**PromQL** — Prometheus's query language. Example: `rate(http_requests_total[5m])` computes the per-second average rate of requests over the last 5 minutes.

**Instant vector (Prometheus)** — A set of time-series with a single sample each, at a specific timestamp. Example: `http_requests_total` at right now returns one sample per (method, endpoint, code) combination.

**Range vector (Prometheus)** — A set of time-series with a range of samples over time. Example: `http_requests_total[5m]` returns all samples from the last 5 minutes for each series.

**Recording rule (Prometheus)** — A pre-computed query stored as a new time-series, reducing query load for dashboards and alerts. Example: pre-compute `job:request_rate:rate5m` so your 20 dashboards don't all run the same `rate()` query.

**Alerting rule (Prometheus)** — A PromQL expression evaluated on a schedule that fires an alert when the result is true. Example: `up{job="api"} == 0` fires a "service down" alert if the API hasn't responded to a scrape for 60 seconds.

**Target (Prometheus)** — An endpoint Prometheus scrapes, defined by a static config or service discovery. Example: `myapp:8080/metrics` on port 8080.

**Service discovery (Prometheus)** — Automatic target discovery from an external system. Example: Kubernetes SD watches the API server and adds/removes pod targets as pods are scheduled and terminated.

**Pushgateway (Prometheus)** — A standalone component for short-lived jobs (batch, cron) that cannot be scraped because they don't run long enough. The job pushes its final metrics to the gateway, and Prometheus scrapes the gateway.

**Tetragon**: Cloud-native eBPF-based security observability and runtime enforcement tool that monitors kernel-level events for detecting and preventing malicious behaviour in containers and Kubernetes.

**eBPF (extended Berkeley Packet Filter)**: Linux kernel technology that allows sandboxed programs to run within the kernel without modifying kernel source code or loading modules, used for observability, networking, and security.

**tetra**: Tetragon's CLI tool for streaming process, file, and network events from a running Tetragon agent, used for real-time debugging and ad-hoc observation.

**TracingPolicy**: Tetragon custom resource that defines which kernel events to observe (exec, file access, network connect) and optional enforcement actions, written in YAML with match criteria for binaries, namespaces, and process ancestry.

**kprobe (Tetragon)**: A kernel probe hook that fires when a specific kernel function runs. A Tetragon TracingPolicy lists kprobes (e.g. `security_file_permission`) with argument selectors so only matching calls produce events — the mechanism behind narrow file-access policies.

**Macro (Falco)** — Reusable rule fragment in Falco that abstracts common condition patterns, allowing rules to share and compose complex detection logic.

**List (Falco)** — Named collection of values in Falco rules that can be referenced across macros and rules for maintainable, ordered pattern matching.

**Vault Agent auto-auth** — Vault Agent sidecar feature that automatically authenticates with a trusted identity source (Kubernetes service account, AWS IAM, etc.) and renews tokens without manual intervention.

**Sidecar (Vault Agent injector)** — A Vault Agent container injected alongside the application container in the same pod (via the injector webhook annotations). It renders secrets to a shared volume and re-renders the file when the source secret changes, so the app picks up rotated values without a redeploy — though the app itself must re-read the file.

**Automation Framework (ZAP)** — ZAP's structured, scriptable scanning workflow engine that defines contexts, users, and scan sequences for repeatable DAST pipelines in CI environments.

**Idempotency**: A property of configuration management operations where running the same operation multiple times produces the same result as running it once — subsequent runs only make changes if the current state differs from the desired state.

**Desired state**: The target configuration declared in a configuration management tool (e.g., "nginx 1.24 on port 80"). The tool converges the actual system toward this state.

**Drift (configuration management)**: When a system's actual configuration differs from the desired state defined in code, often caused by manual changes or failed automation runs.

**Push model (configuration management)**: A central server pushes configuration to target nodes on demand, typically via SSH (e.g., Ansible).

**Pull model (configuration management)**: Nodes fetch their configuration from a central source on a schedule, typically using an agent (e.g., Puppet, Chef).

**SLI (Service Level Indicator)**: A specific metric that measures an aspect of service quality, such as the proportion of requests completed under 500ms.

**SLO (Service Level Objective)**: A target value for an SLI, such as "99.9% of requests complete in under 500ms per month."

**SLA (Service Level Agreement)**: A contractual commitment based on SLOs, often with financial penalties for breaches.

**Git hooks**: Scripts that Git runs automatically on events such as pre-commit, pre-push, and commit-msg, used to validate or gate changes before they are committed or pushed.

**Conventional Commits**: A lightweight commit-message convention (`<type>: <description>`, e.g. `feat:`, `fix:`) that makes history readable and machine-parseable for changelogs and release tooling.

**Personal access token (PAT)**: A long-lived credential used for Git over HTTPS or API authentication in place of a password; should be scoped to the minimum required permissions and rotated regularly.

**Private registry**: A container or package registry that is not publicly reachable and requires authentication (tokens, service accounts, or credential helpers). Referenced via a `registries` block in tooling config such as Dependabot, or via a credential helper in CI.

**Module (Terraform)**: A self-contained folder of `.tf` files exposing `variable` and `output` blocks, callable from environment configs by relative path or published version. The unit of reuse that makes infrastructure composable across environments.

**Version constraint (Terraform)**: A semantic-version range (e.g. `~> 2.3`) that pins a module or provider to an acceptable release line. Upgrading to a new minor version requires editing the constraint, making the change visible in a pull-request diff.

**Environment-container pattern (Terraform)**: A thin wrapper configuration that composes versioned service modules into a deployable environment (dev/staging/prod), passing environment-specific values through variables while sharing the same module sources.

**Dependency lock file (`.terraform.lock.hcl`)**: The committed Terraform lockfile that pins exact provider and module versions and checksums, so CI and local runs use the same revisions. Updated deliberately via `terraform init -upgrade`.

**Workspace (Terraform)**: A named state instance within a single configuration, often mapped one-to-one with an environment. `terraform.workspace` exposes the active workspace name for use in locals and resources.

**Backend (Terraform)**: Where Terraform stores state — local or remote (S3, GCS, etc.). Separate backends or workspaces per environment keep a state lock or corruption in one environment from blocking the others.

**Variable precedence (Terraform)**: The order in which variable values win: defaults < `terraform.tfvars` < `*.auto.tfvars` < `-var`/`-var-file` on the command line (and environment variables) — later sources override earlier ones.

**registries block (Dependabot)**: A top-level `registries:` key in `dependabot.yml` (a sibling of `updates:`, not nested inside it) that defines private package and container registries referenced by name from each update entry.

**Registry type (Dependabot)**: The schema-validated `type` value for a Dependabot registry entry (e.g. `npm_registry`, `docker_registry`, `maven_repository`). Values are specific, not free-form — a wrong type is rejected by Dependabot's schema validator.

**replaces-base (Dependabot)**: A flag on a Dependabot registry entry used when a private registry proxies and also hosts the same packages as a public base registry, so updates aren't duplicated against both sources.

**Artifact promotion**: A CI/CD practice where a single build artifact moves through environments (e.g. staging → prod) only when checks pass, instead of rebuilding per environment. The promotion gate compares the staged artifact against the build output so what was tested is exactly what ships.

## DefectDojo

- **Product** — An application or service tracked in DefectDojo.
- **Engagement** — A time-boxed testing window or sprint within a DefectDojo product.
- **Finding** — A single vulnerability or issue imported from a security scanner into DefectDojo.
- **Test** — The result of importing one scan file into a DefectDojo engagement.
- **Deduplication** — Merging identical findings across scans so one issue doesn't fan out into multiple tickets.
- **Initializer (DefectDojo)** — The one-shot Docker Compose service that runs database setup on first boot. It takes several minutes and prints the generated admin password to its logs — watch it before assuming the install is broken.
- **API v2 (DefectDojo)** — The current REST API version, exposed at `/api/v2/`. Product, engagement, and scan imports all live here. The older v1 endpoints still exist but are frozen, so new integrations should target v2 to avoid surprises when the v1 paths eventually change.

**Quality Gate** — SonarQube's pass/fail conditions for a project (e.g., no new bugs, coverage ≥ 80%). Enforced in CI to block PRs that degrade code quality.

**Quality Profile** — SonarQube's per-language set of activated rules. Default is "Sonar way"; teams can create custom profiles with stricter or looser rules.

**Issue (SonarQube)** — A single bug, vulnerability, or code smell detected during analysis. Examples include "Remove this unused parameter" or "Potential SQL injection".

**Hotspot (SonarQube)** — Security-sensitive code requiring human review, such as `eval()` usage or direct SQL string concatenation.

**Technical Debt (SonarQube)** — Estimated remediation time for all maintainability issues in a project, expressed in days or hours.

**Workflow (GitHub Actions)** — A YAML file (`.github/workflows/*.yml`) defining automation that triggers on events like `push`, `pull_request`, or `schedule`.

**Job (GitHub Actions)** — A group of steps that share a runner. A workflow can have multiple jobs (e.g., lint, test, deploy).

**Runner (GitHub Actions)** — The VM or container executing jobs. Can be `ubuntu-latest` (GitHub-hosted) or a self-hosted machine.

**Event (GitHub Actions)** — The workflow trigger. Examples: `push` to main, `pull_request` opened, `schedule` at midnight.

**Action (GitHub Actions)** — Reusable unit from the GitHub Marketplace, like `actions/checkout@v4`.

**Chart (Helm)** — A packaged collection of Kubernetes manifest templates, metadata, and default values. Example: `bitnami/nginx`.

**Release (Helm)** — A running instance of a chart in a cluster with a specific name and configuration. Example: `helm install my-nginx bitnami/nginx`.

**Cluster (Kubernetes)** — A set of machines (nodes) controlled by Kubernetes, combining a control plane with worker nodes.

**Pod (Kubernetes)** — The smallest deployable unit, usually wrapping one container. Example: a single Pod running the `nginx` container.

**Deployment (Kubernetes)** — Manages a set of identical Pods, ensuring the desired count is running and performing rolling updates.

**Service (Kubernetes)** — A stable network endpoint that load-balances traffic to a set of Pods. Example: a ClusterIP Service.

**Namespace (Kubernetes)** — A virtual partition inside a cluster for isolation and resource grouping. Example: `default` or `kube-system`.

**Base (Kustomize)** — The directory with core Kubernetes manifests and a `kustomization.yaml` listing them. The source of truth for common config.

**Overlay (Kustomize)** — A directory with its own `kustomization.yaml` that references bases and adds patches, name prefixes, or namespace changes for a specific environment.

**Patch (Kustomize)** — A partial YAML file (strategic merge or JSON patch) that overrides specific fields in a base resource without rewriting the whole manifest.

**Provider (OpenTofu/Terraform)** — Plugin that talks to a cloud API. Example: `hashicorp/aws`.

**Resource (OpenTofu/Terraform)** — A managed cloud object defined in configuration. Example: `aws_s3_bucket.data`.

**Plan (OpenTofu/Terraform)** — Diff showing what changes OpenTofu will make. Example: `tofu plan`.

**null_resource (OpenTofu/Terraform)** — A Terraform/OpenTofu resource that runs local provisioners or commands (e.g. scripts) as part of a plan/apply, without managing a remote object. Often used for ad-hoc steps that don't map to a cloud API.

**Init (Terraform)** — The `terraform init` command that downloads provider plugins and sets up the working directory before other Terraform commands can run.

**SonarQube** — Static analysis platform inspecting code for bugs, code smells, and security issues with Quality Gates enforced in CI.

**OpenTofu** — Open-source infrastructure-as-code tool forked from Terraform, using the same HCL syntax under an MPL 2.0 license.

**GitHub Actions** — GitHub's built-in CI/CD system using YAML workflow files to automate builds, tests, and deployments.

**Workflow (general)** — A repeatable sequence of automated steps in a CI/CD pipeline.

**Grafana** — Open-source dashboard and visualization layer for time-series metrics, connecting to data sources like Prometheus, Loki, and Elasticsearch.

**Prometheus** — Open-source time-series database and monitoring system that scrapes metrics from HTTP endpoints and exposes a PromQL query API.

**Metric** — A numerical value measured over time, identified by a metric name and key-value labels (e.g., `http_requests_total{status="200"}`).

**Loki** — Grafana Labs' log aggregation system inspired by Prometheus, using a similar label-based indexing approach for log data.

**Repository (repo)** — A folder that Git is tracking, including the full change history.

**Commit** — A snapshot of the project at a point in time, saved with a message explaining why.

**Stage (Git)** — The act of adding changes from the working directory to the staging area (index) with `git add`, preparing them for the next commit. Only staged changes are included in `git commit`.

**Branch** — A parallel version of the code for isolated development.

**Merge** — Combining changes from one branch into another.

**Pull request (PR)** — A proposal to merge changes from one branch into another, usually with code review.

**Diff** — The difference between two versions of a file, showing added and removed lines.

**Remote** — A copy of a Git repository hosted on another server (GitHub, GitLab, etc.).

**Clone / Fork** — Clone: download a remote repo locally. Fork: create a copy of someone else's repo under your own account.

**Kernel** — The core of an operating system that manages hardware resources and system calls.

**Distribution (distro)** — A packaged version of the Linux kernel plus utilities and package manager (e.g., Ubuntu, Alpine).

**Shell** — The command-line interpreter that reads input and executes programs (e.g., Bash).

**Pipeline (`|`)** — A shell mechanism to pass the output of one command as input to another.

**Redirection (`>`, `>>`, `<`)** — Sending command output to a file or reading input from a file.

**Exit code** — A numeric value a process returns on completion (0 = success, non-zero = failure).

**Shebang (`#!/bin/bash`)** — The `#!` sequence at the top of a script that tells the system which interpreter to use.

**Variable** — A named container for data in a shell script.

**Process** — A running instance of a program.

**Command substitution** — Replacing a command's output inline in a script using backticks or `$(...)`. Example: `tar czf backup-$(date +%F).tar.gz /data` embeds today's date in the archive name at run time.

**Globbing** — The shell's wildcard expansion of patterns like `*.txt` into matching filenames before a command runs. Differs from regex: `*` matches any sequence, not a repeat-count quantifier.

**Quoting (single vs double)** — Single quotes (`'$HOME'`) preserve literal text; double quotes (`"$HOME"`) allow variable expansion and command substitution. Mixing them up is a common first-script footgun.

**Declarative configuration** — You describe the desired end state, and the tool figures out how to get there.

**Imperative configuration** — You specify exact steps to achieve the desired state.

**Immutable infrastructure** — Infrastructure that is replaced rather than modified.

**Mutable infrastructure** — Infrastructure that is updated in place (e.g., patching a running server).

**Provisioning** — The act of creating and configuring infrastructure resources.

**State file** — A file tracking the current state of provisioned infrastructure so the IaC tool knows what exists and needs to change.

**Authentication** — Proving who you are (e.g., presenting a username and password).

**Authorization** — Determining what an authenticated identity is allowed to do.

**Principal** — An identity that can request access to a resource (user, service account, IAM role).

**Bearer token** — A credential that grants access to whoever possesses it.

**Least privilege** — The principle of granting only the minimum permissions necessary.

**Rotation** — Regularly changing a secret to reduce the window of exposure if compromised.

**Service account** — An identity assigned to a non-human process or application.

**SLSA (Supply-chain Levels for Software Artifacts)** — A security framework that grades build pipeline trustworthiness (Level 1–4).

**Provenance** — Metadata about who or what produced an artifact and how.

**Signing** — Cryptographically proving that an artifact came from a specific source.

**Dependency confusion** — An attack where a malicious package with the same name as a private package is published to a public registry.

**Typosquatting** — Publishing a package with a name that looks like a popular one to trick users.

**Registry** — A server storing and serving packages or container images.

**Attestation** — A signed statement about something in the supply chain.

**Gatekeeper** — The Kubernetes admission controller that runs OPA as a validating (and optionally mutating) webhook, so Rego policies are evaluated against resources before the API server persists them.

**ConstraintTemplate (Gatekeeper)** — A reusable CRD that pairs a Rego policy with an input schema, defining a new Constraint kind. One template can back many Constraints with different parameters — the unit of reuse in a policy library.

**Constraint (Gatekeeper)** — An instance of a ConstraintTemplate that says where the policy applies (`match` on kinds, namespaces, labels) and with what parameters (e.g. the list of allowed image registries).

**enforcementAction (Gatekeeper)** — The per-Constraint field controlling what a violation does: `deny` rejects the request, `warn` admits it with a message, and `dryrun` records the violation only. Rolling a new policy out as `dryrun` first avoids breaking existing workloads.

**Audit (Gatekeeper)** — The periodic background scan that re-evaluates every Constraint against resources already in the cluster, surfacing pre-existing violations in each Constraint's `status.violations` rather than at admission time.

**Config (Gatekeeper)** — The engine's singleton CRD carrying the deployment-level knobs: process exclusion, excluded namespaces, and webhook settings. It only takes effect under the exact name `config`; a misnamed object applies cleanly and silently changes nothing.

**failurePolicy (Gatekeeper)** — The webhook setting deciding what happens when the policy engine is unreachable: `Ignore` lets the request through, `Fail` rejects it. The engine ships `Ignore` as the default, which makes a broken engine look exactly like a passing one.

**Parameter tier (Gatekeeper)** — Where a policy parameter actually takes effect, in three steps: declared on the ConstraintTemplate schema (validates values, nothing more), supplied in a Constraint's `spec.parameters` (reaches the policy as `input.parameters`, nothing more), enforced by a rule that reads it and denies. Only the third tier is enforcement surface.

**Policy estate** — The whole set of policy objects an organisation runs: one or more ConstraintTemplates plus every per-environment Config and Constraint. It becomes genuinely hard to operate the moment it spans more than one environment, because the templates stop changing and the Constraint values become the thing under governance.

**Promotion order (policy estate)** — The dependency order the policy objects are applied in: `Config`, then `ConstraintTemplate` (which brings its CRD into existence), then `Constraint`. Applying them in environment order instead of dependency order produces sync failures that look like cluster problems.

**One envelope, two callers** — Writing Rego rules so every rule reads the same extracted `resource` field rather than raw `input.spec...` paths, so the identical module runs both as an admission review and as a wrapped `{"review": {"object": ...}}` document in a CI plan gate. One rule set, no adapter layer.

**Pod Security baseline** — A set of minimum container guardrails commonly enforced together: no privileged containers, no host namespaces, a read-only root filesystem, and images restricted to approved registries.

**CodeQL database** — The extracted, queryable representation of a codebase (source plus a relational model of its syntax and data flow) that `codeql database create` produces. Queries run against the database, not the raw files, so it must be rebuilt after code changes.

**Data flow analysis (CodeQL)** — Tracking how a value moves from a *source* (untrusted input) to a *sink* (a dangerous operation) through assignments and calls. Local flow stays inside one function; global (taint) flow crosses function boundaries.

**Source and sink** — In code analysis, the origin of untrusted data (request parameter, environment variable, file read) and the sensitive operation that must not consume it unsanitised (SQL execution, shell command, deserialization).

**Abstract Syntax Tree (AST)** — The tree representation of source code's grammatical structure. Analysing the AST instead of raw text lets a scanner match code shape rather than string patterns, which is the foundation both Semgrep and CodeQL build on.

**Dev server (Vault)** — Vault started with `vault server -dev`: in-memory storage, automatically initialised and unsealed, with a printed root token. Convenient for learning and local testing, and unsuitable for anything persistent.

**KV v2 (Vault)** — The versioned key-value secrets engine. Reads and writes go through a `data/` path segment and older versions are retained, so `vault kv get secret/foo` maps to the API path `secret/data/foo`.

**Sink file (Vault Agent)** — The file Vault Agent writes its acquired token to, so other processes in the pod can read it. Distinct from a rendered template, which contains the resolved secret values rather than the token.

**Composite action (GitHub Actions)** — A reusable action defined in YAML with `runs.using: composite`, bundling several steps behind a single `uses:` reference with its own `inputs`. Reduces copy-paste across workflows without needing a separate container or JavaScript action.

**Database Secrets Engine (Vault)** — Vault engine that generates dynamic database credentials on demand for PostgreSQL, MySQL, Oracle, MSSQL, MongoDB, Cassandra, and other databases. Vault connects with a privileged account, creates unique user/password pairs with a configurable TTL, and drops them on expiry so the requesting client never holds long-lived credentials.

**Cloud Secrets Engine (Vault)** — Vault engine that issues short-lived cloud IAM credentials — AWS STS assume-role tokens, Azure service principal credentials, GCP service account keys. Configured with privileged cloud credentials, it assumes roles or creates service credentials on demand and revokes them automatically, removing the need for static IAM keys in workloads.

**AWS Secrets Engine (Vault)** — A Vault secrets engine that generates dynamic AWS IAM credentials (access keys + STS tokens) by calling `sts:AssumeRole` against a configured IAM role. Clients read short-lived credentials from a Vault path; Vault rotates them automatically, eliminating long-lived AWS keys in workload configuration.

**PKI Secrets Engine (Vault)** — A Vault secrets engine that acts as an internal certificate authority. It generates a self-signed root (or intermediate) CA, issues short-lived leaf certificates from configured roles, and tracks revocations on a CRL. Clients fetch fresh certificates instead of managing long-lived files by hand.

**reachability** — Snyk's signal indicating whether code in a project actually calls a vulnerable function. A finding marked `reachable` is in scope; `no-path` means the vulnerable code is not exercised and can be deprioritized.

**Fix PR (Snyk)** — An automated pull request opened by Snyk that bumps a dependency to a non-vulnerable version, reducing the manual effort required to remediate SCA findings.

**EPSS** — Exploit Prediction Scoring System, a probability score (0–1) estimating the likelihood that a CVE will be exploited in the wild. Used alongside CVSS to prioritize remediation.

**ASPM** — Application Security Posture Management, a discipline that aggregates and correlates security findings across SAST, DAST, SCA, and secret scanners to provide a unified risk view.

## Semgrep

- **Taint mode (Semgrep)** — A rule design that tracks untrusted values from declared sources (e.g. web-framework entry points) to dangerous sinks (e.g. shell execution) instead of matching the sink shape alone. Costs more to write than a search rule but fires only when tainted data actually reaches the sink, trading recall coverage of the source list against precision.
- **Context-constrained search (Semgrep)** — A plain pattern rule narrowed with combinators such as `pattern-not` so constant or otherwise safe matches are excluded. Cheaper than a taint rule and quieter than a broad search, at the cost of missing flows the excluded context would have hidden.

## Checkov

- **Version pin (Checkov)** — A fixed scanner version recorded in the install step (package requirement, image tag, or pre-commit revision) so the CI gate runs a known release. Unpinned installs are the most common source of surprise upgrades.
- **Fail-closed gate** — A CI scan step that blocks merges or releases when the scanner errors or finds violations, rather than passing silently. After a scanner upgrade, the gate must still block a known-bad fixture.
- **Before/after finding diff** — Comparing the full finding list from the old scanner version against the upgraded one on the same test corpus. Every difference should trace to a catalogued breaking change; an unexplained new pass means a check silently stopped running.
- **Custom policy authoring style** — The shape a hand-written Checkov policy takes: a single-attribute YAML comparison, a whole-value YAML policy set, a per-key YAML policy set, or a Python check. The choice matters more than the rule, because each style decides differently about resources that say nothing about the attribute being policed.
- **Absent vs violating (IaC policy)** — The distinction a custom policy has to make about a resource that carries no value for the attribute under inspection. For "no bucket may carry a public ACL", a bucket with no ACL information is not a finding. Policies that conflate the two over-report on every resource that simply omits the field.
- **Labelled fixture corpus** — A small set of hand-classified resources every policy strategy is scored against, so recall and precision are measured on the same ground rather than argued about. The expected per-strategy split is asserted in code, so a later edit that changes a policy's semantics fails loudly instead of quietly re-scoring.
- **Required policy sections** — The blocks a hand-written custom policy must carry (`metadata`, `definition`, and a declared `scope`) for Checkov to load it at all. Validating them before a scan turns a silently-ignored policy into a build failure.
- **`--external-checks-dir`** — The flag that points Checkov at a directory of custom policies outside the repository it is scanning. It is what makes a shared, version-controlled policy library usable from more than one repository.
- **Policy lint vs policy scan** — Two different checks on the same file. A lint asks whether the YAML parses and the required sections are present; a scan asks whether real infrastructure violates the rule. Running only the scan means a malformed policy reports as "clean".
- **Public S3 bucket (Checkov)** — An Amazon S3 bucket that grants public read or write access, a common IaC misconfiguration Checkov's AWS checks flag. The kit's `checkov/configs/public-bucket/` config is a deliberate practice target for the `checkov/no-public-bucket` policy.

## CodeQL

- **Sanitizer** — The data-flow role that neutralizes untrusted input between a source and a sink (e.g. an escaping helper before HTML rendering). Naming the sanitizer explicitly keeps a custom query to one flow path instead of flagging every downstream use.
- **CLI vs Actions scan mode** — The two ways to run CodeQL in CI: the CLI runs database creation and query analysis as local commands under operator control, while the GitHub Actions mode stays declarative (checkout, init, autobuild, analyze) with results uploaded as repository alerts.
- **Query pack (qlpack.yml)** — A versioned directory of `.ql` query files plus a pack manifest, kept beside the code it scans so project-specific checks travel with the repo. A local test script and a CI workflow exercise the same pack, so a query that passes locally behaves the same on a pull request.
- **Query suite (.qls)** — A named list of queries run together as one unit. Suites let a team curate which checks block a PR versus which only report, without editing the queries themselves.

## Falco

- **Rule priority** — The severity tier Falco attaches to each rule firing (from Emergency down to Informational/Debug). Tuning starts by ranking rules on volume, then routing by tier: page on Warning and above while lower tiers stay searchable in logs.
- **Priority override** — Changing a rule's priority in a custom rules layer instead of copying and editing the vendor default. Overrides keep the custom layer small and survive upstream ruleset updates.
- **Rule engine vs eBPF probe** — Two ways to detect runtime behaviour. Falco's built-in engine matches syscall events against rules, which is cheap and easy to reason about; eBPF probes hook specific kernel functions for richer context (caller, arguments, stack) at the cost of per-kernel maintenance. Falco sits closer to the first camp than Tetragon does.
- **Daemon config vs rule file (Falco)** — Two different kinds of YAML in the same folder. A rule file describes one detection; the daemon config is what `--config` points at and decides how rules are loaded, how alerts are formatted, and where the metrics endpoint listens.
- **`rules_files`** — The ordered list of rule sources the daemon loads at startup — the shipped ruleset first, then your own directory. Appending a directory rather than copying vendor rules is what keeps a custom layer small and survives a ruleset update.
- **Output rate limiting (`rate` / `max_burst`)** — The global cap on how many alerts Falco emits per second, with a burst allowance. This is the setting that decides whether a rule firing in a loop floods the log; `max_burst: 1` guarantees a single event is never held back.
- **Unbuffered output** — Writing each alert as it happens rather than in blocks, so the order of lines in the log matches the order of the events. Worth choosing when you are tailing output to follow a rule firing live.
- **Log priority** — Syslog severity for the daemon's own messages, separate from the priority a rule attaches to an alert. Dropping it from `debug` to `notice` after rules are loading keeps the startup lines from being buried on a busy node.
- **Node requirement (Falco)** — Falco watches syscalls on a real node, typically installed as a DaemonSet, so there is nothing to install or observe inside a plain container with no privileged driver. Without a node there is no event to log; the install stays mapped-out until a watchable host exists.
- **Exceptions block (Falco)** — A rule-level `exceptions` list that names fields and values to drop from a rule's matches, used to silence trusted noise (for example a log-shipper sidecar spawning a shell) without weakening detection for everything else. The exception fields must match fields the rule's condition actually uses, or the exception silently does nothing.

## GitGuardian

- **ggshield scan mode** — Which history ggshield looks at: the working tree, staged files, a commit range, or the full history. Choosing the narrowest mode that still covers the change keeps a pre-commit hook fast.
- **ggshield allowlist** — A `.ggshield.yaml` / `.gitguardian.yaml` list of paths, detectors, and known false positives to skip. In a monorepo it is also the mechanism for scoping scans per team.
- **Pre-commit gate vs CI gate** — Running ggshield before a commit (fast, developer-local, easy to bypass) versus running it in CI on the pull request (authoritative, slower). Real setups use both: local for feedback, CI to block the merge.
- **Org secret-scanning policy** — One reviewable file that records which detectors stay enforced, which paths are ignored and why, who owns findings per directory, and what fields an incident handoff must carry. Copied per repo and narrowed to it, so the policy is decided in version control before CI scans are wired.
- **Hosted vs self-managed scanning** — The two shapes secret scanning runs in: a hosted service receives scan content and returns findings, or a self-managed installation keeps content and findings inside team-operated infrastructure. Detection is comparable; what differs is data movement, operational burden, and failure modes. Data residency decides per repository tier and acts as a veto, not a weight.
- **ggshield v2 config format** — The configuration layout introduced in ggshield 1.18, which restructures the top level and renames several keys. The minimum client version for the v2 format is part of the format itself, so a stale CLI reads the new file as if it were empty rather than failing loudly.
- **Org baseline config** — One inherited scanning configuration that replaces many drifted per-repo files. Migrating to it means each repo's exceptions get promoted into the baseline with an owner, instead of being re-invented locally at every repository.
- **Incremental monorepo rollout** — Turning scanning on tier by tier rather than across every repository at once. Keeps the blast radius of a bad configuration change to the estate that just adopted it, and lets each team's exclusions be settled before the next team inherits them.
- **Scanner replacement** — Swapping one secret scanner out for another without losing coverage. The work is in the allowlists: what the old tool ignored must be re-expressed in the new tool's vocabulary, or the first full run comes back red on known-false positives and gets switched off.
- **Dashboard incident (GitGuardian)** — One row in the incidents list: the secret type, the repo and file it was found in, the commit and line, and whether someone already marked it reviewed or assigned it. The unit of the triage-to-revocation handoff.

## Grype

- **Scan target form (Grype)** — What you point the scanner at: an image reference, a directory, a filesystem, or a previously generated SBOM. The choice moves cost more than severity does — an image reference pulls the image and its layers and binds the scan to that tag or digest, while an SBOM scan costs the size of the report.
- **Gate threshold owner** — The named person or team who owns the severity level a build is allowed to fail on. Without an owner the threshold gets changed ad hoc to unblock one pipeline and nobody can say later why it moved.
- **Accepted baseline report** — The last machine-readable result that passed the gate, kept so the next build can be diffed against it. Without it, every run is a fresh list and a regression looks identical to a fresh finding.
- **Report retention vs log output** — Writing a report to durable storage instead of printing it into the build log. Log output is read once and discarded; a retained report is what makes diffing, tracker upload, and post-incident reconstruction possible at all.
- **Report consumer** — Whatever reads the scan output downstream: a ticket tracker, a compliance archive, a diff gate, or a second scanner. Choosing an output format is a decision about the consumer, not about the scan, which is why a new consumer can appear without the scan changing.
- **Output format as a parameter** — Taking the report shape from the caller instead of hard-coding one flag, so a consumer migration does not require rewriting the scan step.
- **Normalized finding set** — The de-duplicated list of matches with stable identities that two reports are compared on. Diffing raw report bytes instead reports reformatting and reordering as if it were a security change.
- **`fail-on-severity`** — The filtering-config key that puts a scan into a failure state at or above any listed severity. An empty list means findings are reported and nothing fails, which is the usual reason a gate appears to do nothing.
- **Ignore rule (Grype)** — One filtered exception carrying a `vulnerability`, optional `package` and `fix-state` selectors, a `reason`, an `owner`, and a `reopen-when`. Every populated field must hold for the entry to apply, so leaving the selectors out makes it a blanket suppression.
- **Narrowest selector (filtering)** — Naming a package, version, or path alongside the advisory ID instead of silencing that CVE everywhere in the image. A vulnerability ID on its own hides real findings for every other package it also matches.
- **Registry-image source vs DB-backed SBOM source** — The two shapes a scan's inputs can arrive in. The registry shape pulls image layers on every run and refreshes the vulnerability database inside the scan's time budget; the DB-backed shape scans a stored SBOM against a database refreshed as its own step, so repeat scans are cheap and the pipeline can run without egress. The two consult the same database once it is present, so any disagreement between their finding sets means the inputs differed, not the shapes.
- **Database freshness gate** — A maximum allowed age for the local vulnerability database. A scan against a stale database completes successfully and reports fewer findings, which reads as "clean" rather than "stale"; gating on age makes the job fail loudly instead.
- **Provider (Grype database)** — One upstream vulnerability feed bundled into Grype's built database: distro package lists on one side, language package feeds on the other. A matcher ties each installed package to the right provider's records, which is why two images with different ecosystems yield different finding sets from the same database.

## Lab

- **mini-project** — A self-contained practice setup under `lab/mini-projects/`, pairing a short README with the configs needed to rebuild it. Example: the postgres database server walkthrough.
- **lab environment config** — A small file describing one practice machine or setup (name, what it runs, which ports). Example: the first lab env config in `lab/configs/`.
- **rebuild** — Tearing a practice setup down and recreating it from the saved config to prove the notes are honest. Example: re-running lab steps on a fresh box after an experiment gets messy.

## Helm

- **Revision (Helm)** — A numbered snapshot of a release created on every install or upgrade. `helm history` lists revisions so you can see what changed and when.
- **Rollback (Helm)** — Reverting a release to an earlier revision after a bad upgrade, without reinstalling the chart from scratch.

## GitHub Actions

- **workflow_dispatch (GitHub Actions)** — A manual trigger for a workflow, so a run can start from the Actions tab on any branch instead of waiting for a push event. Handy for iterating on a starter workflow.

## Kubernetes

- **ReplicaSet** — The controller that keeps a stable set of identical Pods running for a Deployment. A Deployment creates a ReplicaSet, the ReplicaSet creates the Pods, and a Service selects those Pods by label.
- **ClusterIP Service** — The default Kubernetes Service type: a stable virtual IP reachable only inside the cluster that load-balances to the backing Pods.
- **ResourceQuota (Kubernetes)** — A namespace-scoped object that caps aggregate resource consumption (CPU, memory, object counts) for that namespace. Used with environment-scoped namespaces to bound a whole environment rather than a single team.
- **RoleBinding (Kubernetes)** — A namespace-scoped grant binding a Role's permissions to users or groups within that namespace. The mechanism that lets teams coexist in a shared environment namespace without touching each other's workloads.
- **`kubectl get all`** — A convenience shortcut that lists a fixed subset of namespaced resources (pods, services, deployments, replicasets, and a few more), not everything in the namespace. ConfigMaps, Secrets, and most other kinds are left out, so an empty `get all` does not mean an empty namespace.
- **`kubectl api-resources`** — The command that lists every resource kind the cluster's API server knows about, including kinds a first look would not expect (leases, endpointslices). The starting point for learning what a cluster can hold before asking what it does hold.

## Git

- **includeIf (Git)** — A conditional-include directive in a Git config file that pulls in extra config only when the repository location matches (e.g. work versus personal directories). An alternative to relying purely on layered system, global, and local config tiers.
- **Layered config (Git)** — Git's default resolution order: system (`/etc/gitconfig`), then global (`~/.gitconfig`), then local (`<repo>/.git/config`), with later tiers winning.

## Ansible

- **Role (Ansible)** — A reusable unit of Ansible content with a conventional directory layout (`tasks/`, `handlers/`, `templates/`, `vars/`, `defaults/`). A role is valid with just one of those directories, so small projects scaffold only what they need and call roles from a `site.yml` entry point.
- **site.yml (Ansible)** — The conventional entry-point playbook that maps plays to hosts and lists the roles each play runs, keeping the top level readable instead of growing one giant playbook.

## Docker

- **Compose file (Docker Compose)** — A YAML document (`compose.yaml`) declaring the services, networks, and volumes of a multi-container app. One file describes what runs, how services find each other by name, and what persists across restarts.
- **depends_on with health condition (Compose)** — A service dependency that gates startup on another service's health check, so an API only starts once the database reports healthy instead of crash-looping through initialisation.
- **Named volume (Compose)** — A Docker-managed persistent volume referenced by name in the Compose file. Database data survives container rebuilds because it lives in the named volume, not in the container filesystem.
- **Smoke test (container image)** — A fast post-build check that starts the freshly built image and runs one command expected to exit zero, catching missing dependencies or a wrong start command before the image is pushed.
- **Build once, deploy by tag** — A CI pattern where a single image build is verified and pushed under a unique tag (e.g. the commit SHA), and the deploy step pulls that exact tag so what runs is byte-identical to what passed CI.

## Cosign

- **Keyless signing (Cosign)** — Signing where the pipeline mints a short-lived certificate from its OIDC identity at run time, so there is no long-lived private key to store or rotate. Verification pins the expected issuer and workflow identity instead of a public key file.
- **Image digest** — The content-addressed identifier a registry assigns on push (e.g. `image@sha256:…`). Signing the digest rather than the mutable tag binds the signature to the exact bytes that were built.
- **Verify gate** — A pipeline or admission stage that fails the run when an image signature does not check out, so unsigned images cannot drift into the environment unnoticed.
- **Key rotation (Cosign)** — Replacing the signing trust (a key or an OIDC identity) and re-pointing every verifier at the new material. Done as a migration set: change the trust, re-sign images that must stay deployable, update verifiers, and only then remove the old path.

## ArgoCD

- **app-of-apps (ArgoCD)** — A root Application whose desired state is a directory of further Application manifests, so one sync bootstraps a whole fleet of apps. The last step of the plain-YAML to Kustomize to Helm to app-of-apps ladder.
- **ApplicationSet (ArgoCD)** — An ArgoCD generator that renders Applications from parameters (list, clusters, Git directories) instead of hand-writing one manifest per app. An alternative to app-of-apps when many similar apps differ only in values.

## Dependabot

- **Ecosystem (Dependabot)** — The package manager an update entry watches (e.g. `npm`, `pip`, `docker`, `terraform`). One entry covers one ecosystem in one directory; a monorepo needs one entry per manifest location.
- **Version-control workflow wiring (Dependabot)** — Routing dependency updates through the normal branch-and-review flow: each update opens a branch, gets a reviewer, and merges under the same branch protection as any other change, instead of arriving as a surprise pull request nobody owns.
- **Auto-merge (Dependabot)** — Letting dependency update PRs merge without human review once checks pass, usually limited to patch or minor bumps. Trades review effort against the risk of a bad update landing unattended.
- **Auto-dismiss (Dependabot)** — A rule that automatically closes Dependabot alerts matching a pattern (e.g. dev-dependency-only scope below a severity threshold), so the alert queue reflects what the team will actually fix.
- **Policy promotion (Dependabot)** — Moving a proven repository-level alert configuration up to an organization-wide security policy, so new repos inherit the same severity filters, notification routing, and auto-dismiss rules.
- **Grouping (Dependabot)** — Bundling updates for several dependencies into a single pull request instead of one PR per package, so a busy repository gets a reviewable queue rather than dozens of isolated bumps. Configured per update entry with optional patterns scoping which packages travel together.
- **Branch targeting (Dependabot)** — Choosing which branch an update pull request opens against, so fixes land on a release branch as well as the default one instead of only where Dependabot points by default.

## Tetragon

- **Tracepoint (Tetragon)** — A static instrumentation hook compiled into the kernel that fires when a specific subsystem event runs (e.g. `raw_syscalls:sys_enter`). A TracingPolicy lists tracepoints with argument selectors so only matching calls produce events — the lowest-overhead way to answer "what ran" across a fleet, at the cost of coarser signal than a kprobe.
- **Observe mode (Tetragon)** — A TracingPolicy posture that records matching events without blocking the underlying action, so a new policy can be validated against live traffic before any enforcement is considered.

## Terrascan

- **TerrascanConfig** — The top-level configuration document Terrascan reads, whose recognised keys are `policy`, `notifications`, `rules`, `category`, `severity`, and `k8s-admission-control`. Any other key is silently ignored, so a plausible-looking section such as `scan:` has no effect at all.
- **Policy envelope vs policy body (Terrascan)** — Terrascan rule definitions are a YAML document wrapped around a Rego body. The envelope carries metadata and match criteria; the body carries the logic. A document whose envelope loads but whose body never fires reports nothing, which reads as "no findings" rather than as a broken rule.
- **Silent pass** — A scan that runs, finds violations, and still reports success because nothing translates findings into a failure decision. The default failure mode of an ungated IaC scan, and the reason a severity threshold has to be applied by the pipeline rather than assumed from the tool's own output.
- **Severity gate vs `--severity` filter (Terrascan)** — The `--severity` flag narrows which findings are printed without changing the process exit code, so it cannot express a build-failure threshold on its own. A thresholded gate means parsing the JSON result and failing the step directly.
- **Scan unit (IaC scanning)** — What a single scan invocation covers. For Terrascan, a raw directory scan catches misconfiguration in files as written, including resources no module references, while a plan-based scan catches what will actually exist after variable and module resolution. The two are complementary, not alternatives.

## Shell automation

- **Per-step wrapping** — Isolating each step of a multi-step script in its own function or subshell so a failure is attributed to a named step and the remaining steps still report. Without it, the first non-zero exit hides everything after it.
- **Retry with a bound** — Re-running a step that failed for a transient reason (a network call, a registry hiccup) a fixed number of times with a delay, so a flaky dependency doesn't fail the run and an actual fault still surfaces. Retry only on the specific failure, never on every error.
- **key=value config file** — A flat `KEY=value` file read by the script instead of hardcoded values, so configuration changes never require editing the script body. Pair it with a default applied for any key the file omits.

## Vault deployment

- **Raft storage backend (Vault)** — Vault's integrated HA storage where each replica keeps a copy of the encrypted data and elects a leader. Replicas need a stable identity (`node_id`) so the cluster can tell them apart after restarts.
- **Headless Service (Vault on Kubernetes)** — A Kubernetes Service with `clusterIP: None` that returns individual pod addresses instead of one virtual IP, so each Vault replica is reachable for Raft join and peer traffic.
- **PDB (PodDisruptionBudget)** — A Kubernetes object that limits how many pods of a workload can go down at once during voluntary disruptions, so a 3-replica Vault StatefulSet keeps quorum while nodes drain.
- **Per-pod ConfigMap render (Vault)** — A pattern where one shared ConfigMap template is rendered per pod with a unique `node_id`, so replicas share configuration shape but keep distinct Raft identities.

## Semgrep rules

- **Rule inventory (Semgrep)** — A complete list of every rule file with its ID, language list, and what it detects, recorded with file paths so duplicates and near-duplicates surface before migration.
- **Rule envelope normalization (Semgrep)** — Rewriting every rule's metadata wrapper (ID, languages, severity, message) into one consistent shape, so reviews compare detection logic instead of formatting drift.
- **Severity standardization (Semgrep)** — Mapping ad-hoc severity labels onto one controlled set before CI gating, so a threshold means the same thing across every rule in the migrated set.

## Environments

- **Environment tier (IaC)** — One of the deployable stages of the same infrastructure (dev, staging, prod), each a self-contained root module calling shared module sources. Switching tiers means changing directory, not editing values.
- **State key (Terraform backend)** — The `key` inside a `backend "s3"` block that names one state object within the bucket. It is a backend setting, not a variable, so it appears in no `.tfvars` file and is easy to copy between directories by accident.
- **Shared state key (Terraform)** — The failure mode where two or more root modules declare the same `bucket` and `key`, so a plan in one tier reads another tier's state and plans to destroy its resources. One line per directory fixes it.
- **Duplicate output block (Terraform)** — The same `output` declared in two files of one root module, which Terraform rejects at `validate` before any module is called.
- **`terraform.tfvars` scoping** — Values are loaded only from the directory the command runs in, so running `plan` from the repo root silently falls back to the defaults in `variables.tf` — which are usually one environment's values.
- **Promotion gate (environments)** — Per-tier rules describing what a change must clear before it lands: dev auto-applies and smoke-tests, staging applies once dev passes, prod pauses for a manual approval. Example: the promote-on-pass chain in `environments/configs/`.

## Acronyms

**OCI (Open Container Initiative)** — A set of open-source standards for container image formats and distribution, used by registries like Docker Hub, GitHub Container Registry, and AWS ECR.

**OCI attestation** — A signed statement about a container artifact stored in an OCI registry, used to establish supply chain provenance for images and SBOMs.

**OCI push** — The act of uploading a container image or artifact to an OCI-compliant registry.

**CI/CD** - Continuous Integration/Continuous Deployment
**IaaS** - Infrastructure as a Service
**PaaS** - Platform as a Service
**SaaS** - Software as a Service
**VCS** - Version Control System
**RCE** - Remote Code Execution
**DoS** - Denial of Service
**SSRF** - Server-Side Request Forgery
**OTel** - OpenTelemetry
**ACR** - Azure Container Registry
**KRaft** - Kafka Raft (consensus protocol)

## ZAP

- **Spider scan (ZAP)** — ZAP's crawler that follows links, forms, and sitemap entries to discover every reachable page before scanning. A baseline run is spider plus passive scan; an undiscovered page is an unscanned page.
- **AJAX spider (ZAP)** — The browser-driven crawler for single-page apps whose navigation happens in JavaScript. Needed when the traditional spider sees only the landing page because routes render client-side.
- **Active scan (ZAP)** — Sending attack payloads at discovered endpoints to confirm exploitability. Finds what passive observation cannot, but mutates state — run only against non-production targets with explicit authorization.
- **Passive scan (ZAP)** — Inspecting requests and responses in flight (missing headers, cookie flags, information disclosure) without sending any attack traffic. Safe to run against any environment, including production.
- **Scan strategy (ZAP)** — The choice a team makes between passive baseline, active full scan, and narrowed-context active scan, rather than a yes/no decision on whether to scan. Each strategy trades coverage against wall-clock time and against how much the target is allowed to change.
- **Blast radius (scan planning)** — How much state a scan is allowed to change on the target it runs against. A passive baseline has none; an active scan that sends state-changing requests against a target you do not own is the maximum. Scored when comparing strategies so an unowned or production target is not scanned with the wrong one.
- **Context-based scan (ZAP)** — An active scan narrowed to a known endpoint list, authenticated contexts, or specific input parameters, so coverage is concentrated where the risk is instead of spread over everything the crawler found.
- **Seed vs crawl (scan planning)** — Whether discovery starts from a spider walk or from an endpoint inventory you already hold. Seeding skips discovery time and can cover routes a spider never reaches; crawling finds what you forgot to list.

## Linux system administration

- **Reachable but degraded** — The triage distinction between a host you cannot log into at all and a host that answers with a problem. They are different incidents with different next steps, and collapsing them sends you to the console when the fix was a full disk.
- **Resource triage order** — Checking load, memory, and disk in that order rather than all at once, because each reading changes how you interpret the others: high load with free memory points at CPU, high load with no free memory points at pressure.
- **Severity ladder (host health)** — Reporting a check's outcome as a small ordered set (healthy, degraded, critical) and exiting with a distinct code per level, so a monitoring system can page on one level and only record the other.
- **Per-host profile override** — Letting every threshold in a health check be overridden from the environment, so a host with unusual disk sizing gets its own numbers without editing the script body.
- **Zombie process** — A process whose parent has exited but which has not been reaped. A handful is normal churn; a large count means something is not collecting its children.
- **Inode pressure** — Running out of file entries while free space remains. `df` on blocks alone reports the filesystem as healthy, so a usage check that ignores inodes misses a whole class of "disk full" incidents.
- **Snapshot before change** — Capturing the current state of a host immediately before a change so the rollback has a known-good target. Without it, "roll back" means reconstructing from memory.
- **Resource saturation vs memory pressure** — Two different exhaustion paths: the CPU run queue exceeding core count, and available memory falling under a percentage floor. They are measured against different numbers and get different first responses.

## OPA

- **Built-in check (OPA)** — A decision the platform already ships (an admission check or ready-made constraint kind) that a team configures with parameters instead of authoring logic. Reach for it when the requirement matches what exists; write Rego when conditions combine, when they refer to organisation-specific data, or when a custom message is needed.
- **Policy instance tuning** — Adjusting a policy's behaviour per environment by changing Constraint scope, enforcement, and parameters — audit-only where workloads are still being fixed, enforcing where the baseline is clean — without editing the shared ConstraintTemplate.
- **Default deny (Rego)** — A `default allow = false` line that denies every request the allow rules do not explicitly permit. The first line of most real policies: without it, an input no rule mentions is allowed by default rather than rejected.

## Snyk

- **snyk test** — The CLI command that scans a target and reports findings to stdout, exiting non-zero when findings breach the severity gate. Used for fast feedback in pull requests and local checks.
- **snyk monitor** — The CLI command that pushes a scan snapshot to the Snyk dashboard so the same project can be tracked over time. Used on merge and on a schedule rather than per pull request.
- **Project configuration (Snyk)** — A per-project file recording what gets scanned, what severity fails the build, and what is deliberately excluded with a reason. Keeps the gate definition next to the code instead of hardcoded in the workflow.
- **CLI vs API scan (Snyk)** — Two ways to drive the same scan engine: the CLI runs scans from a shell or CI step and reports through exit codes and stdout, while the HTTP API runs them from custom code with results consumed programmatically. The finding set for identical inputs should agree; the choice is about caller and consumption, not coverage.

## Gitleaks

- **Full-history vs staged scan (Gitleaks)** — A full-history scan (`detect --source`) walks every commit for secrets already merged, while a staged-changes check scans only what is about to be committed. Run the full history when adopting the tool and the staged check on every commit to keep new secrets out.

## Syft

- **Short flag vs long name (Syft output formats)** — Syft's `-o` spellings drifted between 0.x and 1.x while the long format names (`syft-json`, `cyclonedx-json`, `spdx-json`, …) stayed stable. Prefer the long name in scripts: it survives short-flag renames and matches what the format's documentation calls the format. If a pinned flag stops producing the expected output after an upgrade, `syft <target> -o help` lists what the installed binary actually accepts.

## Terrascan

- **Policy source (Terrascan)** — Where Terrascan looks for rules: a local directory via the `path` key in the `policy` block, or a remote repo via `repo_url` and `branch`. Migrating between the two means setting one and blanking the other; `rego_subdir` keeps pointing at a writable cache directory in both cases.

## Trivy

- **Scan entry point (Trivy)** — The smallest kit artifact that does a given container-scanning job: a snippet for a first look at one image, a script for a gated pipeline or a mixed-target run, a manifest for scheduled or in-cluster scans. Matching the job to the entry point keeps one-off scans out of pipeline scripts and pipeline logic out of one-off snippets.
- **Database migration (Trivy)** — Moving the vulnerability-database location or cache layout (a new database path, a changed cache directory, or a shift to a shared pre-populated cache) with a baseline report, a single canary target, and touchpoint-by-touchpoint rollout, so scan gates keep passing and coverage history survives the move.

## TruffleHog

- **Verification gating (TruffleHog)** — Selecting which result classes (`verified`, `unknown`, `unverified`) fail a scan via `--results`. Some detectors report only findings they can confirm against the live service; others report unverified matches, so the same repo yields different gates depending on which classes are selected.
- **Detector selection (TruffleHog)** — Limiting a scan to specific detectors with `--include-detectors` or `--exclude-detectors`. Narrowing the set cuts noise from irrelevant services but silently drops coverage for everything excluded, so the selection belongs in version control next to the gate it serves.
- **Decoder chain (TruffleHog)** — Automatic decoding of base64 and other encodings before detection, so a secret hidden inside an encoded blob is still matched. Encoded fixtures that match no plain-text detector exercise this chain.
- **Filesystem scan (TruffleHog)** — Running `trufflehog filesystem` against a local directory instead of git history or a remote repo. The pragmatic first scan when there is no token handy for the remote, with findings emitted as JSON for jq filtering.
- **Verified flag (TruffleHog)** — The per-finding field recording whether the detector confirmed the credential against the live service. Gates usually fail on verified findings and only report the rest, since some detectors report matches they cannot confirm.

## Nuclei

- **Template (Nuclei)** — One YAML file per check carrying an `id` and an `info` block with severity, plus the request definition and matchers. The unit of reuse: a first run should be one template against one target rather than the whole shared collection.
- **Matcher (Nuclei)** — The condition inside a template that decides a match, e.g. a `word` matcher looking for a string on the page. Severity `info` keeps a first probe harmless while proving the template loads and fires.
- **Target ownership (Nuclei)** — The rule that a scan only ever points at something you control, such as a throwaway page served locally. Pointing a scanner at an unowned target is off the table regardless of how harmless the template looks.

## Cosign

- **Keypair (Cosign)** — The `cosign.key` / `cosign.pub` pair minted by `cosign generate-key-pair`, with the private key protected by a password. Signing takes the image reference plus the private key; verification takes the public key.
- **Full registry reference (Cosign)** — The complete `registry.io/repo:tag` path a signing command needs. A short name fails with a confusing reference error, so the registry prefix is part of the command, not decoration.
- **Key password in scripts (Cosign)** — The interactive password prompt on `cosign sign` blocks scripted runs unless the secret arrives via `--password` or `COSIGN_PASSWORD`. The first manual run works; the second run makes it non-interactive.

## GitHub Actions

- **Silent non-run (GitHub Actions)** — A workflow file outside `.github/workflows/` never triggers: no runs, no errors, just silence. The first fix for "nothing ran" is checking the file's location, not its syntax.
- **Scheduled workflow (GitHub Actions)** — A workflow fired by a `schedule` cron entry instead of a push, paired with `workflow_dispatch` so the same workflow can be re-run by hand while the cron is tuned.
- **Trigger via gh (GitHub Actions)** — Firing a named workflow from the CLI with `gh workflow run`, then watching the run in the Actions tab. The quick loop for iterating on a starter workflow without pushing empty commits.

## Grafana

- **Dashboard provisioning (Grafana)** — A providers document telling Grafana which folder to load dashboard JSON from at startup. The provisioning half and the dashboard JSON half are separate: one points, the other fills.
- **Datasource query via API (Grafana)** — Hitting `/api/datasources` with a token to list backends the way the UI does behind the scenes. The smallest check that the datasource from setup is actually visible before building panels.

## tfsec

- **Inline ignore (tfsec)** — A comment placed directly above a line, `# tfsec:ignore[check-id]`, that suppresses that specific check for that specific resource. Kept next to the code it hides, so an audit pass is one grep away and the reason travels with the finding.
- **`.tfsec.yml`** — tfsec's local config file, created by hand (there is no `tfsec --init`). It sets severity overrides, excludes checks, and tunes the scan scope. Without it every run uses the defaults; with it the scan reflects what your environment actually accepts.
- **`--minimum-severity` (tfsec)** — A gate flag that only reports findings at or above a chosen severity. The default exit code is 1 whenever any finding exists, which is wrong for CI — pairing `--minimum-severity=HIGH` with the flag makes the build fail only on findings you actually care about.
- **`--module-depth` (tfsec)** — Controls how far tfsec recurses into `modules/` directories. Deep module trees are scanned by default and can slow the run; `--module-depth=0` skips modules entirely for a fast shallow pass.
- **`--tfvars-file` (tfsec)** — Tells tfsec to load a `.tfvars` file so variable references resolve during the scan. Without it, tfsec evaluates variables as unknown and can miss or misreport findings that only appear after interpolation.

## Recently Added

- **kubernetes deployment** — A Kubernetes resource that manages a set of identical pods, ensuring the desired count is running and performing rolling updates. Defines the pod template, replica count, and update strategy.
- **kubernetes rolling update** — A deployment strategy that gradually replaces old pods with new ones, maintaining availability during updates. Controlled by maxSurge and maxUnavailable parameters.
- **kubernetes probe** — Health checks for containers: liveness probes determine when to restart a container, readiness probes determine when a pod should receive traffic, and startup probes handle slow-starting containers.
- **resource limits (kubernetes)** — CPU and memory limits enforced by the container runtime. Limits prevent a container from consuming more than its share; requests are what the scheduler uses for placement.
- **namespace strategy (kubernetes)** — Organizing cluster resources by environment (dev/staging/prod) or team. Environment-based isolation separates workloads by lifecycle; team-based isolates by ownership.
- **flat variable profile** — A single YAML file containing all template variables without nesting, used for simple template rendering without cookiecutter.
- **cookiecutter variable profile** — Variables generated through cookiecutter's interactive prompts, producing nested context for complex project scaffolding with conditional logic.
- **template catalog validator** — A script that verifies template scaffolds have required files (README, renderable configs, .gitignore) and can be rendered without errors.
- **quickstart followup** — Documentation capturing what happened after running a tool's quickstart — what worked, what tripped up the user, and the next steps they took.
- **quickstart repro script** — A one-shot script that reproduces a quickstart flow end-to-end, used to verify the documented steps still work and to share with others.
**Asset inventory**: A machine-readable catalog of infrastructure assets (diagrams, configs, scripts) with metadata such as size, type, and modification time. Used to detect orphaned assets and enforce documentation hygiene in CI.

**Asset tracking**: The practice of maintaining a canonical index of all infrastructure assets, mapping each asset to its consumers (docs, scripts, pipelines) so changes can be impact-assessed.

**Environment promotion**: A controlled workflow for moving infrastructure changes through dev → staging → prod tiers, where each tier has distinct validation gates (auto-apply in dev, smoke-test in staging, manual approval in prod). The `environments/` directory implements this with byte-identical Terraform configurations and per-environment `terraform.tfvars`.

- **Checkov IaC scan** — Running Checkov against Terraform to catch misconfigurations such as public S3 buckets, typically gated in pull requests.
- **Trivy config scan** — Trivy's `config` subcommand scanning IaC files (Terraform, Kubernetes manifests) for misconfigurations.
- **CKV2 custom policy** — A hand-written Checkov rule with an ID prefixed `CKV2_`, used for organization-specific checks.

## OpenTofu

- **OpenTofu** — A community-driven fork of Terraform that maintains open-source compatibility with the last fully OSS version of Terraform, governed by the Linux Foundation.
- **Terraform Cloud** — HashiCorp's hosted SaaS platform for managing Terraform workspaces, state, and runs; certain features are behind paywalls or the BSL.
- **Provider compatibility** — The degree to which a cloud provider's API can be provisioned using a given IaC tool's configuration language without modification.
- **State migration** — The process of moving Terraform state from one version or tool to another, often requiring `terraform state migrate` or manual conversion.
- **Sentinel** — HashiCorp's policy-as-code engine for Terraform Cloud; not available in OpenTofu, which uses OPA/Gatekeeper instead.

## DevSecOps practice

- **Shift-left security** — Moving security checks earlier in the development lifecycle (IDE, pre-commit, and CI) so issues are found and fixed before they reach later stages like staging or production. In this kit, the `learn/03-shift-left/` lessons and CI gate configs (e.g., Trivy, Semgrep, Gitleaks) demonstrate shift-left in practice.

## Cosign admission

- **Signed image admission** — A Gatekeeper policy that rejects Kubernetes pods whose images are not signed (Cosign) or not pinned by digest, so only verified images can run.

## Argo CD

- **App of Apps** — An Argo CD pattern where a root Application points at a set of child Applications, one per environment or team, so a single sync operation cascades deployments across many clusters and namespaces.
- **ApplicationSet** — An Argo CD controller that generates Applications from generators (Git, list, matrix, pull request) instead of declaring each Application by hand.
- **Application** — Argo CD’s declarative resource that tracks a Git source, a destination cluster and namespace, and a sync policy, then continuously reconciles the cluster to match.

## CodeQL

- **QL** — CodeQL’s declarative query language for expressing code patterns and security vulnerabilities across multiple programming languages.
- **CodeQL database** — A compiled representation of a codebase that CodeQL queries run against, produced by extracting the source tree once and querying many times.
- **Query suite (.qls)** — A file that groups multiple CodeQL queries together so a scan can run a named set of checks as one unit.
- **Taint tracking** — A CodeQL analysis that follows data from sources (untrusted input) to sinks (dangerous operations) to flag injection and data-exposure paths.

## DefectDojo

- **Product** — A DefectDojo object that represents an application or service and owns its engagements, findings, and scan imports.
- **Engagement** — A time-boxed testing effort inside a product, used to group scans and findings by release, sprint, or assessment window.
- **Finding** — A single defect or vulnerability recorded in DefectDojo, linked to a product, engagement, and tool scan, with severity, status, and remediation fields.
- **Scan import** — The act of uploading scanner output (SARIF, Trivy, ZAP, Gitleaks, etc.) into DefectDojo so findings are deduplicated and triaged in one place.

## GitGuardian

- **ggshield** — GitGuardian’s CLI tool for scanning git repositories, files, and CI/CD pipelines for exposed secrets and sensitive data.
- **Secret scan** — A ggshield run over a repository or diff that matches high-entropy strings and regex patterns against known secret formats.
- **Policy** — A GitGuardian rule set that defines what counts as a secret, which paths to exclude, and what action to take when a match is found.

## Prometheus

- **PromQL** — Prometheus’s query language for selecting and aggregating time-series metrics, used for alerts, recording rules, and Grafana panels.
- **Scrape** — Prometheus’s pull-based collection of metrics from instrumented endpoints at a configured interval.
- **Recording rule** — A precomputed PromQL query whose result is saved as a new time series, used to make expensive queries cheap for dashboards and alerts.
- **Exporter** — A sidecar or standalone process that exposes third-party metrics (node, database, cloud) in Prometheus format for scraping.

## Scripts

- **Toolkit** — A curated collection of scripts, documentation, and templates focused on a specific domain, versioned together so a team can adopt a consistent way of working.
- **Guardrail** — A safety check built into a script to prevent unintended modifications or destructive operations, often a dry-run flag or confirmation prompt.
- **Dry-run** — A mode where operations are simulated without making actual changes, used for validation and safety before executing potentially destructive actions.

## Snippets

- **Cheatsheet** — A short, copy-pasteable snippet that demonstrates one common task with a tool, meant to be adapted rather than read end to end.
- **One-liner** — A single command that performs a focused operation, often combining flags and pipes to avoid writing a full script.

## SonarQube

- **Quality Gate** — A set of conditions (coverage, duplication, bugs, vulnerabilities, security hotspots) that a project must pass before it can be merged or released.
- **Security Hotspot** — A SonarQube finding that requires a developer review to determine whether the code is actually vulnerable, as opposed to a confirmed vulnerability.
- **Quality Profile** — A set of activated coding rules for a language, used by SonarQube to measure issues and compute quality gate status.
