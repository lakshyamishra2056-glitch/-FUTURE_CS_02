# Phishing Email Detection & Awareness System
**Author:** Lakshya Mishra
**Task:** Cyber Security Task 2 — Future Interns Program (2026)

## Overview

Phishing is one of the most common and costly attacks faced by organisations today, and it succeeds far more often by exploiting human trust and urgency than by exploiting technical flaws. This repository contains a phishing email analysis and employee awareness project completed in the style of a real security analyst engagement: representative phishing email samples were analysed, common indicators were identified, each sample was classified by risk level, and the findings were turned into prevention guidance.

This is a security education and analysis project — no hacking, exploitation, or unauthorized access of any kind is involved.

## Repository Contents

| File / Folder | Description |
|---|---|
| `Phishing_Detection_Awareness_Report.docx` | Full report: sample analysis, header/indicator breakdown, risk classification, prevention guidelines, and Do's/Don'ts. |
| `Phishing_Detection_Awareness_Report.pdf` | PDF version of the same report. |
| `samples/` | Six sample emails used as evidence for the analysis (five phishing/suspicious, one legitimate for contrast), each with a simulated header and the indicators identified. |

## Tools Used

- **Email header analysis:** [Google Admin Toolbox – Message Header](https://toolbox.googleapps.com/apps/messageheader/), [MxToolbox Email Header Analyzer](https://mxtoolbox.com/EmailHeaders.aspx)
- **Domain / link inspection:** manual review of sender domains and link destinations using browser tools, without visiting unverified links directly
- **Documentation:** Word / PDF report generation

## Analysis Approach

1. Collected representative phishing email samples covering common attack themes — account verification, banking, prize scams, IT helpdesk impersonation, and internal-looking requests.
2. Reviewed each email's sender address, display name, and subject line for inconsistencies.
3. Inspected link destinations and domain authenticity without clicking through to unverified links.
4. Modelled each sample's email header fields, focusing on SPF and DKIM authentication results, the way a header-analysis tool would surface them.
5. Classified each sample as **Safe**, **Suspicious**, or **Phishing**, with the reasoning documented.
6. Compiled the findings into prevention guidelines and a Do's/Don'ts reference suitable for employee security-awareness training.

## Risk Classification Summary

| Sample | Theme | Key Indicator | Classification |
|---|---|---|---|
| 1 | Account verification | SPF fail + fear-based urgency | Phishing |
| 2 | Bank card suspension | Request for CVV / PIN | Phishing |
| 3 | Lottery / prize scam | Request for government ID | Phishing |
| 4 | IT helpdesk spear-phish | Multi-hop redirect to fake login | Phishing |
| 5 | Internal HR request | Domain mismatch, mild urgency | Suspicious |
| 6 | Internal newsletter | SPF/DKIM pass, no data request | Safe |

## Key Takeaways

- The strongest, most consistent phishing signals across the samples were: domain mismatches, failed SPF/DKIM authentication, requests for credentials or personal documents, and urgency/fear-based language.
- Well-written emails with no spelling errors can still be phishing — grammar quality is not a reliable signal on its own.
- The most reliable remaining defence against well-crafted phishing is a workforce that knows what to look for and feels comfortable pausing, verifying through a separate channel, and reporting rather than clicking.

## Disclaimer

All sender names, domains, and personal details used in the samples are illustrative and were constructed to demonstrate common phishing patterns. They do not reference real victims, real organisations, or real ongoing campaigns. Public phishing-sample and dataset repositories were consulted only to understand typical structure during research; no content from them is reproduced in this repository.
