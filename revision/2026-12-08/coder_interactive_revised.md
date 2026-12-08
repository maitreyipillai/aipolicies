# Interactive coding mode, REVISED run (Claude Code session, subscription)

You are the coder in this session. Do not call the Anthropic API or use an API
key. Output is a first pass for audit, not a reproducible run.

## Read first, once per session
1. revision/2026-12-08/codebook_detailed_revised.md (v2.0.2): use it for theme
   scope, boundaries, anchors, the 0-3 scale, the Score-3 Evidence Test, the
   Theme 4 rules (unit-bound scoring, removal rule) and the RR definition
   (section 3.1). Ignore its binding_status, score3_evidence, flag, derived
   label, provenance, study-measure (4.4) and JSON-schema sections. The script
   computes everything derived.
2. data/benchmarks/gold_standard_v2_30_benchmarks.json: calibration for the six
   scores only. Benchmarks 25-30 are synthetic anchors.
3. prompts/coder_v1.md: use the decision procedure and boundaries only. Ignore
   its JSON output instructions and placeholders.
4. data/corpus_manifest.csv for country and document metadata.

## Input
data/units/{doc_id}.jsonl, one unit per line, with fields unit_seq, unit_id,
page_start, page_end, section_path, word_count and text. Code only the
documents named in the session; if told to code every PDF, work through them one
at a time. If a document has no units file, prepare it as described under
"Preparing documents" in CLAUDE_revised.md, then code it.

## What to code, per unit
- summary: one line on what the paragraph is doing.
- T1..T6: independent integers 0-3 per the codebook. Pay particular attention
  to T4 = 1 vs 2: 2 needs a concrete safeguard (specific programme, target
  group, technical measure, oversight body, or statutory reference) inside this
  unit. General or aspirational rights language is 1. An institutional testing
  toolkit such as AI Verify is 2; a passing general mention of a framework is 1.
  Score T4 only on what this unit itself contains. A unit that removes or
  weakens a protection does not score T4 for the protection it removes.
- RR: 1 only if T4 = 0 and the unit (a) names an existing rights protection or
  oversight mechanism, (b) states an intent to repeal, eliminate, weaken or
  exempt it, and (c) attributes the action to the government (codebook section
  3.1). Omission, silence on rights, and general deregulation that names no
  protection are 0. RR can never be 1 when T4 > 0.
- dual_use_note: ambiguous terms (security, safety, resilience, data sharing,
  monitoring) with the tie-breaker applied, or "None".
- confidence: 1 = low (polysemic ambiguity, buzzwords, conflicting mandates, an
  unresolved boundary); 2 = moderate (one judgment call, e.g. T4 1 vs 2);
  3 = high (scores follow directly from the text).
- rationale: why that confidence.
- notes: a justification for every theme scored 1 or higher, quoting the text.
  None needed for 0s.

Do NOT code CEP, CSA, Mandate Status, Review Flag, binding status or any flag
other than RR.

## Output
Append one row per unit to data/coded_revised/{doc_id}.csv immediately after
scoring it, with this header:
country,doc_id,page,unit_seq,unit_id,summary,T1,T2,T3,T4,T5,T6,RR,dual_use_note,confidence,rationale,notes
- page = page_start. country = jurisdiction from the manifest.
- Write rows with Python's csv module (UTF-8, QUOTE_ALL). Never assemble CSV by
  hand.

## Procedure
- Score each unit independently; earlier units must not influence later ones.
- Batches of 20 units; after each batch report done, remaining, and how many
  have RR = 1 or confidence 1, then continue.
- To resume, read the CSV and skip any unit_seq already present.
- Never edit the codebook, benchmarks, existing units or existing outputs. Write
  only to data/coded_revised/, plus the files created under "Preparing documents".
