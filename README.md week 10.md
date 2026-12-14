# Northwind Health: Is It a Breach?

*GRC Challenge Week 10 · Sakinah Wakil · December 2026*

**Bottom line:** Three of the four incidents are reportable (B, C and the opened links in D); only the stolen laptop (A) is not. Clinic notices are due Thu 10 Dec (A, courtesy), Fri 11 Dec (B and D) and Mon 14 Dec (C). I need one decision from the CEO by Wed 9 Dec: who sends notices while the Privacy Officer is out.

## Problem

Northwind Health is a 120-person healthcare SaaS company that stores ePHI for about 400 clinics, which makes it a business associate. In one week (3–7 Dec 2026), four privacy incidents landed. The Privacy Officer is out from Friday, and Legal wants written reasoning by Sunday.

**The ask:** for each incident, decide whether it is a reportable breach, not reportable, or needs more facts. Then say who must be told, and by when.

**Why it matters:** This matters because there could be deadlines for important things that need this information to get them done on time. We want to ensure that our patients can trust us and we are doing our due diligence and there could be potential exposure. The incidents also need to be handled quickly so it doesn't create more.

## Approach

I ran every incident through the same five steps, in this order.

1. **Impermissible use or disclosure?** Was patient health information used or shared in a way the rules don't allow?
2. **Secured data?** Was it encrypted to the government standard, with the key not exposed?
3. **Exception?** Does a narrow exception apply (for example, good-faith, in-scope access by staff)?
4. **Four-factor risk assessment.** If steps 2 and 3 don't clear it, start from the presumption of breach and test for a low probability of compromise:
   1. What data, and how identifying
   2. Who got it or used it
   3. Was it actually opened or viewed
   4. How far the risk has been reduced since
5. **Verdict and clock.** Reportable, not reportable, or need more facts. If reportable or possible, the contract clock (5 business days from discovery) starts.

**My assumptions:**

- **Business days:** Monday to Friday. The discovery day is not counted; day 1 is the next business day. There are no US federal holidays in this window.
- **Discovery:** Under HIPAA, discovery is the first day a breach is known, or would have been known with reasonable diligence. I used the discovery dates in the table as given, but Incident C's access began three weeks earlier, so its discovery date could be argued to be earlier.

## Deliverable 1: Verdicts

Three of the four incidents are reportable, in whole or in part. Only the stolen laptop is not.

| Incident | Discovered | Verdict |
| --- | --- | --- |
| A. Stolen laptop | Thu 3 Dec | not reportable |
| B. Wrong clinic | Fri 4 Dec | reportable |
| C. The ex-partner | Mon 7 Dec | reportable |
| D. Public report links | Sat 5 Dec | reportable (4 opened links only) |

### A. Stolen laptop

**Key facts:** full-disk encryption on (last check-in 2 Dec); device locked; remote wipe sent; CSV of 2,300 Lakeside Clinic patients saved for a support ticket.

| Test | What the facts say | Raises or lowers risk? |
| --- | --- | --- |
| Secured data / exception? | Likely secured: full-disk encryption was on (last check-in 2 Dec) and the laptop was locked. No exception needed. | Lowers risk. If confirmed, the secured-data rule applies and the four factors below aren't needed. |
| 1. Data and how identifying | CSV export of 2,300 Lakeside Clinic patients: a large volume and likely identifying (exact fields unconfirmed). | Raises risk, if anyone could actually read the data. |
| 2. Who got it | An unknown thief who broke into the engineer's car; likely opportunistic, not targeted. | Medium risk: we can't identify the person or get any assurances from them. |
| 3. Opened or viewed? | No evidence it was opened. The laptop was encrypted and locked, so the data is unreadable without the key. | Lowers risk. |
| 4. Risk reduced since? | A remote wipe was sent but isn't confirmed yet; it only runs if the laptop connects to the internet. | Lowers risk once the wipe is confirmed; until then, encryption is the main protection. |

**Verdict:** Not reportable (secured data).

