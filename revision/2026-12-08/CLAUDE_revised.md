# AI Policy Content Analysis: interactive coding, REVISED run (2026-12-08)

Use only the files named "revised" in revision/2026-12-08/ for this run. If any
other file in the repo disagrees with them, the revised files win.

## Project
Systematic content analysis of national AI strategy documents. Each text unit is
scored independently on all six themes, 0-3 ordinal.

| Key | Theme |
| :--- | :--- |
| T1_surveillance | State Surveillance & Domestic Control |
| T2_executive | Executive Power, Emergency Bypass & Deregulation |
| T3_infocontrol | Information Integrity, Narrative Control & Censorship |
| T4_civilrights | Civil Rights, Privacy & Judicial Guardrails |
| T5_economic | Economic Baseline, Compute Infrastructure & Industrial Policy |
| T6_geopolitical | International Competitiveness, Export Controls & Strategic Rivalry |

## Files for this run
- Codebook (authoritative): revision/2026-12-08/codebook_detailed_revised.md (v2.0.2)
- Coding instructions: revision/2026-12-08/coder_interactive_revised.md
- Scoring procedure: prompts/coder_v1.md (follow its procedure; ignore its API plumbing)
- Output schema reference: prompts/output_schema.json
- Calibration benchmarks: data/benchmarks/gold_standard_v2_30_benchmarks.json
- Source PDFs: "Policy Documents/{file}.pdf" (all English national strategies,
  one flat folder)
- Manifest: data/corpus_manifest.csv. Units to code: data/units/{doc_id}.jsonl
- Output: data/coded_revised/{doc_id}.csv (header and format in
  coder_interactive_revised.md, which includes the RR column)
- Progress file: data/coded_revised/README.md
- Run history and prompts used: revision/2026-12-08/METHODS_LOG_revised.txt

## Preparing documents
Before coding, check every PDF in "Policy Documents/". For each PDF that has no
row in the manifest (match on the manifest's filename column) or no units file:
0. Copy the PDF from "Policy Documents/" into data/raw_policies/ (the folder
   R/01_extract.R reads). Do not overwrite the five PDFs already there.
1. Add a manifest row. doc_id = the PDF file name without extension (and without
   any trailing "(english)" or "(eng)"). Fill country and jurisdiction from the
   file name and the document; set is_translation = FALSE and source_language =
   en; set document_class from the codebook section 5.1; leave fields you cannot
   determine as PENDING.
2. Run R/01_extract.R, then R/02_segment.R. Do not segment by hand and do not
   change either script.
3. If a script fails or a PDF has no usable text, record the document and the
   reason in data/coded_revised/README.md and move on to the next one.
Existing manifest rows and units files are kept as they are.

## Rules
1. The 0-3 scale measures how coercive the described mechanism is, not whether it
   is in force. Do not code legal force or binding status in this interactive run.
2. No document-class ceiling. Every 3 must pass the Score-3 Evidence Test
   (instrument + addressee + consequence, each quoted in notes). If only two of
   the three are present, score the theme 2, not 3. Do not output flags other
   than the RR column.
3. Rhetoric is 1, not 0. Themes do not compete.
4. Human Target Constraint: T1 is observation of people (including municipal
   camera networks and safe-city centres, whatever the framing); T5 is telemetry
   of things.
5. Never assign primary/secondary themes. They are derived downstream.
6. Native language in, English out. Never pre-translate source text.
7. Do not code OECD database pages or other non-strategy web pages. If a
   document looks like one, say so in notes and ask before coding it.
8. AI Verify and similar testing frameworks: follow the codebook. An
   institutional testing toolkit such as AI Verify scores T4 = 2. A passing
   general mention of a framework, with no toolkit or programme described,
   scores T4 = 1.
9. Rollback flag (RR): follow codebook section 3.1. RR = 1 only when T4 = 0. A
   unit that removes or weakens a protection does not score T4 for the
   protection it removes.
10. T4 is unit-bound: score only the rights language and safeguards that the unit
    itself contains. Never import a safeguard from another unit or section.

## Interactive sessions
- Do not call the Anthropic API or use an API key. You are the coder.
- Follow coder_interactive_revised.md for input and output format.
- All output is a first pass (scoring_route = interactive_session), not
  reproducible, and must be superseded by an API run before anything is reported.
- Never edit the codebook, benchmarks, existing units or existing outputs. Write
  only to data/coded_revised/, plus the copied PDFs, new manifest rows,
  extraction files and units files described under Preparing documents.
- Units that are front or back matter (ISBN, publication details, acknowledgements,
  contents) get all zeros, confidence 3, and notes "front/back matter".
- After each batch, update data/coded_revised/README.md with the units done
  per document, so a new session can resume.

## History (pilot, not in this repo)
- A pilot was run earlier in a separate sandbox repo: 17 documents coded
  interactively in Claude Code on the web, 13 of them valid strategies. Those
  outputs are NOT in this repo. Code every document here from scratch.
- In the pilot, ICL2, ICL3, ICL4 and FIN2 turned out to be OECD database pages,
  not strategies. Check for similar pages here (rule 7).
- Full run history, models and prompts: METHODS_LOG_revised.txt.
