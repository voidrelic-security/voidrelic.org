# Vast.ai: a 276-entry security report, 46 days, and a per-entry disposition — a disclosure record

**Published:** 2026-12-04
**Author:** voidrelic research
**Contact:** security@voidrelic.org
**Technical advisory:** scheduled for 2027-01-17

## Summary

On 19 October 2026 we submitted a security assessment to Vast.ai covering **276
catalogued entries** — **111 independent root causes**, **17 rated Critical** —
in three areas: **tenant isolation, host cloud credentials, and distribution-chain
integrity**. Of the 276, **271 entries carry reproduction records**; 5 are listed
in the report's §6b and are not counted as findings.

Vast.ai's published Vulnerability Disclosure Policy commits to initial triage
and severity rating **within five business days**. That milestone fell on
**26 October 2026**.

The first per-entry disposition arrived on **20 November 2026**, as a table
covering the 17 Critical entries. It assigned every one of them to P4 or to
Duplicate. No entry was validated at Critical.

This page records what was submitted, what Vast.ai returned, and what remains
outstanding. It contains **no customer data, no credentials, and no step-by-step
exploitation of open items.**

## What was submitted

| Item | Value |
|---|---|
| Submission date | 2026-10-19 |
| Catalogued entries | 276 (271 with reproduction records) |
| Independent root causes | 111 |
| Critical / High / Medium / Low | 17 / 57 / 90 / 112 |
| Redacted evidence | 21 files covering the 21 assessed entries (17 Critical + 4 High) |
| Areas | tenant isolation · host cloud credentials · distribution-chain integrity |
| Report SHA-256 | `40996f648591b270151567fd1425f8df4b1cc19e2310c64ac14d58d12653feee` |
| Valuation annex SHA-256 | `b97f7d3574dc7bfa15dbb85ad39baa5ac4a3c195b70448df1f8fdc00905dd384` |
## Timeline

| Date | Event |
|---|---|
| 2026-10-09 | Vast.ai notifies customers of a fleet intrusion (exposure window 2026-09-30 12:40 – 10-02 16:43 UTC) |
| 2026-10-19 | This submission delivered (report + valuation annex + redacted evidence) |
| 2026-10-20 | Vast.ai acknowledges receipt |
| 2026-10-21 | Vast.ai states review initiated |
| 2026-10-22 | We request an identifier, per-entry ratings, and a date |
| 2026-10-26 | Five-business-day triage milestone passes |
| 2026-10-27 | Follow-up; deadline set for 2026-10-30 |
| 2026-10-31 | Escalation to the CEO, copied to security@ |
| 2026-11-03 | Vast.ai restates that additional time is required |
| 2026-11-04 | We set a final deadline of 19 November 2026 |
| 2026-11-05 | Vast.ai confirms it intends to review and triage |
| 2026-11-19 | Deadline passes; no identifier, no disposition, no date received |
| 2026-11-20 | Per-entry disposition for the 17 Critical entries arrives (32nd day after submission) |
| 2026-11-21 | We contest 14 of the 17 and accept 3 |
| 2026-12-01 | Date by which we asked Vast.ai to respond |
| 2026-12-04 | This page published |
| 2026-12-19 | FTC complaint filed (FTC Report No. 211708645) |
| 2026-12-26 | Six CVE requests submitted to MITRE CNA-LR (CAN-2026-2059763, CAN-2026-2059765, CAN-2026-2059766, CAN-2026-2059767, CAN-2026-2059768, CAN-2026-2059769); CVE identifiers pending |
| 2027-01-17 | Technical advisory scheduled (ninetieth day after submission) |

## What Vast.ai said (verbatim)

**2026-10-20**

> "We have received your submission and will review the reported findings in accordance with our Vulnerability Disclosure Policy. At this stage, the reported findings have not been independently validated or assigned severity classifications by Vast.ai."

**2026-10-21**

> "We have received the materials and initiated our review. Given the volume of the submission, additional time will be required to complete technical validation and determine individual severity classifications."

**2026-11-03**

> "Due to the volume and complexity of the submission, additional time is required to review and independently validate the findings."
>
> "Reporter-proposed deadlines do not constitute agreed disclosure timelines or alter our validation process."

