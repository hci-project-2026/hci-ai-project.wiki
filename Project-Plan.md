# Project Plan
 
**Name of the project:** Delegating to AI Agents: Interfaces That Make Checking Easy
**Team:** Muslima Akhmedova, Demirhan Demir, Hashir Sarfaraz Mian, Alexandr Tichonov
**First draft:** 2 Nov 2026 · **Last updated:** 21 Dec 2026
 
Sections 1–13 are the plan as written before testing, including the acceptance criteria, which were not changed afterwards. Section 15 shows how the plan turned out.
 
## 1. Problem
More and more work is delegated to AI agents (e.g. "summarise this client's credit file and flag anything that differs from last year"). The human's job changes from doing the work to checking the AI's result and being responsible for it. People tend to over-trust fluent answers, and checking long documents is slow. We will design and test an interface for delegating a document task to an AI agent that makes mistakes easy to find and makes responsibility clear.
 
## 2. Users
Analysts, clerks and managers who delegate document-heavy work (finance, law, insurance, healthcare administration). Study participants will be classmates from the HCI course, plus anyone with document-checking experience we can recruit
 
## 3. Scenarios
- **Scenario A:** The user asks the agent to summarise a client file and flag differences from last year, then checks the summary against the source documents.
- **Scenario B:** The user approves or rejects the agent's draft before it is sent to a client. A record shows who decided what.
 
## 4. Research question
Do interfaces that show sources, uncertainty and a clear sign-off step help people (1) find AI mistakes better and (2) know who is responsible, compared with an interface that shows only the AI's answer?
 
**Hypotheses**
- H1: Users find a higher share of planted errors with source links, highlights and confidence notes than with plain answers.
- H2: Users are better able to say who is responsible when there is an explicit sign-off step and audit log.
 
## 5. Conditions (within-subject)
| Condition | Description |
|---|---|
| A | Plain AI answer only (baseline) |
| B | Answer with source links, highlights and a confidence note |
| C | Our own design: checking workflow, side-by-side evidence, approval step and audit log |
 
Every participant tries all conditions, with different documents and different planted errors in each. Order is counterbalanced and each participant starts with a practice round.
 
## 6. Requirements (testable) and acceptance criteria
Defined before testing. 
 
| ID | Requirement | Acceptance criterion |
|---|---|---|
| R1 | Users can find planted errors in the AI summary | In condition C, users find at least 80% of planted errors; and at least 20 percentage points more than in condition A |
| R2 | Users do not reject correct statements without reason | Wrongly rejected correct statements: no more than 10% in B and C |
| R3 | Checking is not too slow | Median time per document is no more than [5] minutes in C |
| R4 | The agent never sends or changes anything important without explicit human approval | 100% of send actions in testing require an approval click (verified in logs) |
| R5 | An audit trail records what the agent did, what the human checked and who approved | A person outside the team can reconstruct who approved what from the log alone in under 2 minutes |
| R6 | Users know who is responsible | At least 80% of participants correctly name the decision-maker after a task in C |
| R7 | The final design is usable | SUS score of at least 68 (average) for condition C |
| R8 | Data protection | Only synthetic documents are used; no real personal or client data anywhere in the repo |
| R9 | Accessibility | Highlights do not rely on colour alone; the app is keyboard-usable and has readable contrast |
 
## 7. Measures
Primary (logged automatically in code):
- Share of planted errors found (missed errors indicate over-trust)
- False rejections (indicate under-trust)
- Time per document
 
Questionnaires and interview:
- Who is responsible? (participants answer per task)
- Confidence in the result (Likert 1-5)
- SUS for the final design
- NASA-TLX if workload turns out to matter
- Short follow-up interview
 
## 8. Prototype plan
- **Stack:** React (Vite) frontend and FastAPI (Python) backend; runs on a laptop and on an Ubuntu lab computer.
- **Documents:** a small set of synthetic documents (credit file, contract, statement), with deliberately planted errors in the AI summary.
- **Agent (simulated):** pre-written summaries with planted errors, or a local LLM (e.g. Ollama). We will state clearly in the README which parts are simulated.
- **Logging:** inspected sources, approvals, rejections and timestamps.
- **Stretch:** "what changed since last year" view; hints on which claims most need checking.
 
