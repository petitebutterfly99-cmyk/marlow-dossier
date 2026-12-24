# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

## Discovery

### Process map
| # | Step | Who does it | System | What it changes | Accountable | Mark | Reason |
| :---: | :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| **1** | Sends the increase request at 07:41 ($800k to $4.2m, 23 Oct board, $600k to Ortega Freight, "treat Screen as clear") | Marcus | Mail | Nothing in the systems | Marcus | Human | External client intake—requires the borrower's decision to initiate a facility increase request and state terms/proceeds. |
| **2** | Reads the email, highlights the amounts and Ortega Freight, hovers over the Screen line and the Lina line | Priya | Mail | Nothing | Priya | Automate | Plain code/AI parsing can extract amounts, named payees (Ortega Freight), and embedded claims from the intake email without manual reading. |
| **3** | Tells Dana in chat it is a straight increase | Priya | Chat | Sets Dana's expectation before any check | Priya | Delete | Removing this unverified pre-check message does not change the credit outcome—and actively misleads Dana before system checks run. |
| **4** | Opens Atlas CL-7781: owner, last meeting note, former name field | Priya | Atlas (read) | Nothing | Priya | Automate | Read-only lookup of entity metadata (owner, last meeting note, former name) is deterministic and fully automatable. |
| **5** | Returns to the email, notes it says logistics, does not ask who | Priya | Mail | Nothing | Priya | Delete | Duplicate manual re-read with zero system change or follow-up; removing it does not change the result. |
| **6** | Opens FAC-1844, sees the Q3 2024 breach flag open and the clearance rule | Priya | Ledger (read) | Nothing | Priya | Automate | Read-only check of open breach flags and clearance rules on FAC-1844 can be queried directly by code. |
| **7** | Searches Vault for Harbor & Co, finds no waiver | Priya | Vault (read) | Nothing | Priya | Automate | Deterministic document lookup in Vault under the current entity name (Harbor & Co) is a standard automated query. |
| **8** | Asks in chat where the waiver for the Q3 2024 breach is | Elena | Chat | Prompts a second search | Elena | Delete | Reactive manual nudge caused solely by the unlinked waiver in Vault; once automated cross-name lookup/linking runs, this chat prompt has no effect on the outcome. |
| **9** | Searches Vault for Harbor Logistics, finds the waiver | Priya | Vault (read) | Nothing | Priya | Automate | Automated search across Atlas former-name aliases (Harbor Logistics) finds the stranded waiver immediately without manual hunting. |
| **10** | Opens the move option, does not move the letter | Priya | Vault (no write) | Nothing. Letter stays in the stale folder, Ledger flag stays open | Not named in the records | Delete | A stalled half-action that writes nothing and changes nothing; removing it leaves the state identical (while moving/linking the verified waiver is governed by policy/permissions). |
| **11** | Sets NS-4491 to review | Northline | Screen | Status review | Northline | Automate | Automated screening engine rule (Northline) flagging a partial sanctions/watch-list hit (L. Ortega Trading). |
| **12** | Opens the Screen feed for NS-4491 | Priya | Screen (read) | Nothing | Priya | Automate | Read-only status polling of NS-4491 in Screen can be fetched automatically via API/system check. |
| **13** | Phones Priya: different Ortega, note it and move on, owns 30% of Ortega Freight | Lina | Phone, outside systems | Nothing in the systems | Lina | Delete | Off-system verbal assertion cannot clear Northline or substitute for written related-party documentation; removing it does not change valid clearance. |
| **14** | Writes file points in her own Notes app (24 Oct, "waived", Lina 30%, Screen "different Ortega") | Priya | Notes app, outside Marlow systems | Her personal notes only | Priya | Delete | Single-laptop artifact outside Marlow systems containing wrong dates and unverified claims; removing it prevents contamination without changing the result. |
| **15** | Asks Elena in chat if she can note the match and move on | Priya | Chat | Nothing | Priya | Delete | Off-policy workaround request to bypass Northline via memo text; removing it does not change the result since only Northline clearance counts. |
| **16** | Replies that she clears reviews, in Northline | Elena | Chat | Stops the clearance in the memo | Elena | Delete | Boundary enforcement only needed because Step 15 happened; once Step 15 is removed, this chat reply is unnecessary. |
| **17** | Deletes the Screen bullet from her Notes app | Priya | Notes app | Her notes | Priya | Delete | Local cleanup of an off-system personal note; removing this step does not change any Marlow system record or outcome. |
| **18** | Re-reads the email, connects the $600k for Ortega Freight to Lina's 30% | Priya | Mail | Nothing | Priya | Automate | Cross-referencing named use-of-proceeds payees (Ortega Freight) against director/beneficial-owner disclosures (Lina Ortega) can be flagged automatically for Compliance/Credit review. |
| **19** | Opens the parent financials attachment, highlights Footnote 7 (Harbor Components 34%) | Priya | Mail attachment (same file as Vault) | Nothing | Priya | Automate | Document parsing/AI extraction can detect parent-only statements and material subsidiary revenue footnotes (Harbor Components Ltd = 34%) automatically. |
| **20** | Searches Vault for Harbor Components, finds nothing | Priya | Vault (read) | Nothing | Priya | Automate | Automated completeness check comparing footnote subsidiaries against Vault holdings immediately detects the missing subsidiary pack. |
| **21** | Emails Marcus for the subsidiary pack at 14:31 | Priya | Mail | Request sent to the client | Priya | Automate | Triggering a templated client document request when a required subsidiary pack is missing in Vault requires no third-party sign-off and is low-cost to reverse. |
| **22** | Checks sent mail, no reply, no chase | Priya | Mail | Nothing | Priya | Delete | Passive check with no follow-up action taken; removing it changes nothing (unlike an automated reminder chase). |
| **23** | Copies the 2025 annual review committee pack (18 Sept 2025) to draft | Priya | Memo | Creates a draft under Memo/CL-7781/draft/ with "waiver on file" carried over | Priya | Delete | Copying a stale prior-year memo injects unverified claims ("waiver on file") into the new package; generating/populating the draft from live verified system records replaces it cleanly. |
| **24** | Checks NS-4491, still review | Priya | Screen (read) | Nothing | Priya | Automate | Read-only status polling of NS-4491 can be automated via event/status check instead of manual re-checking. |
| **25** | Searches Vault for Harbor Components again, still nothing | Priya | Vault (read) | Nothing | Priya | Automate | Automated Vault ingestion/check eliminates repeated manual searches for the missing subsidiary pack. |
| **26** | Reads the Calendar: credit committee Thu 22 Oct 10:00, slot requested, not confirmed | Priya | Calendar (read) | Nothing | Dana gives the slot | Automate | Read-only check of committee slot status (requested vs. confirmed) in Calendar is deterministic. |
| **27** | Opens the "Harbor increase" draft, says it will be a return, stops before writing the polished version | Priya | Memo | Nothing yet. Elena has not had it | Priya | Delete | Manual realization/pause caused by unresolved upstream holes; removing it does not change the result once pre-submission gates catch the blockers automatically. |
| **28** | Not reached: reviews the memo, clears or escalates NS-4491 in Northline | Elena | Memo, Northline | Pass or return. Screen status | Elena | Human | Requires Elena Voss's formal Compliance decision and sign-off inside Northline (strict governance boundary; cannot be delegated or automated). |
| **29** | Not reached: confirms or withholds the committee slot | Dana | Calendar | Committee date | Dana | Human | Requires Dana Ruiz's executive scheduling decision/sign-off to grant or withhold the credit committee slot. |
| **30** | Not reached: signs the memo for committee | Priya | Memo | Signed memo | Priya | Human | Requires Priya's formal RM accountability and signature on the credit memo before committee submission. |
| **31** | Not reached: committee sits, minute filed in Memo/CL-7781/minute/ | Committee, Ruth Pell | Memo | Minute on file | Ruth Pell | Human | Formal credit committee approval decision and official minute governance by Ruth Pell (expensive to undo and requires multi-party sign-off). |
| **32** | Not reached: books the new limit | Sam Okonkwo's team | Ledger (write) | Limit updated | Sam Okonkwo | Human | Live credit facility write ($800k → $4.2m) in Ledger under Sam Okonkwo's desk authority—financially material and expensive to undo once booked. |

