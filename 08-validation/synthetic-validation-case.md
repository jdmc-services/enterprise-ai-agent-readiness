# 🧪 Synthetic Worked Assessment: Enterprise Knowledge Assistant

**A fictional example of evaluating readiness before authorizing an AI pilot.**

This case illustrates how to connect an operational problem with
architecture, security, human accountability, workforce preparation,
and measurable acceptance criteria.

> **Evidence boundary:** The organization, people, systems, metrics,
> findings, scores, and recommendations are fictional.
>
> No production deployment, executed control test, measured improvement,
> or independent validation is reported.

---

## 🧭 How to Use This Case

Read the scenario, question the assumptions, and review the proposed
decision.

As you work through it, distinguish:

- **Scenario assumptions:** Conditions invented for the exercise.
- **Proposed controls:** Requirements that have not been implemented.
- **Planned tests:** Verification activities that have not been executed.
- **Acceptance criteria:** Conditions requiring evidence before approval.
- **Recommendations:** Proposed decisions, not real authorizations.

Return to the [Start Guide](../START-HERE.md) or
[Main README](../README.md) for the complete framework.

---

## 🏢 1. Fictional Organization

| Attribute | Scenario assumption |
|---|---|
| Organization | Northstar Services Cooperative |
| Sector | Professional services |
| Employees | Approximately 1,200 |
| Locations | 12 |
| Technology-support analysts | 18 |
| Support model | Centralized support for distributed business units |

Policies, standards, procedures, and troubleshooting guidance are
distributed across several repositories.

Some content is duplicated, outdated, or missing clear ownership.
Employees cannot consistently distinguish approved guidance from
informal notes.

The organization is considering a read-only knowledge assistant
that retrieves approved information and provides source-supported answers.

---

## 🎯 2. Problem & Value Hypothesis

### Operating Problem

- Staff search multiple repositories.
- Analysts sometimes rely on personal notes.
- Document approval and review dates are inconsistent.
- Missing information contributes to escalations.
- Knowledge-search performance is not consistently measured.

### Value Hypothesis

A permission-aware assistant may reduce search effort and improve
response consistency if its information is current, authorized,
source-supported, and subject to human verification.

Better documentation or search may solve some of the problem without AI.
Those alternatives should be considered before selecting a platform.

### Synthetic Baseline

| Measure | Fictional value |
|---|---:|
| Average knowledge-search time | 7.4 minutes |
| Average handle time | 16.2 minutes |
| First-contact resolution | 61% |
| Ticket reassignment rate | 14% |
| Reopened-ticket rate | 11% |
| Quality-review score | 86% |
| Documents with confirmed owners | 58% |
| Documents reviewed within 12 months | 46% |

These are invented teaching values, not observations.
A real pilot requires validated reporting definitions and source data.

---

## 🔎 3. Candidate Use Cases

| Candidate | Proposed direction | Reason |
|---|---|---|
| Read-only knowledge assistant | Prepare a limited pilot | Bounded access and a defined operational need |
| Ticket summarization | Assess separately later | Requires its own data and quality review |
| Automated routing | Defer | Improve ticket quality and routing definitions first |
| Autonomous account remediation | Exclude | Adds privileged actions and greater operational risk |

### Selected Capability

The proposed assistant would:

- Retrieve approved knowledge.
- Preserve the requesting user's permissions.
- Provide source-supported responses.
- Indicate uncertainty or decline unsupported requests.
- Collect feedback and direct unresolved questions to people.

### Excluded Capability

It would not:

- Modify business records or infrastructure.
- Reset passwords or grant access.
- Make employment, financial, legal, clinical, or safety decisions.
- Retrieve information outside the user's authorization.
- Replace authoritative source systems.

Read-only access reduces action risk.
It does not eliminate disclosure, misinformation, or overreliance risks.

---

## 👥 4. Proposed Accountability

| Role | Responsibility |
|---|---|
| Executive sponsor | Funding, scope, and final pilot authorization |
| Business owner | Operational outcome and workflow |
| Technical owner | Architecture, integrations, reliability, and support |
| Security reviewer | Security requirements and verification |
| Data owners | Source approval, classification, permissions, and retention |
| Knowledge manager | Content quality, ownership, and review cycles |
| Workforce lead | Training, communication, and feedback |
| Participants | Appropriate use, verification, and issue reporting |

Security, privacy, procurement, and other reviewers participate
according to organizational requirements.

---

## ⚖️ 5. Illustrative Risk Assessment

Using the [AI Risk Assessment](../03-security-governance/ai-risk-assessment.md),
the exercise assigns ratings from 1 to 5.

Higher values indicate greater concern.

