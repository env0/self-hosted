## v5.7.4

### New
- Set CONSOLE_LOGS_MAX_RECORD_BYTES on the self-hosted agent to a whole number of 8192 or more to split larger console log records into numbered parts with a shared id and a sha256 checksum, for log collectors such as Azure Log Analytics that cut long lines. (#25092)

### Fixes
- Drift detection runs that find no drift no longer try to close the fix pull request on GitHub when its fix branch does not exist, and a failed close now adds a warning to the deployment log. (#25005)
- Helm now keeps the self-hosted agent's state volume claim (helm.sh/resource-policy: keep) when you uninstall the chart or upgrade to values that no longer use it. Upgrade the chart to this version first, and change storage settings in a later upgrade: doing both in one upgrade still deletes the claim. Delete the claim with kubectl once you no longer need its contents. (#25055)
- Resources deployed with the google-beta provider are sent to the Control Center as GCP resources instead of showing as unmanaged. (#25064)

### Improvements
- Performance and stability improvements (#24850, #24331, #25095)

Bundled Python: 3.14.11
&nbsp;
## v5.7.3

### Breaking changes and required actions
- The agent images now run on Alpine 3.25, which fixes high-severity CVEs. If a custom flow or a custom image installs Alpine packages at pinned versions, update the pins to Alpine 3.25 versions. (#24766)
- Alpine 3.25 no longer installs python3-ndbm with python3. If your scripts import dbm.ndbm, install python3-ndbm in your custom flow or custom image. (#24766)
- Alpine 3.25 points apk at cdn.alpinelinux.org instead of dl-cdn.alpinelinux.org. Both names serve the same content from the same servers. If your egress allowlist names hosts, add cdn.alpinelinux.org. (#24766)

### New
- The agent loads platform-owned settings, such as the polling interval and log level, from the platform at startup and every 5 minutes, and the trigger and proxy do not start if the first call fails. (#24737, #24735)
- The agent can receive a wake signal over a WebSocket to the platform's AppSync Events endpoint, so it picks up new work at once. It connects only when the platform offers the connection. If egress blocks it, the agent keeps polling as before. Set agentWake.enabled to false to turn it off. (#24450)
- The drift-fix agent can edit YAML and JSON files that Terraform reads with yamldecode or jsondecode. (#24792)
- Approval policy results, and approve and reject actions, are recorded in the audit log once the agent is upgraded. (#24771)

### Fixes
- Runs that fail before the IaC binary is installed no longer end with a misleading terraform not found error, and a failed CloudFormation read no longer clears the environment's resources. (#24603)
- The drift-fix agent skips drifts where only cloud-set or hidden values changed, and sees the changed parts of long attribute values. (#24751, #24752)
- The agent sends resources to the Control Center after deployments where OpenTofu sets the provider on each instance, a custom flow deletes .terragrunt-cache, or Terragrunt prints text around the state. (#24763)
- Moving an environment from local state to the remote backend keeps its state, and variables deleted since the previous run no longer load into later runs. (#24915, #24932)
- A deployment whose pod stops before it reports started is picked up again instead of failing after 1 hour with Task Trigger Timeout. (#24955)
- Deployments with an AWS OIDC credential no longer fail when an AWS role external ID variable is also set, for example from a parent project. (#25022)
- Commit statuses are posted for GitLab projects that the name search does not find, by looking the project up by its path. (#24784)

### Improvements
- Agents poll for tasks every 5 seconds by default, on an interval that the platform sends, instead of every second. The platform now sets the polling interval and the per-organization job limit, so agentThrottling.maxConcurrentJobsPerOrganization, agentThrottling.tasksPollingInterval and agentProxy.maxConcurrentRequests no longer have an effect. Existing values files still pass helm upgrade. (#23424, #24737)
- Terraform, OpenTofu and CloudFormation commands on self-hosted agents always run with AWS_REGION and AWS_DEFAULT_REGION set to us-east-1, also during a platform failover. An AWS_REGION you set on the agent pod now applies to the agent's own AWS calls. (#24964, #24973)
- Commands the agent runs, including custom flow steps, get an open files limit of 1048576 when the pod allows more. (#24966)
- IaC scans run faster with several policies, plans with no checked resources and large template folders. (#24869)
- The default Checkov version for IaC scans is now 3.4.15 (was 3.4.14). (#24879)
- Deployment logs and error messages say runner instead of agent, for example Running on runner instead of Running on agent. (#24635)
- The deployment log shows the AWS request ID when an assume role with web identity attempt fails. (#24710)
- Performance and stability improvements (#24625, #24658, #24623, #24620, #24699, #24739, #24862, #24902, #24962, #24981, #24803, #24967)
&nbsp;
## v5.7.2

- Fix: Root setup commands in deployments can run with a minimal environment (system PATH, HOME, proxy and CA certificate variables), turned on per organization by env0 (#24278)
- Fix: Show the full decline reason of the drift-fix agent in the deployment log and pull request (#24471)
- Fix: A permanent AWS STS refusal of the web identity token now fails on the first attempt with a message that points to the role trust policy and identity provider (#24500)
- Fix: Terragrunt 0.81.5 and newer read env0 module registry credentials from the CLI config file (#24517)
- Fix: Stop a drift fix without a Code Write connection before it calls the model, with a warning that says to add one (#24532)
- Fix: Added an optional deploymentEgressPolicy helm value that limits where deployment pods can connect to (#24543)
- Feature: Export the env0 OIDC token as TERRAFORM_VAULT_AUTH_JWT so the Terraform Vault provider can log in with it (#24474)
- Feature: Run approval policies on OPA 1.23.0 by default and pick Rego v1 or v0 for each policy by parsing it first (#24477)
&nbsp;
## v5.7.1

- Fix: Fixed a glob vulnerability (CVE-2026-118773) in the npm that the agent image ships (#24410)
- Feature: Allow setting the grace period of deployment pods in the agent Helm chart (#24449)
&nbsp;
## v5.7.0

- Feature: Report specific runner termination reasons instead of generic heartbeat timeout (#23254)
- Feature: The agent can now forward deployment logs to an Azure Storage Account container, authenticating with an env0 OIDC token (#24149)
- Feature: Show the drift-fix agent's summary, and its reason for each drift it declined, in the deployment log, also when no fix pull request opens, and have the summary name a repository instruction the agent did not follow because the cloud lacks the value it asks for (#24245)
- Fix: Fixed drift runs reporting a changed state when only the OpenTofu or Terraform version changed since the last deployment (#24089)
- Fix: Updated how the agent runs internal setup commands during deployments (#24160)
- Fix: With strictSecurityContext enabled, deployment code can no longer read the agent's environment (#24210)
- Fix: The drift fix agent now runs git with only PATH and HOME from the agent's environment (#24211)
- Fix: Fixed agent log delivery throttling by sending log batches one at a time per stream (#24339)
&nbsp;
## v5.6.3

- Fix: Agent-trigger now labels each deployment job and pod with its task when the job starts the task, instead of the pod labelling itself; the agent-trigger Role now needs patch on batch/jobs and on pods (#23457)
- Fix: When az or checkov is installed, pip3 and python3 in custom flows now use the agent's Python packages first and fall back to the ones bundled with those tools (#23583)
- Fix: Improved user logs ingestion reliability under DynamoDB throttling (#23596)
- Fix: Checkov installed in a custom agent image with STRICT_MODE now works when strictSecurityContext is enabled; in STRICT_MODE, checkov now installs under /opt/static-packages instead of /opt/packages (#23608)
- Fix: Saved plan applies (terraform apply <planfile> through the env0 remote backend) now enforce Allow Remote Apply and project approval policies (#23735)
- Fix: Provider downloads during terraform/tofu init that time out or return a 5xx are now retried up to 5 times, and a providerInstallation network mirror is kept when only downloads from outside the mirror, such as GitHub releases, fail (#23826)
- Fix: Splunk log forwarding reuses HTTPS connections, so log lines are no longer lost when the collector resets connections under load (#23865)
- Fix: Fixed deployments failing with "The security token included in the request is invalid" when the chart runs an agent image pinned with dockerImage to a version older than 5.5.0, and added a helm install warning when the dockerImage tag is older than the chart (#23949)
- Feature: Added opt-in consent and audit logging for Ask AI in Cloud Compass organization policies (#23797)
- Feature: The agent can now take variable files sent with a deployment, write them beside the template and pass each to OpenTofu or Terraform as -var-file. Nothing sends them yet, and deployments without them run as before (#23803)
- Feature: Terraform and OpenTofu versions can resolve to the newest release that the code's required_version allows, and latest-allowed now follows OpenTofu's ~> rules (#23816)
- Feature: When a drifted value comes from a variable file that environment discovery passes to the deployment, the drift-fix run names that file's path in the discovery repository instead of reporting the value's source as unknown (#23828)
- Feature: Added Ask AI to Cloud Compass as a docked panel with page-aware suggested questions (#23901)
- Chore: Replace the deprecated crypto-js with node:crypto for environment output encryption, keeping the encrypted format unchanged (#24115)
&nbsp;
## v5.6.2

- Fix: Fixed AWS OIDC role assumption for GovCloud roles to use correct STS endpoint (#22540)
- Fix: Fixed deployments failing when a multi-select variable is empty (#23389)
- Fix: Saved remote-backend plan JSON no longer contains raw sensitive values. Self-hosted agents must upgrade to get this fix (#23423)
- Fix: Fixed deployments failing due to API Gateway rate limiting by retrying 429 responses (#23533)
- Fix: Fixed the pretty plan view omitting nested "(known after apply)" values and showing unchanged list elements as modified (#23656)
- Fix: Fixed environments showing as drifted, and deployments waiting for approval, when the plan has no changes, including Terragrunt units whose hooks write to stdout (#23677)
&nbsp;
## v5.6.1

- Feature: Log forwarding destinations now show delivery failure warnings on the Integrations card (#23374)
- Feature: Deleting an API key now ends its tokens on the next request; the agent is unchanged (#23379)
&nbsp;
## v5.6.0

- Fix: Fixed commit status checks staying pending when a deployment fails after checking out the code (#23267)
- Feature: Run the repository env0.yml that env0 sends for a pull request from that file's folder, so organizations that limit repository custom flows to verified users can use them with a self-hosted agent (#23280)
- Feature: Added a DynamoDB table to the shared stack for upcoming access revocation work; the agent is unchanged (#23285)
- Feature: Added the writer for the access table to the shared stack; the agent is unchanged (#23345)
&nbsp;
## v5.5.12

- Fix: Fixed provider installation retry logic to handle checksum mismatches from provider mirrors (#23197)
- Fix: Refreshed agent Alpine packages daily and pinned OpenSSH to patch security advisories (#23204)
- Fix: Fixed drift detection incorrectly flagging OpenTofu ephemeral resources as changes (#23282)
- Feature: Reduced deployment run duration by preinstalling gcloud in the agent image (#23210)
- Feature: Optimized deployment agent pod exit timing to reduce run duration by ~9 seconds (#23212)
- Feature: Show which custom flow ran, with its repository file path and commit, in the load-spec deployment step for organizations with repository custom flow controls enabled (#23259)
&nbsp;
## v5.5.11

- Fix: Improved masking of custom secrets in deployment logs (#23053)
&nbsp;
## v5.5.10

- Fix: Upgraded pip to 26.2.2, which no longer trusts the compromised eMudhra CA (#23073)
- Fix: Upgraded the Azure CLI to 2.91.0, which bundles certifi 2026.10.19 and no longer trusts the compromised eMudhra CA (#23074)
- Fix: Upgraded Checkov to 3.3.30, which no longer trusts the compromised eMudhra intermediate CAs (#23075)
&nbsp;
## v5.5.9

- Feature: GitHub Enterprise branches and tags are now listed through the agent, so templates and deployments offer a branch/tag dropdown (#22773)
- Fix: Showed OpenTofu and Terraform forget actions in plans, so resources removed from state without being destroyed no longer appear as "no changes" (#22888)
- Fix: Upgraded Node.js to 24.22.1 and terratag to 0.8.1, which no longer trust the compromised eMudhra intermediate CAs (#23041)
&nbsp;
## v5.5.8

- Chore: Removed the outdated OS-level pip (CVE-2026-13346) from the agent image. pip, pip3 and python3 -m pip keep using the agent's pinned pip (#22672)
- Fix: Restored the agent name, agent version and pod name in the deployment log's variables step for self-hosted agents (#22733)
- Fix: Improved masking of sensitive values in agent logs (#22749)
- Fix: Improved error message for unsupported custom flow file versions (#22758)
- Fix: Improved reliability of deployment log uploads (#22788)
- Fix: Improved reliability of pinned Git references by retrying transient fetch and checkout errors (#22801)
- Fix: Improved agent proxy performance by caching GitHub Enterprise installation ID lookups for 5 minutes (#22805)
- Fix: Explained the cause and the fix when the env zero GitHub App has no access to the template repository during Git Clone (#22835)
- Fix: Upgraded agent dependencies to patch security advisories (#22944)
- Feature: Added support for Infracost CLI v2.x installations from its new repository (#22784)
&nbsp;
## v5.5.7

- Fix: Fixed identifiers in agent logs that could be partially obscured (#22608)
- Fix: Masked secret-named fields in logger and tracer labels to prevent sensitive values from reaching external monitoring systems (#22632)
- Feature: Pulumi preview, up and destroy accept custom CLI args via ENV0_PULUMI_CLI_ARGS_<command> (#22614)
- Chore: Updated terratag to 0.8.0 to support OpenTofu .tofu files (#22631)
&nbsp;
## v5.5.6

- Fix: Fixed deployments that hung while saving the working directory when it contained hardlinked files. Saving now logs compression progress and fails when it stops making progress, instead of running until the job timeout. (#22387)
- Fix: Fixed helm test failures in env0-agent chart by checking for correct deployment entry point (#22437)
- Fix: Fixed agent gateway retries firing back to back with no backoff, and drift fix pull requests not being counted as opened when their creation was retried (#22466)
- Fix: Fixed agent scaling issue by adding pendingAndRunningCount to queue-state endpoint (#22478)
- Fix: Improved retry logic for provider downloads that timeout or encounter connection issues (#22496)
- Fix: Cloud-to-code no longer attempts fixes for drift caused by state changes or version updates outside deployments (#22552)
- Fix: Patched security advisories in deployment agent base image (#22625)
&nbsp;
## v5.5.5

- Fix: Fixed race condition in VCS connection creation to enforce uniqueness (#22214)
- Fix: Fixed Auth0 rate limits being misreported as missing Terraform deployer tokens (#22295)
- Fix: Authorization headers sent as arrays are now redacted in logs (#22296)
- Fix: Improved reliability of git clone operations by retrying transient VCS host errors (#22297)
- Fix: Fixed OpenTofu provider download retries for transient failures (#22298)
- Fix: Improved reliability of package installation by adding retry logic to binary cache downloads (#22300)
- Fix: Prevented cloud-to-code runs on unsupported VCS providers to avoid wasting drift analysis and model calls (#22314)
- Fix: Fixed repository access verification for GitHub Enterprise templates (#22316)
- Fix: Fixed Azure DevOps environment creation for legacy visualstudio.com organizations whose project name contains a space (#22352)
&nbsp;
## v5.5.4

- Fix: Fix a 403 error when deploying an environment that inherits a variable set from a parent project as a user scoped only to a sub-project (#22213)
&nbsp;
## v5.5.3

- Fix: Improve self-hosted VCS proxy error messages by including the underlying error (#22190)
- Fix: Fixed deployments failing on a transient log forwarding error (#22201)
- Feature: Added opt-in environment variable to skip Pulumi preview refresh (#22211)
&nbsp;
## v5.5.2

- Fix: A module test run with no test files now logs "No test files found." instead of announcing tests that never start (#21991)
- Fix: Agent proxy errors now include the real VCS response body, and the agent always uploads a proxy response instead of leaving the backend to time out (#22050)
- Fix: Fixed module test crashes when .tftest.hcl files contain no run blocks (#22074)
- Fix: Module registry now reports an unreachable VCS or self-hosted agent as a clear 424 instead of a generic 500 (#22129)
- Fix: Fixed Vault OIDC installation on ARM64 runners (#22180)
&nbsp;
## v5.5.1

- Fix: Improve stability of bulk deployments with GitHub Enterprise (#22038)
&nbsp;
## v5.5.0

- Fix: Fixed transient Vault OIDC authentication failures by adding automatic retry logic (#21868)
- Fix: Fixed commit status incorrectly reverting to pending after plan completion in Bitbucket PR plans (#21883)
- Fix: Reduced S3 waiter timeout to prevent agent-down webhook alerts from flooding monitoring (#21885)
- Fix: Deployments using AWS OIDC no longer fail when AWS STS is briefly unable to verify the identity token (#21926)
- Fix: Fixed deployments failing when log forwarding transport encounters errors (#21927)
- Fix: Fixed self-hosted agent deployments failing on non-Kubernetes runtimes like Azure Container Apps (#21948)
- Feature: Added self-service deletion for SAML and Azure AD SSO connections (#21932)
&nbsp;
## v5.4.1

- Fix: Fixed OpenTofu apply and destroy to re-pass the -var-file from ENV0_TERRAFORM_CONFIG_FILE_PATH so saved plans no longer fail with a variable mismatch (#21456)
- Fix: Retry transient Lambda errors in the deployment state machine (#21806)
- Fix: Keep sensitive attributes the provider withholds in the pretty plan (#21808)
- Feature: Email org admins at 80% and 100% of monthly run usage (#21817)
- Chore: Bump bundled AWS CLI to 2.36.21 and Azure CLI 2.89.1 (#21820)
&nbsp;
## v5.4.0

- Fix: Fixed task deployments on root path templates failing due to symlink loop (#21623)
- Fix: Drift fix pull requests no longer corrupt a Terraform file when the original resource block cannot be located, and now name every drifted resource they left unchanged along with the reason (#21627)
- Fix: Drift fix pull requests no longer overwrite commits someone else pushed to the fix branch, and each environment's fix branch is now named after its full environment id so two environments in one repository can no longer close each other's pull requests (#21628)
- Fix: Fixed agent status and version reporting for ephemeral self-hosted agents (#21649)
- Fix: Fixed AI-generated code reaching drift-remediation and code-fix pull requests with a markdown fence language tag (e.g. hcl) as the first line, producing invalid Terraform (#21654)
- Fix: Improve environment resource name handling (prevent resources count mismatch) (#21667)
- Fix: Restored the original git branch after drift detection and stopped formatting-only AI fixes from opening pull requests (#21690)
- Fix: Cloud-to-code drift fixes no longer write masked secret placeholders into customer Terraform; resources whose only drift is a sensitive value are skipped and named in the PR (#21694)
- Fix: Fixed transient failures when resolving AWS SSM secret references with OIDC on self-hosted agents (#21711)
- Fix: Fixed deploy tasks with S3 log forwarding failing after credential expiry (#21716)
- Fix: Finished the code-issue fix job cleanly instead of failing when the AI fix is a no-op (#21720)
- Fix: Fixed code optimizer fix pull requests failing when the analyzed repository has a branch named envzero (#21721)
- Fix: Stop requiring forced approval when the plan has no changes (#21730)
- Fix: Fix "internal failure" deployment agent crashes on module tests with long single-line JSON output (#21737)
&nbsp;
## v5.3.0

- Feature: The agent now uploads the Terraform/OpenTofu plan JSON (with sensitive values masked) after a successful plan, enabling download via API for external policy tools (#21507)
- Feature: Include the member's role, name and email on the internal userAddedToOrganization event (#21547)
- Feature: Organization membership and role changes made by SSO logins now take effect immediately instead of waiting for the nightly sync (#21548)
- Fix: Retry Terraform/OpenTofu init on transient provider download errors from the provider mirror (#21519)
- Fix: Improve deployment reliability when the provider mirror is temporarily unavailable (#21520)
- Fix: Retry OIDC token minting when Auth0 rate-limits, instead of failing the deployment with a misleading "not found" error (#21522)
- Fix: Fixed HCL variables with null value being incorrectly quoted as strings (#21546)
- Fix: Fixed task runs failing with an internal error when the environment has no working directory archive (#21645)
- Chore: Reduced working directory archive size (#21557)
&nbsp;
## v5.2.3

- Fix: Fixed state file migration between agent pools and improved decryption resilience (#21446)
- Fix: Retry git clone with a re-resolved VCS token when authentication fails, preventing intermittent clone failures during concurrent deployments (#21483)
- Fix: Retry git clone on transient DNS resolution errors (#21493)
&nbsp;
## v5.2.2

- Fix: Fixed Kubernetes DNS naming violations in agent Helm chart resource names (#21459)
- Fix: Fixed GitLab.com and GitLab Enterprise merge request plan checks getting stuck on "Running" after the plan completed successfully (#21461)
- Fix: Fixed the agent task poller crashing repeatedly when agent credentials are rejected (#21463)
- Chore: Upgraded the deployment agent base image and removed unused packages to improve security (#21462)
&nbsp;
## v5.2.1

- Fix: Fixed Terragrunt run-all destroy to execute modules in correct reverse dependency order (#21365)
- Fix: Fixed Ansible deployments getting stuck when approval is required with check step skipped (#21409)
- Fix: Fixed agent image build failures caused by Alpine edge removing the pinned curl and OpenSSH package versions (#21438)
&nbsp;
## v5.2.0

- Feature: Added support for v2 OIDC tokens with per-cloud-provider audiences for AWS, Azure, GCP, and Vault credentials (#21363)
- Fix: Fixed agent image build failure by updating curl to version 8.21.0-r0 (#21413)
&nbsp;
## v5.1.5

- Fix: Improved module download reliability for self-hosted VCS (#21267)
- Fix: Fixed automated drift remediation failing to open a fix PR due to branch name collision (#21305)
- Fix: Upgraded default AWS CLI to 2.35.5 (#21313)
&nbsp;
## v5.1.4

- Fix: Improved GCP secret retrieval reliability and error reporting (#21268)
- Fix: Fixed Helm destroy failing when the release was already uninstalled or never existed (#21282)
&nbsp;
## v5.1.3

- Fix: Fixed private module READMEs larger than 1MB rendering as blank (#21208)
- Chore: Upgraded dependencies and patched container image security advisories (#21216)
&nbsp;
## v5.1.2

- Chore: Improved reliability of VCS data handling (#21113)
- Chore: Security improvements to agent image (#21138)
- Fix: Fixed agent stability under repeated upstream failures (#21175)
- Fix: Fixed Lambda timeouts when Auth0 returns rate limit errors by disabling SDK-level retry (#21176)
&nbsp;
## v5.1.1

- Fix: Preserve pretty plan output changes with empty string values (#21069)
&nbsp;
## v5.1.0

- Refactor: Improve agent version tracking (#20910)
- Refactor: Simplified agent image build process by inlining base image dependencies (#21090)
- Feature: Remote backend: Support saved cloud plans — tofu plan -out, tofu show, and tofu apply with saved plan files (#21028)
- Fix: Improved deployment latency telemetry (#21085)
&nbsp;
## v5.0.4

- Chore: Upgraded dependencies to patch security advisories (#21029)
&nbsp;
## v5.0.3

- Fix: Terragrunt run-all: Fixed pretty plan view for terragrunt >= 0.80.0 (#20648)
- Fix: Fixed log buffer overflow by flushing logs when record threshold is reached (#20919)
- Fix: Fixed state loss for default Terraform workspace deployments without backend configuration (#20989)
- Fix: Fix incorrect Terraform addresses for data sources and providers without underscore in targeted deployments (#20998)
- Chore: Resolved security vulnerabilities in deployment infrastructure base image (#20965)
- Feature: Added ENV0_TERRATAG_FILTER environment variable to control which resource types receive cost tags (#20967)
&nbsp;
## v5.0.2

- Fix: Fixed OPA approval policy input to include plan data for Terragrunt run-all deployments (#20909)
&nbsp;
## v5.0.1

- Chore: Enhanced job trigger metrics logging to include throttling configuration details (#20899)
- Fix: Patched a critical security vulnerability in the agent image (#20902)
- Fix: Backward compatibility for agent upgrades with legacy `agentKey` and `env0ApiGwKeyEncoded` configuration (#20907)
- Fix: Fixed mirror metadata requests to respect proxy configuration in self-hosted environments (#20914)
&nbsp;
## v5.0.0

Feature: Self-service Agent Pools (#20815)
Fix: Fixed deployment commit status check not updating to failure when a deployment times out (#20869)
&nbsp;
## v4.2.1

Fix: Fixed HIGH severity CVEs in core Docker image (#20858)
&nbsp;
## v4.2.0

Chore: Improve agent infrastructure security and scalability (#20722)
Chore: Remove unused values from agent helm chart (#20783)
Chore: Fixed security vulnerabilities in agent Docker image (#20800)
Feature: Added MULTI_SELECT_LIST variable type for selecting multiple values from predefined options (#20765)
Feature: Added resource visibility for Terragrunt run-all deployments (#20779)
&nbsp;

&nbsp;
## v4.0.80

Fix: Better handling of failed AI code generation in cloud-to-code (#20644)
Fix: Added progress logging during large working directory extraction to prevent deployments appearing stuck (#20691)
Fix: Fixed terragrunt run-all destroy being incorrectly skipped when a module plan parsing fails (#20694)
&nbsp;
## v4.0.79

Fix: Fixed edge-cases where causing invalid HCL markdown syntax in AI-generated drift remediation code (#20633)
&nbsp;
## v4.0.78
  
Fix: Targeted deployments: Fixed Terraform state parsing for resources with multiple quoted sections in the full resource name (#20532)&nbsp;
## v4.0.77

Fix: Eliminated 2 HIGH severity CVEs in env0-core Docker image (#20494)&nbsp;
## v4.0.76

Feature: Improved release notes with structured changelogs for self-hosted agent updates (#20473)&nbsp;
## v4.0.75


- Chore: model-create-shared-deployment-logs-ddb-table (#20443)&nbsp;
## v4.0.72


- Chore: Pre signed s3 url to manage state [agent-side] (#20406)&nbsp;
## v4.0.70


- Chore: Pre signed s3 url to manage state [backend-side] @HeverFarber (#20405)&nbsp;
## v4.0.68


- Stability Improvement&nbsp;
## v4.0.64


- Chore: ddb-based-vcs-proxy - Part 1 (backend) @HeverFarber (#20327)&nbsp;
## v4.0.55


- Chore: remove-old-agent-trigger-old-entry-point @HeverFarber (#20228)&nbsp;
## v4.0.49


- Feature: Run drift detection tasks on separate node pool @chpl (#20157)&nbsp;
## v4.0.46


- Feature: Add async handling for CloudToCodeResourceBlock AI prompt @GiliFaroEnv0 (#20171)&nbsp;
## v4.0.45


- Chore: Remove deprecated IaC version management code @HeverFarber (#20192)&nbsp;
## v4.0.44


- Chore: switch-to-new-install-iac-for-shag @HeverFarber (#20177)&nbsp;
## v4.0.34


- Chore: post EKS migration cleanup @chpl (#20113)&nbsp;
## v4.0.29


- Chore: Move same API-Gateway data sources to root module @chpl (#20051)
- Chore: Default agents to use new EntryPoint , supporting Code Optimizer (K8S agent) @RLRabinowitz (#20043)&nbsp;
## v4.0.27


- Chore: rename BE from code insights to code optimizer @eranelbaz (#20017)&nbsp;
## v4.0.20


- Chore: warm pods for agent throttling @chpl (#19858)&nbsp;
## v4.0.16


- Feature: Implement OnCodeGeneration API @yarden-fishler-dev (#19881)&nbsp;
## v4.0.14


- [eng-578]: high-and-critical-vulnerabilities-reduction-from-latest @HeverFarber (#19872)&nbsp;
## v4.0.12


- Chore - create priority class only if agent throttling is enabled @chpl (#19857)&nbsp;
## v4.0.9


- Chore: disable-logs-for-money-saving @HeverFarber (#19813)&nbsp;
## v4.0.8


- Disable PITR in secondary regions for deployment logs DDB tables @chpl (#19816)&nbsp;
## v4.0.7


- Chore - dynamic placeholder priority class naming to prevent clash @chpl (#19810)
- Chore -  use cluster over provisioning instead of worm pods @chpl (#19786)
- Chore: agent level throttling - agent trigger @chpl (#19725)&nbsp;
## v4.0.3


- Feat: Add OnRepositoryAnalysisComplete message handler + queue @liranfarage89 (#19710)
- eng-439: pull not_started tasks + create context url @HeverFarber (#19684)&nbsp;
## v4.0.0
🚨 Breaking Changes

Starting with this version, no tools will be preinstalled by default.
This change may affect your existing custom flows.

If you require additional tools, you can either:
* Install them during runtime, or
* Extend the base image in advance.

👉 For detailed instructions, please see our [documentation](https://docs.env0.com/docs/extending-deployment-image).

ℹ️ Tool Download Sources
Tools are downloaded from a few external sources. If your agent is restricted by a firewall, please ensure the following domains are accessible:

* **github.com**
* **amazonaws.com**
* **dl.google.com**
* **get.helm.sh**
* **dl.k8s.io**
* **releases.hashicorp.com**
&nbsp;
## v3.0.1172


- fix: resolve helm schema validation errors on newer versions @alonnoga (#19699)&nbsp;
## v3.0.1167


- ENG-75 - Add tag based retention @eranelbaz (#19603)&nbsp;
## v3.0.1163


- eng-284: Deployment Image v4.0.0 @HeverFarber (#19555)&nbsp;
## v3.0.1160
🚨 Important Change

Starting with this version, deployments will automatically download and install any required tools during runtime.
You no longer need to rely on preinstalled binaries.

Examples:
* Kubernetes users: kubectl (and helm if needed) will be installed automatically.
* CloudFormation users: the AWS CLI will be downloaded as part of the deployment.
* Most IaC tools (such as Terraform) are not affected, since they already download the required versions during runtime.

🔮 Coming Soon

In the next release, no tools will be preinstalled by default.
We’ll share a detailed update well in advance.

Also:
- ENG-129 Halt the deployment and do not upload working dir when we had an issue with fetching the last working dir @Yossi-kerner (#19544)
- Chore: Read and Write ORG secrets to both Secret Manager and DDB with fallback @chpl (#19533)
- eng 177 deployment should be consumed evenly from sqs @yarivg (#19551)
- eng-198: Install packages on demend @HeverFarber (#19477)&nbsp;

&nbsp;
## v3.0.1159


- Chore: Make API GW of SaaS in prod regional @Yossi-kerner (#19529)&nbsp;
## v3.0.1141


- Chore: change deployment timeout to 1 hour @HeverFarber (#19379)&nbsp;
## v3.0.1128
- Stability Improvement&nbsp;
## v3.0.1114


- Chore - additionalPodConfig on agent-proxy and agent-trigger @chpl (#19188)&nbsp;
## v3.0.1093


- add to missed value to schema json @eranelbaz (#19028)&nbsp;
## v3.0.1082


- Fix: use a different PVC mount for the cache @GiliFaroEnv0 (#18890)&nbsp;
## v3.0.1074


- Add configuration that allows the user to block all destroy and task commands in the agent @yarden-fishler-dev (#18852)&nbsp;
## v3.0.1058


- Chore: Invoke AI model thru built in prompts @sagydr (#18692)&nbsp;
## v3.0.1053


- Chore: Adding new GetGitToken lambda accessible from the GW @sagydr (#18653)&nbsp;
## v3.0.1044


- Chore: Add manage-pull-request lambda @sagydr (#18578)&nbsp;
## v3.0.1027


- Chore add lambda to get last apply deployment data in agent @alonnoga (#18449)&nbsp;
## v3.0.1024
- Stability Improvement&nbsp;
## v3.0.1021


- Chore: rotate assumer access key @Wassap124 (#18393)&nbsp;
## v3.0.1013


- Chore add an endpoint to update the deployment log from the agent @alonnoga (#18266)&nbsp;
## v3.0.1012


- Chore: Add custom env0 labels to the deployment pod @yaronya (#18273)&nbsp;
## v3.0.1010


- Chore: load primary region state once to avoid tf plan failures @ItamarMalka (#18211)&nbsp;
## v3.0.1009


- Add agent additional env vars @eranelbaz (#18247)&nbsp;
## v3.0.1006


- Stability Improvement&nbsp;
## v3.0.998


- Chore: support multiple install ids for GHE @HeverFarber (#18104)&nbsp;
## v3.0.987


- Chore: Add CA certificates to the trigger pod @RLRabinowitz (#18027)
- Chore: module usage - resolve modules @sagilaufer1992 (#17956)&nbsp;
## v3.0.985


- Chore: Remove CRON_JOB_API from agent trigger pod @yaronya (#18019)&nbsp;
## v3.0.978


- Chore: state resource calculate compass id @HeverFarber (#17951)&nbsp;
## v3.0.970


- Chore: Add OCI helm values @ItamarMalka (#17885)&nbsp;
## v3.0.969


- Feat: Create UpdateStateResources Lambda stub @liranfarage89 (#17873)&nbsp;
## v3.0.960


- Chore change table class of dynamodb @omry-hay (#17815)&nbsp;
## v3.0.944


- Chore: add ignore ssl in proxy pod @ItamarMalka (#17722)&nbsp;
## v3.0.942


- feat - support passphrase for Vault login @tomporat247 (#17646)&nbsp;
## v3.0.933


- Stability Improvement&nbsp;
## v3.0.915


- Stability Improvement&nbsp;
## v3.0.892


- Chore: Change k8s CronJob api to batch/v1 @yaronya (#17236)&nbsp;
## v3.0.887


- Stability Improvement&nbsp;
## v3.0.877


- Chore: Remove unused agent_image_pull_secret TF var @yaronya (#17048)&nbsp;
## v3.0.876


- Chore: add new agentImagePullSecretRef helm value @yaronya (#17022)&nbsp;
## v3.0.873


- Chore: Improve agent proxy ability to handle high load @chpl (#16947)&nbsp;
## v3.0.867


- FEAT: add GetSensitiveVariables lambda for agent @tomer-landesman (#16907)
- Chore: Add k8s version logs @yaronya (#16929)&nbsp;
## v3.0.858


- Chore: Allow override OIDC SSM credentials for SHAG @GiliFaroEnv0 (#16830)&nbsp;
## v3.0.854


- Chore: Agent Helm Chart - add resource contraints to initcontainer @GiliFaroEnv0 (#16799)&nbsp;
## v3.0.851


- Chore: support deployment toleration @Wassap124 (#16791)&nbsp;
## v3.0.839


- feat use oidc for aws ssm @alonnoga (#16330)
- Chore: Sunset EFS - Part 2 @yaronya (#16656)&nbsp;
## v3.0.833


- Fix: Agent http proxy OOM @avnerenv0 (#16593)&nbsp;
## v3.0.832


- Chore: Update karpenter annotation to new key @avnerenv0 (#16537)&nbsp;
## v3.0.804


- feat: add InitContainer / Custom Volume Mount @away168 (#15938)&nbsp;
## v3.0.796


-  CHORE: remove tofu versions token from docker image @tomer-landesman (#16236)&nbsp;
## v3.0.791


- Chore: runAsUser and runAsGroup as Int @away168 (#15750)&nbsp;
## v3.0.790


- make cpu limits optional @away168 (#15793)&nbsp;
## v3.0.776
- Stability Improvement&nbsp;
## v3.0.770


- Fix - treat the env vars from k8s secrets as sensitive vars @chpl (#15907)&nbsp;
## v3.0.757


- StateEncryptionKey can be found in K8S Secret @sagydr (#15827)&nbsp;
## v3.0.755


- Allow passing/overriding values.yaml secrets via user defined K8s secret @roni-frantchi (#15794)&nbsp;
## v3.0.750


- Chore: Update agent RBAC @away168 (#15722)&nbsp;
## v3.0.745


- chore: add pvc storage configuration request @away168 (#15496)&nbsp;
## v3.0.730


- Chore - ability to use custom UID for the agent @chpl (#15477)&nbsp;
## v3.0.724


- encrypt terraform outputs if the user opt-in @eranelbaz (#15360)&nbsp;
## v3.0.722


- add helm value to encrypt sensitive values @eranelbaz (#15355)&nbsp;
## v3.0.706


- Feat: Handle multiple approval policies in deployment @liranfarage89 (#15163)&nbsp;
## v3.0.703


- Fix: Add kubernetes path to login @liranfarage89 (#15150)&nbsp;
## v3.0.689


- Feat: Vault OIDC authentication for secrets @liranfarage89 (#14920)&nbsp;
## v3.0.686


- feat add helm config for provider caching ( network mirror in tfrc ) @alonnoga (#14828)&nbsp;
## v3.0.683


- feat: add secrets and secret mounts @away168 (#14903)&nbsp;
## v3.0.673


- chore: fix quoting logic for additional env vars @away168 (#14784)&nbsp;
## v3.0.663


- Chore - stricter security context @chpl (#14696)&nbsp;
## v3.0.652


- Chore - delete kinesis @weinguy-env0 (#14467)&nbsp;
## v3.0.650


- Chore: helm agent annotations @away168 (#14529)&nbsp;
## v3.0.646


- Add additional annotations and env vars to values @roni-frantchi (#14507)&nbsp;
## v3.0.640


- Chore: Add karpenter do-not-evict annotation for scaled-job @avnerenv0 (#14461)&nbsp;
## v3.0.631


- Feature: allow using User-Managed identity for Azure @sagilaufer1992 (#14270)&nbsp;
## v3.0.623


- Chore - jobHistoryLimit defaults in the values.yaml @chpl (#14204)
- Fix: API gateway no integration defined @Yossi-kerner (#14182)&nbsp;
## v3.0.621


- Chore: revert API GW cache for agents APIs @yaronya (#14186)&nbsp;
## v3.0.620
- Stability Improvement&nbsp;
## v3.0.611
- Stability Improvement&nbsp;
## v3.0.607
- Stability Improvement&nbsp;
## v3.0.599


- Fix: possible agent list modification deadlock @yaronya (#13992)&nbsp;
## v3.0.589
- Stability Improvement&nbsp;
## v3.0.584


- Chore - no warm pods in the secondary region @chpl (#13846)&nbsp;
## v3.0.580


- Chore - fixes for deploying services to prod dr @chpl (#13762)&nbsp;
## v3.0.579


- Chore: remove old KMS key @yaronya (#13724)&nbsp;
## v3.0.576


- Chore: support weighted DNS @yaronya (#13638)&nbsp;
## v3.0.573


- Chore - make TF plan of the GW faster @chpl (#13696)
- fix: 11230 exclude saas agent from active region check @amit-alkobi-env0 (#13625)&nbsp;
## v3.0.571
- Stability Improvement&nbsp;
## v3.0.568


- Chore: custom domain names for DR @yaronya (#13582)&nbsp;
## v3.0.565


- Chore - API GW and SaaS agent in secondary region @chpl (#13533)&nbsp;
## v3.0.561


- Chore: Add agent support for efs-csi-driver static provisioning @ronnyorot (#13456)
- Fix: shorter names for agent-related IAM resources @yaronya (#13494)
- Stability Improvements @yaronya (#13482)&nbsp;
## v3.0.560


- Chore: migrate agent-related DDB tables to be global @yaronya (#13360)
- Add active-region table @roni-frantchi (#13455)
- Add active region endpoint for agent @roni-frantchi (#13472)&nbsp;
## v3.0.558


- CHORE: change agent GW domain to regional API @tomer-landesman (#13449)&nbsp;
## v3.0.547


- Add API key id as agent gateway stack output @roni-frantchi (#13301)&nbsp;
## v3.0.535


- Chore : remove epsagon @GiliFaroEnv0 (#13131)&nbsp;
## v3.0.530


- Fix: Helm chart installation fails when providing proxy resources.requests @roni-frantchi (#13149)&nbsp;
## v3.0.529


- Fix: Agent Helm chart typo causes @roni-frantchi (#13148)&nbsp;
## v3.0.526


- Chore: Allow configuring agent proxy's resources request @GiliFaroEnv0 (#13108)&nbsp;
## v3.0.525


- Remove iac references to crypto password @weinguy-env0 (#13090)&nbsp;
## v3.0.522


- Enable delete protection on all DDB tables @roni-frantchi (#13042)&nbsp;
## v3.0.520


- Chore: Allow configuring agent proxy's log level and log forma @GiliFaroEnv0 (#13021)&nbsp;
## v3.0.515


- chore add lumigo logging @amit-alkobi-env0 (#12948)&nbsp;
## v3.0.514


- Chore: Add  New Chart Config: Logger (format, level), Proxy-limits, imagePullPolicy @liranfarage89 (#12929)&nbsp;
## v3.0.510
- Stability Improvement&nbsp;
## v3.0.505


- Chore: Upgrade  prerequisites EKS cluster @liranfarage89 (#12726)
- Feat: create new SaaS agent on new EKS cluster, same Persistent Volume @liranfarage89 (#12769)
- chore remove saas s3 access @alonnoga (#12824)&nbsp;
## v3.0.501


- return s3 permissions for saas for warm pods @alonnoga (#12817)
- chore change s3 state path and limit access per stage @alonnoga (#12758)&nbsp;
## v3.0.497


- Chore docker agent pr improvments @GiliFaroEnv0 (#12763)&nbsp;
## v3.0.495
- Stability Improvement&nbsp;
## v3.0.488


- Chore: add new IAM access key and API GW key to TF agent stack @yaronya (#12731)&nbsp;
## v3.0.481


- feat docker agent env file @alonnoga (#12556)&nbsp;
## v3.0.475


- feat: use enctyption-key to read state by decrypting @yarivg (#12565)
- feat: use ENV0_STATE_ENCRYPTION_KEY to encrypt uploaded state. @igalklebanov (#12559)
- Chore: Update helm chart readme @yaronya (#12586)&nbsp;
## v3.0.473
- Stability Improvement&nbsp;
## v3.0.459


- Chore: set deployment queue message timeout @yaronya (#12425)&nbsp;
## v3.0.458
- Stability Improvement&nbsp;
## v3.0.452


- Fix: Self-hosted agent running with RO root FS has empty home dir @chpl (#12321)&nbsp;
## v3.0.444
- Stability Improvement&nbsp;
## v3.0.419


- feat-empty-helm-deployment-handler @tomporat247 (#11825)&nbsp;
## v3.0.416


- Fix - set security context for the init container @chpl (#11797)
- Chore: Fix gitlab enterprise base url suffix helm parameter name @ItamarMalka (#11794)
- chore: add deployment affinity helm value @orr-levinger (#11772)&nbsp;
## v3.0.414


- Fix: copy homedir content to the mounted volume @chpl (#11756)&nbsp;
## v3.0.399


- Chore - handle kms 4096 bytes limit @chpl (#11536)&nbsp;
## v3.0.382


- feat-remove-old-crypto-leftovers @tomporat247 (#11410)&nbsp;
## v3.0.381


- feat-remove-unneeded-encryption-permissions-from-self-hosted-agent-gateways @tomporat247 (#11392)&nbsp;
## v3.0.378


- Chore kms configuration @orr-levinger (#11357)&nbsp;
## v3.0.371


- chore: Use new crypto common in deployment service @orr-levinger (#11302)&nbsp;
## v3.0.359


- Fix - apply network policy only to the env0 pods @chpl (#11169)&nbsp;
## v3.0.358


- Chore: warm pods @yaronya (#11054)&nbsp;
## v3.0.355


- Fix: deployment service API GW deployment @yaronya (#11099)&nbsp;
## v3.0.351
- Stability Improvement&nbsp;
## v3.0.325
- Stability Improvement&nbsp;
## v3.0.324


- Chore: Fix remote run tables resources deletion @ItamarMalka (#10767)&nbsp;
## v3.0.321


- Chore: add remote run tables tf and attributes @ItamarMalka (#10713)&nbsp;
## v3.0.313


- Chore: change download configuration version code logic to use s3 signed url (WIP feature) @ronnyorot (#10559)&nbsp;
## v3.0.306


- FEAT: create download code step @tomer-landesman (#10388)&nbsp;
## v3.0.298


- Chore: Node does not pickup on Custom CA certificats @avnerenv0 (#10434)&nbsp;
## v3.0.293


- Feat : Allow adding custom certificates to our agent @razbensimon (#10195)&nbsp;
## v3.0.258


- Fix: reduce apiGW lambda permissions to per stage @liranfarage89 (#9894)
- Fix: add an explicit dependency between API GW usage plan and API GW stage @yaronya (#9890)&nbsp;
## v3.0.246


- Chore: increase agent trigger liveness probe timeout @yaronya (#9692)&nbsp;
## v3.0.230
- Stability Improvement&nbsp;
## v3.0.224


- Fix: Empty values in generated values.yaml overrides user's custom values when  @roni-frantchi (#9456)&nbsp;
## v3.0.222


- Chore: Make proxy vars in k8s yamls conditional @avnerenv0 (#9410)<br />
## v3.0.206


- Chore: Hard-coded dockerImages in agent-chart @liranfarage89 (#8861)<br />
## v3.0.204


- Chore: switch lambda invocation before deletion @Wassap124 (#8984)<br />
## v3.0.197


- change module-reader to deployment-servie organization-role type @Wassap124 (#8870)<br />
## v3.0.194


- fix - after adding DNS for API GW PRs envs occasionally throw error  @eladmosh (#8903)<br />
## v3.0.191


- chore - exposing DNS record for each of our agents @eladmosh (#8833)<br />
## v3.0.172


- Feat: OIDC token (JWT) new lambda for Vault CLI integration @razbensimon (#8698)<br />
## v3.0.167


- KEDA agent cleanup - remove podHistory @chpl (#8672)<br />
## v3.0.156


- Harden pods - runAsNonRoot @roni-frantchi (#8476)
- Feat add vault secret fetching @Wassap124 (#8462)<br />
## v3.0.154


- Fix: revert home mount @HeverFarber (#8501)<br />
## v3.0.152


- Add Vault details to SHAG @eranelbaz (#8455)<br />
## v3.0.148


- Chore: Adjust Agent for working behind a proxy @roni-frantchi (#8371)<br />
## v3.0.143


- chore support big plans @alonnoga (#8227)<br />
## v3.0.137


- Fix: Send xStarted events to FIFO topic + retry them @avnerenv0 (#8034)<br />
## v3.0.91


- chore: add Server Side Encryption to SQS and SNS @omry-hay (#7643)<br />
## v3.0.80


- Chore add waf 2 @alonnoga (#7445)<br />
## v3.0.72



- Chore: Update agent-chart readme @liranfarage89 (#7381)<br />


