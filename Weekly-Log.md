# Weekly Log
 
One entry per week, newest first: what was done and by whom, decisions, what we learned, problems, and what is next.
 
---
 
## Week 8 (14–20 Dec): Final presentation, report and evaluation results
 
| Done | By | Link |
|---|---|---|
| Finalised the evaluation: removed pilot, practice, incomplete and repeated records; scored 18 tasks and 216 claim decisions against the answer keys; analysed the questionnaires and SUS; uploaded the anonymised data and responses | Demirhan Demir | [Evaluation](../tree/main/Evaluation) |
| Final presentation (Tue 15 Dec): results of the user study | Demirhan Demir | |
| Recorded the project demo video | Hashir Sarfaraz Mian | [Project-Demo-Video](../tree/main/Project-Demo-Video) |
| Report: 1 Introduction and research question, 2 Related work, 3 Users, scenarios and requirements, 7 Limitations and future work | Hashir Sarfaraz Mian |  |
| Report: 4 Design and rationale | Muslima Akhmedova |  |
| Report: 5 Implementation | Alexandr Tichonov |  |
| Report: 6 Evaluation | Demirhan Demir |  |
| Updated the README, Weekly Log and Contributions pages | Muslima Akhmedova | [README](../blob/main/README.md) |
| Uploaded the final submission on Moodle | Hashir Sarfaraz Mian | |
 
**Decisions**
- Participant ID P05 was used by two people by mistake; only the first person's submissions and survey answers are kept.
- Results are reported as indicative only, because of the small sample and unequal set difficulty.

**Learned:** Condition C found the most planted errors (73.3%, against 70.0% for A and 63.3% for B) and rejected the fewest correct claims (2.4%), but missed the 80% detection target. Its SUS score of 73.3 met the target of 68. Four of six participants preferred C, two preferred B.
 
**Problems:** six participants is a small sample, and the three client files were not equally difficult.
 
**Next:** final checks of the repository and wiki.
 
---
 
## Week 7 (7–13 Dec): Evaluation preparation and main study
 