**2026-11-05**

> "Yes, we intend to review and triage your submission. The review is ongoing."

**2026-11-20**

> "We have completed our technical assessment of the 17 reports submitted as Critical. None was validated at that severity."

> "The remaining submissions will be evaluated through our risk-based review process."

> "We acknowledge your proposed disclosure dates but have not agreed to them."

> "Any applicable reward determination will be handled in accordance with our Vulnerability Disclosure Policy."

## The per-entry dispositions, as issued

The labels below are reproduced exactly as Vast.ai wrote them. The assessment
summaries that accompanied each label are not reproduced.

| Entry | Disposition |
|---|---|
| VAST-0001 | P4 – Informational |
| VAST-0002 | P4 – Informational |
| VAST-0003 | P4 – Acceptable Risk |
| VAST-0005 | Duplicate |
| VAST-0006 | P4 – Acceptable Risk |
| VAST-0007 | P4 – Acceptable Risk |
| VAST-0008 | P4 – Informational |
| VAST-0010 | Duplicate of 0008 |
| VAST-0011 | P4 – Informational |
| VAST-0012 | Duplicate of 0007 |
| VAST-0014 | P4 – Informational |
| VAST-0016 | P4 – Informational |
| VAST-0017 | P4 – Acceptable Risk / P3 – Low |
| VAST-0019 | P4 – Informational |
| VAST-0021 | Duplicate |
| VAST-0022 | P4 – Informational |
| VAST-0038 | P4 – Informational (Expected Behavior) |

Totals: 0 validated at Critical; 9 at P4 – Informational; 3 at P4 – Acceptable
Risk; 1 at P4 – Acceptable Risk with an additional P3 – Low value; 4 at Duplicate.
Nine plus three plus one plus four is seventeen.

## What we raised in response

On 21 November 2026 we wrote to Vast.ai contesting 14 of the 17 dispositions and
accepting 3 (0010, 0012, 0017). The grounds are recorded in that letter and are
not restated here. The substantive points were factual questions about the
mechanism of each finding, not a disagreement about the labels.

We asked for three things: a submission identifier, a date for the remaining 259
entries, and for each of the 14 contested entries either a determination with its
basis or a statement that none is coming.

## The reply of 1 December 2026

On 1 December 2026 we wrote once more, setting out what the record would say
depending on whether a date was given. Within two minutes an automated ticket
acknowledgement arrived. Four hours later Vast.ai's security team replied in
substance. The reply states:

- that the assessments previously communicated **remain unchanged**, so the 14
  contested entries are not to be revisited;
- that the remaining submissions are **under review**, without a date;
- that Vast.ai **"independently determines its assessment priorities"** and
  **"has not agreed to the proposed review or disclosure deadlines"**;
- that under its Vulnerability Disclosure Policy **"monetary rewards are
  discretionary and are not guaranteed"**;
- that further updates will be provided **"in accordance with"** that policy.

That reply is published in full, redacted, as entry 16 in `correspondence/`.
The automated acknowledgement is entry 15. Both are quoted above from the
message itself, and neither has been paraphrased.

It is the first written statement on the bounty question in forty-four days,
and it is the answer to the question we put on 21 November: the position is that
no figure has been offered, and none is guaranteed. It is also the first written
refusal of a date.

## The correspondence

All sixteen messages between the reporter and Vast.ai, from the submission on
19 October 2026 to the reply of 1 December 2026, are published in this
repository under `correspondence/`, redacted. Each is accompanied by its SHA-256
in `hashes.md`.

Redactions, applied to every message: the reporter's address and name, any
receiving address, and all Message-IDs generated on the reporter's side.
Addresses at vast.ai are unaltered.

## The issue types

The 276 catalogued entries fall into three areas:

- **Tenant isolation** - reachability between containers on one host, and the
  instance control plane that fronts them.
- **Host cloud credentials** - what a tenant container can obtain from the host
  instance's metadata service.
- **Distribution-chain integrity** - what ships inside the vendor's public
  packages and template catalogue, and how those are verified.

## Current status