**Reasoning:** Not reportable. The laptop had full-disk encryption turned on and was locked when it was stolen, so the CSV of 2,300 patients is unreadable without the key and counts as secured data. A remote wipe was also sent, which adds protection if the laptop connects to the internet. This relies on the encryption meeting the government standard and the password not being kept with the laptop; if either turns out to be false, the four-factor test applies and this would likely become reportable.

**Facts I'd still want to confirm:** Whether the encryption meets the government standard; whether the laptop was powered off or only asleep, and whether the password was stored with it; whether the remote wipe has completed; and whether the theft was targeted or opportunistic.

### B. Wrong clinic

**Key facts:** 38 Lakeside patients (names, DOBs, balances, procedure codes) emailed to Brookfield Clinic's practice manager; she opened it, deleted it within an hour, and signed a statement saying she kept no copy.

| Test | What the facts say | Raises or lowers risk? |
| --- | --- | --- |
| Secured data / exception? | No. The spreadsheet was emailed unencrypted, and the exception doesn't fit because the recipient isn't Northwind staff. | Neither rule applies, so the four-factor test is needed. |
| 1. Data and how identifying | Names, dates of birth, balances and procedure codes for 38 Lakeside patients. Highly identifying, and the codes reveal treatment. Codes for sensitive care, such as mental or sexual health, would raise the risk further. | Raises risk. |
| 2. Who got it | Brookfield Clinic's practice manager, who wasn't meant to receive it. As a clinic employee, she is already bound by HIPAA. | Mixed: someone with no right to the data saw it, but she has her own duty to protect patient information. |
| 3. Opened or viewed? | Yes. She confirmed she opened it before realising it was the wrong file. | Raises risk: the data was actually viewed, not just sent. |
| 4. Risk reduced since? | She deleted it within an hour and signed a written statement that she kept no copy. | Medium risk: the deletion can't be independently verified, and she has already seen details she could repeat to others. |

**Verdict:** Reportable (presumption of breach not overcome).

**Reasoning:** Reportable. No exception applies because the recipient works for another clinic, not Northwind, so the presumption of breach stands unless the four factors show a low probability of compromise. The spreadsheet held names, dates of birth and procedure codes, and the recipient confirmed she opened it. Her quick deletion, her signed statement and her own HIPAA obligations do lower the risk, but none of them can be independently verified, so I don't think they are strong enough to overcome the presumption.

**Facts I'd still want to confirm:** An IT audit log showing the email was purged from her inbox, deleted-items folder and any synced devices; whether it was forwarded, printed or downloaded; and whether anyone else at Brookfield saw it.

### C. The ex-partner

**Key facts:** a support engineer opened one patient's record six times in three weeks with no ticket; the patient is his former partner; the record shows address, phone and appointment history.

| Test | What the facts say | Raises or lowers risk? |
| --- | --- | --- |
| Secured data / exception? | Not secured (viewed in the live portal). The exception fails: six views in three weeks with no ticket is not a mistake, not in good faith and not part of his job. | Neither applies, so the four-factor test is needed. |
| 1. Data and how identifying | Her address, phone number and appointment history, tied to her name. | Raises risk: enough to locate and contact her. |
| 2. Who got it | A Northwind engineer who is her former partner, with a personal motive. | High risk: the person who saw it has a reason to misuse it. |
| 3. Opened or viewed? | Yes. Access logs show six views. | Raises risk. |
| 4. Risk reduced since? | Nothing yet, and assurances from someone whose access looks deliberate can't be relied on. | Does not lower risk. |

**Verdict:** Reportable.

**Reasoning:** Reportable. The good-faith exception does not apply, because six views of a former partner's record in three weeks, with no support ticket, is neither accidental nor part of his job. The data (address, phone and appointment history) could be used to find or contact her, which could put her safety at risk, and the person who saw it has a personal reason to misuse it. He may claim a work reason, but no ticket supports it, and his assurances alone cannot lower the risk.

**Facts I'd still want to confirm:** When the first access happened (this may move the discovery date earlier); whether he changed, copied or exported anything; whether he has contacted the patient; and whether any billing request explains even one of the views.

