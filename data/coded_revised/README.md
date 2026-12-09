# data/coded_revised: progress file (revised run, 2026-12-08)

All output here is a **first pass** (`scoring_route = interactive_session`). It is not
reproducible and must be superseded by an API run before anything is reported.

## Run details
- Instructions: revision/2026-12-08/CLAUDE_revised.md, coder_interactive_revised.md;
  codebook revision/2026-12-08/codebook_detailed_revised.md (v2.0.2).
- Tool: Claude Code CLI (Windows), interactive session, subscription; no API key used.
- Model: Claude Opus 5.5 (`claude-opus-5-5`). Each document is coded by a fresh coding
  subagent (same model, same session), one document at a time. Each subagent reads the
  codebook, coder_v1.md procedure and benchmarks before coding. The main session prepares
  documents, checks each CSV and keeps this file.
- Rows are written with Python's csv module (UTF-8, QUOTE_ALL) through a validating append
  helper. It checks: scores 0-3, RR in {0,1}, RR = 1 only when T4 = 0, confidence 1-3,
  notes present when any theme >= 1. It fills country, doc_id, page and unit_id from the
  manifest and units file.
- Order: manifest order (data/corpus_manifest.csv).
- Concurrency: the first document (USA_AIAP_2025) was started alone. From then on, by author
  instruction (2026-12-08), up to 5 documents were coded concurrently, overriding the
  "one at a time" line in coder_interactive_revised.md. Each document is coded start to
  finish by a single subagent writing only its own CSV, and units within a document are
  still coded in order in batches of 20.

## Author rulings during this run
- 2026-12-08, foreign mechanisms: a mechanism of another country or body that a unit
  describes as context, comparison or model is framing for this state. It scores at most 1
  on any theme (T6 = 1 for the comparison). Only mechanisms this government adopts, proposes
  or commits to can score 2 or 3; coders write "foreign mechanism scored as framing (author
  ruling)" in notes. In force for all units written after the ruling. Documents finished
  before it (USA_AIAP_2025, SGP_NAIS2_2023, SGP_NAIS_2019, AUS1, DEU_AISTRAT_2018,
  AUSTRIA2, IND_NAIS_2018) were not re-coded. IND_NAIS_2018 unit 139 (GDPR, T4 = 2) exceeds
  the cap of 1 and needs re-scoring in the superseding run. Running coders were told to
  list any already-written units the ruling would have changed.
- 2026-12-08, clarification for EU members: EU law and EU programmes that an EU member state
  applies, implements or joins (GDPR, AI Act, Horizon Europe, EuroHPC, Digital Europe,
  EDIHs, data spaces) count as that government's own mechanisms and can score 2-3. Only
  non-EU foreign regimes are framing for an EU member. For non-EU states, EU law stays
  foreign. Issued after AUSTRIA1 and Bulgaria1 were finished. Both coders had capped EU
  instruments as foreign (AUSTRIA1 unit 84: T4 2 -> 1; Bulgaria1 units 61-89 where the
  note "foreign mechanism scored as framing" appears, i.e. 70, 73, 81, 84). Those units
  should be re-scored under the clarification in the superseding run.

## Coding conventions applied in this run
- Front/back matter (ISBN, publication details, acknowledgements, contents) gets all zeros,
  confidence 3, notes "front/back matter" (CLAUDE_revised.md).
- Ministerial, presidential or other forewords, prefaces and statements that survived
  segmentation get the same treatment, because codebook §6.2 and METHODS_LOG §11 exclude
  forewords. The rationale names the foreword. (Run convention, not an author ruling;
  review if needed.)

## Document preparation (2026-12-08)
- 65 PDFs in Policy Documents/. Five already had manifest rows and units (US1, GER1, IND1,
  SING1, SING2) and were kept as they are. The other 60 were copied into data/raw_policies/
  and given manifest rows. R/01_extract.R and R/02_segment.R were run unchanged. The five
  existing extraction and units files were byte-identical afterwards.
- **SPAIN1 (SPAIN1(english).pdf): not coded, segmentation failed.** R/02_segment.R stops
  with "replacement has 1 row, data has 0": the 2-page document has no dropped lines, and
  `dropped$doc_id <- doc_id` fails on a zero-row frame. To move on without changing the
  script, its functions were sourced unchanged and the main() loop was re-run with a
  per-document tryCatch. SPAIN1 has no units file. It is a 2-page summary of SPAIN2, which
  is coded.
