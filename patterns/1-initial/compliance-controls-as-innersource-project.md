## Title
 
Compliance Controls as an InnerSource Project
 
## Patlet
 
Teams facing common compliance problems, such as privacy and security, each create their own assessments, standards, and controls, and nobody can find, reuse, or improve a shared answer. Publish them as an InnerSource project, a library of best practices and reference implementations that privacy/legal govern and any team can contribute to, and, optionally, keep adoption status in a separate, access-tiered register.
 
## Problem
 
Teams know they should implement compliance controls but not the best way to do it or what is needed. This pattern uses privacy as its worked example. Retention and deletion, encryption, data minimization, and obfuscation are only some of the many privacy controls, and security controls face the same problem. Requirements live in policy PDFs, wikis, and a small central team, so teams facing the same problem each create similar assessments, standards, and controls separately, and have no way to find the owner or contribute improvements. This is the usual InnerSource problem, a shared solution nobody can find, reuse, or improve, applied to compliance guidance instead of product code.
 
The central team also needs to know which services have implemented which controls. A record of who has not is a list of weak points, so it cannot be opened up the way the library can.
 
## Story
 
Three teams in a large organization each independently build a solution for redacting PII from application logs, over the same one-year period. None knows the others exist. One implementation misses a common data format and leaks partial PII into a logging pipeline for months. When the gap is found, there turns out to be no authoritative reference for redacting PII from logs at this company, only three unreviewed interpretations of the same requirement. A shared, tested reference implementation would have let the missed format be fixed once for every team.
 
## Context
 
* Many engineering teams build and operate services independently.
* A small central function (privacy, legal, compliance, or security) defines requirements.
* Code already lives in version control, and teams already use pull requests. The organization has some InnerSource practice, or wants a first project to practice it on.
* Requirements change over time.
* Information about unaddressed gaps is sensitive.
## Forces
 
* **Reuse vs. team autonomy:** a shared implementation saves effort and is easier to audit, but teams resist controls that ignore their context.
* **Open contribution vs. central authority:** engineers can improve how a control is implemented, but whether a legal obligation exists must be decided centrally.
* **Contribution incentive:** teams contribute back only if doing so is cheaper than keeping a private copy.
* **Review capacity:** a small central team cannot review every contribution without becoming a bottleneck.
* **Currency vs. effort:** guidance goes stale unless updating it is part of normal engineering work.
* **Openness vs. exposure:** a detailed record of "what's missing" is also a map of weak points, and teams record gaps honestly only if it does not feel like exposing themselves.
## Sketch
 
```
 ┌─────────────────────────────┐        ┌───────────────────────────────┐
 │  Compliance Controls         │        │  Posture Register (optional)   │
 │  Library (broadly readable)  │        │  (access-tiered)               │
 │                               │        │                                 │
 │  PC-001 Data retention        │  used  │  service-a.md: PC-001 ✓ PC-002 ✗│
 │  PC-002 Encryption at rest    │◄──by──►│  service-b.md: PC-001 ✓ PC-002 ✓│
 │  PC-003 Data minimization     │  teams │  service-c.md: PC-001 ✗ ...     │
 │  reference implementations    │        │                                 │
 └───────────────┬───────────────┘        └───────────────┬─────────────────┘
                  │  PR + review                            │  PR + review
                  ▼                                          ▼
        Trusted committers                          Trusted committers
     (privacy / legal / security)                (privacy champions + core team)
```
 
## Solution
 
Treat compliance controls, assessments, and standards as an InnerSource project: a shared library of documentation and reference code kept together in one repository. Add a restricted register only if the central team also needs to track adoption.
 
**1. Publish the controls as a shared library.**
Create a repository of individually identified controls (for example `PC-001-data-retention.md`) with best practices for implementing them. Each has a short definition, the regulatory clauses it maps to (several regimes where more than one applies, with mapping changes released as versions), a tier (mandatory / recommended / situational, assigned by privacy/legal), and, where possible, a reference implementation a team can import: a shared library, a Terraform module, or a config template. Assessment templates and standards can live in the same repository.
 
```
PC-001  Data retention
Tier:        mandatory
Maps to:     GDPR Art. 5(1)(e), storage limitation
Definition:  Personal data is deleted or anonymized once its retention period ends.
Reference:   retention-lib v2.3 / terraform module "retention-policy"
```
 
The repository is broadly readable and carries a `README`, a `CONTRIBUTING` guide, and a `CODEOWNERS` file naming the trusted committers. Name at least two, so ownership survives someone leaving. Teams build from the reference implementation, consume it like a versioned dependency, and contribute back when they improve on it.
 