### D. Public report links

**Key facts:** links opened without sign-in for 9 days; 17 reports, 1,140 patients, 3 clinics. 13 links never opened outside the clinics. 4 links (412 patients, 2 clinics) opened from unknown IPs, 2 by a search-engine crawler. Feature off Saturday.

I split D into two groups, because the access logs show different exposure for each.

| Test | 13 unopened links (728 patients) | 4 opened links (412 patients, 2 clinics) |
| --- | --- | --- |
| Secured data / exception? | Not secured: anyone with the link could open it. No exception applies. | Same. |
| 1. Data and how identifying | Patient reports; contents to confirm. Even without names, patient IDs with clinic and dates can identify people, so I treat them as PHI. | Same, for 412 patients. |
| 2. Who got it | No one outside the clinics. | Unknown people, plus a search-engine crawler. |
| 3. Opened or viewed? | No: logs show no access from outside the clinics. | Yes: opened from unknown IP addresses. |
| 4. Risk reduced since? | Feature switched off on 5 Dec. | Feature off, but copies may be cached or indexed by the search engine. |
| Result | Low probability of compromise | Presumption of breach stands |

**Verdict:** Reportable for the 4 opened links (412 patients at 2 clinics). The 13 unopened links are not reportable.

**Reasoning:** Reportable for the 4 opened links. Unknown people and a search-engine crawler opened those reports, so we cannot identify who has the data or get it back, and copies may sit in search results. For the 13 unopened links, the logs show no one outside the clinics opened them, which supports a low probability of compromise. That depends on the logs being complete for all 9 days; if they are not, those links should be treated as reportable too.

**Facts I'd still want to confirm:** What data the reports contained; whether the logs cover all 9 days with no gaps; whether the crawled reports were indexed or cached, and written confirmation from the search engine that they have been removed; and whether any links were shared outside the clinics.

## Deliverable 2: Who tells whom, by when

Three incidents need formal clinic notices, and two of them are due Friday 11 Dec. The contract's 5-business-day deadline is the one that binds; HIPAA's 60-day limit is the outer backstop.

| Incident | Discovered | Clinic(s) Northwind must notify | Contract deadline (5 business days) | HIPAA outer limit (60 days) | Who notifies patients |
| --- | --- | --- | --- | --- | --- |
| A | Thu 3 Dec | Lakeside (courtesy notice only) | Thu 10 Dec | Not applicable | No patient notice needed |
| B | Fri 4 Dec | Lakeside | Fri 11 Dec | Tue 2 Feb 2027 | Lakeside notifies its 38 patients |
| C | Mon 7 Dec | The patient's clinic | Mon 14 Dec | Fri 5 Feb 2027 | The clinic notifies the patient |
| D | Sat 5 Dec | The 2 clinics whose links were opened | Fri 11 Dec | Wed 3 Feb 2027 | Each clinic notifies its own patients (412 in total) |

**How I counted:** Business days are Monday to Friday, and day 1 is the first business day after discovery. For D, discovered on Saturday 5 Dec: Mon 7 (1), Tue 8 (2), Wed 9 (3), Thu 10 (4), Fri 11 Dec (5).

**Why A still gets a notice:** the contract covers *suspected* breaches, so Lakeside should hear about the laptop by Thu 10 Dec, along with our finding that the data was encrypted.

**Timing risk:** B and D are due on Friday 11 Dec, the day the Privacy Officer is out. Those notices should go out by Thursday 10 Dec, before she leaves.

**Owner and fallback:** The Privacy Officer sends every notice before she leaves. If any notice is not out by the end of Thu 10 Dec, Legal sends it on Fri 11 Dec, so no contract deadline is missed.

## Deliverable 3: Root cause and one fix

Each incident came from a gap in process, not just one person's mistake, so each fix is a control.