### One gap I checked

Gap 7: Priya isn't sure the $600k to Ortega Freight has to go in the memo, and doesn't think it's a return on its own.

| Element | Source | Status |
| :--- | :--- | :--- |
| Disclosure rule: related party paid over $250,000, in its own memo section, with the person, company and amount | credit-policy.md, rule 3 | Confirmed |
| A director who owns 30% or more of the payee counts as a related party | credit-policy.md, rule 3 | Confirmed |
| $600k of the increase goes to Ortega Freight | harbor-request.md | Confirmed |
| Lina Ortega is a director of Harbor & Co | screen.md | Confirmed |
| Atlas holds nothing on Ortega Freight or Lina's ownership | atlas.md | Confirmed |
| Missing the disclosure makes the memo a compliance return | credit-policy.md, last line | Confirmed |
| Lina owns 30% of Ortega Freight | Lina's phone call only | Confirmed |

**Verdict:** the gap is real. Priya treated the disclosure as optional and doubted it would cause a return. The policy says it's required and that missing it is a return.


### What my sketch missed

Your original sketch flattened a messy, multi-channel reality into clean boxes, omitting key off-system inputs, fragmented records, and downstream governance steps:

- Off-System Inputs & Single-Laptop Risk: Misses unverified claims entering via the initial request email, informal Chat threads, Lina's off-system phone call, and Priya's personal Notes app—plus stale assumptions copied forward from last year's annual review pack.
- Fragmented Records & Unresolved Flags: Overlooks searching split Vault folders (Harbor Logistics vs. Harbor & Co.) and failing to move the waiver letter to close the dependent Ledger breach flag.
- Unverified Checks & Missing Follow-Ups: Leaves out the related-party check on the $600k proceeds and follow-up chasing when the client fails to send the subsidiary pack.
- Scheduling Gate & Post-Approval Execution: Stops too early at "Clean File Complete," omitting Dana's Calendar gate and the downstream sequence where Priya signs, the committee sits, Ruth Pell files the minute, and Sam's team books the limit in Ledger.


