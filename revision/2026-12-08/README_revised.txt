REVISION 2026-12-08: START HERE

Use the files in this folder for the full coding run. If they disagree with
files elsewhere in the repo, use these.

Files (all in revision/2026-12-08/):
- CLAUDE_revised.md             instructions for the coding session
                                (use instead of the root CLAUDE.md)
- coder_interactive_revised.md  input and output format
                                (use instead of prompts/coder_interactive.md)
- codebook_detailed_revised.md  codebook v2.0.2
                                (use instead of codebook/codebook_detailed.md)
- METHODS_LOG_revised.txt       run history, models and prompts
- README_revised.txt            this file

Output goes to data/coded_revised/ (not data/coded_interactive/).

What changed in the codebook (v2.0.1 to v2.0.2):
- New RR flag for rights rollback (section 3.1). RR = 1 only when T4 = 0.
- Theme 4: score only what the unit itself contains; a unit that removes a
  protection does not score T4 for it.
- Worked examples added for Themes 4 and 5.
- New section 4.4 listing the study measures computed in R (documentation only).
- Scores, anchors, the Score-3 Evidence Test, binding_status and segmentation
  are unchanged.

What changed in the coding instructions:
- Output folder is data/coded_revised/.
- binding_status is not coded in this interactive run (the API run produces it).
- AI Verify-type testing toolkits score T4 = 2.
- Do not code OECD database pages or other non-strategy pages.

Suggested prompt: "Follow revision/2026-12-08/CLAUDE_revised.md and
revision/2026-12-08/coder_interactive_revised.md. The codebook is
revision/2026-12-08/codebook_detailed_revised.md. Code every PDF in
Policy Documents/ that is not yet in data/coded_revised/, preparing documents
first as CLAUDE_revised.md says. Write output to data/coded_revised/."

Deliberately not changed: prompts/coder_v1.md and prompts/output_schema.json
(used by the API run; R/03_evaluate.R expects these names). Before the API
run: add RR to the schema and "Rights Rollback" to flag_reason, add an RR step
to coder_v1.md, and bump its versions. The ingest script reads
data/coded_interactive/; point it at data/coded_revised/ or copy the files.
