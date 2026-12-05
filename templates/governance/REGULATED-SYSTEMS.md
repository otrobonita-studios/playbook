# Regulated Systems Addendum

## Does this apply?

**Use this file only if at least one statement is true:**

1. The project processes personal data of people in the EU or EEA (GDPR).
2. Customers buy it under a security attestation or certification, such as SOC 2 or ISO 27001, or require one from you.
3. It is a product with digital elements placed on the EU market (EU Cyber Resilience Act).
4. It is an ICT service used by an EU financial entity (DORA).
5. It is, or contains, an AI system placed on the EU market or used in the EU (EU AI Act).
6. It runs on customer premises in a regulated sector.

**If every statement is false, this file does not apply. Delete it.**

This file is a checklist, not legal advice. Which rules apply, and how, depends on your role and your contracts. Confirm every item marked ⚖ against the regulation's text or with counsel before relying on it.

## Decide first

Record these before working through the checklist. An agent must not guess them.

| Decision | Answer | Decided by | Date |
|---|---|---|---|
| Which regulations and frameworks apply, and why | | | |
| Our role under each: for example GDPR controller or processor, AI Act provider or deployer, CRA manufacturer | | | |
| Certifications and attestations we actually hold today, with their scope and expiry | | | |
| Owner of incident and vulnerability reporting | | | |
| Owner of customer security questionnaires and audits | | | |

## 1. Supply chain and CI

- [ ] Pin every third-party CI action to a full 40-character commit SHA, not a movable tag such as `@v4`. Let a dependency bot propose updates.
- [ ] Install dependencies without lifecycle scripts (`npm ci --ignore-scripts` or the equivalent) and verify registry signatures (`npm audit signatures`).
- [ ] Fail CI on moderate or higher vulnerabilities. Never hide an audit failure with `|| true`.
- [ ] Generate a software bill of materials (for example CycloneDX) for every release.
- [ ] Build releases on a hosted build platform that produces signed provenance (SLSA Build Level 2 or higher).
- [ ] Sign release artifacts and container images (for example with Sigstore `cosign`) and tell customers how to verify them.

## 2. Privacy, egress and the browser

- [ ] Self-host fonts, scripts and media. No third-party CDNs, trackers or beacons that send end users' IP addresses elsewhere.
- [ ] Send a strict Content Security Policy, for example `default-src 'self'; script-src 'self'; style-src 'self'; object-src 'none'; base-uri 'none'`.
- [ ] With `style-src 'self'`, avoid inline `<style>` and `style="…"`. Do not put secrets in attributes that CSS selectors can probe.
- [ ] Minimise data at the customer boundary: redact or allow-list attributes before telemetry leaves the customer's network.
- [ ] ⚖ Record where personal data goes outside the EEA and on which transfer basis (GDPR Chapter V).

## 3. Plugins, skills and extensions

- [ ] In production and on customer premises, never download plugins, skills or extensions at runtime.
- [ ] Every extension declares the capabilities it needs, and CI checks that declaration.
- [ ] Bundle approved extensions at build time, inside the signed release and its bill of materials.

## 4. Incidents and vulnerabilities

- [ ] Write down who is told, by whom, and how fast, for each kind of incident. Practise it.
- [ ] ⚖ GDPR: a controller notifies its supervisory authority within 72 hours of becoming aware of a personal-data breach (Art. 33(1)). A processor notifies its controller without undue delay (Art. 33(2)). If you are the processor, your contracts must let your customers meet their 72 hours.
- [ ] ⚖ CRA: a manufacturer reports actively exploited vulnerabilities and severe incidents through the EU single reporting platform, with an early warning within 24 hours. Reporting duties apply from 11 September 2026; most other duties from 11 December 2027.
- [ ] ⚖ DORA: the financial entity reports major ICT incidents. As its ICT provider, support it with the notice periods, information and audit access your contract promises.
- [ ] Publish how to report a vulnerability, and handle reports within a stated time.

## 5. Erasure, export and exit

- [ ] Erase a tenant's or a person's data on request, and keep evidence that it was done (GDPR Art. 17).
- [ ] Export a customer's data in a documented, machine-readable format.
- [ ] ⚖ If you provide a data processing service under the EU Data Act, check its switching rules: switching and data-egress charges are phased out, and are not allowed from 12 January 2027.
- [ ] ⚖ For DORA customers, support the exit plans and contractual terms they must have with ICT providers.
- [ ] Run dated backup-restore drills and tenant-isolation tests, and keep the results.

## 6. AI systems

Skip this section if the project contains no AI system.

- [ ] ⚖ Classify each AI system under the AI Act: prohibited practice, high-risk, transparency obligations only, or none. Record the reasoning.
- [ ] ⚖ Tell people when they are interacting with an AI system, and mark generated or manipulated content where the AI Act requires it.
- [ ] ⚖ For a high-risk system, plan for risk management, data governance, technical documentation, logging, human oversight, and accuracy and robustness testing before it is placed on the market.
- [ ] Keep the evaluation evidence for each released model or prompt version (see the `evals` module).

## 7. Honest compliance wording

- [ ] In `SECURITY.md` and architecture documents, separate **What holds today** from **Planned**.
- [ ] Never say that the product or a customer "complies with" a regulation or "is certified" unless a current, verified audit or certificate supports it, and name its scope.