| Done | By | Link |
|---|---|---|
| Evaluation method and study design: within-subject, each participant uses A, B and C with a different client file | Demirhan Demir | [Evaluation](../tree/main/Evaluation) |
| Prepared the consent form, participant instructions, post-task questionnaire (NASA-TLX, confidence, responsibility), SUS and final feedback questions | Demirhan Demir | [Evaluation](../tree/main/Evaluation) |
| Recruited participants and planned the counterbalanced order of conditions and client files | Demirhan Demir | |
| Ran a pilot session to check the app and the logging, then started the main study sessions | Demirhan Demir | |
| Hosted the app online so participants could take part without installing anything | Hashir Sarfaraz Mian | [Website](https://delegatingai.online/) |
 
**Decisions**
- Main study: six participants (P01–P06); each condition is paired with each client file twice.
- Measures: planted errors found, correct claims rejected, NASA-TLX, confidence, responsibility, SUS for Condition C, and final preference.
- The pilot checks the app and logging only and is not part of the results.
 
**Learned:** because participants now mark every statement, error detection can be scored directly from the logged decisions and the answer keys.
 
**Problems:** none recorded
 
**Next (week 8):** finish the analysis, final presentation on Tue 15 Dec, write the report.
 
---
 
## Week 6 (30 Nov – 6 Dec): Initial user tests and Presentation 3
 
| Done | By | Link |
|---|---|---|
| Added to Condition C: sign-off dialog, source checks, claim sorting, "Changes since last year" tab, full-summary view | Alexandr Tichonov | [backend](../commit/72ac5fc) |
| Updated the README with prototype status and setup instructions | Alexandr Tichonov | [README](../blob/main/README.md) |
| Initial user tests: 3 participants, two rounds, observation and short interview | Whole team | |
| Prepared the slides for Presentation 3 | Muslima Akhmedova |  |
| Presentation 3 (Tue 1 Dec): live demo and initial user tests | Alexandr Tichonov| |
 
**Decisions**
- Participants found it hard to check the AI's claims about last year, so we added the "Changes since last year" tab and linked it from each claim.
- Made the audit log button clearer.
 
**Learned:** with only "sign off" and "reject" we could not measure which mistakes people found, so marking each statement is needed for the study (added in week 5).
 
**Problems:** the test participants are not representative users, and three is a small sample; we treat these tests as a pilot.
 
**Next (week 7):** study protocol, consent form, questionnaires, analysis plan.
 
---
 
## Week 5 (23–29 Nov): Prototype v1 and v2
 
| Done | By | Link |
|---|---|---|
| Participant ID, automatic logging (audit log) and marking each sentence correct or incorrect in A and B | Alexandr Tichonov | |
| Condition C: claim cards, claim detail, sign-off gate and audit log | Alexandr Tichonov | [#17](../issues/17) |
| README: installation and run instructions | Alexandr Tichonov | |
 
**Decisions**
- Tech stack: React frontend and FastAPI (Python) backend, running locally; study documents loaded from the synthetic study-materials files.
- Every interaction is logged with a timestamp and an anonymous participant ID.
 
**Learned:** loading every condition from the same data file keeps the summary and the planted mistakes identical across A, B and C.
 
**Problems:** none recorded.
 
**Next (week 6):** remaining Condition C features, first user tests, Presentation 3.
 
---
 
## Week 4 (16–22 Nov): Implementation - Prototype 1
| Done | By | Link |
|---|---|---|
| FastAPI backend and React frontend for Conditions A and B | Alexandr Tichonov | |
| Presentation 2 (Tue 17 Nov): project introduction, research, design | Muslima Akhmedova| |
| Revised the designs after feedback | Muslima Akhmedova | [Design](../blob/main/Design/design.md) |
| Updated the research documents and the user requirements | Hashir Sarfaraz Mian | [Research](../tree/main/Research) |
 
**Decisions:** start implementation of Condition C.
 
**Learned:** -
 
**Problems:** none recorded.
 
**Next (week 5):** prototype v1 and v2, automatic logging.
 
---
 
## Week 3 (9–15 Nov): Design
 
| Done | By | Link |
|---|---|---|
| Created sketches, storyboard, user flow and wireframes for Conditions A, B and C in Figma. Built a clickable low-fidelity prototype of Condition C and tested it with 2 people. Wrote the design document and uploaded the images.  | Muslima Akhmedova | [Design](../blob/main/Design/design.md) |
| Created the synthetic client documents and AI summaries with planted mistakes for the study | Muslima Akhmedova | [study-materials](../tree/main/study-materials) |
| Prepared the slides for Presentation 2 | Muslima Akhmedova | |
 
**Decisions**
- Condition C will be a hybrid: a claim queue for decisions and sign-off, next to a document viewer with highlighted sources.
- The study uses three matched client files plus a practice file, so no participant sees the same file twice.
 
**Learned:** the low-fidelity test showed that the per-claim decisions and the blocked sign-off were understood without explanation.
 
**Problems:** none recorded.
 
**Next (week 4):** Presentation 2 on Tue 17 Nov; start prototype v1 with the core checking flow; pilot test with a classmate.
 
---
 
## Week 2 (2–8 Nov): Repository and research
 
| Done | By | Link |
|---|---|---|
| Created the GitHub repository, README and wiki. Added the Project Plan, Contributions and Weekly Log pages. Emailed the repository URL and chosen brief to the lecturer | Muslima Akhmedova | [README](../blob/main/README.md), [Project Plan](Project-Plan), [Contributions](Contributions) |
| Wrote the literature review | Hashir Sarfaraz Mian | [Literature review](../blob/main/Research/literature_review.md) |
| Wrote the analysis of existing solutions | Hashir Sarfaraz Mian | [Existing solutions](../blob/main/Research/analysis_of_existing_solutions.md) |
| Wrote the secondary user research analysis | Hashir Sarfaraz Mian | [User research](../blob/main/Research/secondary_user_research_analysis.md) |
| Wrote the user requirements with acceptance criteria | Hashir Sarfaraz Mian | [User requirements](../blob/main/Research/user_requirements.md) |
 
**Decisions**
- Within-subject study with three conditions (A plain answer, B sources and confidence, C our own design), counterbalanced order and a practice round.
- Acceptance criteria set before testing, for example at least 80% of planted errors found in Condition C and a SUS score of at least 68.
- User research is based on published user studies instead of our own interviews; this is stated as a limitation.
 
**Learned:** existing tools show sources but lack claim-by-claim decisions, a sign-off step and an audit record. This gap is the focus of our design.
 
**Problems:** none recorded.
 
**Next (week 3):** design phase: sketches, storyboard, wireframes and a tested low-fidelity prototype; synthetic documents; slides for Presentation 2.
 
---
 
## Week 1 (26 Oct – 1 Nov): Presentation 1 
 
| Done | By | Link |
|---|---|---|
| Prepared slides for the presentation | Alexandr Tichonov | |
| Gave the presentation on the lecture topic "Interacting with large language models: How much do we hand over?" | Alexandr Tichonov | |
| Chose brief 6, "Delegating to AI Agents: Interfaces That Make Checking Easy" | Whole team | |
| Agreed team roles | Whole team | [Contributions](Contributions) |
 
**Decisions**
- Brief 6, because it lets us study over-trust in AI output and responsibility with a within-subject study and planted errors.
- Roles: project manager and research lead Hashir Sarfaraz Mian; design and documentation lead Muslima Akhmedova; implementation lead Alexandr Tichonov; evaluation lead Demirhan Demir.
 
**Learned:** requirements must be testable, acceptance criteria must be set before testing, and AI use must be declared.
 
**Problems:** the brief was chosen at the end of the week, so the repository and plan were created at the start of week 2.
 
**Next (week 2):** create the repository and wiki; write the project plan; research related work and existing products; write the requirements.
 
