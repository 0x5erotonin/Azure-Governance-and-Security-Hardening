# Azure Lab 05 - Governance and Security Hardening

![Azure RBAC](https://img.shields.io/badge/Azure-RBAC-0078D4?logo=microsoftazure&logoColor=white)
![Azure Policy](https://img.shields.io/badge/Azure-Policy-0078D4?logo=microsoftazure&logoColor=white)
![Framework](https://img.shields.io/badge/Framework-NIST%20CSF-1F2937)
![Level](https://img.shields.io/badge/Level-Beginner-green)
![Time](https://img.shields.io/badge/Time-60--75%20min-lightgrey)

Three guardrails on one Azure resource group, each answering a different governance question. **RBAC** decides who can act: a test user is limited to the Reader role. **Azure Policy** decides what can be deployed: only two small VM sizes are allowed, and the rule applies to every user including the Owner. **Cost Management** decides who finds out about spend: a monthly budget emails an alert before the bill becomes a surprise. Each control is tested, and the lab maps to the first four functions of the NIST Cybersecurity Framework.

---

## Video walkthrough

[![Watch the walkthrough](https://img.shields.io/badge/Watch%20the%20walkthrough-Loom-625DF5?style=for-the-badge&logo=loom&logoColor=white)](https://www.loom.com/share/9b5f7a26432042a18b470319e3b906a0) <-- Click Here!

---

## Table of contents

- [Video walkthrough](#video-walkthrough)
- [What this lab shows](#what-this-lab-shows)
- [Architecture](#architecture)
- [NIST CSF mapping](#nist-csf-mapping)
- [Repository layout](#repository-layout)
- [Quick start](#quick-start)
- [Validation](#validation)
- [Security review](#security-review)
- [Clean up](#clean-up)
- [Lessons learned](#lessons-learned)
- [Next steps](#next-steps)

---

## What this lab shows

| Skill | How it shows up here |
|---|---|
| Least privilege | A new Entra ID user gets only the Reader role, scoped to one resource group |
| Deny by default | The user has no access until a role is explicitly assigned |
| Negative testing | The user signs in through an Incognito window and a Storage Account creation fails with `AuthorizationFailed` |
| Preventive configuration control | Azure Policy `Restrict-VM-Sizes` (effect: Deny) blocks `Standard_D2s_v3` and allows `Standard_B1s` |
| Two-way verification | The policy is proven to block a violation and to allow a permitted size |
| Cost awareness as a security signal | A `$50` monthly budget with an 80% Actual alert and a 100% Forecasted alert |
| Framework alignment | Every control is mapped to a NIST CSF function |
| Clean teardown | Resource group, policy assignment, budget, and test user are all removed |

---

## Architecture

![Lab 05 architecture diagram](docs/images/architecture-diagram.png)

### Control flow

```mermaid
flowchart LR
    admin(["Cloud Admin<br/>Owner"]) -->|"1. create user"| entra["Microsoft Entra ID<br/>junior-dev-yourname"]
    admin -->|"2. assign Reader<br/>scope: resource group"| rbac["RBAC assignment"]
    admin -->|"3. assign policy<br/>scope: resource group"| pol["Restrict-VM-Sizes<br/>Deny"]
    admin -->|"4. create budget<br/>$50 per month"| bud["Monthly-Lab-Budget"]

    entra --> jr(["Junior Developer"])
    jr -- "create Storage Account" --> rbac
    rbac -- "AuthorizationFailed" --> jr

    admin -- "create VM" --> pol
    pol -- "B1s: passes<br/>D2s_v3: blocked" --> admin

    bud -- "80% actual<br/>100% forecasted" --> mail["Email alert"]
```

### Which control stops which problem

```mermaid
flowchart TB
    subgraph who["Who can act"]
        r["RBAC Reader role"]
    end
    subgraph what["What can be deployed"]
        p["Azure Policy Deny"]
    end
    subgraph spend["Who hears about spend"]
        b["Budget alerts"]
    end
    r --> s1["Accidental delete by a junior user<br/>blocked before anything is touched"]
    p --> s2["Oversized VM deployment<br/>blocked at validation, no cost incurred"]
    b --> s3["Forgotten resource or runaway spend<br/>alert fires, a human investigates"]
```

---

## NIST CSF mapping

| Function | Control in this lab | Where |
|---|---|---|
| **Identify** | Create the user in Microsoft Entra ID and know who they are before granting anything | Phase 2 |
| **Protect** | Reader role limits what an identity can change. Policy limits which configurations can exist. | Phases 2 to 5 |
| **Detect** | Budget alerts surface abnormal spend, which can indicate a misconfiguration or a compromised account | Phase 6 |
| **Respond** | The alert email starts an investigation | After Phase 6 |
| **Recover** | Clean up to a known good state by deleting the group and the test user | Clean up |

---

## Repository layout

```
azure-lab-05-governance-security/
├── README.md                     # You are here
├── docs/
│   ├── lab-guide.md              # Portal steps, CLI equivalents, verification, troubleshooting
│   ├── security-review.md        # Control analysis, bypass paths, detections, hardening
│   ├── images/                   # Architecture diagram (PNG and SVG)
│   └── screenshots/              # Screenshots from my run of the lab
└── scripts/
    ├── setup.sh                  # Resource group, user, Reader role, policy (Azure CLI)
    ├── validate.sh               # Checks RBAC, policy, and optional VM size tests
    └── cleanup.sh                # Deletes the resource group and the test user
```

---

## Quick start

**Prerequisites:** an Azure subscription where you hold Owner, and a private browser window for the sign-in test.

The lab is written for the portal in [docs/lab-guide.md](docs/lab-guide.md). The same controls can be created from Azure Cloud Shell (Bash):

```bash
git clone https://github.com/0x5erotonin/azure-lab-05-governance-security.git
cd azure-lab-05-governance-security

export NAME="yourname"          # lowercase letters and numbers
./scripts/setup.sh              # RG, test user, Reader role, Restrict-VM-Sizes policy
```

The budget is created in the portal (Phase 6 of the guide). After 10 to 30 minutes for policy propagation:

```bash
./scripts/validate.sh policy    # RBAC, policy assignment, and VM size validation tests
```

---

## Validation

| Check | Expected result |
|---|---|
| `junior-dev-yourname` in Entra ID | User exists |
| Resource group IAM | Junior Developer holds Reader, assigned at the resource group |
| Incognito sign-in, create a Storage Account | `AuthorizationFailed` |
| Policy assignments | `Restrict-VM-Sizes` scoped to the resource group |
| VM validation with `Standard_D2s_v3` | Validation failed, policy `Restrict-VM-Sizes` named |
| VM validation with `Standard_B1s` | Validation passes |
| Budget | `Monthly-Lab-Budget`, `$50`, 80% Actual and 100% Forecasted, recipient set |

<!-- ![Authorization failed](docs/screenshots/authorization-failed.png) -->
<!-- ![Policy validation failed](docs/screenshots/policy-validation-failed.png) -->
<!-- ![Budget alert conditions](docs/screenshots/budget-alerts.png) -->

---

## Security review

Full analysis in **[docs/security-review.md](docs/security-review.md)**.

**Configured in this lab**
- Reader role at resource group scope, with no assignment at subscription scope
- Deny policy on VM sizes for the resource group
- Spend alerts on both actual and forecasted cost
- Test identity and resources removed after the exercise

**Limits to understand**
- A Deny policy applies to Owners at deployment time, but an Owner can still edit or delete the assignment or create an exemption
- Reader can view configuration, which may be sensitive
- A budget only sends email. It never stops spending.
- Policy checks run when resources are created or updated, so existing resources are not blocked retroactively

**Production changes:** Conditional Access with MFA, Privileged Identity Management for Owner, policy at management group scope, action groups that trigger automation, and Activity Log alerts on changes to role assignments and policy.

---

## Clean up

```bash
NAME="yourname" ./scripts/cleanup.sh
```

Or in the portal: delete the resource group (this also removes the policy assignment and budget scoped to it), then delete the test user in Microsoft Entra ID.

---

## Lessons learned

- **RBAC and Policy answer different questions.** RBAC is about the identity. Policy is about the configuration, whoever submits it.
- **Scope keeps experiments safe.** Both the role and the policy were assigned to one resource group, so nothing else in the subscription was affected.
- **Test both directions.** A policy that blocks a bad size is only trustworthy if it also lets a good size through.
- **Policy is not instant.** Propagation takes 10 to 30 minutes, so a failed first test may only mean waiting.
- **Deny is not tamper-proof.** The policy blocks the Owner from deploying a prohibited size, but the Owner can change the policy itself. Protect Owner with PIM and alert on policy changes.
- **A budget is a smoke detector, not a sprinkler.** It sends email and nothing else unless an action group is wired to automation.
- **Cost anomalies are security signals.** Unexpected spend is often the first visible sign of a forgotten resource or a compromised account.
- **Delete test identities.** An unused user left in Entra ID is extra attack surface.

---

## Next steps

- [ ] Require MFA for all users with Conditional Access
- [ ] Use Privileged Identity Management so Owner is time-limited and approved
- [ ] Move the policy to a management group and add policies for allowed regions and required tags
- [ ] Attach an action group to the budget to notify a team channel or open a ticket
- [ ] Alert on role assignment and policy assignment changes in the Activity Log
- [ ] Define the same controls as code with Terraform or Bicep

---

**Author:** Blayqe Forbes · [LinkedIn](https://www.linkedin.com/in/bforbes07/) · [GitHub](https://github.com/0x5erotonin)
