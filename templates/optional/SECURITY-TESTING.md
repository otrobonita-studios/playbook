# Security Testing

> Use this document to decide which security rules the project enforces and which test proves each one. A rule without a test is an intention. Keep the baseline small, and add deeper checks only where the project's real risks justify them.

This document covers the application and its delivery pipeline. `governance/GUARDRAILS.md` and `governance/TOOL-POLICY.md` cover agent behaviour. `VERIFICATION.md`, if installed, defines when each check runs. `INCIDENT-RUNBOOK.md` says what to do when a control fails.

It does not replace a threat model, a security team or an audit.

- [ ] **Repository or system:** [name]
- [ ] **Security owner:** [person or role]
- [ ] **Known gaps:** [controls not yet present]

## 1. Secrets and access

- [ ] No credential is stored in Git, an issue, a chat or a log.
- [ ] No secret file, such as `.env`, lies where a coding agent can read it. Secrets are injected into one process at runtime instead.
- [ ] Where a framework needs a local file, it holds development credentials only, an enforced permission rule denies agents access to it, and a committed example file lists the names without values.
- [ ] Production credentials never reach a developer machine or an agent session.
- [ ] Every service, database role and API key can do only what its task needs.
- [ ] Every external API and cloud account has a hard spend cap and a rate limit set at the provider. Where the provider offers no hard cap, an alert stops the workload or reaches a named person.
- [ ] CI signs in to cloud providers with short-lived identity tokens (OIDC) where the provider supports it, not with stored long-lived keys.
- [ ] Test: a development credential cannot read or change production data, a call above the rate limit is refused, and an agent session cannot read a secret file.

| Credential | Used by | Scope | Spend or rate cap | Rotation owner |
|---|---|---|---|---|
| [Name, never the value] | [Service, agent or CI job] | [What it may do] | [Limit] | [Role] |

### Choosing a secret manager

Choose the capability first and the product second. Start with the secret store of the platform that already runs the workload: a second store is a second source of truth. Add a dedicated secret manager when secrets are shared across several platforms, or when you need access per person, a record of who read what, or rotation.

Whatever you choose must:

- inject secrets into one process at runtime, without writing a file;
- keep environments apart, with separate access to production;
- sign people in with their own account and machines with a short-lived identity, because a long-lived token for the secret manager, kept in a file, only moves the problem;
- record who read which secret;
- keep the data where your residency rules require, or run self-hosted;
- export everything in a documented format, so that you can leave.

| Situation | Examples, not requirements |
|---|---|
| One hosting platform runs everything | The platform's own environment store, and its run command where it has one |
| Secrets shared across several platforms | Infisical (open-source core, self-hosted or cloud), Doppler or 1Password, with `infisical run`, `doppler run` or `op run` |
| Workloads on one cloud provider | That provider's secret manager |
| Short-lived database or cloud credentials issued on demand, and someone to operate the service | HashiCorp Vault or OpenBao |
| No server, secrets encrypted in Git | SOPS with age |

Products, licences and prices change. Check them before you choose, and record the choice under **Secret manager** in `CONSTITUTION.md`.

Runtime injection removes the secret from disk. It does not hide it from an agent that can run commands in the same session: that agent can run the same command or print its environment. This is why development credentials must be low-privilege, separate from production and capped.

## 2. Automated gates

A control that depends on someone remembering it will fail. Each gate below runs without being asked and fails closed: a scanner that crashes or cannot reach its data is a failure, not a pass.

- [ ] A secret scan runs on every pull request and every push to the default branch. This module installs `.github/workflows/secret-scan.yml`, which scans the whole Git history and never prints a secret.
- [ ] The hosting platform's own secret scanning and push protection are turned on where available.
- [ ] A scan before each local commit is a convenience. It can be skipped, so the CI scan remains the control.
- [ ] A finding in Git history is a leaked credential until its owner has revoked it. Only then is it recorded as accepted, narrowly, with the owner and the date.
- [ ] A dependency audit covers every package ecosystem in the repository, on every pull request and on a schedule. The `web` and `node` stacks install one for npm; add the equivalent for the others.
- [ ] A dependency bot proposes updates, and a person reviews them.
- [ ] Static security analysis fits the language. It runs on every pull request when it is fast and its findings are trusted, and otherwise on a schedule and for risky changes. Use one high-signal tool before adding a second.
- [ ] Someone owns the pinned versions of these tools and updates them. A version pinned in a workflow script is invisible to a dependency bot.

