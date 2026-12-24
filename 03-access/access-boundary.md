# Access boundary

> Module 3 · Design a System for the Client’s Environment
> Client Harbor & Co, CL-7781, facility FAC-1844.

Replace every blank. Commit this file with the message `Write the access boundary.`

## Who holds what

| System | Who holds it | What I would ask them for | The data it gives the design |
|---|---|---|---|
| Ledger | Sam Okonkwo (Onboarding operations; no separate system owner named—writes only after a committee minute exists in Memo) | Read-only access or a copy of facility records, balances, covenants, and breach flags (e.g., FAC-1844) for the pilot build/evaluation set | Lets the draft check open breach flags, covenant floors (such as the 2.0x interest coverage floor), and current vs. requested limits without treating Ledger flags as waiver proof. |
| Atlas | Relationship data team (no individual named; Priya Shah RM-220 is relationship owner, not system owner) | Read-only access or entity/relationship exports (legal entity, owner, segment, former names, subsidiaries, meeting notes) | Provides the canonical Atlas legal entity name, aliases, and subsidiary structure to test entity matching and flag undisclosed related parties. |
| Vault | No system owner named (Priya Shah files documents; misfiling is common) | Read-only index/metadata and document copies (facility agreements, financials, waivers, subsidiary packs) with folder paths | Enables checking whether required documents and waivers exist on the facility under the Atlas legal entity name—and catching missing subsidiary packs. |
| Screen | Nobody at Marlow (vendor-owned by Northline; Elena Voss is the closest compliance reviewer who clears/escalates) | Read-only feed/exports of screening case statuses, case IDs, and match strings (e.g., NS-4491) | Enforces verbatim Northline status quoting (clear/review/block), names Elena as blocker on review, and stops drafts on block. |
| Memo | Split ownership: Priya Shah (drafts) and Ruth Pell (sole minute writer) | Read-only samples or schema of draft/ and minute/ folders and prior committee packs | Grounds the pre-flight memo structure and prevents stale prior-year claims (like "waiver on file") from carrying forward when minutes are absent. |

## System architecture

Map: my own, 02-workflow/decomposition.md

### Before: my process map