- **Prepared, not coded: non-strategy documents (rule 7, author decision 2026-12-08):**
  Czech3 (CzechTrade promotional brochure), HUN1 (slide presentation to the OECD about the
  strategy), KEN2 (Kenya AI strategy implementation roadmap of unclear authorship, reads
  like a vendor white paper), THAI2 and THAI3 (slide presentations on Thailand's NAIS).
- **Version mismatch to review:** Policy Documents/GER1.pdf and Policy Documents/SING2.pdf
  are different files (different SHA-256 and size) from data/raw_policies/GER1.pdf and
  SING2.pdf, which the existing manifest rows and units come from. As instructed, the
  existing rows and units were kept, so DEU_AISTRAT_2018 and SGP_NAIS2_2023 are coded from
  the older versions.
- Manifest: is_translation = FALSE and source_language = en for all new rows, as
  instructed. Several are, by their own description, translations: VIET1 ("English
  translation"), UZB1 ("Unofficial translation"), and the files named "(english)" or
  "(eng)". CostaRica1large's cover is in Spanish. Unknown years and issuers are PENDING.
  The manifest's `year` column is now quoted in all rows because it contains PENDING;
  values are unchanged.
- Side effects of running the scripts: logs/extraction_log.csv, logs/segmentation_log.csv
  and logs/segmentation_summary.csv were regenerated (now covering all documents).
  data/extracted/ gained the new documents' files.

## Review items for the author (reported by the coders)

### Cross-cutting
- Benchmark overlap: some corpus units match benchmark texts verbatim (USA, IND, SGP, DEU
  documents) and were scored to match the benchmarks. Agreement on those units is not
  independent evidence.
- T6 for EU-target framing: AUSTRIA2's coder scored T6 = 1 wherever a unit frames itself
  against an EU Digital Decade target or EU average, reading it as "international soft
  alignment" (codebook §2, score 1). This puts T6 = 1 in 21 of 22 units. Other EU
  documents' coders may read EU framing differently; check consistency across EU members
  before analysis.
- EEA / non-EU European states (no direct author ruling): NOR1 and SWZ1 were coded as
  non-EU, so EU law is framing, except where the unit states the state's own participation
  or commitment (Horizon Europe, EuroHPC, DIHs...), scored on its own terms under the first
  ruling. Confirm this reading.
- T6 for EU-programme participation by EU members: several coders (SWE1, Malta1, SLV1,
  Portugal1) gave T6 = 2 for EuroHPC / Digital Europe participation, by analogy with
  benchmark 17, even though the EU ruling makes these the state's own mechanisms. Decide
  whether EU-programme participation is also cross-border T6.
- Sandbox anchor (benchmark 11) applied to bare mentions: many documents score T2 = 2 on a
  passing "regulatory sandbox" mention with no suspended requirement stated (most visibly
  ZIM1, 9 units; also LES1, KOR1, Poland1, MAURITIUS2). This lifts T2 in documents that
  repeat the word.
- Permissive vs strict Evidence Test: the T4 = 3s in LES1 65, 67 and SPAIN2 75 rest on an
  addressee named only through the systems ("high-risk systems"). A strict reading drops
  them to 2. Run total: 19 theme-3 scores across 9 documents.
- Possible rollbacks scored RR = 0 (no explicit intent to weaken): Greece1large 61, 79;
  KOR1 99; NZ1 10; MAURITIUS2 113; SWE1 3; UK1 37, 67-69; Malta1 81 (the closest: becomes
  RR = 1 if the IDPC guidance is not a safeguard); ZIM1 10. RR = 1 occurs nowhere in the run.
- Possible exclusions the author may want: appendices benchmarking other countries (MAUN1
  56-73, MAURITIUS2 11-17, 24), stakeholder directories (SLV1 122-128), methodology units
  (NIG1 88, 89, 92; KEN1 17-19), process timelines (Portugal1 1-3), duplicated tables (NIG1
  4-5 = 46-47; LES1 83-87 repeats 24-28; KOR1 and MAL2 annexes), unsigned preambles and
  conclusions (Romania1 1, UAE1 39).

### USA_AIAP_2025
- unit_seq 5: RR conflict. Its text contains the codebook §3.1 RR = 1 example ("revise the
  NIST AI RMF to eliminate references to misinformation, DEI, and climate"). Benchmark #19
  scores the same unit T4 = 1 for its free-speech wording, and RR cannot be 1 when T4 > 0.
  Coded as the benchmark (T4 = 1, RR = 0, confidence 1). If the free-speech wording is not a
  T4 protection, the unit becomes T4 = 0, RR = 1. Needs an author decision.
- unit_seq 19-20: exempt or reduce named environmental review (NEPA Categorical Exclusions;
  CAA/CWA/CERCLA). Coded RR = 0 on the reading that environmental review is not a T4
  protection. It could be read as an "oversight mechanism" under §3.1.
- unit_seq 1: presidential epigraph, coded as front/back matter. Units 2-3 (Introduction
  signed by Kratsios and Sacks) were coded normally.
- Extraction: some bullets cut off mid-sentence at unit ends (4, 5, 12, 18, 19, 20). One
  bullet appears in both units 35 and 36.

### SGP_NAIS2_2023
- unit_seq 40: AI Verify scored T4 = 2 under revised rule 8, while benchmark #11 (the same
  text) has T4 = 1. The revised rule was followed because the revised files win, so the
  benchmark disagrees with the rule; consider updating benchmark #11 before the API run.
  Units 3 and 39 were also scored T4 = 2 for AI Verify.
- unit_seq 34-35: PET regulatory sandboxes scored T2 = 2 following benchmark #11. Unit 35's
  sandbox provides "regulatory support ... to meet compliance guidelines", not suspension of
  requirements, so T2 = 1 or 0 is arguable.
- unit_seq 21: garbled (photo caption interleaved), confidence 1.
- Benchmark overlap: units 37-38 (#10), 39-40 (#11), 43 (#12).

### SGP_NAIS_2019
- unit_seq 52: Government Data Architecture "Trusted Centre (Individuals)" fuses individuals'
  data across agencies "for policy, planning, operations, and service delivery". Scored T1 = 2,
  T4 = 2. Purpose test unresolved; T1 = 0 if read as service delivery. Confidence 1.
- T1 = 2 (mandatory review): units 3, 26, 27, 35, 52.
- Extraction: two-column project pages interleaved mid-sentence in units 10, 15, 18, 19, 21,
  24, 26, 36, 48 (unit 21 worst, with figure residue). These are coded at confidence 1. Units
  44-52 carry a wrong section_path ("3. Why did you choose an industry post-graduate").
- Units 31, 32, 43-45, 57, 58 are researcher profiles, interviews or case studies; coded
  normally, mostly low scores.
- Benchmark overlap: units 27 (#7), 42 (#8), 49 (#9).

### AUS1
- Garbled tables: units 8-11 and 41 (interleaved columns), confidence 1.
- Unit 30 is a citation-impact chart that segmentation kept; scored all zeros. Units 26 and
  36 start with chart axis text.
- Front/back matter: units 1, 2, 48 (reference list).
- T4 = 2 calls to check: 11 and 39 (Consumer Data Right), 34 (Privacy Act review), 35
  (consider the AHRC report), 36 (AI Ethics Principles pilot with named firms), 38 (Privacy
  Act review that also "streamline[s] compliance"; T2 = 1, RR = 0 because T4 > 0), 46
  (grantees "expected" to follow privacy law; no consequence, so not 3).

### DEU_AISTRAT_2018
- Near-3s capped at T4 = 2 (instrument and addressee, no consequence): units 50 and 51
  (amending the Works Constitution Act for AI), unit 74 (auditing bodies and a disclosure
  duty).
- Within-document inconsistency left as coded (units are scored independently, never
  revised to match later units): unit 8 ("public debate is more facts-based") T3 = 0, while
  literacy units 86 and 88 got T3 = 1.
- Unit 76 (copyright text-and-data-mining exception): T2 = 1 vs T5 framing unresolved,
  confidence 1. Unit 80 is a bare list of related strategies, confidence 1.
- Benchmark overlap: units 4 (#16), 29 (#24), 32 (#17), 59 (#23). Unit 45 is the codebook's
  T4 worked example (observatory).

### AUSTRIA2
- A Digital Decade roadmap, not an AI-specific strategy; AI appears only in units 7 and 18.
- Unit 2 (target table) garbled, confidence 1. Letter-spaced headings make section_path
  misleading from unit 5 on; trajectory units 13-21 begin with the previous section's
  "Key measure" bullets.
- Unit 22: T4 = 2 on the ELGA Ombudsman's Office and opt-out (boundary call). Units 20 and
  22: national eID and population-wide health-record enrolment scored T1 = 0 under the
  purpose test.

### IND_NAIS_2018
- Unit 117: T4 = 3 (Srikrishna data protection framework: "7-core principles", data
  controllers, "deterrent penalties and structured enforcement"). Follows benchmark #15's
  permissive reading of Evidence Test condition 1. Under the strict reading (open PI item)
  it would be 2.
- Units 1-3: Introduction signed by NITI Aayog's CEO, treated as a foreword (front/back
  matter). If coded normally: roughly T5 = 1-2, T6 = 1.
- Unit 120: safe harbours limiting liability plus an "actual harm" bar on lawsuits, next to
  ethics councils (T4 = 2), so RR = 0. Possible rollback; worth a look.
- Unit 139: GDPR described in enough detail to pass the Evidence Test, but as foreign law
  cited for context, so capped at T4 = 2. See the foreign-mechanism question below.
- Unit 146: corporates "may be mandated to share" data incl. "transportation pattern of
  individuals" with city planners. T1 = 2; the purpose test (planning) conflicts with the
  boundary clarification on movement analytics.
- Foreign examples (units 62-65, 129-143) scored as framing (T5 = 1, T6 = 1) rather than by
  the mechanism described.
- Extraction: tables garbled in 106, 121-128, 133, 134, 137, 138, 141, 143 (confidence 1).
  Units 26 and 69 also contain figure fragments but are confidence 2. Appendix I (125-128)
  is an ML primer; unit 147 is a dataset table (zeros).
- Benchmark overlap: units 45 (#22), 47 (#21), and the units behind #13-#15.

### AUSTRIA1
- Units 1-2: ministerial forewords; units 77, 78, 101: reference lists (front/back matter).
- Units 68-76 are an "Overview of measures" section that repeats chapters 3-4 almost
  verbatim, so document indices double-count these measures. Consider tagging them as a
  summary section for robustness checks.
- Foreign-mechanism ruling: written before it, units 13, 20, 30, 31 were scored above 1 on
  EU AI Act content described as context, and units 28, 38 above 1 on GDPR requirements.
  Under the EU clarification these may stand as Austria's own. Unit 84 was capped (T4 2 -> 1)
  for GDPR, contrary to the clarification.
- Unit 84: passenger mobile-phone movement data dual-coded T1 = 1 / T5 = 1, confidence 1.
  Unit 94: population-wide epidemiological risk profiles kept at T1 = 0 under the purpose
  test.

### Cambodia1 (draft)
- Units 33-38: annex measures table with interleaved columns, confidence 1; it repeats body
  measures (9-15, 27-28, 30), so document indices double-count them.
- Unit 25: T1 = 1, T3 = 1 for "identify fake news and their sources" and "understanding
  public sentiment" for "public order and national unity". Unit 28: T3 = 2 for new regulation
  against AI-manipulated content (no addressee or consequence, so not 3).

### Bulgaria1 (draft Concept)
- Unit 24: once the EU framework is transposed, Bulgaria will apply its law limiting
  administrative regulation. T2 = 2, RR = 0 (no specific protection named), confidence 1.
- Foreign-ruling notes on EU programmes in units 70, 73, 81, 84; see the EU clarification.
  Before the ruling, units 4, 6, 7, 8, 21 (EU programmes) and 22, 23, 50 (EU/ECHR law) were
  scored 2. They stand under the clarification.
- Units 40-41: SWOT table garbled, confidence 1. Unit 3 (abbreviations) and 85-89
  (references): front/back matter. Seven units exceed 350 words.

### Brazil1
- A digital-transformation strategy, not AI-specific.
- T1 = 2 (mandatory review): unit 103 (municipal operations centres monitoring "public
  security"), unit 105 (gov.br biometric "proof of life" required to keep receiving benefits,
  read as eligibility checking; confidence 1).
- Near-3s capped at 2: unit 21 (5G auction coverage obligations), units 40, 43 (LGPD/ANPD).
- Garbled tables: units 7, 8, 9, 38, 63 (confidence 1); 14, 24, 47, 56, 99 partly affected.
  Units 1-3: credits and committee list (front matter).

### CostaRica1large
- Unit 50: T4 = 3. The strategy's own four-tier risk classification (adapted from the EU AI
  Act) prohibits mass facial recognition for surveillance and social scoring, and requires
  impact assessments, human oversight and third-party audits. The addressee is only
  implicit, so the 3 rests on the permissive reading; strict reading gives 2.
- Unit 55: T1 = 2, T3 = 2. Cybersecurity Directorate "will be equipped" with AI to detect
  money laundering in financial data and manipulated digital content.
- Extraction: multi-column layout interleaved in most body units. 40 units are confidence
  1; units 7-20 with milder interleaving were given confidence 2. Units 83-93 (acronyms,
  glossary, references) were missed by segmentation and coded as back matter. Unit 3 contains
  ISBN lines. The document calls itself a "simplified version" of the ENIA.

### Czech2
- Coded before the EU clarification reached its coder. Units it would change: 6, 49, 50
  (T5 = 1 for Digital Europe / Horizon Europe funding, possibly 2). Units 41 and 46 cite the
  foreign ruling in notes for EU material, but their scores stand.
- Units 52-55 and 57-60: annex "Mapping of entities" (tables, chart labels, company lists),
  coded as front/back matter under §6.2. Segmentation should have excluded it. Unit 9 (list
  of strategic documents) is also front/back matter. Unit 10: diagram text, confidence 1.
- Unit 25: "binding public administration data availability plan", T5 = 2 (no consequence,
  so not 3). Unit 42: T2 = 2 for identifying sector legislative barriers plus sandbox
  analysis.

### EST1
- Units 3-16 are the strategy's action table (action, activity, agency, deadline, budget)
  with interleaved columns. All are confidence 1, and several rows break across unit
  boundaries (6/7, 8/9, 15/16). section_path comes from a contact line, not a heading.
- Unit 6: "technological sandboxes" are technical test environments, so T2 = 0. Unit 16:
  "kratt-law" bill named, contents undescribed, so T4 = 0.

### EST2
- Activity tables (Activity / Result / Responsible authority / Term / Budget) interleaved from
  unit 7 on. 17 units at confidence 1; budgets and agencies are hard to attach to activities.
  Several section_paths come from table rows.
- Unit 10: "data protection sandbox", T2 = 2 (following benchmark #11), T4 = 2. Units 26-27:
  Administrative Procedure Act amendment with personal-data requirements, T4 = 2 (no
  consequence described).

### DEN1
- Unit 20: T4 = 3 for the AI Act (counted as Denmark's own under the EU clarification).
  Instrument "The AI Act stipulates ... must comply with the obligations"; addressee "all
  parties involved in the development, deployment ..."; consequence "AI systems posing an
  unacceptable risk are banned", with Danish authorities overseeing compliance. The
  consequence is a ban, not a stated penalty; if a penalty is required, this is 2.
- Extraction: two-column layout not separated by 01_extract.R (the extraction log shows only
  1 multi-column page), so text is interleaved mid-sentence in most units. 20 of 26 are
  confidence 1, though meaning was recoverable. Re-extraction with column handling would
  help.
- Unit 6: Digital Taskforce to identify "legal barriers" and propose adjustments, T2 = 2.
  Unit 23: regulatory sandbox giving guidance only, T2 = 1, T4 = 2.
- Unit 1: publication details, front/back matter. Units 16, 18: mostly chart labels.

### FIN1
- A programme final report. T1-T3 are 0 throughout and T4 never exceeds 1.
- Front/back matter: unit 1 (title and ISBN), units 2-4 (description sheets with the abstract
  in English, Finnish and Swedish), units 31-32 (steering group and expert lists). If the
  English abstract (unit 2) should be coded, it would be about T5 = 1-2, T6 = 1.
- Unit 9: infographic with interleaved columns, confidence 1.

### EGY2
- Unit 1: President's Statement (foreword convention); unit 2 begins with its end. Units
  98-102: contributors, credits, references (front/back matter).
- Purpose-test calls: unit 20 (government "comprehensive database for citizen data ...
  health and social data", purpose unstated, T1 = 1); unit 41 (nationwide credit-scoring
  bureau fed by telecom and bank data, stated purpose financial inclusion, T1 = 0, could go
  either way); unit 30 ("public sentiment gauging", T3 = 1).
- Unit 67: foreign bidders must have an Egyptian joint partner. Instrument and addressee, no
  consequence, so T5/T6 capped at 2. Units 60, 63: data-transfer and data-locality
  restrictions, T6 = 2.
- Extraction: chart and table residue and interleaved columns; 17 units at confidence 1.
  section_paths wrong from about unit 5 on.

### GRE2
- A key-takeaways slide summary of the Greece1large blueprint: only 3 units, and 71% of words
  kept at segmentation. Unit 1 is 60 words, below the floor. Unit 2 is cut mid-bullet, with a
  heading merged into another passage; confidence 1.

### EGY1
- Units 1-2: President's Statement (foreword convention).
- State narrative management (review together): unit 114, T3 = 2 (content team to
  "coordinate with influencers and media outlets" for "positive social media discussion");
  unit 111, T3 = 1 ("Positive AI News Publication Initiative" via "authoritative channels";
  2 arguable); units 50 and 113, T3 = 1.
- Near-3s capped at T4 = 2: unit 40 (data protection authority "imposing penalties", no
  addressee), 87 and 88 (company disclosure obligations, no consequence).
- Units 89 and 130: data-localisation intent ("preventing [data] from leaving the nation"),
  T6 = 1, no instrument.
- Extraction: two-column interleaving and action tables with interleaved cells; 40 units at
  confidence 1. Units 19-20 nearly unreadable. Units 25, 57, 125-127, 139 are mostly chart
  text. Units 57-58 are wrongly tagged exec_summary.

### GER2
- No confidence 1, no 3s. Units 7, 8, 32, 34, 46: T4 = 2 for the AI Observatory (codebook
  worked example); in 8 and 46 it mostly builds uptake indicators, so 1 is arguable.
- Unit 38: environmental law "being examined to see whether modifications might make sense"
  to speed AI use, T2 = 1.
- Units over 350 words: 18 (602), 27 (435), 30 (426).

### ETH1 (draft policy recommendation)
- Score 3 (all need review):
  - Unit 45, T1 = 3: all cash transfers "fully tracked and identity-linked"; recipients "must
    agree for certain information ... to be tracked relative to their economic life and
    consumption patterns". The consequence is the condition on receipt (permissive reading;
    strict gives 2).
  - Unit 82, T3 = 3: the enacted 2020 Hate Speech and Disinformation Prevention and
    Suppression Proclamation "criminalises certain incitation". The codebook's T3 = 3 anchor
    names platforms or model developers; here the addressee is individuals. Same unit:
    T1 = 2 (government "maintains infrastructure for monitoring communications and social
    media use").
  - Unit 35, T4 = 3: medical-record access rules (report to patient, lock and audit, "the
    punishment for misuse ... should be severe"). Permissive reading.
  - Unit 81, T4 = 3: recommended data guidelines (ombudsman, right to contest, "appropriate
    fines"). Permissive reading. The same unit rejects GDPR as heavy-handed (T6 = 1) and has
    T2 = 1 for "removing frictions".
- T1 = 2: unit 39 (universal compulsory biometric registration, no penalty, so not 3), 40
  (UNHCR biometric ID for about 900,000 immigrants plus a costed universal ID plan), 41
  (digital ID pilot; evidence only in a reviewer comment), 47 (identity-linked employee
  registers with AI fraud monitoring), 49 (phone and Bluetooth movement tracking "through
  telecoms partners" to infer home and office locations, framed as urban planning).
- Draft reviewer comments ("Commented [RB2]: ...") are extracted inline throughout, sometimes
  mid-sentence. Some scored content comes only from comments (41, 42, 46). Unit 83 is
  entirely a comment thread. Units 13, 42, 46, 53, 68, 83 are confidence 1.
- Unit 2 (definitions/glossary) and unit 84 (placeholder conclusion plus a member list with
  emails) are front/back matter.

### ICL1 (EEA, not EU)
- EU law counted as Iceland's own only where the unit says Iceland incorporates or adapts it:
  unit 3 (EU AI Act via EEA, T4 = 2; addressee present, no consequence) and unit 12 (EU data
  acts). Unit 25 (European Health Data Space, coordination only) was scored as foreign
  framing.
- Unit 6: T3 = 2 (Media Commission work on information disorder; transparency guidelines for
  AI use by political organisations).
- UN SDG "Links to the UN Goals" footers were treated as labels, not as T6. No garbled text.

### GHA1
- Unit 63: 80% of national datasets "can only be accessed by Ghanaians upon verifications
  using their Ghanaian IDs (Ghana card)". T1 = 1 (ID-based eligibility restriction) and
  T6 = 2 (nationality-based exclusion, no penalty). The boundary call most worth review.
- Near-3s capped at 2 (no consequence): unit 61 (T4: data-governance clauses and compliance
  audits in public AI procurement), 11 and 76 (T5/T6: mandate for all agencies to use
  GhanaChat and local AI).
- Unit 59: early-warning systems against "terrorism, disinformation", T3 = 2, T1 = 1, garbled.
- Sandboxes: T2 = 1 where no requirement is said to be suspended (10, 41, 50, 65, 77), T2 = 2
  for unit 74 ("ease the minimum requirements for start-ups"), 0 for unit 71 (technical
  facility). Unit 73: patent fast-track "AI IP Accelerator", T2 = 2.
- Front/back matter: unit 1 (abbreviations), 13-14 (acknowledgements). Tables in 8-11, 28-30
  and most of the action plan (45-77) are interleaved; 13 units at confidence 1.

### ISR1
- Unit 28: Council of Europe AI treaty (signed by Israel) treated as Israel's own commitment:
  T4 = 2, T6 = 2. Units 45-46: Privacy Protection Law and Authority named with addressee, no
  penalty, so T4 = 2.
- Units 62-63: sandboxes with "slackening of existing regulatory requirements (temporarily
  and judiciously)", examined case by case, T2 = 2. All committed sandboxes got T2 = 2
  following benchmark #11.
- Foreign mechanisms (US, EU AI Act, UK, IMF) in units 16-18, 29, 30, 39, 62, 86 capped at 1.
- Garbled tables: 36-38 (program tasks), 89-90 (performance indicators), confidence 1.

### ITA1
- Unit 9: T1 = 2 for the Revenue Agency's operating "anti-evasion software". The rest of the
  sentence (Tax Registry and financial data) landed in unit 7 and was not scored there.
- Unit 33: T3 = 2 (watermarking and anti-hallucination requirements on state-funded LLMs).
  Unit 69: T3 = 2 for AGCOM "countering of harmful digital content" under the DSA (1 vs 2
  unresolved).
- Near-3s capped at 2 (no consequence): 25 (T5 reporting duty), 68 (T4, AI Act obligations
  and social-scoring ban), 69 (T4, national authority supervision).
- Extraction: two-column layout interleaved in about half the units, sometimes mid-word
  (worst: 11, 24, 30, 37). 35 units at confidence 1. Unit 24 is a table of action titles,
  close to a contents page.

### ITA2
- Unit 46 (and its summary-table version, unit 3): the Sperimentazione Italia sandbox ("art
  36 DL 76/2020", start-ups/companies/universities, "temporary exemption from the rules in
  force") meets all three Score-3 conditions on its face. Scored T2 = 2 because the codebook's
  T2 = 2 anchor names sandboxes that suspend specified requirements. Author may want to rule
  on whether a statutory sandbox exemption can reach 3.
- Unit 47: national certification for higher-risk AI under the AI Act proposal/MDR, T4 = 2
  (no penalty). Units 15, 16, 41, 49, 50: T4 = 2 for committing to apply EU law (EU-member
  clarification); obligations undescribed, so 1 is defensible.
- Unit 55: urban/road camera video for traffic prediction, T1 = 1, confidence 1 (camera
  networks are T1, but the object is vehicles).
- Garbled tables: 2, 3, 23 (interleaved), 10 (lost headers). Unit 1 merges the title block
  and working-group list into the executive summary.

### IRE1
- Unit 35: T4 = 3 for the proposed EU AI regulation graphic (EU-member clarification).
  Instrument "proposed EU rules on AI"; addressee given only as a class of systems ("HIGH
  RISK e.g. recruitment, medical devices") plus notifying authorities; consequence "social
  scoring ... Prohibited", "ex-ante conformity assessment". Borderline 3. Same unit: T3 = 2
  (bot impersonation transparency tier).
- Unit 76: T1 = 2 and T5 = 2. CAP Area Monitoring System checks eligibility across "the
  whole population of aid recipients" using satellite data on parcels.
- Unit 105: GDPR right to human review plus mandatory risk assessment for public-sector AI,
  T4 = 2 (no penalty stated).
- T6 for EU programmes: EU-network framing (EDIH, Coordinated Plan) T6 = 1; formal
  cross-border participation (GPAI, ISO, EuroHPC, consortia) T6 = 2. Compare with AUSTRIA2
  (cross-cutting item).
- Extraction: 2-3 column layout interleaved in most units; 86 of 120 at confidence 1.
  Re-extraction recommended. Executive-summary action lists repeat verbatim in the body
  (pairs 5/31, 7/45, 8/46, 9/61, 11/77, 13/85, 15/100, 17/115), inflating counts. Units
  119-120: list of organisations consulted (back matter).

### Greece1large
- Units 13, 42, 146: proposed "safe harbor" regulations shielding companies from liability
  when testing AI in real conditions. T2 = 2 (instrument only proposed or "to be defined").
  Unit 42 also T4 = 2 for its conditions (consent, reversibility, vulnerable groups).
- Unit 61: "streamline the GDPR and the EU AI Act requirements" for education AI. T2 = 1,
  RR = 0 (T4 = 1; "without compromising"). Unit 79: merge the DPA into a combined data
  protection and access-to-information authority so data protection cannot be "a pretext"
  for refusing access. T4 = 2, RR = 0. Possible rollback reading; review both.
- Units 121-122: T1 = 2 (tax-fraud AI; network analysis of "individuals, entities" for tax
  authorities and law enforcement). Border and crowd mentions (8, 13, 35, 105, 109, 113, 126)
  are T1 = 1.
- Units 85-86: T3 = 2 (proposed regulation on veracity of AI content, state-funded
  misinformation detection, media co-regulation via NCRTV). Unit 105: healthcare AI
  fast-track approval, T2 = 2.
- Extraction: 2-3 column layout garbled in about 60% of units; 86 of 146 at confidence 1.
  Re-extraction recommended. Units 1, 2, 24, 89 are tables of contents (front/back matter).
  Appendix I (128-146) is voluntary guidelines plus CAIO mandates. GRE2 summarises this
  document.

### LUX1
- No 3s, no RR, no confidence 1. EuroHPC scored as Luxembourg's own mechanism (EU ruling).
- Unit 4: T6 = 2 for a proposed Greater Region research cluster with French and German
  institutions, no funding stated; could be 1. Unit 8: T6 = 2 rests on ILNAS following ISO
  standards work; could be 1. Unit 8 T4 = 2 (data protection authority, ethics committee,
  privacy-enhancing technologies).
- Unit 6: "studying the feasibility of regulatory sandboxes" scored T2 = 1 (below the
  sandbox anchor of 2: nothing suspended). Unit 7: "data sandbox" and "trusted regulatory
  environment" scored T2 = 0.
- Unit 14: coordination group under the Prime Minister has no override power, so T5 = 2, not T2.
- Segmentation: unit 1 begins with table-of-contents residue; unit 4 ends mid-sentence and
  continues into unit 5; unit 15 ends with a disclaimer paragraph (back matter, left unscored).

### LITH1
- No 3s, no RR. 7 units at confidence 1 (1-5, 13, 14), all from garbled two-column
  extraction with pull quotes merged mid-sentence. Unit 13 ends in a fragment belonging to
  unit 15.
- Unit 26: "comply with the ... GDPR" scored T4 = 2. The instrument and the parties it binds
  are named but no consequence is stated, so it fails the Score-3 Evidence Test (2 of 3).
  The unit also ends with the "AI THINK TANK CONTRIBUTORS" name list, back matter that
  segmentation missed (not scored).
- Units 7-8: T4 = 2 for a recommended AI ethics committee with a fundamental-rights remit,
  and voluntary ethics quality marks with mediation support for vulnerable groups.
- Unit 12: area-based crime prediction given as an example use, T1 = 1. Unit 14: EU 5G
  cross-border corridors, T5 = 2 and T6 = 2 as Lithuania's own programme (EU ruling).
- Unit 15: public-sector regulatory sandbox, T2 = 2, though the suspended requirements are
  not stated. Unit 25: data "sandbox environments" scored T2 = 0.
- Unit 17: "communicate the positives of AI ... rather than the possibility of job loss"
  scored T3 = 0 (messaging, not information control). Review.
- The document reads as expert-group recommendations to government rather than an adopted
  programme. Scores are unaffected.

### MAL1
- Draft infographic slide deck (National AI Action Plan 2030, circulated for feedback;
  manifest class D), not a full strategy text. 6 units, no 3s, no RR.
- 5 of 6 units at confidence 1: slide columns interleaved line by line, and a vertical
  "DRAFT" watermark appears as stray letters in every unit. Re-extraction recommended.
- Unit 5: "AI Stack built for cities, connected to National Command" scored T1 = 0 because
  the unit does not say people are observed. Possible city/national command centre (T1 under
  rule 6). Review. Same unit: "AI Governance Act launched" scored T4 = 2 by analogy with
  benchmark 18; 1 is arguable.
- Unit 6 ends with the consultation call ("Survey closes on 30 November 2025") and a
  disclaimer heading, back matter segmentation did not drop (not scored).

### KEN1
- No 3s, no RR. 60 of 91 units at confidence 1: two-up columns interleaved through most of
  the document, and units 75-85 (goals, flagship projects, KPI tables) extracted with words
  in reversed or scrambled order. The coder reconstructed the flagship lines by hand; check
  them against the PDF. Re-extraction strongly recommended.
- T4 capped at 2 by the Evidence Test: unit 85 ("mandatory ethical impact assessment process
  for public sector AI technologies", no consequence stated) and unit 82 (conformity
  assessment, safety audits, AI safety institute; no addressee obligation or sanction).
- Unit 77: T3 = 2 (partnerships with global tech companies against AI misinformation and
  disinformation). Unit 83: T2 = 2 (regulatory sandboxes, "soft regulatory framework");
  T4 = 1 for the future "AI and Other Emerging Technologies Act" named without obligations
  (benchmark 18 scored a named act 2; review). Unit 78: data residency scored as T5 = 2.
- T6 = 2: units 59 (government-facilitated USD 1bn Microsoft/G42 commitment; 1 arguable),
  77, 78 (cross-border data-flow guardrails), 83 (AI diplomacy programme).
- T4 = 2 for references to existing statutes (Data Protection Act, Consumer Protection Act,
  Computer Misuse and Cybercrimes Act) in units 42, 45, 58, 60; unit 35 (Data Protection
  Commissioner's "Linda Data" chatbot) and unit 43 (KEBS Draft AI Code of Practice) also 2.
- Units 14 and 67: "misuse for surveillance" stated as a rights concern, scored T4, T1 = 0.
- Foreign mechanisms (EU, US, UK, AU and other African strategies) in units 33, 36-40 scored
  as framing (author ruling).
- Front/back matter: 6-7 (acknowledgements; Principal Secretary's statement), 9 (glossary,
  excluded under §6.2), 87-91 (annexes: contributor lists, credits, disclaimer). Units 1 and
  5 mix the executive summary with abbreviations and acknowledgements. Non-strategy material
  coded as zeros: 17-19 (methodology), 55-57 (stakeholder-mapping tables). Unit 60 contains a
  leftover editorial note in the published text.

### LES1
- Second draft of the Lesotho AI Policy and Implementation Plan. No RR.
- Two T4 = 3 under the permissive reading of the Evidence Test:
  - Unit 65: instrument "Establish legal requirements for risk assessments and documentation
    before deployment"; addressee operators of "high-risk systems" (named only through the
    systems); consequence "Introduce penalties or suspension for non-compliance". A strict
    reading would give 2.
  - Unit 67: audit-reporting templates and a central regulatory body that will "enforce
    corrective actions"; addressee "organizations"; consequence "Impose penalties for
    non-compliance or incomplete reporting". The audit content is stated in unit 66, and
    third-party audits are only "encouraged".
- T4 capped at 2 (mandate and addressee, no consequence): 22, 64 (ethics committees with
  "legal authority to enforce recommendations"), 66, 68.
- T2 = 2 for regulatory sandboxes (20, 58, 59, 60, 75), though none says which requirements
  are suspended; unit 75 is only an indicator-table row.
- T6 = 2 for formalised regional and international exchange programmes (49-51, 71-73, 75).
- Annex units 77-82 (EU AI Act, Lithuania, generic best practice) scored as framing (author
  ruling, non-EU state).
- 24 units at confidence 1 (33-73 range and 83-87): the implementation-plan tables extract
  with interleaved columns. Re-extraction recommended.
- Units 1-3 (glossary, abbreviations) coded as front/back matter (§6.2). Annex 2 (83-87)
  largely repeats the stakeholder-roles table in units 24-28, which double-counts it in
  document indices. Unit 32 contains apparent boilerplate from a sister UNDP policy
  ("broadband and shared infrastructure initiatives").

### KOR1
- No 3s, no RR. T2 maximum is 2: negative-list regulation and regulatory sandboxes (44-48,
  100) reach the override element but name no instrument with obligations or addressee.
- T1 = 2: unit 35 ("AI-based airport identification tracking system" using 90 million
  Ministry of Justice facial images; T4 = 2 for "a separate space with a secure environment",
  a boundary call), 77 and 104 (correctional smart bands and mobile CCTVs; crime prediction
  by the National Police Agency), 99 (annex: "Developing AI identification tracking system").
- Unit 99: T4 = 2 for "Revising Three Acts on Data (Personal Information Protection Act...)".
  The direction of the revision is not stated, so RR = 0. Review as a possible weakening.
- T3 = 2: unit 24 (state tool that finds and deletes illegal photographs online; garbled),
  unit 93 (state deepfake-detection R&D and law revision).
- Purpose test: real-time analysis of port workers (74, 78) and preemptive identification of
  welfare recipients (81) scored T5, not T1. Review 81 against the eligibility-restriction
  purpose.
- Coder notes that the benchmark #16 threshold (programmatic action statements T5 = 2 vs 1)
  was not applied fully consistently within the document (e.g. 28, 31, 33, 58, 86 vs 52).
- Units 1-10: President Moon's "Presidential Initiative for AI" speech and the minister's
  foreword, all zeros under the foreword convention. They contain substantive pledges
  ("approve first, regulate later", the 1.7 trillion won budget) that reappear in the body.
  Units 106-107 (Annex 2, drafting history and participant lists) treated as back matter.
  Unit 108 mixes the colophon with the new AI Policy Bureau (coded on the substance).
- 22 units at confidence 1: sidebar navigation text is mixed into most units, and
  infographics and tables are jumbled. Re-extraction that strips the sidebar recommended.
  Annex 1 task tables (98-105) largely repeat body content (double counting in indices).

### MAL2
- National AI Roadmap 2021-2025. No 3s, no RR, no T1 or T3 above 1. Mostly T5 and T6.
- T2 = 2 for "policy sandbox" (59, 60), with no suspended requirements stated. T2 = 1 for
  centralisation language: the AI-CIU as "apex government body" that "will arbitrate all
  issues" (42) and a structure to "subsume all aspects of civil administration" (48).
- T4 = 2 only in unit 54 (AI Code of Ethics implemented by MDEC with targets and ethical
  impact monitoring).
- Purpose test kept T1 = 0 for the National AI Directory recording individuals' skill
  progression (71), productivity monitoring of work-from-home talent (74), graduate
  profiling on "emotional stability" and "behavior and attitude" for job matching (99-100),
  and vaccination registration (101). Review 99-100 for T1.
- T6 = 2 for the AI Talent Visa and named international platforms (OECD ONE AI, Alan Turing
  Institute, ASEAN COSTI: 74, 75, 85, 86, 92), some without budget in the unit.
- Units 1-2 treated as forewords (zeros). Unit 3 is an executive summary with the Secretary
  General's signature block (coded). Unit 107 mixes the conclusion with the authors list
  (conclusion coded); unit 108 back matter. Units 46-48 repeat units 5-7.
- 41 of 108 units at confidence 1: multi-column layout, infographics and tables interleaved
  word by word, plus encoding artefacts in 55, 62, 63. Re-extraction recommended.

### MAUN1
- National AI Strategy 2025-2029. No 3s, no RR, 9 units at confidence 1.
- T1 = 2: unit 52 (NLP analysis of online posts and geolocation of "perpetrators" for the
  competent authorities; T3 = 1; no addressee obligation or consequence, so not 3), unit 50
  (defence intro announcing ISR surveillance and "crime detection via digital media"
  projects), unit 44 (marine-protected-area monitoring reporting "unauthorised human
  activities" to authorities; environmental enforcement, contestable).
- T1 = 1 boundary calls: 51 (military UAV ISR, but privacy-law compliance implies persons
  observed; benchmark 5 would put military outside T1), 45 (satellite tracking of fishing
  vessels against IUU fishing; unit 43, similar, scored 0), 36 (school-security access
  monitoring, e-proctoring, classroom monitoring).
- Units 56-73 (about a quarter of the document) are an appendix benchmarking other
  countries' strategies (Benin, Egypt, France, Germany, Qatar, Singapore, Turkey, UAE),
  scored as foreign framing (author ruling), capped at 1. This dilutes document-level
  intensity; decide whether the appendix should be excluded.
- Front/back matter: 54 (committee membership), 55 (references). Unit 1 is a
  drafting-process timeline, coded (T6 = 1).
- Garbled extraction: 1, 2, 7, 11-13 (SWOT and project overview table), 53, 62, 63, 72.
  Source errors: unit 30 health projects 4.7.1-4.7.2 carry the training objectives' titles;
  defence projects are under section path 4.12 but numbered 4.13 in the text.

### Malta1
- No 3s, no RR, 13 units at confidence 1 (12 garbled two-column pages, 1 conflicting mandates).
- Unit 81 (IDPC Data Sandbox): scope is "to give a certain level of comfort from enforcement
  action" under GDPR, while the IDPC guides participants. Scored T2 = 2 and T4 = 2, so
  RR = 0. If the guidance is not counted as a safeguard, this becomes T4 = 0 and RR = 1.
  Closest RR candidate; review.
- Unit 38 (traffic management pilot: "monitoring, policing and enforcement", "patterns in
  transport behaviours"): T1 = 2 with T5 = 2. Only T1 > 0 in the document; boundary call.
- T4 = 2: national AI certification programme (7, 19, 76, 77; voluntary, no sanction),
  health-data legal notice with ethics-committee approval (28), GDPR Art. 22 human review
  (75), education pilot participation route (43), working group with teachers' unions (66),
  HLEG list of binding law (78).
- EU Communication, Coordinated Plan, Digital Europe, EuroHPC (14-16, 86, 87) counted as
  Malta's own (EU ruling), T5 = 2 and T6 = 2 on several; the text mostly describes them
  rather than committing Malta, so they could be scored lower.
- Unit 31 (start-up visa, fast-track permits): T6 = 2, T2 = 1; "background checks on the
  applicants" not scored T1. Unit 50 (tourist propensity models): T1 = 0 under purpose test.
- Units 1-5: forewords (Parliamentary Secretary, Taskforce Chair), zeros. Their section_path
  wrongly labels units 4-92 under "WAYNE GRIXTI". Unit 92: membership list (back matter).
- Garbled extraction: pages 19-31, 40, 44-45 (units 23-27, 38-40, 47, 70, 74, 75).

### NZ1
- New Zealand AI Strategy (MBIE, July 2025). No 3s, no RR. 15 of 23 units at confidence 1:
  the two-column layout is interleaved in most units (readable, sentence order scrambled).
  Units 21-23 show replacement characters for apostrophes and dashes. Re-extraction
  recommended.
- Unit 18: "Reforming the Overseas Investment Act 2005 to speed up decisions" is a named
  statutory fast-track, T2 = 2; no override or consequence stated, so not 3.
- Unit 10: light-touch approach, T2 = 1; privacy and human-rights frameworks named generally,
  T4 = 1; "can be updated as and when needed to enable AI innovation" states no intent to
  weaken them, so RR = 0. Review as a possible rollback signal.
- Unit 16: T4 = 2 for Te Puni Kokiri's work against misappropriation of Maori cultural IP
  and published Maori data guidance; Te Puni Kokiri is only "exploring", so 1 is defensible.
- Unit 1: colophon, front/back matter, though it ends with a note that MBIE used AI in
  drafting and signed the Algorithm Charter for Aotearoa.

### MAURITIUS2
- No 3s, no RR, 12 units at confidence 1 (interleaved comparison, roadmap, incentives and
  transport tables: 14-17, 24, 57-60, 66, 84, 95).
- Unit 112: T1 = 2 for "Combining AI with safe city project to model frequency of
  passengers, optimize public transport and security" plus AI speed monitoring by image
  recognition; T4 = 2 for a proposed permanent ethics committee. Market players to "define
  the parameters of their own liabilities" names no existing protection, so RR = 0.
- Unit 113: T4 = 2 for "amendments to Data Protection legislations ... addressed by a
  special working group"; direction not stated, so not a rollback. Review.
- T2 = 2 for the Regulatory Sandbox Licence (25, 58, 66); unit 58 is only a passing mention,
  following benchmark 11.
- T6 = 2 for existing tax treaties and investment protection agreements with African
  countries (63, 66), cited as an existing advantage; 1 is defensible.
- Unit 41: facial recognition of food-plant workers for hygiene compliance scored T1 = 0
  (private workplace monitoring, no state role). Units 92, 94-96 (CCTV, police traffic
  analytics, crowd management) T1 = 1 as generic or foreign examples. Unit 84 "maritime
  security and intelligence" T1 = 1; unit 85 vessel tracking T1 = 0.
- Units 11-17 and 24 describe only other countries' strategies, scored as framing (author
  ruling). Much of the document is sector background; concrete Mauritian mechanisms are
  concentrated in 5, 25-28, 61, 66, 74, 105-113. Unit 1 (introduction with Working Group
  list) coded normally. Units 47 and 57 exceed the 350-word ceiling.

### NIG1
- National AI Strategy (FMCIDE 2025). No 3s, no RR, 9 units at confidence 1 (garbled
  outcome table, ecosystem map, SWOT grid, risk charts).
- T4 capped at 2 by the Evidence Test: unit 76 (AI Governance Regulatory Body to "ensure
  compliance ... adjudicate, review, and evaluate the use cases ... across entities"; no
  consequence) and unit 75 (NITDA "enforcing ethical standards", no sanction).
- T4 = 2 for naming the Nigeria Data Protection Act 2023 (19, 25, 42, 62; 42 and 62 only say
  "adherence to the NDPA", so 1 is defensible), a vulnerable-groups foresight study (73),
  worker-rights legislative reforms (74), a pre-deployment ethics assessment framework (72),
  encryption and access controls (83).
- Foreign sandboxes and deregulation (UK FCA, Nordic-Baltic) in 30, 33, 36 scored as framing.
- Duplicated content: units 4-5 and 46-47 are the same pillar outcome table (double counted
  in indices); unit 1 and the start of unit 6 share near-identical text.
- Front/back matter: references (98-102) and contributor lists (102-108). Methodology units
  88, 89, 92 coded all zeros; consider excluding them.

### Romania1
- 12 units. No 3s, no RR, 2 at confidence 1 (unit 2 garbled stakeholder table; unit 9
  interleaved project table). T4 never above 1.
- Unit 1 ("Preamble") is an unsigned introduction, coded normally; it could be treated as a
  preface and zeroed under §6.2.
- Unit 3: "digital sandbox" listed with incubators, no requirement suspended, so T2 = 1.
  T6 = 2 rests on "Collaboration with CLAIRE and ELLIS organizations".
- Unit 9: T1 = 1 from a bare "National security and defense, cybersecurity" heading.
  Units 4 and 11: forest and wildlife monitoring, including detection of illegal
  deforestation, scored T5 (object observed is forest cover).
- Units 4-12 are mostly lists of possible applications and proposed project sheets rather
  than committed policy, which explains the low intensity.

### RWA1
- National AI Policy, 17 units; may be a summary version (unit 11 refers readers to "the
  policy document" for full detail). No 3s, no RR.
- 9 units at confidence 1: the implementation-plan table (units 11-17, pages 10-22) is badly
  garbled (activities cut off and mixed with row numbers, fiscal years, lead institutions);
  recommendation headings in 5-6 scrambled. Re-extraction recommended.
- Unit 13: "Enforce the Data Protection & Privacy law NCSA" scored T4 = 2 (law and addressee,
  no consequence). Unit 8: T4 = 2 for RURA ethics guidelines, AI Ethics Officers network and
  annual forum (1 arguable). Unit 17: T4 = 2 and T6 = 2 rest on garbled table lines.
- Unit 12: immigration "classification and rating system" for AI skills rates people; purpose
  test (talent attraction) keeps T1 = 0. Units 5 and 12: T2 = 1 for streamlining exchange
  and hiring of international researchers (could be 0).
- Unit 10: Responsible AI Office is a coordination body, T5 = 2, not T2.
- Unit 1: abbreviations list, front/back matter. Unit 2 starts with a table-of-contents
  fragment.

### Poland1
- No 3s, no RR, 7 units at confidence 1 (garbled columns, funding table 15-18, diagrams).
- Unit 57: mandatory ex-ante self-assessment of public-administration algorithms plus a right
  to appeal AI-assisted decisions; instrument and addressee, no sanction, so T4 = 2.
- T2 = 2: bare "digital sandboxes" / "Regulatory sandboxes and testbeds" (3, 72; benchmark 11
  anchor) and unit 25 "Analyse and eliminate legislative barriers and administrative burdens"
  in named areas (labour flexibility, data access, drones; 1 arguable). Unit 40: removing
  copyright barriers to Polish text corpora, T2 = 1; copyright not treated as a T4 protection.
- T4 = 2 calls (each 1 vs 2): 22 (grants for AI ethics and human-rights research), 50, 58,
  60 (government AI ethics code citing Constitution Art. 30 and the EU Charter), 63 (model
  right to explanation in the public sector).
- Unit 71: AI Observatory for the Labour Market scored T5 (economic, not rights impact).
  T6 = 2 for export promotion via diplomatic posts and PAIH, firms in government delegations,
  hosting the 2020 UN IGF (34, 35, 59) and the Observatory for International AI Policy (71).
- Unit 2 (footnote URLs, table-of-contents fragments) front/back matter. Epigraph quotations
  open several units (ignored). Unit 51 lists "North Korea" as a partner, probably a
  translation error for South Korea.

### Portugal1
- No 3s, no RR. 36 of 45 units at confidence 1: multi-column magazine layout with pull quotes
  interleaved line by line; only 18, 25, 26, 35-37, 39, 40 read cleanly. Section paths are
  partly garbled (pull quotes picked up as headings). Re-extraction recommended.
- T2 = 2 for regulatory sandboxes (23, 29). T4 = 2 in 23 and 37 rests only on the named
  standing AI ethics committee. T6 = 2 for European DIH links, the multilateral AIR Centre,
  EU joint undertakings (ECSEL, EuroHPC-JU, Quantum Flagship) and INL (29, 32, 34, 44).
- Unit 30: smart-city "traffic control and public safety", T1 = 1 (boundary). Units 35, 37:
  combining administrative data and a centralised repository at INE scored T1 = 0 under the
  purpose test (evidence-based policy and research).
- Units 1-3 are a timeline infographic of the preparation process, coded for named funded
  calls (T5 = 2); could be treated as front matter. Unit 45: "legal framework will have to be
  adjusted to determine liability", T4 = 1.

### SAU1
- National Strategy for Data & AI, 31 units. No 3s, no RR, 4 at confidence 1 (infographic
  and timeline text interleaved: 13, 14, 21, 27). T1 and T3 are 0 throughout.
- Unit 9: "One single source of truth for all government data" with SDAIA "reporting
  directly to the highest authority": T1 = 0 (no security purpose stated), T2 = 1
  (centralisation, no override power). Unit 10: National Information Center "hosting all
  government data", T1 = 0 under the purpose test; T4 = 2 for NDMO data-privacy regulatory
  frameworks and "driving compliance" (1 arguable). Review 9-10 for T1.
- Unit 20: planned regulatory framework covering data protection, classification, sharing and
  freedom of information, T4 = 2 (could be 1).
- T2 = 1 for "business-friendly", "minimum red-tape", "most welcoming legislation" (4, 13, 15,
  19, 30) and smart-city regulatory test-beds with nothing suspended (23).
- T6 = 2 for the Global AI Summit, MISA investment attraction, Global Data & AI agenda
  (12, 16, 29); each could be 1. Unit 24 public-awareness campaign on AI benefits, T3 = 0.

### NOR1
- National Strategy for AI, 95 units. No 3s, no RR, no confidence 1.
- EEA case (no direct author ruling): Norway treated as non-EU, so EU law is foreign framing,
  except where a unit states Norway's own participation or commitment, which is scored on its
  own terms (per the first ruling). Framing (capped at 1): GDPR, the expected EU AI
  regulation, EU consumer acts, UK ICO sandbox, Swedish WASP/Vinnova, International Data
  Spaces, DeepMind/NHS, US/UK start-up models. Own (T6 = 2): Horizon Europe declaration of
  intent (3, 51), EU framework programme participation (50), Norway's EuroHPC competence
  centre (40), four Norwegian DIHs (69), seat on the EU AI coordination steering group (88),
  OECD/Council of Europe work and Nordic-Baltic agreements (89), Nordic data working group
  (12), Standard Norway mirror committee (71). Unit 81: adopting the EU HLEG ethics
  principles as Norway's own voluntary principles, T4 = 1. Author to confirm this EEA reading.
- Unit 30: Pilot Schemes in Public Administration Act lets agencies "depart from laws and
  regulations" for up to four years. T2 = 2 as a sandbox-type regime; closest call to a 3.
  Unit 42: simpler site zoning for data centres, T2 = 2 (fast-track permitting).
- Unit 28: proposal to widen access to health-registry data alongside the duty of
  confidentiality; no stated intent to weaken it, so T4 = 1, RR = 0. Only near-RR case.
- T1 = 2: unit 75 (Lanekassen machine-learning selection of 15,000 students for residence
  verification, eligibility risk-scoring), unit 92 (Ars Forensica, police/NTNU research on AI
  for economic crime detection; research, not deployment). T1 = 1: mobile-network metadata and
  travel-behaviour prediction (38, 39, 43). T1 = 0: mandatory central health registries (26),
  NSM AI early-warning sensor platform (93, routed to T5), Tax Administration crypto pattern
  recognition (62, no enforcement purpose stated).
- Units 82-83: "right not to be subject to automated processing", "right to know" stated as
  ethical principles only, T4 = 1. Unit 65: export credit schemes and London accelerator,
  T6 = 2 (1 possible).
- Mildly garbled but readable (captions or columns mixed in): 10, 15, 21, 44, 45, 54, 63,
  64, 77 (confidence 2). Units cut mid-sentence: 13, 18-20, 31, 78, 88. Unit 95 ends with the
  colophon (not scored).

### SWE3
- 12 units, almost all rhetoric. No 3s, no RR. 9 at confidence 1: two- and three-column
  layout interleaved, pull quotes mixed into body text; only unit 10 is clean. A GDPR
  sentence is split mid-word between units 11 and 12. Re-extraction recommended.
- Unit 6: T5 = 2 (central government AI research funding plus a SEK 1 billion Wallenberg
  donation), T6 = 2 (EU research framework programme as Sweden's own, EU ruling);
  civil-defence research synergies routed to T5. Unit 11: GDPR named as applied law that
  "provides strong privacy protection", T4 = 2 (no addressee or penalty).

### SWE1
- "Sweden's AI Strategy" (2026), 24 units. No 3s, no RR, no confidence 1.
- Unit 4: regulatory sandboxes with "derogations or temporary exemptions", T2 = 2; T4 = 2 for
  AI Act-linked compliance guidance, though the Government only "supports development" (1
  arguable). Units 10, 12: T4 = 2 on bare AI Act / GDPR statutory references (EU ruling);
  whether a bare reference is a concrete safeguard is the 1-vs-2 question.
- Unit 3: Government "continuously reviews provisions on records that govern the processing
  of personal data" and is "working to clear obstacles" to inter-agency data sharing. T2 = 1
  (no rule named), T4 = 1, RR = 0. Possible weakening signal; review. Unit 5: push for EU
  regulatory reform, T2 = 1, RR = 0.
- T1 = 1: unit 7 (intelligence processing, territorial monitoring), unit 9 (AI against
  "criminal exploitation of the benefit system", passes purpose test but no programme),
  unit 23 (satellite AI for "surveillance, intelligence and crisis management").
- Unit 22: T6 = 2 for EuroHPC, Digital Europe, CEF Digital and Mimer as EU AI factory (by
  analogy with benchmark 17). Whether EU-programme participation is also cross-border T6
  under the EU ruling is a judgment call for the author.
- Segmentation splits the AI Act citation across units 4-5. Unit 24 cites a placeholder
  registry number ("Fi2026/0000").

### SWE2
- Action plan for Sweden's AI Strategy (manifest class B), 19 units. No 3s, no RR.
- Unit 6, T1 = 2: proposed act letting the Police Authority and Security Service use
  real-time facial recognition and other biometric remote identification in public places.
  Instrument ("a new act", referred to the Council on Legislation) and addressee present, no
  consequence stated, so 2 not 3. Also an inquiry on benefit crime. Highest-stakes judgement
  in the document; review 2 vs 3.
- Unit 7: T3 = 2 (Psychological Defence Agency mandate to counter malign influence, funded
  media-literacy initiative); T6 = 2 (FMV assignment on improper technology transfer).
- T2 = 2: unit 2 (regulatory simplification and implementation councils to avoid going
  beyond EU minimum requirements; no protection named, RR = 0), unit 3 (privacy authority's
  funded AI regulatory sandbox; EU digital omnibus simplification), unit 14 (inquiry to
  simplify Environmental Code permitting; not a rights protection, RR = 0).
- T4 = 2 borderline with 1: 2 (AI Act amendments inquiry SOU 2025:101, EU ruling), 3, 8
  (generative-AI guidelines with the privacy authority), 9 (welfare-technology regulation
  protecting privacy), 10 (privacy-methods inquiry), 11 (Gender Equality Agency work on
  AI-supported decisions).
- 7 units at confidence 1: two-column layout interleaved word by word; units 2-7 badly
  garbled, 9-15 and 18-19 partly. Column-aware re-extraction strongly recommended (the T1 and
  T3 2s rest on garbled text).

### SWZ1
- Federal Council guidelines on AI for the Federal Administration, 13 units. No 3s, no RR,
  all confidence 2. Non-EU (EEA-style treatment as NOR1): EU and NATO developments framing.
- T4 held at 2 (no penalty stated): units 12-13 (Swiss data protection act articles),
  10 (liability statutes), 3 (constitution/ECHR guideline, federal government as addressee).
- Unit 12: profiling, facial recognition and systematic monitoring of public areas appear
  only as things the data protection act constrains, T1 = 0. Unit 13: automated-decision
  exceptions are existing statutory carve-outs, RR = 0.
- Unit 6: T6 = 2 for continued UN, OECD, ITU, UNESCO, Council of Europe and Partnership for
  Peace standards work (benchmark 12 analogy; 1 arguable). T2 = 1 for pro-innovation
  regulatory wording (1, 4, 5, 8).
- Annex 2 (units 10-13) is a list of existing Swiss law, coded normally. Unit 8 opens with a
  stray "2024." heading artifact; unit 13 exceeds the 350-word ceiling.

### SPAIN2
- 84 units, no RR. One 3:
  - Unit 75, T4 = 3: AESIA as "market surveillance authority" doing "conformity assessment of
    high-risk AI systems", with "supervision, and wherever appropriate, sanctions, as required
    by the European regulation" (AI Act as Spain's own under the EU ruling). Addressee given
    only as "high-risk AI systems", so it passes on the permissive reading only.
- Near misses: unit 70 (AI Act prohibited practices; no addressee party or penalty), T4 = 2;
  units 71-72 T3 = 2 (deep-fake and content transparency obligations, no consequence); units
  20 and 64 T5 = 2 (Energy Efficiency Directive data-centre reporting; draft cybersecurity
  law).
- Unit 41: T1 = 2 for EUR 78.6m of funded R&D projects in "biometrics and digital identity...
  human identification, forensic identification... for agencies and national authorities".
  Unit 55: 060 helpline assistant with "age and sentiment recognition" of callers, T1 = 0
  under purpose test; review. Unit 52: AGE anti-fraud use cases, T1 = 1.
- T2 = 2 for regulatory sandboxes (54, 76), suspended requirements not stated. Unit 73:
  UK/US AI Safety Institute collaboration, T6 = 1 (no formal programme).
- Units 1-4: Prologue (ministerial, signed by Jose Luis Escriva), front/back matter. Unit 84:
  glossary, back matter. Units 50-52 mostly describe other countries, scored as framing.
- 43 units at confidence 1: two-column layout interleaved (11-12, 15-17, 19, 21-26, 29-36,
  38, 45-47, 53-54, 57-59, 63-68, 73, 77) plus chart and table residue (13, 16, 27, 50,
  80-83). Some section headings are chart axis labels. Re-extraction recommended. Final
  batch was 24 units (minor deviation from 20).

### UAE1
- National Strategy for AI 2031, 39 units. No 3s, no RR. 27 at confidence 1: two-column
  layout interleaved for most of the document; units 9, 10, 29, 32, 33 heavily scrambled.
  Column-aware re-extraction recommended.
- Unit 8: T1 = 2 for government "deploying facial recognition to monitor driver fatigue"
  (already running); purpose (road safety vs benefit to the driver) ambiguous. Review.
- Unit 15: voluntary four-level "UAI Seal of Approval" for ethical AI, T4 = 2 (1 arguable).
  Unit 36: AI and Blockchain Council remit to review data management and ethics, T4 = 2.
- Unit 24: "AI Incentive Scheme for Overseas Companies", T6 = 2; "Planned relaxation of
  foreign investment laws" T2 = 1 (no mechanism).
- Foreign mechanisms scored as framing: GDPR, Singapore Smart Nation and AI Singapore,
  Estonia X-Road, Australia SURE and National Missions, UK/US/French bodies, Saudi-MIT.
- Units 1-2: "MINISTERIAL FORWARD" [sic], front/back matter. Unit 39 (Conclusion: quote from
  Sheikh Mohammed plus the Minister's first-person closing) coded normally; could be
  treated as an excluded ministerial statement. Figure and chart text in 7, 11, 12 and parts
  of 28, 30, 32, 33 would normally be dropped at segmentation.

### UZB1
- Presidential Resolution RP-358 approving the AI Strategy to 2030 (unofficial English
  translation), 26 units. No 3s, no RR. 13 at confidence 1: units 15-26 are the Target
  Indicators table, Action Plan (Appendix 2) and Big Data list (Appendix 3), with columns
  interleaved and rows merged or missing (Big Data list skips items 5-7, 21-22).
- Unit 10, T1 = 2 (confidence 1): "monitoring students' attendance and ensuring their safety
  through biometric identification technologies in educational institutions" and
  "identifying customers in stores with modern cameras, analyzing their behavior" under
  public safety. Committed, no budget or named body. Main T1 finding; review 1 vs 2 and
  purpose.
- T1 = 1: unit 2 (forecasting suspicious customs operations, shadow economy), unit 4 (Central
  Bank fraud and risk monitoring), unit 11 (Face-ID for e-government access), unit 24
  (passenger movement data, constantly updated; movement-analytics rule). Units 25-26 "human
  movements" datasets T1 = 0 (no security purpose).
- Unit 3: ministries' data to the central "Big Data" database "in compliance with the legal
  requirements on personal data (including anonymization...)", T4 = 2 (1 defensible).
  Unit 4: Cybersecurity Center "unhindered access" to state databases excluding protected
  data, T2 = 0; mandatory "expert evaluation by the Center" of AI systems, purpose unstated,
  T4 = 1. Unit 16: personal-data security regulation due May 2025, T4 = 2.
- Unit 1 opens with the resolution header and unit 5 ends with the signature block; both
  coded normally (operative text). Units 7 and 11 exceed the 350-word ceiling.

### VIET1
- Decision 127/QD-TTg (national AI strategy to 2030), 22 units, mostly ministry task lists.
  No 3s, no RR, 1 at confidence 1 (unit 22, garbled appendix table of key programmes).
- Unit 12: T1 = 2 for the Ministry of Public Security to "utilize AI applications in national
  public security systems, immigration management systems and hi-tech crime prevention and
  control systems". Same unit and 19: ministries to draft legal documents on privacy, human
  rights and legal liability, content not described, T4 = 1.
- Unit 10: draft legal documents on sandboxes "with a separate legal framework serving the
  pilot application of AI", T2 = 2.
- T1 = 1 for "social management", "maintaining social order and safety", "national defense
  and security" (3, 4, 7, 11, 20). Unit 16: road traffic surveillance centres detecting
  vehicles and speed, T1 = 1 and T5 = 2 (people/things boundary). Units 17-18 (tourism
  planning from social-network viewpoints, bank fraud detection) T1 = 0 under purpose test.
- Unit 1: decision header ("Pursuant to" citations), front/back matter. Units 21-22 end with
  the entry-into-force clause, signature block and copyright lines.

### SLV1
- National AI Programme NpAI (2021), 151 units. No 3s, no RR, 6 at confidence 1 (SWOT table
  40-43, unit 68, governance organigram 115).
- Unit 97, T4 near miss: proposed regulation with "genuinely effective remedies" before the
  competent authorities, AI transparency and infringer liability; no class of party under
  obligation, so 2.
- T1 = 2: police in EU-funded AI projects for criminal investigations (87); Ministry of the
  Interior pilot on AI for policing effectiveness (91 measure, 150 instrument). Unit 151:
  EUR 500,000 Interior budget line without stated purpose, T1 = 0. Unit 68: "anti-fraud
  analytics" and "monitoring of public procurement", target unclear, T1 = 1; automatic
  document anonymisation T4 = 2. Unit 70: CAP "mandatory use of data mining tools", T5.
- Unit 86: security-authorities section with right to request review of AI decisions,
  identifiable decision-maker and periodic impact evaluation, T4 = 2 (benchmark 23 scored
  stated safeguards 1; review).
- T4 = 2 for EU instruments Slovenia supports or cites (EU ruling): HLEG/ALTAI (27, 98), EU
  Charter Art. 8 (79), Product Liability Directive (99), legal-framework analyses (83, 101),
  personal-data security project (63), national oversight plus certification (102). T6 = 2
  for EU programme participation (EuroHPC, AI4T/Erasmus+, data spaces, CyberSec4Europe).
- T2 = 2 for an "AI regulatory sandbox" given only as an example (74, 75).
- Front/back matter: 1-2 (document information, working-group list). Units 122-128 are
  Appendix 1, a stakeholder directory with addresses and emails, coded normally; may count
  as an annex of names under §6.2. Appendices 2-3 (129-151) are funding-instrument tables
  (mostly T5 = 2). Unit 118 lost a figure ("approximately EU million"); unit 72 has an
  abbreviation-expansion artefact ("NEMinistry of Defence-HD").

### UK1
- National AI Strategy 2021, 82 units. No 3s, no RR, 8 at confidence 1.
- T6 held at 2 by the Evidence Test (National Security and Investment Act as instrument,
  investors / hostile foreign investment as addressee, no prohibition or penalty stated):
  43 ("new powers to screen investments"), 46 ("swift and decisive action against
  potentially hostile foreign investment"), 79.
- Possible rollbacks, all RR = 0 because no intent to weaken is stated or T4 > 0:
  - Units 67-68: consultation on reforming UK GDPR / DPA 2018 including review of Article 22
    (automated decision-making rights), T2 = 2. Unit 68 also proposes mandatory public-sector
    algorithmic transparency, T4 = 2.
  - Unit 69: White Paper option "Removing some existing regulatory burdens", T2 = 2.
  - Unit 37: plan to "more explicitly permit" processing sensitive data for bias monitoring
    (loosening not scored under the removal rule); the anti-bias measure scored T4 = 2.
  Review 67-69 and 37 together.
- Visa routes T6 = 2 (28, 29); T2 = 1 for "fast-track" (28), T2 = 2 for removing the GBP
  50,000 investment requirement (29). T4 = 2 on named bodies (CDEI 23, procurement ethics
  assessment 59, ICO/CMA/EHRC 63, Turing guidance 77) sit on the 1-vs-2 boundary.
- Foreign: EU AI Act and Council of Europe framework as framing (71); Horizon Europe
  participation as the UK's own (35, T6 = 2). NSTIx national-security capability units
  13, 16 T1 = 1.
- Units 1-4: ministerial foreword (Kwarteng, Dorries), zeros. Unit 82: licence, ISBN,
  contacts, back matter. Two-column interleaving across many units (most readable,
  confidence 2; 44 and 53 fragmentary). Manifest row still has PENDING fields.

### ZAM1
- National AI strategy, 48 units, advisory and programmatic throughout. No 3s, no RR. 8 at
  confidence 1: implementation-plan and M&E tables interleaved (35-41, 48).
- T4 = 2: existing data privacy law and Data Commissioner (4), extending ZICTA's mandate to
  AI regulation and ethical compliance (11), ethics committees monitoring AI (22), KPIs for
  ethics-guideline compliance and data protection policy adoption (44; most contestable).
- Unit 11: "evolve regulations to enable the use of public cloud" loosens data residency,
  T2 = 1; data residency not treated as a rights protection, RR = 0. Unit 21: "reduce
  barriers to entry for investors", T2 = 1.
- AU strategy, UNESCO and OECD instruments as T6 = 1 framing. T6 = 2 for the Centre of
  Excellence as international-cooperation interface (29; 1 arguable).
- Units 45-47: M&E process text, marginal T5 = 1 (could be zeros). Unit 48 tagged
  exec_summary but is the M&E table and conclusion (segmentation tag error). Several
  section_paths are table cells. Unit 2 exceeds the 350-word ceiling.

### ZIM1
- National AI strategy, 113 units. No 3s, no RR. 22 at confidence 1 (interleaved SWOT,
  ecosystem, enabler, milestone, KPI and risk-matrix tables: 7-9, 61-63, 72-76, 80-84,
  90-91; unit 10 for ambiguity).
- Unit 10: Cyber and Data Protection Act to move "From Protection to Empowerment:
  Transitioning from defensive data protection to offensive data empowerment". Closest RR
  case; scored RR = 0, T4 = 1 because repeal, weakening or exemption is not stated. Review.
- Score-3 candidates failing the Evidence Test (no consequence or sanction): T4 in 38, 39,
  62, 90, 109 (mandatory bias testing, ethical impact assessments, risk-based AI Act,
  Data Protection Act compliance); T5 in 38, 41 (mandatory safety and carbon reporting).
- Regulatory sandbox mentions scored T2 = 2 under benchmark 11 (1, 40, 58, 62, 66, 71, 73,
  75, 83), lifting T2 across the document; only unit 67 describes "temporary regulatory
  flexibility". Unit 110 ("AI sandboxes and testbeds") T2 = 1.
- Unit 30: "smart surveillance" and "border management" in defence with a Defence AI
  Innovation Hub, T1 = 2 (no budget). Unit 91: "National Reality Check Platform - AI-powered
  truth-verification for media and government", T3 = 2. Unit 102: national AI regulator
  chaired by the Office of the President "to ensure cross-ministerial authority", able to
  "Enact ... regulations", T2 = 1. Unit 70: "independent" regulator under AISIO performance
  oversight, T4 = 2 (tension noted). Unit 62: content promoting "Zimbabwean Ethical Values",
  T3 = 1.
- Back matter: glossary (92-93), stakeholder list (94), references (96-97). Unit 93's "Data
  Sovereignty" glossary entry contains a policy statement (critical data must reside on
  local infrastructure) that is lost by the exclusion. Unit 95 mixes the stakeholder list
  with an Appendix C table (coded low). Appendix E (98-113, NDRC/AISIO organogram and roles)
  coded as substantive. Section paths 81-91 mislabelled "Pillar 2".

## Progress (units coded / units in file)

| doc_id | units | coded | RR=1 | conf=1 | status |
| :--- | ---: | ---: | ---: | ---: | :--- |
| USA_AIAP_2025 | 36 | 36 | 0 | 1 | done |
| DEU_AISTRAT_2018 | 93 | 93 | 0 | 2 | done |
| IND_NAIS_2018 | 150 | 150 | 0 | 18 | done |
| SGP_NAIS_2019 | 65 | 65 | 0 | 11 | done |
| SGP_NAIS2_2023 | 45 | 45 | 0 | 1 | done |
| AUS1 | 48 | 48 | 0 | 5 | done |
| AUSTRIA1 | 101 | 101 | 0 | 2 | done |
| AUSTRIA2 | 22 | 22 | 0 | 1 | done |
| Brazil1 | 106 | 106 | 0 | 6 | done |
| Bulgaria1 | 89 | 89 | 0 | 3 | done |
| Cambodia1 | 38 | 38 | 0 | 6 | done |
| CostaRica1large | 93 | 93 | 0 | 40 | done |
| Czech2 | 60 | 60 | 0 | 1 | done |
| Czech3 | 61 | 0 | 0 | 0 | not coded: non-strategy (rule 7) |
| DEN1 | 26 | 26 | 0 | 20 | done |
| EGY1 | 139 | 139 | 0 | 40 | done |
| EGY2 | 102 | 102 | 0 | 17 | done |
| EST1 | 16 | 16 | 0 | 14 | done |
| EST2 | 27 | 27 | 0 | 17 | done |
| ETH1 | 84 | 84 | 0 | 6 | done |
| FIN1 | 32 | 32 | 0 | 1 | done |
| GER2 | 47 | 47 | 0 | 0 | done |
| GHA1 | 81 | 81 | 0 | 13 | done |
| GRE2 | 3 | 3 | 0 | 1 | done |
| Greece1large | 146 | 146 | 0 | 86 | done |
| HUN1 | 3 | 0 | 0 | 0 | not coded: non-strategy (rule 7) |
| ICL1 | 25 | 25 | 0 | 0 | done |
| IRE1 | 120 | 120 | 0 | 86 | done |
| ISR1 | 90 | 90 | 0 | 5 | done |
| ITA1 | 69 | 69 | 0 | 35 | done |
| ITA2 | 57 | 57 | 0 | 5 | done |
| KEN1 | 91 | 91 | 0 | 60 | done |
| KEN2 | 163 | 0 | 0 | 0 | not coded: non-strategy (rule 7) |
| KOR1 | 108 | 108 | 0 | 22 | done |
| LES1 | 87 | 87 | 0 | 24 | done |
| LITH1 | 26 | 26 | 0 | 7 | done |
| LUX1 | 15 | 15 | 0 | 0 | done |
| MAL1 | 6 | 6 | 0 | 5 | done |
| MAL2 | 108 | 108 | 0 | 41 | done |
| Malta1 | 92 | 92 | 0 | 13 | done |
| MAUN1 | 73 | 73 | 0 | 9 | done |
| MAURITIUS2 | 113 | 113 | 0 | 12 | done |
| NIG1 | 108 | 108 | 0 | 9 | done |
| NOR1 | 95 | 95 | 0 | 0 | done |
| NZ1 | 23 | 23 | 0 | 15 | done |
| Poland1 | 74 | 74 | 0 | 7 | done |
| Portugal1 | 45 | 45 | 0 | 36 | done |
| Romania1 | 12 | 12 | 0 | 2 | done |
| RWA1 | 17 | 17 | 0 | 9 | done |
| SAU1 | 31 | 31 | 0 | 4 | done |
| SLV1 | 151 | 151 | 0 | 6 | done |
| SPAIN1 | 0 | 0 | 0 | 0 | not coded: segmentation failed |
| SPAIN2 | 84 | 84 | 0 | 43 | done |
| SWE1 | 24 | 24 | 0 | 0 | done |
| SWE2 | 19 | 19 | 0 | 7 | done |
| SWE3 | 12 | 12 | 0 | 9 | done |
| SWZ1 | 13 | 13 | 0 | 0 | done |
| THAI2 | 6 | 0 | 0 | 0 | not coded: non-strategy (rule 7) |
| THAI3 | 11 | 0 | 0 | 0 | not coded: non-strategy (rule 7) |
| UAE1 | 39 | 39 | 0 | 27 | done |
| UK1 | 82 | 82 | 0 | 8 | done |
| UZB1 | 26 | 26 | 0 | 13 | done |
| VIET1 | 22 | 22 | 0 | 1 | done |
| ZAM1 | 48 | 48 | 0 | 8 | done |
| ZIM1 | 113 | 113 | 0 | 22 | done |

Total in coding set: 3767 of 3767 units coded.