| Area | Rating | Scenario rationale |
|---|---:|---|
| Data sensitivity | 3 | Internal operational knowledge remains sensitive |
| Autonomy | 1 | No transactional actions |
| User impact | 2 | Incorrect guidance could affect work |
| Operational dependency | 3 | Users may become reliant on the assistant |
| Regulatory exposure | 2 | Restricted datasets are excluded, but obligations still require review |
| External connectivity | 2 | Model and monitoring connections require approval |
| Tool access | 1 | Restricted, read-only retrieval |
| Reversibility | 1 | No record changes; disclosed information cannot necessarily be recalled |
| **Illustrative total** | **15/40** | **Requires domain-level review** |

These ordinal ratings are discussion aids.
The sum is not a probability, validated risk measure, or approval threshold.

A serious individual risk can block a pilot regardless of the total.

---

## 📋 6. Illustrative Readiness Assessment

Scale:

**1 — Not established · 2 — Emerging · 3 — Defined ·
4 — Implemented · 5 — Measured and improved**

Ratings below are fictional assumptions, not independently assessed findings.

| Domain | Rating | Principal gap |
|---|---:|---|
| Business ownership | 4 | Confirm authority and approval evidence |
| Knowledge readiness | 2 | Resolve ownership, duplication, and outdated content |
| Architecture | 3 | Complete integration design and testing |
| Identity and access | 3 | Verify permission preservation |
| Security and governance | 2 | Complete controls and reviews |
| Operations | 2 | Establish monitoring, support, and response procedures |
| Workforce | 3 | Complete role-specific preparation |
| Measurement | 3 | Validate reporting sources and definitions |
| **Illustrative total** | **22/40** | **Mandatory gaps remain** |

Do not interpret the total as a readiness percentage or deployment approval.

**Finding:** Prepare a limited pilot only after required conditions
are satisfied. Unrestricted deployment is not recommended.

---

## 🏗️ 7. Architecture & Information Requirements

| Area | Proposed requirement | Evidence needed |
|---|---|---|
| Identity | Named ownership and approved user/workload authentication | Identity and access review |
| Retrieval | Preserve source permissions | Positive and negative access tests |
| Knowledge | Approved sources with owners and review dates | Source inventory and approval records |
| Model service | Approved endpoint and handling terms | Vendor and data-flow review |
| Network | Only necessary communication paths | Connectivity and denied-path tests |
| Credentials | Approved credential management | Configuration review |
| Observability | Useful, access-controlled event records | Logging and retention tests |
| Resilience | Safe failure, disablement, and manual fallback | Recovery exercises |
| Cost | Usage limits, alerts, and ownership | Budget and consumption tests |

### Included Sources

- Approved technology-support articles.
- Current employee-facing procedures.
- Reviewed troubleshooting guidance.
- Published request and escalation instructions.

### Excluded Sources

- Personnel and customer records.
- Privileged legal material and security investigations.
- Credentials and authentication secrets.
- Restricted financial records or contracts.
- Unapproved personal notes.
- Archived content without an accountable owner.
- Sources whose permissions cannot be preserved.

### Information Lifecycle

Require classification, provenance, approval status, and review dates.

Test how permission changes, superseded documents, and deletions propagate
to indexes, caches, and other derived stores.

Treat embeddings and metadata as potentially sensitive.
Define backup and retention handling separately.

---

## 🛡️ 8. Control & Verification Plan

| Control | Planned verification |
|---|---|
| Authenticated access | Session and identity tests |
| Least privilege | Connector, resource, and action review |
| Permission-preserving retrieval | Authorized and unauthorized user cases |
| No operational write actions | Tool configuration and adversarial tests |
| Source-supported answers | Claim-level review against retrieved evidence |
| Prompt-injection resistance | Malicious document and instruction tests |
| Restricted network paths | Allowed and blocked connectivity tests |
| Appropriate logging | Completeness, access, redaction, and retention checks |
| Human escalation | Unsupported-question and error scenarios |
| Disablement | Timed shutdown and access-revocation exercise |
| Recovery | Restoration and manual-fallback exercise |

Prompts alone do not enforce security.
Authorization and tool restrictions must operate outside model instructions.

Logs should capture necessary evidence without automatically retaining
complete sensitive prompts, documents, or outputs.

Citation presence does not prove correctness.
Review whether the cited source actually supports the answer.

**All checks in this case are proposed, not executed.**

---

## 🎓 9. Workforce Preparation

Participants should understand:

- Approved and prohibited uses.
- How to inspect sources and verify important information.
- When to decline reliance on an answer.
- How to report errors or suspected disclosure.
- Escalation and manual alternatives.
- How pilot measures will be used.

Involve frontline staff in design and feedback.

Do not use adoption counts alone for individual performance judgments.
Provide a safe way to report failures and suggest improvements.

Support personnel must demonstrate agreed operating tasks
before accepting the service.

---

## 📊 10. Illustrative Pilot Criteria

These teaching targets require approval and appropriate measurement
definitions before use in a real pilot.