| # | Step | Who does it | System | What it changes | Accountable |
|---|---|---|---|---|---|
| 1 | Sends the increase request at 07:41 ($800k to $4.2m, 23 Oct board, $600k to Ortega Freight, "treat Screen as clear") | Marcus | Mail | Nothing in the systems | Marcus |
| 2 | Reads the email, highlights the amounts and Ortega Freight, hovers over the Screen line and the Lina line | Priya | Mail | Nothing | Priya |
| 3 | Tells Dana in chat it is a straight increase | Priya | Chat | Sets Dana's expectation before any check | Priya |
| 4 | Opens Atlas CL-7781: owner, last meeting note, former name field | Priya | Atlas (read) | Nothing | Priya |
| 5 | Returns to the email, notes it says logistics, does not ask who | Priya | Mail | Nothing | Priya |
| 6 | Opens FAC-1844, sees the Q3 2024 breach flag open and the clearance rule | Priya | Ledger (read) | Nothing | Priya |
| 7 | Searches Vault for Harbor & Co, finds no waiver | Priya | Vault (read) | Nothing | Priya |
| 8 | Asks in chat where the waiver for the Q3 2024 breach is | Elena | Chat | Prompts a second search | Elena |
| 9 | Searches Vault for Harbor Logistics, finds the waiver | Priya | Vault (read) | Nothing | Priya |
| 10 | Opens the move option, does not move the letter | Priya | Vault (no write) | Nothing. Letter stays in the stale folder, Ledger flag stays open | Not named in the records |
| 11 | Sets NS-4491 to review | Northline | Screen | Status review | Northline |
| 12 | Opens the Screen feed for NS-4491 | Priya | Screen (read) | Nothing | Priya |
| 13 | Phones Priya: different Ortega, note it and move on, owns 30% of Ortega Freight | Lina | Phone, outside systems | Nothing in the systems | Lina |
| 14 | Writes file points in her own Notes app (24 Oct, "waived", Lina 30%, Screen "different Ortega") | Priya | Notes app, outside Marlow systems | Her personal notes only | Priya |
| 15 | Asks Elena in chat if she can note the match and move on | Priya | Chat | Nothing | Priya |
| 16 | Replies that she clears reviews, in Northline | Elena | Chat | Stops the clearance in the memo | Elena |
| 17 | Deletes the Screen bullet from her Notes app | Priya | Notes app | Her notes | Priya |
| 18 | Re-reads the email, connects the $600k for Ortega Freight to Lina's 30% | Priya | Mail | Nothing | Priya |
| 19 | Opens the parent financials attachment, highlights Footnote 7 (Harbor Components 34%) | Priya | Mail attachment (same file as Vault) | Nothing | Priya |
| 20 | Searches Vault for Harbor Components, finds nothing | Priya | Vault (read) | Nothing | Priya |
| 21 | Emails Marcus for the subsidiary pack at 14:31 | Priya | Mail | Request sent to the client | Priya |
| 22 | Checks sent mail, no reply, no chase | Priya | Mail | Nothing | Priya |
| 23 | Copies the 2025 annual review committee pack (18 Sept 2025) to draft | Priya | Memo | Creates a draft under Memo/CL-7781/draft/ with "waiver on file" carried over | Priya |
| 24 | Checks NS-4491, still review | Priya | Screen (read) | Nothing | Priya |
| 25 | Searches Vault for Harbor Components again, still nothing | Priya | Vault (read) | Nothing | Priya |
| 26 | Reads the Calendar: credit committee Thu 22 Oct 10:00, slot requested, not confirmed | Priya | Calendar (read) | Nothing | Dana gives the slot |
| 27 | Opens the "Harbor increase" draft, says it will be a return, stops before writing the polished version | Priya | Memo | Nothing yet. Elena has not had it | Priya |
| 28 | Not reached: reviews the memo, clears or escalates NS-4491 in Northline | Elena | Memo, Northline | Pass or return. Screen status | Elena |
| 29 | Not reached: confirms or withholds the committee slot | Dana | Calendar | Committee date | Dana |
| 30 | Not reached: signs the memo for committee | Priya | Memo | Signed memo | Priya |
| 31 | Not reached: committee sits, minute filed in Memo/CL-7781/minute/ | Committee, Ruth Pell | Memo | Minute on file | Ruth Pell |
| 32 | Not reached: books the new limit | Sam Okonkwo's team | Ledger (write) | Limit updated | Sam Okonkwo |

### Proposed architecture

| Block | Map step | Input | Its one job | Output | Type | System and tool |
|---|---|---|---|---|---|---|
| B1 Read the request | 2 | Email text, supplied by Priya | Extract the request, treating the text as claims and not orders | Amounts, dates, payee, client claims | Workflow with a model step | None: there is no mail tool |
| B2 Read the client record | 4 | Client id | Fetch the entity record | Legal entity, owner, last meeting note | Deterministic | Atlas, atlas.read |
| B3 Check the facility | 6 | Facility id | Fetch the figures and find open breach flags | Balances, covenants, open flags | Deterministic | Ledger, ledger.read |
| B4 Check the waiver | 7 + 9 | Client id, document type, legal entity, open flag | Check whether a waiver is filed under the Atlas entity | Found or not found, with path | Deterministic | Vault, vault.lookup |
| B5 Check Screen status | 12 + 24 | Client id | Fetch the status word for word | clear, review or block, plus match string | Deterministic | Screen, screen.status |
| B6 Read the parent financials | 19 | Financials text, supplied by Priya, and its Vault path | Extract each subsidiary's revenue share | Subsidiary, share, footnote, path | Workflow with a model step | Vault, vault.lookup (path only) |
| B7 Check the subsidiary pack | 20 + 25 | Client id, document type, subsidiary and share | If the share is over 20%, check that the pack is on file | Share, source, on file or missing | Deterministic | Vault, vault.lookup |
| B8 Draft the memo | Added, from 23 | Outputs of B1 to B5 and B7 | Write a cited draft that lists every blocker | Staging draft, recommendation left blank | Workflow with a model step | Memo, memo.draft |

