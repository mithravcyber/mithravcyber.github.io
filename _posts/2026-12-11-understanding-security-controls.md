---
layout: post
title: "How Companies Actually Defend Data: Understanding Security Controls"
date: 2026-12-11
categories: [cybersecurity, grc]
---

Once a company writes its security policies and identifies its risks, how does it actually stop threats in the real world? Through **Security Controls**.

In Governance, Risk, and Compliance (GRC) and IT auditing, a control is any safeguard, rule, or tool put in place to protect data and reduce risk. Today, I explored how auditors classify every security measure based on when it acts and how it is implemented.

## 1. The 3 Functional Types of Security Controls

Auditors organize security controls into three distinct categories depending on whether they act before, during, or after an incident:

### Preventive Controls (Stop It Before It Happens)

These act like locks and barriers designed to block an incident from occurring in the first place.

- **Real-world examples:** Multi-Factor Authentication (MFA), firewalls, strong password rules, and ID badge swipes required to enter a server room.

### Detective Controls (Catch It While or After It Happens)

No defense is 100% unbreakable, so companies need alarms and visibility to spot suspicious behavior as quickly as possible.

- **Real-world examples:** CCTV cameras, antivirus alerts, smoke detectors, and reviewing login audit logs to spot hundreds of failed password attempts.

### Corrective Controls (Fix the Damage Afterward)

When an incident does happen, corrective controls step in to limit the damage and restore normal operations.

- **Real-world examples:** Restoring files from nightly database backups after a server crash, applying emergency software patches, or immediately revoking a compromised password.

## 2. Technical vs. Administrative Controls

Beyond when a control works, GRC professionals also look at how it is enforced:

- **Technical (Logical) Controls:** Safeguards built directly into hardware or software—such as full-disk encryption, automatic screen locks, and network firewalls.
- **Administrative Controls:** Safeguards enforced through people, processes, and paperwork—such as employee security awareness training, background checks, and signing Non-Disclosure Agreements (NDAs).

## Quick Self-Check Scenarios

One classic audit interview question is distinguishing between controls that prevent an issue versus those that fix it afterward. Try classifying these three real-world safeguards:

1. **Scenario:** Every night at midnight, a company automatically backs up its customer database so data can be recovered if a server fails.
   - **Classification:** **Corrective Control** (A common trick question! Backups don't stop a server from crashing—they restore data afterward.)
2. **Scenario:** A security analyst reviews weekly login logs and notices someone tried to guess an admin password 500 times last night.
   - **Classification:** **Detective Control** (It catches suspicious activity after the fact.)
3. **Scenario:** Employees must swipe an authorized ID badge to unlock the server room door.
   - **Classification:** **Preventive Control** (It physically blocks unauthorized access before an incident occurs.)
