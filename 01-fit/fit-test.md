# Fit test

> Module 1 · Choose the Right Client and Pitch the Plan

Your company has one forward-deployed engineer free for the rest of 2026. Marlow and Halden Health have both asked. Score both, then recommend one.

## Six questions

For each client, yes, no or can’t tell, then one line on why.

1. **Unknown.** Is the workflow still unknown enough that someone has to work inside it to learn how it runs?
   - Marlow: No: Known workflow, bounded defects: Volume (118 files), rework rate (2.3x), and the four compliance rejection reasons are already quantified. Rather than open-ended workflow discovery, Marlow only needs targeted root-cause analysis on those four failure modes.
   - Halden: Yes: Undocumented & fragmented workflow: Zero written SOPs and hospital-by-hospital variation across referrals, scheduling, and prior auth mean the baseline process is a black box. Embedded shadowing is mandatory before engineering can begin.
2. **Worth it.** Is the value large enough to pay for an embedded engineer? A slogan is not a value.
   - Marlow: Yes: Quantified value & commercial trigger: Replaces slogans with hard operational targets (reducing median cycle time from 11 days to ≤5 days and eliminating 4 recurring compliance return reasons across 15 consecutive files) that directly unlock a sponsor-funded pilot.
   - Halden: No: Slogan without a business case: "AI across patient access" is an unquantified aspiration. While a 30% call drop rate signals pain, the client has defined no target outcome or economic value—asking engineers to invent the business case rather than deliver against a funded ROI threshold.
3. **An owner.** Will someone inside the business own the result after you leave? Name them. The person who uses it is a different role.
   - Marlow: Yes: True outcome ownership & clean handoff: Separates governance (Operations Lead as named owner) from day-to-day execution (two analysts), with concrete exit criteria (a 4-page runbook and independent file execution without the FDE).
   - Halden: No: Orphaned post-handoff: The only named contact (Director of Patient Access) is framed as a day-to-day operator rather than an enduring outcome owner—and retires on January 15, 2027 (two weeks after the half ends) with no successor named.
4. **A way home.** Is what you learn on this engagement allowed to change the core product?
   - Marlow: Yes: Contracted productization path: The platform team has agreed in writing to review any recurring pattern across multiple files, ensuring field learnings directly inform reusable core product improvements rather than dead-end custom code.
   - Halden: No: Reusable scope unfunded: The only broadly reusable asset (the patient record connector) is unfunded for the current half. Committing an engineer now forces bespoke, non-transferable work across unstandardized hospital workflows with no path back to the core product.
5. **An end.** Does the engagement have a fixed end date? Give the date.
   - Marlow: Yes: Fixed end date: 18 December 2026. Strictly time-boxed (12 Oct – 18 Dec 2026, checkpoint 20 Nov) with a hard roll-off ("the embedded person is gone"). Uses 1 engineer and finishes cleanly inside the H2 2026 cutoff (31 December 2026).
   - Halden: No: No fixed end date (lists 31 March 2027 with an option to extend). Fails the fixed-date gate due to the extension clause, violates the 31 December 2026 half-year cutoff by running through Q1 2027, and demands 2 engineers when only 1 is available.
6. **Alignment.** Does the client fit your company's values and priorities? FDE time is limited.
   - Marlow: Yes: Full strategic and operational fit: Commercial banking matches Kestrel's regulated target market with strong reference-customer potential, and the engagement uses 1 FDE finishing inside the half (18 Dec 2026).
   - Halden: No: Fails resource and boundary rules despite sector fit: Although healthcare is a priority vertical, requesting 2 engineers running into 2027 directly breaches Kestrel's 1-engineer capacity limit and 31 December 2026 hard stop.

## One more question

**Building blocks.** Does the platform team already have the pieces this client needs, or would you build them first?
- Marlow: Yes: Building blocks ready: Pilot tools already exist, allowing the single FDE to focus directly on the compliance workflow and finish inside the half (18 December 2026) without waiting on platform builds.
- Halden: No: Critical prerequisite missing: No connector exists for their patient record system, and the ~10-week build required before any workflow can run guarantees spillover past the 31 December 2026 half-year cutoff.

## Recommendation

We recommend assigning Kestrel’s single free engineer to Marlow through 18 December 2026 and deferring Halden Health because Marlow is a turnkey, high-leverage commercial banking engagement that fits Kestrel's exact capacity and half-year rules, whereas Halden Health violates headcount and timeline limits and lacks the prerequisites required for a successful deployment this half.