## 9. Design principles to apply
Visibility and feedback, human control, error tolerance, calibrated trust, responsibility.
 
## 10. Study and ethics
- At least 5 participants (aim for 10), within-subject, counterbalanced order, practice round first.
- Written informed consent, the right to stop at any time, anonymised data only.
- Synthetic data only. We never publish names, signed consent forms, photos or recordings.
 
## 11. Roles
| Role | Person | Second Person |
|---|---|---|
| Project manager | Whole team |  |
| Research lead | Hashir Sarfaraz Mian | |
| Design lead | Muslima Akhmedova |  |
| Implementation lead | Alexandr Tichonov | |
| Evaluation lead | Demirhan Demir |  |
| Documentation lead | Hashir Sarfaraz Mian | |
 
(One person can take two. Everyone takes part in everything.)
 
## 12. Timeline
| Week starting | Plan | Output |
|---|---|---|
| 26 Oct | Choose brief, repo and wiki, roles, plan | This plan |
| 2 Nov | Related work, existing products, interview or survey 3-5 users, requirements | Requirements list, related-work notes |
| 9 Nov | Sketches and storyboards, low-fidelity prototype tested with 2-3 people | Design rationale |
| 16 Nov | Prototype v1, pilot test. **Slides due Mon 16 Nov, presentation Tue 17 Nov** | Prototype v1 |
| 23 Nov | Remaining conditions, logging, study materials | Prototype v2, study protocol |
| 30 Nov | First user tests. **Slides due Mon 30 Nov, presentation Tue 1 Dec** | First data |
| 7 Dec | Main study, analysis, final improvements | Results |
| 14 Dec | **Slides due Mon 14 Dec, presentation Tue 15 Dec.** Final code and report due **Fri 18 Dec, 23:59** | Final delivery |
 
## 13. Risks
| Risk | Mitigation |
|---|---|
| Too few participants | Recruit early; classmates are fine, and we will state this in the limitations |
| Scope too large | Pre-written agent outputs first, LLM only if time allows |
| Installation problems on Ubuntu | Test on a lab computer every week |
| Team member unavailable | Shared tasks on the board, everyone understands the whole project |
 
## 14. AI-use statement
The AI tools we used, and for which parts, are listed in the [README AI-use statement](https://github.com/hci-project-2026/hci-ai-project#12-ai-use-statement) and in the report. Every member can explain the work they committed.
 
## 15. How the plan turned out
 
**Timeline**
 
| Week starting | Planned output | What happened |
|---|---|---|
| 26 Oct | This plan | Brief chosen, roles agreed, Presentation 1 given |
| 2 Nov | Requirements list, related-work notes | Done: literature review, 11 existing tools, requirements. We used published user studies instead of our own interviews (a limitation) |
| 9 Nov | Design rationale | Done: three alternatives, storyboard, wireframes, clickable prototype tested with 2 people, synthetic study documents |
| 16 Nov | Prototype v1 | Done: Conditions A and B; Presentation 2 |
| 23 Nov | Prototype v2, study protocol | Done: Condition C, logging, sentence marking in A and B |
| 30 Nov | First data | Done: two rounds of tests with 3 participants; Changes tab and clearer audit log added; Presentation 3 |
| 7 Dec | Results | Study materials, pilot and main study (Demirhan Demir) |
| 14 Dec | Final delivery | Evaluation finalised, final presentation, report written and submitted |
 
**Changes to the plan**
- The agent is simulated with pre-written summaries; no LLM was used.
- NASA-TLX was used after every task.
- The main study had six participants (P01–P06), within the planned 5–10.
 
**Results against the main acceptance criteria**
 
| ID | Criterion | Result | Met? |
|---|---|---|---|
| R1 | At least 80% of planted errors found in C, and 20 points more than A | C 73.3%, A 70.0% | No |
| R2 | No more than 10% of correct statements rejected in B and C | B 4.8%, C 2.4% | Yes |
| R7 | SUS of at least 68 for C | 73.3 | Yes |
 
The other criteria are discussed in section 6 of the report.