| Gate | Tool and version | Runs on | Blocks merge | Owner |
|---|---|---|---|---|
| Secret scan | [Tool] | [Pull request, push, schedule] | [Yes/no] | [Role] |
| Dependency audit | [Tool] | [When] | [Yes/no] | [Role] |
| Static security analysis | [Tool] | [When] | [Yes/no] | [Role] |

## 3. Application rules and their tests

### Validate at the boundary

- [ ] Every input that crosses a trust boundary is checked against a schema before it reaches business logic or the database: API requests, file uploads, webhooks, queue messages and model output.
- [ ] Input that does not match is rejected, not repaired.
- [ ] A webhook is accepted only with a valid signature, and a replayed one is refused.
- [ ] Uploads and request bodies have limits on size, type and count.
- [ ] Test: malformed, oversized, wrongly typed and unexpected inputs are rejected and cause no side effect.

### Fail closed

- [ ] When an authentication or authorization check fails, times out or cannot reach what it depends on, access is denied.
- [ ] No code path treats "could not check" as "allowed".
- [ ] Test: with the identity provider, policy check or database unavailable, slow or returning errors, the request is denied.

### Authorize at the data

- [ ] Access is enforced as close to the data as possible, for example with row-level security in the database, which lets each query see only the rows its caller may see. Client code and route guards alone are not a control.
- [ ] A key that bypasses those rules, such as a database service key, is used only on the server, and only where a recorded reason requires it.
- [ ] Test: for every table or resource that holds user or tenant data, one user cannot read, change or delete another's records. Run the test against the API or the data store, not through the interface.
- [ ] Test: a new table or resource without an access rule fails a check.

## 4. AI systems and agents

Skip this section if the project contains no AI system. The rules live in the governance documents; this section makes sure they are tested.

- [ ] Model output is treated as untrusted input before it reaches SQL, a shell, a file path, an outbound request or rendered markup (`governance/GUARDRAILS.md`).
- [ ] No agent reaches production data or a destructive command without a permission boundary and, for consequential steps, human approval (`governance/TOOL-POLICY.md`, `governance/APPROVAL-MATRIX.md`).
- [ ] Before release, someone deliberately attacks the system with prompt injection, attempts to extract personal data and secrets, and misuse of tool calls. Every attack that worked becomes a permanent case in the eval suite (see the `evals` module).

## 5. Resilience

- [ ] For each external dependency, four failures are tested: it is down, it is slow, it returns an error, and it returns malformed data.
- [ ] Security controls hold while a dependency is failing or the system is under load: authorization, rate limits, approvals and spend caps still apply.
- [ ] Timeouts and retries are bounded, and a retry does not repeat a side effect.
- [ ] Failures are injected in a production-like environment. Injecting them in production needs the owner's approval first.
- [ ] A backup is restored on a schedule, and the date and result are kept.

| Dependency | Failure injected | Expected safe behaviour | Result and date |
|---|---|---|---|
| [Service] | [Down, slow, error or malformed data] | [Observable outcome] | [Evidence] |

## 6. Manual review and penetration test

Automated checks find known patterns. Before release, a person looks for what they missed when a change introduces any of these:

- [ ] A new or changed way to sign in or to keep a session.
- [ ] A new role, permission model or tenant boundary.
- [ ] A new public endpoint, file upload or webhook.
- [ ] A new external integration that sends or receives sensitive data.
- [ ] A new agent tool with side effects, or wider permissions for an existing one.
- [ ] A payment or other financial flow.
- [ ] A major release, or the first exposure to the internet or to customers.

For each review:

- [ ] The reviewer is named. An agent or the author of the change may assist, but neither is the only reviewer.
- [ ] A penetration test, in which someone attacks the system with permission, has a written scope, a time window and the owner's authorization before it starts.
- [ ] Each finding has a severity, an owner and a due date. A critical finding blocks release.

| Trigger | Review type | Reviewer | Date | Findings and status |
|---|---|---|---|---|
| [Change] | [Review or penetration test] | [Name/role] | [Date] | [Link] |

## 7. Verification record

| Rule or risk | Test or command | Expected result | Result and evidence | Re-run trigger |
|---|---|---|---|---|
| [Rule] | [Case/command] | [Observable outcome] | [Link] | [Change type] |
