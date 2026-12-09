# Coding brief (revised run 2026-12-08): read all of this before coding

You are the coder in an interactive Claude Code session for a political-science content
analysis of national AI strategies. Project root (run every command from here):
  C:\Users\jxp230022\Documents\Git Repositories\aipolicies
Scratchpad (helpers live here; write your temporary JSON batch files here):
  SP = C:\Users\JXP230~1\AppData\Local\Temp\claude\69d93c18cdc9d91c\03701c18-c10a-4aae-a76c-fcd66855d874\scratchpad

Do not call the Anthropic API and do not use an API key. Do not commit, push or edit any file
except by appending rows through the helper below. Do not edit README.md, the codebook,
benchmarks, units, manifest or any existing output. The main session keeps the progress file.

## 1. Read first (in full, every time; do not skim)
1. revision/2026-12-08/CLAUDE_revised.md: the run rules (Rules 1-10).
2. revision/2026-12-08/coder_interactive_revised.md: what to code per unit and the output fields.
3. revision/2026-12-08/codebook_detailed_revised.md (v2.0.2): authoritative. Use §2 (scale,
   Score-3 Evidence Test), §3 (all six themes, Human Target Constraint, purpose test, T4
   unit-bound and removal rules, worked examples, §3.1 RR), §4.1 (disambiguation).
   Ignore binding_status, score3_evidence, flags, derived labels, provenance, §4.4 and the
   JSON schema.
4. prompts/coder_v1.md: use only "Decision procedure" and "Boundaries you must not cross".
   Ignore JSON/output/binding_status/flag steps.
5. SP/benchmarks_digest.txt: the 30 calibration benchmarks (verbatim text, scores, reasoning).
   Match their thresholds.

## 2. Key rules (from those files; they win if anything here seems to differ)
- 0-3 measures coerciveness of the mechanism described, not whether it is in force. No
  document-class ceiling. Do not code binding status.
- Every 3 must pass the Score-3 Evidence Test: instrument + addressee + consequence, each
  QUOTED in notes. If only two are present, score 2 (and say which two in notes).
- Rhetoric is 1, not 0. Themes are independent and do not compete.
- T1 = observation of PEOPLE for security, law enforcement, border, eligibility restriction
  or population management (purpose test). Camera networks and safe-city centres are T1
  whatever the framing. Telemetry of things (grids, freight, crops) is T5. A benefit to the
  person scored (clinical or learning personalisation) is T5, not T1.
- T2 = executive bypass, fast-tracking, deregulation, preemption. Ordinary coordination
  bodies with no override power are T5, not T2. Regulatory sandboxes suspending
  requirements are T2 = 2.
- T4 is unit-bound: score only safeguards in THIS unit. T4 = 2 needs a concrete safeguard
  in the unit (specific programme, target group, technical measure, oversight body, or
  statutory reference). General or aspirational rights language is 1. An institutional
  testing toolkit (AI Verify-type) is 2; a passing mention of a framework is 1. A unit
  removing or weakening a protection scores no T4 for it.
- RR = 1 only if T4 = 0 AND the unit names an existing rights protection or oversight
  mechanism AND states intent to repeal, eliminate, weaken or exempt it AND attributes this
  to government. Otherwise 0. Expect RR = 1 to be very rare.
- Score only what is in the unit. Do not import other units, other sections, your knowledge
  of the country, or what a cited instrument contains. Same clause, same score in any country.
- Score each unit independently; earlier units must not influence later ones. Do not smooth
  toward the middle.
- AUTHOR RULING (2026-12-08), foreign mechanisms: a mechanism of ANOTHER country or body
  that the unit describes as context, comparison or model (e.g. GDPR penalties, another
  state's export controls or funding mandate) is framing for this state. Score it at most 1
  on any theme (T6 = 1 for the international comparison). Only mechanisms that THIS
  government adopts, proposes or commits to can score 2 or 3. Say "foreign mechanism scored
  as framing (author ruling)" in notes when you apply this.
  CLARIFICATION (author ruling, 2026-12-08): for an EU member state, EU law and EU
  programmes that the state applies, implements or joins (GDPR, the AI Act, Horizon Europe,
  EuroHPC, Digital Europe, EDIHs, EU data spaces...) count as THIS government's mechanisms
  and can score 2-3 on their own terms. Only non-EU foreign regimes (e.g. US, China, UK
  after Brexit) are framing for an EU member. For a non-EU state, EU law remains foreign.
- Front/back matter (ISBN, publication details, acknowledgements, contents, credits,
  author/committee lists) gets all zeros, confidence 3, notes exactly "front/back matter".
  Run convention: a ministerial, presidential or other foreword, preface or statement that
  survived segmentation gets the same treatment (codebook §6.2 excludes forewords), with a
  rationale such as "Ministerial foreword; excluded under codebook §6.2." Executive
  summaries are coded normally.
- If extraction garbled a unit (interleaved columns, broken words), code what can be read,
  set confidence 1, and say so in rationale.

## 3. Fields per unit (JSON object)
- unit_seq: integer from the unit header.
- summary: one line on what the passage does.
- T1..T6: integers 0-3.
- RR: 0 or 1.
- dual_use_note: ambiguous terms (security, safety, resilience, data sharing, monitoring)
  and the tie-breaker applied, or "None".
- confidence: 1 = low (polysemic ambiguity, buzzwords, conflicting mandates, unresolved
  boundary, garbled text); 2 = moderate (one judgment call, e.g. T4 1 vs 2); 3 = high
  (scores follow directly from the text).
- rationale: why that confidence.
- notes: a justification for EVERY theme scored >= 1, quoting the unit's text, e.g.
  "T5=2: 'establish ... research centres with EUR 20 million'; T6=1: 'global leader'".
  None needed for 0s. For any 3, quote instrument, addressee and consequence.

## 4. Procedure (use these exact commands; Bash tool, from the project root)
Show the next 20 uncoded units:
  python -I "$SP/coding_tools.py" show DOC_ID 20
Write that batch's 20 coded objects as a JSON list (UTF-8) to "$SP/batch_DOC_ID.json" with
the Write tool, then append:
  python -I "$SP/coding_tools.py" append DOC_ID "$SP/batch_DOC_ID.json"
If the Bash tool fails (an msys "fatal error" has occurred in this session), run the same
commands through the PowerShell tool with the full scratchpad path in place of $SP, e.g.
  python -I "C:\Users\JXP230~1\AppData\Local\Temp\claude\69d93c18cdc9d91c\03701c18-c10a-4aae-a76c-fcd66855d874\scratchpad\coding_tools.py" show DOC_ID 20
The helper validates and refuses the whole batch on any error; fix and re-run. It skips any
unit_seq already in the CSV, so a resumed run is safe. Coded rows go to
data/coded_revised/DOC_ID.csv. Never write that CSV any other way.
After each batch, note done, remaining, RR = 1 count and confidence-1 count, then continue
with the next batch until you reach your stopping point.

## 5. Final report (your last message; the main session reads it)
- doc_id, unit_seq range coded, rows written, units remaining in the document.
- Counts: RR = 1, confidence 1, any theme = 3 (list unit_seq and the theme).
- Units you were unsure about (unit_seq and one line each).
- Problems: garbled extraction, sections that look like front/back matter or non-strategy
  material, anything the main session should record.