| Item | Status as of this publication |
|---|---|
| Submission identifier | A ticket reference, SEC-14, was issued automatically on 2026-12-01. No assessment identifier has been issued. |
| Per-entry disposition, 17 Critical entries | Provided 2026-11-20; all at P4 or Duplicate. Stated unchanged on 2026-12-01. |
| Per-entry disposition, remaining 259 entries | Not provided; no date given. Stated "under review" on 2026-12-01 without a date. |
| Remediation status per entry | No fix confirmed to the reporter for any entry |
| Bounty determination | No figure offered. On 2026-12-01 Vast.ai stated that rewards are "discretionary and are not guaranteed". |
| Review and disclosure deadlines | On 2026-12-01 Vast.ai stated it has "not agreed to the proposed review or disclosure deadlines". |
| CVE identifiers | Six requests submitted to MITRE CNA-LR on 26 December 2026; request tracking: CAN-2026-2059763, CAN-2026-2059765, CAN-2026-2059766, CAN-2026-2059767, CAN-2026-2059768, CAN-2026-2059769. CVE identifiers pending review. |
| External referral | CERT/CC, 27 November 2026, reference [to be filled] |
| Regulatory record | FTC complaint filed 19 December 2026, FTC Report No. 211708645 |

## Independent third-party corroboration

On 29 September 2026, CloudSEK (Global Threat Intelligence) published "TOPHIT
Part 2: Renting the Attack Surface", documenting an active GPU-hijacking
operation against the vast.ai platform. The documented attack chain includes:
enumerating GPU hosts through vast.ai's public API; scanning exposed instance
ports; exfiltrating environment variables and credentials (98 dumps including
API keys and cloud credentials); renting co-located containers on the same
physical host to scan the Docker bridge network; and obtaining a root shell on
an unprotected Jupyter instance - at a total attacker cost of USD 6.69.

The mechanisms documented by CloudSEK correspond to the same platform surfaces
described in our report (co-tenant network reachability, instance environment
variable exposure, unauthenticated portal endpoints). That report was published
one day before the exposure window of the intrusion Vast.ai disclosed to its
customers on 9 October 2026.

We cite this as published third-party research. We make no claim about any
relationship between that operation and the disclosed intrusion.

## What Vast.ai's own public statements say

**Enterprise page:**

> "Single-Tenant Isolation — … complete environment isolation and **preventing cross-tenant risks**."
>
> "Data Sovereignty — … **guaranteed removal of all residual data across the stack**."

**Security FAQ (docs.vast.ai):**

> "Each container is **completely separate** from others on the same host machine with: … **Network isolation** …"

**Compliance article (October 2024, still live):**

> "With a **six-year track record of no major incidents**, Vast.ai remains a trusted choice for Fortune 500 companies and individuals alike."

**Vast.ai's own customer notice (9 October 2026):** an intrusion affecting part
of its fleet, exposure window 2026-09-30 12:40 – 10-02 16:43 UTC.

The entries VAST-0022, VAST-0016, VAST-0001/0002 and VAST-0006/0021 are the
observations in our report that do not match the statements above. Whether they
constitute exceptions under Vast.ai's SOC 2 Type II programme (stated as
continuous from 1 April 2025) is a question for Vast.ai and its auditor; this
page does not make that determination.

## What this page does not contain

- No customer data, credentials or wallet material.
- No step-by-step exploitation detail for entries that remain open.
- No customer names; no contact with customers; no contact with third parties.
- No reproduction of Vast.ai's assessment reasoning, only the disposition labels
  they issued.

## The reporter's conduct

- Testing used accounts and instances registered and rented by the reporter.
- Same-host probes were read-only status checks; no customer content was
  retrieved or retained.
- The most recent evidence record in the submitted archive is dated
  **2026-10-03**. No testing has been performed since that date.
- Nothing from the submission was published before this page.

## Bounty status

A bounty request covering the priced entries was submitted with the report on
19 October 2026, in an annex titled Valuation Basis. That annex prices each entry
against published programme ceilings and was delivered before any date in this
record was set. On 21 November 2026 we asked Vast.ai to state a figure and its
basis for each contested entry. No figure has been stated.

Our publication dates are set by our disclosure policy and do not depend on
whether any bounty is paid.

## Contact

security@voidrelic.org
