# Weekly Log

One entry per week, newest first: what was done and by whom, decisions, what we learned, problems, and what is next.

---

## Week 7 (7–13 Dec): Evaluation preparation

| Done | By | Link |
|---|---|---|
| Prepared the study materials: protocol, consent form, task instruction, questionnaires (NASA-TLX, responsibility, SUS), interview guide, observation sheet |  | `evaluation/materials/` *(not yet uploaded)* |
| Wrote the analysis script that scores the app's logs against the answer keys and the questionnaires, tested on simulated data | | `evaluation/analysis/` *(not yet uploaded)* |

**Decisions**
- Main study: within-subject, A, B and C each with a different client file, counterbalanced order, 6–10 new participants.
- Measures: mistakes found, false rejections, time, responsibility question, NASA-TLX, SUS for Condition C.
- People who took part in the earlier tests do not take part in the main study.

**Learned:** our acceptance criteria from week 2 can be scored automatically from the app's logs, because participants now mark every statement.

**Problems:** the answer keys are in the public repository, so participants could find them. To fix before the study.

**Next (week 8):** pilot one session, run the main study, analyse the results, final presentation on Tue 15 Dec, report and code due Fri 18 Dec.

**AI tools:**
---

## Week 6 (30 Nov – 6 Dec): Initial user tests and Presentation 3

| Done | By | Link |
|---|---|---|
| Added to Condition C: sign-off dialog, source checks, claim sorting, "Changes since last year" tab, full-summary view | Alexandr Tichonov | [commit 72ac5fc](../commit/72ac5fc) |
| Updated the README with prototype status and setup instructions | Alexandr Tichonov | [README](../blob/main/README.md) |
| Initial user tests: 3 participants, two rounds, observation and short interview | [names] | |
| Prepared the slides for Presentation 3 | Muslima Akhmedova |  |
| Presentation 3 (Tue 1 Dec): live demo and initial user tests | Alexandr Tichonov| |

**Decisions**
- Participants found it hard to check the AI's claims about last year, so we added the "Changes since last year" tab and linked it from each claim.
- Made the audit log button clearer.

**Learned:** with only "sign off" and "reject" we could not measure which mistakes people found, so marking each statement is needed for the study (added in week 5).

**Problems:** the test participants are not representative users, and three is a small sample; we treat these tests as a pilot.

**Next (week 7):** study protocol, consent form, questionnaires, analysis plan.

**AI tools:**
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

**AI tools:** Claude Code for implementation, as declared in the README.

---

## Week 4 (16–22 Nov): Implementation - Prototype 1
| Done | By | Link |
|---|---|---|
| FastAPI backend and React frontend for Conditions A and B | Alexandr Tichonov | |
| Presentation 2 (Tue 17 Nov): project introduction, research, design | Muslima Akhmedova| |
| Revised the designs after feedback | Muslima Akhmedova | [Design](../blob/main/Design/design.md) |
| Updated the research documents and the user requirements | Hashir Sarfaraz Mian | [Research](../tree/main/Research) |

**Decisions:** start implementation of Condition C.

**Learned:** 

**Problems:** none recorded.

**Next (week 5):** prototype v1 and v2, automatic logging.

**AI tools:** None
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

**Problems:** none this week.

**Next (week 4):** Presentation 2 on Tue 17 Nov; start prototype v1 with the core checking flow (Alexandr Tichonov); pilot test with a classmate.

**AI tools:** AI was used to support with synthetic documents, storyboard, and the design document.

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

**Problems:** none this week.

**Next (week 3):** design phase: sketches, storyboard, wireframes and a tested low-fidelity prototype; synthetic documents; slides for Presentation 2.

**AI tools:** used for the research documents, as declared at the end of each file.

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
- Roles: project manager and research lead Hashir Sarfaraz Mian; design and documentation lead Muslima Akhmedova; implementation lead Alexandr Tichonov; evaluation leads Demirhan Demir and Alen Yildiz.

**Learned:** requirements must be testable, acceptance criteria must be set before testing, and AI use must be declared.

**Problems:** the brief was chosen at the end of the week, so the repository and plan were created at the start of week 2.

**Next (week 2):** create the repository and wiki; write the project plan; research related work and existing products; write the requirements.

**AI tools:** "None".