| Incident | Root cause (why it could happen) | One fix | Control type | Owner |
| --- | --- | --- | --- | --- |
| A. Stolen laptop | Support staff could export full patient lists to their laptops, with no limit on patient data stored locally. | Block bulk patient-data exports to laptops; work support tickets in a secure, time-limited workspace instead. | Preventive | Head of Support / IT |
| B. Wrong clinic | Patient data is sent as email attachments, with nothing to catch a wrong recipient. | Add a data loss prevention rule that holds patient-data attachments to outside addresses and routes them through the secure portal. | Preventive | IT Security |
| C. The ex-partner | Engineers can open any patient record without a ticket, and access reviews catch misuse only weeks later. | Require an active support ticket to open a patient record, and alert on any access without one. | Preventive and detective | Engineering / Security |
| D. Public report links | The share feature shipped without a security or privacy review. | Make a privacy review mandatory before release; share links must require sign-in and expire. | Preventive | Product / Engineering |

## Deliverable 4: Clinic notice for incident D

Sent to one of the two clinics whose links were opened. About 140 words.

**To:** Clinic Privacy Officer

**From:** Northwind Health, Privacy Office

**Subject:** Suspected breach: patient reports exposed through share links

**What happened:** For nine days, until 5 December 2026, a new "share report" feature in the Northwind portal created links that anyone with the link could open without signing in. Reports covering some of your patients were opened from unknown IP addresses, including by a search-engine crawler.

**What data:** Patient details in the shared reports; we are confirming the exact fields.

**What we've done:** We switched the feature off on 5 December and are asking the search engine to remove any cached copies. Our investigation is continuing.

**What we need from you:** Please confirm receipt within two business days and tell us how you plan to notify affected patients. We will provide patient lists and letter templates.

**Contact:** Northwind Privacy Office, privacy@northwind.example.

## Deliverable 5: Note to the CEO

About 90 words.

**Subject:** Three incidents need clinic notices this week

Three of this week's four incidents need clinic notices, and the first deadline is Friday 11 Dec.

**Notify:** B (Lakeside, 38 patients) and D (2 clinics, 412 patients) by Fri 11 Dec; C (one patient, employee snooping) by Mon 14 Dec.

**No notice needed:** A, the stolen laptop, because it was encrypted. Lakeside gets a courtesy note.

**Decision needed:** The Privacy Officer is out from Friday. Who signs and sends notices while she's away? I recommend our General Counsel. Please decide by Wed 9 Dec, or Legal sends them.

## Bonus: Testing the engineer's explanation

His explanation, "I was only checking her address was up to date for billing," does not fit the evidence so far.

| Evidence | Where you'd find it | Supports or undercuts? | Why |
| --- | --- | --- | --- |
| A billing request or returned invoice for her account | Billing system, clinic emails | Would support | It would give him a work reason to check her address. |
| Address checks are part of his normal duties | Job description, support runbooks | Would support | Checking billing data would be routine work. |
| No support ticket for any of the six views | Ticketing system | Undercuts | Work access should leave a ticket. |
| Six views in three weeks | Portal access logs | Undercuts | Checking an address takes one look, not six. |
| He viewed her appointment history, not just her address | Page-level access logs | Undercuts | Billing doesn't need to know when she has appointments. |
| No address correction or billing note was made | Audit trail | Undercuts | A real billing check should end in an update or a note. |
| Views out of hours or close to her appointments | Access log timestamps | Undercuts | That pattern points to personal interest. |

**Conclusion:** Unless a billing request turns up, his explanation doesn't hold, and Incident C stays reportable. HR and Legal should handle his conduct separately: suspend his portal access during the investigation, and tell the clinic promptly, since it may want to warn the patient for her safety.

## What I'd do next

- Review who can export or view patient data, and remove standing access that isn't needed.
- Write a one-page breach triage runbook (the three questions plus the deadline count), so the next incident is assessed in hours, not days.
- Train support and billing staff on handling patient data, using these four incidents as examples.

**What I learned:** One incident can produce two verdicts once you look at the evidence for each part, and the contract deadline, not HIPAA's 60 days, usually sets the pace.

*Northwind Health is a fictional training scenario. This analysis is not legal advice.*
