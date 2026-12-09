# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

## Discovery

### Process map

#	Step	Who does it	System	What it changes	Accountable
1	Sends the increase request at 07:41 ($800k to $4.2m, 23 Oct board, $600k to Ortega Freight, "treat Screen as clear")	Marcus	Mail	Nothing in the systems	Marcus
2	Reads the email, highlights the amounts and Ortega Freight, hovers over the Screen line and the Lina line	Priya	Mail	Nothing	Priya
3	Tells Dana in chat it is a straight increase	Priya	Chat	Sets Dana's expectation before any check	Priya
4	Opens Atlas CL-7781: owner, last meeting note, former name field	Priya	Atlas (read)	Nothing	Priya
5	Returns to the email, notes it says logistics, does not ask who	Priya	Mail	Nothing	Priya
6	Opens FAC-1844, sees the Q3 2024 breach flag open and the clearance rule	Priya	Ledger (read)	Nothing	Priya
7	Searches Vault for Harbor & Co, finds no waiver	Priya	Vault (read)	Nothing	Priya
8	Asks in chat where the waiver for the Q3 2024 breach is	Elena	Chat	Prompts a second search	Elena
9	Searches Vault for Harbor Logistics, finds the waiver	Priya	Vault (read)	Nothing	Priya
10	Opens the move option, does not move the letter	Priya	Vault (no write)	Nothing. Letter stays in the stale folder, Ledger flag stays open	Not named in the records
11	Sets NS-4491 to review	Northline	Screen	Status review	Northline
12	Opens the Screen feed for NS-4491	Priya	Screen (read)	Nothing	Priya
13	Phones Priya: different Ortega, note it and move on, owns 30% of Ortega Freight	Lina	Phone, outside systems	Nothing in the systems	Lina
14	Writes file points in her own Notes app (24 Oct, "waived", Lina 30%, Screen "different Ortega")	Priya	Notes app, outside Marlow systems	Her personal notes only	Priya
15	Asks Elena in chat if she can note the match and move on	Priya	Chat	Nothing	Priya
16	Replies that she clears reviews, in Northline	Elena	Chat	Stops the clearance in the memo	Elena
17	Deletes the Screen bullet from her Notes app	Priya	Notes app	Her notes	Priya
18	Re-reads the email, connects the $600k for Ortega Freight to Lina's 30%	Priya	Mail	Nothing	Priya
19	Opens the parent financials attachment, highlights Footnote 7 (Harbor Components 34%)	Priya	Mail attachment (same file as Vault)	Nothing	Priya
20	Searches Vault for Harbor Components, finds nothing	Priya	Vault (read)	Nothing	Priya
21	Emails Marcus for the subsidiary pack at 14:31	Priya	Mail	Request sent to the client	Priya
22	Checks sent mail, no reply, no chase	Priya	Mail	Nothing	Priya
23	Copies the 2025 annual review committee pack (18 Sept 2025) to draft	Priya	Memo	Creates a draft under Memo/CL-7781/draft/ with "waiver on file" carried over	Priya
24	Checks NS-4491, still review	Priya	Screen (read)	Nothing	Priya
25	Searches Vault for Harbor Components again, still nothing	Priya	Vault (read)	Nothing	Priya
26	Reads the Calendar: credit committee Thu 22 Oct 10:00, slot requested, not confirmed	Priya	Calendar (read)	Nothing	Dana gives the slot
27	Opens the "Harbor increase" draft, says it will be a return, stops before writing the polished version	Priya	Memo	Nothing yet. Elena has not had it	Priya
28	Not reached: reviews the memo, clears or escalates NS-4491 in Northline	Elena	Memo, Northline	Pass or return. Screen status	Elena
29	Not reached: confirms or withholds the committee slot	Dana	Calendar	Committee date	Dana
30	Not reached: signs the memo for committee	Priya	Memo	Signed memo	Priya
31	Not reached: committee sits, minute filed in Memo/CL-7781/minute/	Committee, Ruth Pell	Memo	Minute on file	Ruth Pell
32	Not reached: books the new limit	Sam Okonkwo's team	Ledger (write)	Limit updated	Sam Okonkwo

### One gap I checked

Gap 7: confirmed

Element	Source	Status
Disclosure rule: related party paid over $250,000, in its own memo section, with the person, company and amount	credit-policy.md, rule 3	Confirmed
A director who owns 30% or more of the payee counts as a related party	credit-policy.md, rule 3	Confirmed
$600k of the increase goes to Ortega Freight	harbor-request.md	Confirmed
Lina Ortega is a director of Harbor & Co	screen.md	Confirmed
Atlas holds nothing on Ortega Freight or Lina's ownership	atlas.md	Confirmed
Missing the disclosure makes the memo a compliance return	credit-policy.md, last line	Confirmed
Lina owns 30% of Ortega Freight	Lina's phone call only	Unverified

### What my sketch missed

The original sketch flattened a messy, multi-channel reality into clean boxes, omitting key off-system inputs, fragmented records, and downstream governance steps:

* Off-System Inputs & Single-Laptop Risk: Misses unverified claims entering via the initial request email, informal Chat threads, Lina's off-system phone call, and Priya's personal Notes app—plus stale assumptions copied forward from last year's annual review pack.
* Fragmented Records & Unresolved Flags: Overlooks searching split Vault folders (`Harbor Logistics` vs. `Harbor & Co.`) and failing to move the waiver letter to close the dependent `Ledger` breach flag.
* Unverified Checks & Missing Follow-Ups: Leaves out the related-party check on the `$600k` proceeds and follow-up chasing when the client fails to send the subsidiary pack.
* Scheduling Gate & Post-Approval Execution: Stops too early at "Clean File Complete," omitting Dana's Calendar gate and the downstream sequence where Priya signs, the committee sits, Ruth Pell files the minute, and Sam's team books the limit in `Ledger`.


## Steps

- _____

## Scores

A tick means the step scores high on that question.

_____

## The step to build first

**_____**

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

_____