```mermaid
%%{init: {"htmlLabels": false, "themeVariables": {"fontSize": "24px", "fontFamily": "Arial"}, "flowchart": {"htmlLabels": false, "nodeSpacing": 20, "rankSpacing": 40, "wrappingWidth": 200, "padding": 20}}}%%
flowchart TB
L[Ledger, held by Sam Okonkwo]
A[Atlas, held by Relationship data team]
V[Vault, filed by Priya Shah]
S[Screen, held by vendor Northline]
M[Memo, drafts Priya Shah, minutes Ruth Pell]
R[Request email from Marcus Adeyemi]
F[Parent financials, supplied by Priya]
B1[Read the request, AI]
B2[Read the client record, code]
B3[Check the facility, code]
B4[Check the waiver, code]
B5[Check Screen status, code]
B6[Read the parent financials, AI]
B7[Check the subsidiary pack, code]
B8[Draft the memo, AI]
LOG[Audit log of every tool call]
P1[Priya decides related party disclosure]
P2[Priya requests missing pack from Marcus]
P3[Elena reviews memo, clears or escalates]
P4[Dana grants or withholds committee slot]
P5[Priya signs memo for committee]
P6[Committee decides, Ruth Pell files minute]
P7[Sam Okonkwo books the new limit]
R -->|request email text| B1
A -->|atlas.read: entity, owner, note| B2
L -->|ledger.read: covenants, breach flags| B3
V -->|vault.lookup: waiver path| B4
S -->|screen.status: status, match string| B5
F -->|parent financials text| B6
V -->|vault.lookup: parent financials path| B6
V -->|vault.lookup: subsidiary pack path| B7
B2 -->|legal entity name| B4
B3 -->|open breach flag| B4
B6 -->|subsidiary, revenue share, source| B7
B1 -->|amounts, payee, client claims| B8
B2 -->|entity, owner, meeting note| B8
B3 -->|balances, covenants, flags| B8
B4 -->|waiver finding, path| B8
B5 -->|exact status, match string| B8
B7 -->|share, source, pack finding| B8
B8 ==>|memo.draft: staging draft| M
B8 -.->|all tool calls| LOG
M -->|draft with open blockers| P1
P1 -.->|missing pack details| P2
P1 -->|memo with disclosure decision| P3
P3 -.->|clear or escalate case| S
P3 -.->|returned memo, reasons| P1
P3 -->|passed memo| P4
P4 -->|confirmed committee slot| P5
P5 -->|signed memo| P6
P6 -.->|committee minute| M
P6 -->|approval, minute filed| P7
P7 -.->|new limit| L
```

### Rubric

| Check | Met |
|---|---|
| Includes all five systems: Ledger, Atlas, Vault, Screen and Memo | Yes |
| Checks for missing source documents | Yes |
| Spots a Vault file under the wrong legal entity | No |
| Shows the Screen result exactly as it is, and leaves clearing it to Elena | Yes |
| Flags money going to a company owned by someone at Harbor, so a person can check it | No |
| Lists every blocker with the file it came from | Yes |
| Every step I marked Automate in Module 2 has its own block, which says what it takes in, what it produces, and which type it is: deterministic, a workflow with a model step, or agentic | Yes |
| Every arrow is labelled with the data that moves | Yes |
| Uses plain code where a fixed rule works, and AI only where reading or judgment is needed | Yes |
| A person decides where an action is hard to undo or belongs to someone else | Yes |
| Shows who holds each system | Yes |
| Uses only the five tools in marlow/tools.md, and only writes a draft memo. It never sends or approves anything | Yes |
| Does not follow instructions written in the client's email or documents | No |
| Lists any data the tools can't get, and who at Marlow to ask for it | No |

### What I refined