**2. Govern contributions at explicit levels.**
Contributions map onto [Explicit Governance Levels](https://github.com/InnerSourceCommons/InnerSourcePatterns/blob/main/patterns/2-structured/governance-levels.md):
 
| Change | Level | Approved by |
|---|---|---|
| Fixing a description, adding a tech stack, improving an example | Contributions Welcome | Privacy champion |
| Changing what a reference implementation does (for example, which fields are redacted) | Contributions Welcome, with tests required | Trusted committer |
| New control, tier assignment, or exception | Originated by privacy/legal | Privacy/legal, with final merge authority |
 
Privacy champions in product teams can be given write access as trusted committers (*Shared Write Access*) for routine changes and escalate anything ambiguous. Engineers can raise the need for a new control, and drafting can happen openly, for example through an RFC.
 
**3. Keep it current through normal workflow.**
Add a short privacy section to the pull request template (data involved, purpose, shared controls reused as name@version, exceptions). Exceptions are approved by privacy/legal and recorded with an expiry date. Release controls with version numbers and a changelog, and give old versions a support window when a control or its legal mapping changes, so consumers know to upgrade. Where a control has a code-detectable signature (for example, "must use the approved PII redaction library"), add a CI check other repositories can import. A check counts as enforced only if it blocks merges, so tune it to keep false positives low enough that teams do not learn to ignore it.
 
**4. Optionally, add an access-tiered Posture Register.**
Create a separate, access-restricted repository (a restricted path in the same repository does not protect git history, forks, or CI logs) where each team records per control ID whether and how its service implements it.
 
```
service-a
  PC-001  implemented   retention-lib v2.3
  PC-002  gap           target Q3, owner: payments-team
```
 
Teams update their entry in the pull request that changes their data model or controls. Name an owner for the register, grant access through a documented request, and flag entries not updated within an agreed period. Restrict read access to privacy champions, team leads, and the central team, and generate wider dashboards from aggregated status ("4 of 5 required controls implemented"), only for groups large enough that no single team's gaps can be inferred. See [Balancing Openness and Security](https://github.com/InnerSourceCommons/InnerSourcePatterns/blob/main/patterns/1-initial/balancing-openness-and-security.md) for sharing levels in general.
 
**Getting started.** Pick one control that many teams implement inconsistently, publish it with a reference implementation, name its trusted committers in `CODEOWNERS`, and invite two teams to adopt and refine it. Track a simple signal of success, such as how many teams reuse the control and how many duplicate implementations are retired.
 
## Resulting Context
 
Teams find which controls apply and how to implement them in one versioned place, which should lead to more unified implementations, and they contribute improvements back instead of building private copies. Audit and customer responses can draw on an evidence trail of review comments, merge timestamps, and diffs. Because that history can be discoverable, have legal review what is recorded. With a register, the central team can query posture instead of surveying teams before every audit. Using a shared control does not by itself make a service compliant, so assessments and legal review still apply.
 
New problems appear: trusted committers can become a bottleneck if contributions outpace review capacity, and register access needs ongoing administration as team structures change.
 
## Rationale
 
Reuse works when the shared asset is easy to find, has a clear owner, and accepts contributions. Documentation refinements carry little risk because they come from engineers who have tried to use the control, and changes to behavior are protected by tests and review, while new controls stay centralized because whether a legal obligation exists is not something breadth of contribution improves. The register is separate because a full account of "who is not compliant with what" is functionally an attack-surface map.
 
**Scope.** This pattern does not decide what a regulation requires or how to assess compliance. That stays privacy engineering and legal work. The pattern covers how the controls are found, owned, contributed to, reviewed, and kept current.
 
## Related Patterns
 
* [Balancing Openness and Security](https://github.com/InnerSourceCommons/InnerSourcePatterns/blob/main/patterns/1-initial/balancing-openness-and-security.md): sharing levels and separating sensitive material. The register applies this to a non-code record that must first be created.
* [Explicit Governance Levels](https://github.com/InnerSourceCommons/InnerSourcePatterns/blob/main/patterns/2-structured/governance-levels.md): the contribution model above maps onto these levels.
* [Trusted Committer](https://github.com/InnerSourceCommons/InnerSourcePatterns/blob/main/patterns/2-structured/trusted-committer.md): privacy/legal staff and champions hold merge authority.
* [Common Requirements](https://github.com/InnerSourceCommons/InnerSourcePatterns/blob/main/patterns/2-structured/common-requirements.md): a shared library must meet the needs of many consuming teams.
* [Transparent Cross-Team Decision Making using RFCs](https://github.com/InnerSourceCommons/InnerSourcePatterns/blob/main/patterns/2-structured/transparent-cross-team-decision-making-using-rfcs.md): a way to propose new controls openly before a committer merges them.
* [Good First Project](https://github.com/InnerSourceCommons/InnerSourcePatterns/blob/main/patterns/1-initial/good-first-project.md): a library with a clear owner and low-risk contributions can be a first InnerSource project.
## Known Instances
 
A large technology company publishes a version-controlled repository of security and compliance guidance, including a regulatory-compliance section, code samples, and contribution guidelines, openly on GitHub. It is curated centrally and aimed at customers, so it illustrates the library side of this pattern only. It has no internal contribution model and no posture register.
 
## Status
 
Initial
 
## Author(s)
 
Shruti Bist
 