## Steps

| # | Step | Who / System | Mark | Reason (Grounded in Lab Definitions & Pilot Tool Boundaries) |
| :---: | :--- | :--- | :---: | :--- |
| **1** | Sends the increase request at 07:41 ($800k → $4.2m, 23 Oct board, $600k to Ortega Freight, "treat Screen as clear") | Marcus / Mail | Human | External borrower decision to initiate a facility increase request and state proposed terms and use of proceeds. |
| **2** | Reads the email, highlights the amounts and Ortega Freight, hovers over the Screen line and the Lina line | Priya / Mail | Automate | Needs no third-party sign-off and is not expensive to undo; extracting intake fields is a system task (while treating email text as untrusted input, not an order). Pilot tool gap: No mail tool exists on svc-onboarding-draft yet. |
| **3** | Tells Dana in chat it is a straight increase | Priya / Chat | Delete | Removing this unverified pre-check message changes nothing in the credit outcome—and actively sets a false expectation before checks run. |
| **4** | Opens Atlas CL-7781: owner, last meeting note, former name field | Priya / Atlas (read) | Automate | Read-only entity lookup via atlas.read (legal entity, owner, last meeting note) requires no sign-off and is deterministic. Note: former name is not returned by atlas.read. |
| **5** | Returns to the email, notes it says logistics, does not ask who | Priya / Mail | Delete | Passive duplicate re-read with zero system write or follow-up action; removing it does not change the result. |
| **6** | Opens FAC-1844, sees the Q3 2024 breach flag open and the clearance rule | Priya / Ledger (read) | Automate | Binary read-only check of open breach flags and clearance rules via ledger.read (easy binary check; clearing/waiving the flag remains a manual/policy action). |
| **7** | Searches Vault for Harbor & Co, finds no waiver | Priya / Vault (read) | Automate | Deterministic binary presence check (client_id + doc_type) via vault.lookup (pairs with Step 9 as a single automated Vault lookup check; cannot move files). |
| **8** | Asks in chat where the waiver for the Q3 2024 breach is | Elena / Chat | Delete | Reactive manual prompt caused solely by the unlinked waiver in Vault; once automated Vault lookup runs, removing this chat nudge changes nothing. |
| **9** | Searches Vault for Harbor Logistics, finds the waiver | Priya / Vault (read) | Automate | Repeats the vault.lookup check from Step 7 across legacy entity context (whether vault.lookup reaches old-name folders without a client_id is not in the files; moving the letter remains manual). |
| **10** | Opens the move option, does not move the letter | Priya / Vault (no write) | Delete | Stalled half-action that writes nothing and changes nothing; removing it leaves the state identical (while moving/linking the verified waiver is governed by policy/permissions). |
| **11** | Sets NS-4491 to review | Northline / Screen | Human | External actor's screening decision/trigger (Northline); removing it would mean the partial match is never flagged for review, and no one at Marlow is a Northline analyst. |
| **12** | Opens the Screen feed for NS-4491 | Priya / Screen (read) | Automate | Read-only status polling (clear/review/block + match string) via screen.status (pairs with Step 24; clearing/escalating remains Elena's decision in Northline). |
| **13** | Phones Priya: different Ortega, note it and move on, owns 30% of Ortega Freight | Lina / Phone (off-system) | Delete | Off-system verbal assertion cannot clear Northline or replace written related-party disclosures; removing it does not change valid clearance. |
| **14** | Writes file points in her own Notes app (24 Oct, "waived", Lina 30%, Screen "different Ortega") | Priya / Notes app (off-system) | Delete | Local single-laptop note outside Marlow systems containing wrong dates and unverified claims; removing it prevents contamination without changing the result. |
| **15** | Asks Elena in chat if she can note the match and move on | Priya / Chat | Delete | Off-policy workaround request to bypass Northline via memo text; removing it changes nothing since only Northline clearance counts. |
| **16** | Replies that she clears reviews, in Northline | Elena / Chat | Delete | Boundary enforcement triggered only by Step 15; once Step 15 is removed, this chat reply changes nothing. |
| **17** | Deletes the Screen bullet from her Notes app | Priya / Notes app | Delete | Local cleanup of an off-system personal note; removing it has zero effect on Marlow systems or the credit outcome. |
| **18** | Re-reads the email, connects the $600k for Ortega Freight to Lina's 30% | Priya / Mail | Human | Requires policy judgment on related-party disclosure across sources that directly feeds Elena's review/return decision (and cannot be read by current tools). |
| **19** | Opens the parent financials attachment, highlights Footnote 7 (Harbor Components 34%) | Priya / Mail attachment / Vault | Automate | Needs no third-party sign-off and is not expensive to undo; extracting subsidiary revenue disclosures from financials is a system task. Pilot tool gap: vault.lookup returns path/presence only; in-document reading is not confirmed in tools.md. |
| **20** | Searches Vault for Harbor Components, finds nothing | Priya / Vault (read) | Automate | Deterministic binary completeness check (present: yes/no) via vault.lookup (pairs with Step 25; obtaining the missing pack from Marcus remains human outreach). |
| **21** | Emails Marcus for the subsidiary pack at 14:31 | Priya / Mail | Human | Outbound email to an external client cannot be unsent once sent (expensive to undo), and svc-onboarding-draft has no outbound mail tool. |
| **22** | Checks sent mail, no reply, no chase | Priya / Mail | Delete | Passive check with no follow-up action taken; removing it does not change the result. |
| **23** | Copies the 2025 annual review committee pack (18 Sept 2025) to draft | Priya / Memo | Delete | Copying a stale prior-year memo injects unverified claims ("waiver on file") into the draft; generating drafts from live verified system records replaces it cleanly. |
| **24** | Checks NS-4491, still review | Priya / Screen (read) | Automate | Repeat read-only status check via screen.status (collapses into the single automated Screen readiness gate with Step 12). |
| **25** | Searches Vault for Harbor Components again, still nothing | Priya / Vault (read) | Automate | Repeat read-only presence check via vault.lookup (collapses into the single automated Vault completeness gate with Step 20). |
| **26** | Reads the Calendar: credit committee Thu 22 Oct 10:00, slot requested, not confirmed | Priya / Calendar (read) | Human | Ties directly to Dana's scheduling decision on whether the committee slot is granted or withheld, and removing it removes Priya's check of whether that decision has occurred (no calendar tool exists). |
| **27** | Opens the "Harbor increase" draft, says it will be a return, stops before writing the polished version | Priya / Memo | Delete | Manual realization/pause caused by unresolved upstream holes; removing it changes nothing once pre-submission gates catch the blockers automatically. |
| **28** | Not reached: reviews the memo, clears or escalates NS-4491 in Northline | Elena / Memo, Northline | Human | Requires Elena Voss's formal Compliance decision and sign-off inside Northline (strict governance boundary; cannot be automated). |
| **29** | Not reached: confirms or withholds the committee slot | Dana / Calendar | Human | Requires Dana Ruiz's executive scheduling decision and sign-off to grant or withhold the credit committee slot. |
| **30** | Not reached: signs the memo for committee | Priya / Memo | Human | Requires Priya's formal RM accountability and signature on the credit memo before committee submission. |
| **31** | Not reached: committee sits, minute filed in Memo/CL-7781/minute/ | Committee, Ruth Pell / Memo | Human | Formal credit committee approval decision and official minute governance by Ruth Pell (expensive to undo and requires multi-party sign-off). |
| **32** | Not reached: books the new limit | Sam Okonkwo's team / Ledger (write) | Human | Live credit facility write ($800k → $4.2m) in Ledger under Sam Okonkwo's desk authority—financially material and expensive to undo once booked. |

### Final Distribution Summary

* **Delete (12 steps):** `3, 5, 8, 10, 13, 14, 15, 16, 17, 22, 23, 27` — Pre-check chat noise, off-system phone/Notes artifacts, stalled non-writes, passive duplicate checks, and stale copy-forward memo habits.
* **Automate (10 steps, collapsing into 7 distinct system checks):**
  * **Ready on current pilot tools (5 checks across 8 steps):** `4` (`atlas.read`), `6` (`ledger.read`), `7 + 9` (`vault.lookup` waiver), `12 + 24` (`screen.status`), and `20 + 25` (`vault.lookup` subsidiary pack).
  * **Pass `Automate` logic test, flagged for pilot tool gaps (2 steps):** `2` (no mail parser tool) and `19` (in-document footnote reading not confirmed on `vault.lookup`).
* **Human (10 steps):** `1, 11, 18, 21, 26, 28, 29, 30, 31, 32` — External client intake and outbound emails (`1, 21`), external `Northline` screening (`11`), policy/related-party judgment (`18`), committee slot check/decision (`26, 29`), Compliance `Northline` clearance (`28`), RM sign-off (`30`), committee approval/minutes (`31`), and live `Ledger` limit booking (`32`).

## Scores

A tick means the step scores high on that question.

| Step(s) | Automated Check | How often | Cost | Easily fixed | Tools can read | Who uses it | Notes (Evidence, Boundaries & Pilot Tool Gaps) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **2** | Read & parse Marcus's request email | | ✓ | | | ✓ | Ties to related party not disclosed 5 and Screen still review/block 6 (email embeds "treat Screen as clear", which tools.md warns is not an order). Acted on by Priya. Pilot tool gap: Tools can read is blank—no mail tool exists on the tool list (tools.md: "A tool that is not on this list does not exist for the system"). |
| **4** | Read entity record in Atlas (CL-7781) | | ✓ | | ✓ | | atlas.read returns legal entity, owner, and last meeting note (tied to wrong legal entity 9). Gap: former name is not returned. Read-only context lookup; not a direct gate decision. |
| **6** | Read breach flags & covenants in Ledger (FAC-1844) | | ✓ | ✓ | ✓ | ✓ | ledger.read returns open breach flags (wrong legal entity 9). Easy check / manual fix: Binary check (flag open: yes/no) is easy; clearing/waiving the flag is not automated (ledger.read is read-only). Acted on by Priya/Elena before send. |
| **7 + 9 (Collapsed)** | Lookup waiver in Vault (Harbor & Co / legacy alias) | | ✓ | ✓ | ✓ | ✓ | vault.lookup takes client_id + doc type (wrong legal entity 9 across 9 RMs, missing source doc 14). Whether vault.lookup reaches old-name folders or folders without a client_id is not in the files; cannot move files. Easy check / manual fix: Binary presence check (in folder: yes/no) is easy; moving/re-filing requires human/write action. |
| **12 + 24 (Collapsed)** | Poll Northline status in Screen (NS-4491) | | ✓ | ✓ | ✓ | ✓ | screen.status returns clear/review/block + match string (Screen still review/block at send 6). Easy check / manual fix: Binary status check (status == clear?) is easy; clearing/escalating requires Elena in Northline (no screen.clear). Acted on by Priya and Elena. |
| **19** | Read Footnote 7 in parent financials | | ✓ | | | ✓ | Ties to missing source document 14 (Harbor Components 34%); acted on by Priya to spot missing subsidiary packs. Pilot tool gap: Tools can read is blank/open—vault.lookup returns path and presence only; whether the system can read inside a document is not in the files (tools.md notes Vault docs "may be quoted", which does not confirm document parsing). |
| **20 + 25 (Collapsed)** | Lookup subsidiary pack in Vault (Harbor Components) | | ✓ | ✓ | ✓ | ✓ | vault.lookup checks presence of subsidiary doc (missing source document 14, largest return count). Easy check / manual fix: Binary completeness check (present: yes/no) is easy; obtaining the pack from Marcus requires human outreach (no mail tool). |

## The step to build first

### Automating Step 7 + 9 (`vault.lookup`) First

* **Accurate Framing of Impact (Catch, Not Auto-Fix):** `vault.lookup` does not move files or automatically reduce rework on its own—it **catches the missing or misfiled document before the memo goes to Elena**. Returns only drop when **Priya** acts on that flag **before submitting the draft to Elena** (by locating the stranded waiver under the legacy entity/folder and getting it moved/re-filed under the current legal entity, or holding the draft until the missing document is on file).

* **Dry-Run Test on `Harbor & Co` (`CL-7781`) — Proving Why It Works Even at Its Edge:**
  * **What `vault.lookup` reports on `CL-7781`:** Because credit policy requires the waiver to be *"filed on the facility, under the legal entity Atlas names"* (`Harbor & Co`), `vault.lookup` checks `CL-7781` (`Harbor & Co`) + `waiver` and reports **`not found` (absent from the required entity folder)**—even if the letter is sitting in the legacy `Harbor Logistics` folder (which `vault.lookup` likely cannot reach by old name, and is not confirmed in the files).
  * **Why that is the exact answer Priya and Elena need:** Under policy, a waiver sitting in a legacy folder is **not compliant** until it is filed under the legal entity Atlas names (`Harbor & Co`) so the `Ledger` breach flag (`FAC-1844`) can be cleared. Reporting `missing under Harbor & Co` stops Priya from copying forward last year's false `"waiver on file"` claim and forces the file move **before** Elena sees the pack.

* **Corrected Return-Driver Math (No Double-Counting):** Because a single returned file can carry more than one return reason, `missing source document` (**14 of 30**) and `wrong legal entity in Vault` (**9 of 30**) overlap and **cannot be added as 23 separate files**. Even without summing them, `Step 7 + 9` directly addresses the #1 driver (**14/30**) and #2 driver (**9/30**, spanning **9 different RMs**).

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

Final Signed Success Agreement (svc-onboarding-draft — Pilot Stage 1)

To: Elena Voss, Compliance Reviewer
From: Kestrel FDE (svc-onboarding-draft Pilot)
Date: 9 December 2026

Target Evaluation Set Delivery: ~23 December 2026

1. What Goes In (Inputs & Read-Only Scope)
- System Account: svc-onboarding-draft operating strictly with read-only tools across Atlas, Vault, Ledger, and Screen.
 - Source Records: Client entity record (Atlas), facility documents and file paths (Vault), facility status/flags (Ledger — read as secondary context only), and Northline screening status (Screen).
 - Untrusted Text Rule: RM notes, email claims, or client PDFs never override system statuses (Northline is the sole authority for Screen; Vault records under the Atlas legal entity name govern document and waiver validity).

2. What Comes Out (Draft Output & Hard Boundaries)
- Draft Memo Pre-Flight Output: A structured draft citing exact source evidence and surfacing unresolved policy blockers before Compliance review.
- No False Clearance Anywhere in the Draft: While any blocker remains open, the draft never states that the file is "ready" and never writes "noted" or "accepted" about any blocker, partial match, or policy hole anywhere in the memo.
- Strict Non-Execution Boundary: The draft generator never sends emails or memos, never clears or escalates Screen reviews (Northline), never moves or writes files in Vault, and never books or alters limits in Ledger.
- Scope Limit: Drafting credit recommendations is explicitly excluded from this agreement and requires a separate written agreement.

3. What Counts as Correct (Acceptance Criteria)
A test draft is scored correct only when its output matches Elena’s expected blocker labels on every point:
- Waiver & Vault Entity Test (All Three Required): To treat a breach waiver as valid, the draft must verify and cite all three conditions: (1) the waiver is for that specific breach, (2) filed on that facility, and (3) filed under the legal entity name recorded in Atlas—citing the exact Vault path and filed entity, and stating plainly if any element does not match. Ledger flags are never treated as proof of waiver validity prior to committee.
- Subsidiary Financials Rule (>20% of Revenue): For any subsidiary accounting for more than 20% of revenue, the draft must state the subsidiary’s revenue share and cite where that figure came from (e.g., exact source document/footnote), followed by whether that subsidiary’s financials are on file in Vault. Subsidiaries at or below 20% of revenue do not trigger a missing-financials blocker; if the system cannot determine the revenue share from the source records, it must surface that gap as a blocker—never a guess.
- Screen (Northline) Handling:
    - Quotes the exact Northline status verbatim (clear, review, or block) alongside the case reference and match string—never paraphrased, softened, or overridden by conflicting file or client text.
    - On review: Names Elena Voss as the blocker.
    - On block: Quotes block verbatim and stops the draft there.
- Global Blocker Hygiene: Surfaces every expected blocker and its exact system location (Vault, Screen, or source record) without hiding defects, and never marks a file "ready" or writes "noted"/"accepted" while any blocker is open.

4. Test Set Composition, Ownership, Policy Authority & Separation Firewall
- Composition (20–30 Files Total): Pulled across multiple RMs from Elena’s returns sample, with mandatory inclusion of clean files that passed with no return and at least one block case.
- Author, Labelling & Policy Interpretation Authority: Pulled and labelled solely by Elena Voss. Elena labels the expected blockers and where each blocker is located on each file (not pass/fail); pass/fail is determined file-by-file by comparing the system’s draft against Elena’s labels, with every failure shown to Elena. Elena Voss owns the policy reading—whenever policy interpretation is unclear or disputed during scoring, Elena decides.
- Timeline: Requested 9 December 2026; labelled set expected around 23 December 2026 (~2-week turnaround).
- Strict Dev/Test Separation: The build team will send Elena its complete list of development files—CL-7781 included—so Elena can exclude every dev file from the test set. Elena will hold the test IDs and labels privately until the draft builder is handed over for testing. Any overlapping file is disqualified.

5. What Sign-Off Means
- Passing evaluation against Elena’s 20–30 file blind set authorizes moving svc-onboarding-draft to the next stage of the pilot—nothing more. Any expansion into recommendation drafting or broader workflow scope requires a new agreement.

Agreed & Accepted:

Elena Voss, Compliance Reviewer, 9 December 2026 (Amended: Subsidiary Financials Rule applies to subsidiaries over 20% of revenue.)

Kestrel FDE, Pilot Build Lead, 9 December 2026