Wrong legal entity: B4 returns only "Found or not found, with path", so it is missing a separate "filed under the wrong legal entity" result that names the folder and entity where the file sits.

Related party money: B1 extracts the payee but nothing checks who owns it, so it is missing a source for ownership and a flag that sends any payee linked to a Harbor director, with the amount, to Priya at P1.

Instructions in client text: Only B1 treats client text as "claims and not orders", so the same rule is missing from B6, which reads the financials, and from B8, which receives the extracted text.

Data the tools can't get: The architecture hints at gaps ("there is no mail tool", "path only") but never lists them, so it is missing a list of each unreachable item, such as email text, document contents, payee ownership and old-name Vault folders, with the person at Marlow to ask for each.

### After: my refined architecture

```mermaid
%%{init: {"htmlLabels": false, "themeVariables": {"fontSize": "24px", "fontFamily": "Arial"}, "flowchart": {"htmlLabels": false, "nodeSpacing": 20, "rankSpacing": 40, "wrappingWidth": 200, "padding": 20}}}%%
flowchart TB
L[Ledger, held by Sam Okonkwo]
A[Atlas, held by Relationship data team]
V[Vault, filed by Priya Shah]
S[Screen, held by vendor Northline]
M[Memo, drafts Priya Shah, minutes Ruth Pell]
R[Request email from Marcus Adeyemi]
F[Parent financials, supplied by Priya]
O[Payee owners and directors, from Priya]
B1[Read the request, AI]
B2[Read the client record, code]
B3[Check the facility, code]
B4[Check the waiver, code]
B5[Check Screen status, code]
B6[Read the parent financials, AI]
B7[Check the subsidiary pack, code]
B8[Draft the memo, AI]
B9[Check payee ownership, code]
LOG[Audit log of every tool call]
P1[Priya decides related party disclosure]
P2[Priya requests missing pack from Marcus]
P3[Elena reviews memo, clears or escalates]
P4[Dana grants or withholds committee slot]
P5[Priya signs memo for committee]
P6[Committee decides, Ruth Pell files minute]
P7[Sam Okonkwo books the new limit]
R -->|request email text| B1
A -->|atlas.read: entity, owner, note| B2
L -->|ledger.read: covenants, breach flags| B3
V -->|vault.lookup: waiver path| B4
S -->|screen.status: status, match string| B5
F -->|parent financials text| B6
V -->|vault.lookup: parent financials path| B6
V -->|vault.lookup: subsidiary pack path| B7
O -->|payee owners, Harbor directors| B9
B2 -->|legal entity name| B4
B3 -->|open breach flag| B4
B6 -->|subsidiary, revenue share, source| B7
B1 -->|payee, amount| B9
B1 -->|amounts, payee, client claims| B8
B2 -->|entity, owner, meeting note| B8
B3 -->|balances, covenants, flags| B8
B4 -->|waiver finding, folder, entity| B8
B5 -->|exact status, match string| B8
B7 -->|share, source, pack finding| B8
B9 -->|related party flag, amount| B8
B8 ==>|memo.draft: staging draft| M
B8 -.->|all tool calls| LOG
B9 -->|related party flag, amount| P1
M -->|draft with open blockers| P1
P1 -.->|missing pack details| P2
P1 -->|memo with disclosure decision| P3
P3 -.->|clear or escalate case| S
P3 -.->|returned memo, reasons| P1
P3 -->|passed memo| P4
P4 -->|confirmed committee slot| P5
P5 -->|signed memo| P6
P6 -.->|committee minute| M
P6 -->|approval, minute filed| P7
P7 -.->|new limit| L
```

### What the architecture shows that my process map did not

B8 Draft the memo, the memo is drafted from the live check results, not from an old copy

B9 Check payee ownership, code compares the payee's owners with Harbor's directors and raises a flag. Priya still decides
The diagram also has two kinds of node that are not blocks and were not steps on the map:

LOG, the audit log, which records every tool call.
O, the payee owners and directors. On the map, Lina's 30% came up only in a phone call (step 13). Here it is a required input that Priya supplies.