| Measure | Fictional baseline | Proposed criterion |
|---|---:|---|
| Knowledge-search time | 7.4 minutes | At least 25% reduction |
| Average handle time | 16.2 minutes | At least 8% reduction |
| First-contact resolution | 61% | At least 5 percentage-point improvement |
| Reassignment rate | 14% | At least 10% relative reduction |
| Quality-review score | 86% | No degradation under an agreed comparison method |
| Source support | Not established | Meet preapproved claim-level evaluation criteria |
| Permission integrity | Not tested | No unauthorized returns observed in defined tests |
| High-severity AI incidents | Not applicable | None during the pilot |
| Weekly active participation | Not applicable | At least 70% of the trained cohort |
| Participant confidence | Pre-pilot survey | Review alongside demonstrated verification ability |

Quality, authorization, incident, and source-support requirements
are acceptance gates.

Define sampling, evaluators, denominators, workload comparability,
and pass/fail rules before launch.

A 12-person, 30-day pilot may provide limited evidence.
Report uncertainty and avoid attributing every change to AI.

Zero observed unauthorized returns is a bounded observation,
not proof that future disclosure is impossible.

---

## 🚦 11. Pilot Boundaries & Stop Conditions

### Proposed Pilot

- **Participants:** 12 trained support employees.
- **Duration:** 30 days.
- **Sources:** Approved technology-support knowledge.
- **Access:** Authenticated and permission-aware.
- **Capability:** Read-only retrieval and source-supported responses.
- **Oversight:** Daily technical review and weekly governance review.
- **Authority:** Named business, technical, and security owners.

### Pause Immediately When

- Unauthorized information is returned.
- A high-severity security or privacy incident occurs.
- Permissions are bypassed.
- Essential monitoring or evidence is unavailable.
- Materially unsupported answers exceed approved thresholds.
- An unapproved action occurs.
- A material service change has not been reviewed.
- Spending exceeds an approved limit.
- Required disablement fails.

Investigate and preserve appropriate evidence.
Restart requires corrective action, retesting, and renewed authorization.

Productivity improvement does not override a failed safety or access gate.

---

## 🗓️ 12. Proposed 90-Day Roadmap

| Period | Work | Exit condition |
|---|---|---|
| **Days 1–30: Define and prepare** | Confirm owners, baseline, sources, architecture, risks, and criteria | Preparation package accepted |
| **Days 31–60: Configure and verify** | Implement controls, test behavior, resolve defects, and train staff | Required evidence accepted and pilot authorized |
| **Days 61–90: Pilot and review** | Operate within scope, monitor, collect feedback, and compare results | Decision package completed |

Timing is illustrative.
Unresolved prerequisites extend the schedule; dates do not override gates.

---

## 📝 13. Executive Recommendation

### Decision Requested

Authorize preparation for a limited knowledge-assistant pilot.

Preparation authorization must specify permitted environments,
information, spending, and activities.
It does not automatically authorize production access or pilot launch.

### Recommendation

**Proceed with bounded preparation.
Do not authorize unrestricted deployment.**

### Conditions Before Launch

- Approved sources and accountable owners.
- Verified identity and retrieval permissions.
- Restricted capabilities.
- Accepted evaluation results.
- Appropriate monitoring and retention.
- Tested escalation, disablement, and recovery.
- Trained users and support staff.
- Approved scope, budget, criteria, and stop authority.

| Decision | Fictional recommendation |
|---|---|
| Preparation | Proceed within explicitly approved boundaries |
| Pilot launch | Await required evidence and authorization |
| Unrestricted deployment | Do not approve at this stage |
| Autonomous operational actions | Excluded |
| Restricted-data expansion | Excluded; separate assessment required |

---

## 🧩 14. Learner Challenge

Adapt the case for a fictional service desk, contact center,
or infrastructure project team.

Submit:

1. A revised intake and scope.
2. Two architecture alternatives.
3. Three material risks and proposed controls.
4. A verification and measurement plan.
5. A short executive recommendation.

Identify assumptions, references, your contribution,
and relevant AI assistance.

**Completion means your reasoning is reviewable.
It does not establish production experience or certification.**

---

## 🔍 15. What This Walkthrough Establishes

The case illustrates how a readiness framework can organize:

- Business needs and ownership.
- Architecture and information boundaries.
- Risk and control requirements.
- Workforce preparation.
- Measurement and stop conditions.
- A conditional executive recommendation.

It does not demonstrate control effectiveness, financial return,
production reliability, or independent validation.

Framework references and conceptual mappings do not establish
certification, endorsement, or legal compliance.

---

## 🔐 Privacy & Reuse Boundaries

Use fictional, non-sensitive information in public exercises.

Keep real assessments, credentials, internal architecture,
operational records, and identifiable incidents in authorized
private environments.

Review the repository license and applicable third-party terms
before reuse.

- 📘 [Main README](../README.md)
- 🧭 [Start Guide](../START-HERE.md)
- 📝 [Use-Case Intake](../01-business-case/use-case-intake-template.md)
- 🛡️ [AI Risk Assessment](../03-security-governance/ai-risk-assessment.md)
