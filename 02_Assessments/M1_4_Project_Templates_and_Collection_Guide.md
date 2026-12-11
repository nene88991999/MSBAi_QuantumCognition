# Project Templates and Collection Guide

Companion to M2A2 and M4A1  |  Editable Working Templates

Use these shared team templates to turn a company decision into a reproducible audit. Replace the response prompts with your own work. The six-condition design below matches the supplied Project Audit Starter notebook and keeps the additional interference comparison explicit.

## Team and Individual Responsibilities

Use the team assigned in Canvas. Submit one proposal, report, deck, executed project notebook, and set of supporting records per team. Each student completes the three discussions, Module 3 practice, oral defense, and reflection individually. The proposal and report receive shared team scores; oral-defense and reflection scores reflect each student’s work.

## Proposal Template

### Company Decision

State the company, the decision owner, the choice to be made, and the measurable outcome. Explain what public evidence establishes the setting. Response: [write here].

### Research Question and Population

State what you want to learn about the questioning process. Identify the people relevant to the eventual business decision and why model responses could help prepare a human study. Response: [write here].

### Frames and Questions

Explain why frame A and frame B matter in this setting. Give the exact background facts and the exact wording of A, B, and F. Each question must have a clear yes-or-no answer. Define yes as 1 and no as 0, or document a different fixed coding. Response: [write here].

### Prediction and Rival

State the direction you predict for F when A and B are reversed. Name the strongest rival, what else it predicts, and the comparison or observation you will use to examine it. Response: [write here].

### Decision Rules

Record the meaningful F difference and the q tolerance in percentage points. State the planned action for a small precise result, a meaningful result, a failed model prediction, and an unresolved result. Response: [write here].

## Worked Decision Rules

Consider an invented retailer testing convenience-first versus privacy-first questions about a shopping assistant. Let F denote enabling the assistant. For this illustration only, the team treats 5 percentage points as a meaningful F difference and sets a separate q tolerance of ±5 points. Actual teams justify both choices before collection. The rows below are alternative possible results, not observations or power forecasts. All numbers are percentage points.

The strongest rival in this example is answer carryover: a respondent tries to stay consistent with an earlier answer. The planned check compares the F order effect in constructed interviews with the corresponding isolated-item baseline. Carryover predicts a larger difference when earlier answers remain available. That pattern also fits other state-updating explanations, so this check alone cannot identify the mechanism. The table applies this rival check to the required panels.

| Possible Result | Intervals and Bracket Check | Planned Action and Rival |
| --- | --- | --- |
| Small and precise | 95% F interval: [−2, 2]. 95% q interval: [−3, 3]. Both direct-minus-conditional intervals include zero. | Keep the current order for this tested setup. No resolved bracket violation. Check the planned answer-carryover prediction before generalizing. |
| Meaningful; q within tolerance | 95% F: [8, 16]. 95% q: [−3, 3]. 97.5% direct-minus-conditional intervals: [2, 10] and [9, 17]. | Order matters in the model panel; direct responses exceed both conditional rates. Examine the answer-carryover rival. Recommend human validation before rollout. |
| q outside tolerance | 95% F: [7, 15]. 95% q: [7, 11]. Both direct-minus-conditional intervals include zero. | The restricted QQ prediction fails this check. Revise that model claim and examine the planned carryover test. A broader process-dependent explanation remains possible. |
| Unresolved | 95% F: [−12, 18]. 95% q: [−10, 12]. A conditional group is empty, so a bracket interval is unavailable. | Report an unresolved verdict. Check coding and the sample plan; seek approval for further collection if feasible. The rival is also unresolved. |

Read each interval against its own frozen threshold. An interval spanning zero may also include important effects. Practical agreement with q requires an interval contained within its tolerance; a small q does not identify a quantum mechanism. A supported bracket violation requires both adjusted direct-minus-conditional intervals to lie strictly on the same side of zero. Bracket evidence can change the interpretation even when the F order effect is small. These checks have no single joint 95% guarantee; if different parts remain unresolved, retain that qualification in the recommendation.

## Six Conditions for the Audit

A and B are the two framing questions; F is the final decision question. Every condition receives the same background information and uses the same coding. Each persona has a fresh interview in every condition. Randomize the run schedule so condition is not confounded with time or model changes.

| Condition Code | Procedure | Role |
| --- | --- | --- |
| isolated_AB | A, B, and F in three fresh conversations | Baseline with an A-first label |
| isolated_BA | B, A, and F in three fresh conversations | Baseline with a B-first label |
| constructed_AB | A then B then F, retaining earlier answers | A-first sequential interview |
| constructed_BA | B then A then F, retaining earlier answers | B-first sequential interview |
| direct | F alone in a fresh conversation | Direct decision rate |
| assessed | A then F, retaining the A answer | Weights and conditional decision rates |

The baseline’s A and B pair is assembled from isolated calls, so its q is a procedural check rather than a sequential-interview test. Interference belongs to the separate direct-versus-assessed comparison. Do not construct it from the A-B-F and B-A-F groups alone.

## Persona Grid and Sample Plan

List fictional persona descriptions relevant to the market. Use the same list in every condition, with one complete interview per persona per condition for this starter design. The notebook resamples each persona and its six records together. If you use repeated interviews, unequal weights, or a different allocation, agree on the analysis with the instructor before collecting the main data.

A planning example uses 24 persona descriptions, giving 144 condition records and 360 one-question model calls. This is a workflow pilot, not a power guarantee. Start with a small technical pilot, estimate cost, and freeze the main sample within the approved budget. Small or empty conditional groups can make the bracket unresolved. More calls from the same narrow grid do not establish representativeness of people.

## Collect and Preserve the Responses

Use Lumen in VS Code with the accompanying Lumen Collection notebook. Its dry run works offline. After the teaching team confirms the model and settings, use a separate technical pilot and then the main run. The Lumen Collection Guide explains account setup, the fixed retry rule, budget checks, and export. Preserve the context rules below: isolated questions start fresh; constructed and assessed interviews retain their own earlier answers.

## Prompt Template

Use the following neutral instruction with your own background facts and persona description: “For this fictional respondent exercise, answer as the person described. Use the supplied background facts. Answer the question with YES or NO only.” Do not name the expected effect, desired company outcome, QQ value, or simulator regime.

1. Freeze the exact persona descriptions, facts, questions, instructions, model version, settings, and retry rule. Save a dated copy before the main run. A model-generated persona description should be reviewed and recorded like any other AI contribution.

2. Shuffle the persona-condition run schedule. In isolated conditions, start a new conversation for each item and include only the common facts, persona, and current question. In constructed and assessed conditions, retain the actual prior questions and answers. The direct condition contains only F.

3. Save the raw output from every call before coding it. Use one fixed rule for valid YES and NO responses. Set a maximum number of retries in advance, retain failed attempts, and identify which valid response is included. Never replace an inconvenient valid answer.

4. Record one analysis row per complete condition interview. Include a unique interview ID, persona ID, condition code, A, B, and F answers where asked, and a path to the raw interview record. Use null for questions not asked. Keep model settings and timestamps in the raw record.

5. Check counts before analysis. The starter requires all six conditions for every retained persona, with no duplicates. If a record remains missing, document the cause and any exclusion of the whole persona from the matched analysis. Report all attrition and discuss how it could affect the result.

The raw interview file should contain every system and user message, every model reply, model and provider identifiers, settings, timestamps, and retry history. Do not put API keys or confidential company material in the repository. No human recruitment is required for this assignment.

## Calculate and Interpret the Results

Use rates between 0 and 1 for calculation. Multiply a difference by 100 to report percentage points. Keep A in rows and B in columns in both answer tables.

| Quantity | Calculation and Denominator |
| --- | --- |
| Main Order Effect | F yes count divided by complete interviews in A-first, minus the corresponding rate in B-first. |
| QQ Statistic q | Within each order, add A yes B yes and A no B no counts and divide by that order’s complete interviews. Subtract B-first agreement from A-first agreement. |
| Assessed Weight | A yes count divided by all complete assessed interviews. The A no weight is the remainder. |
| Conditional Rates | F yes among A yes divided by the A yes assessed count; F yes among A no divided by the A no assessed count. |
| Weighted Prediction | Multiply each conditional rate by its assessed weight and add. With these same records, this equals the overall F yes rate in the assessed condition. |
| Interference | Direct F yes rate minus the weighted prediction. This is a cross-procedure comparison. |
| Bracket | The smaller and larger conditional rates are the endpoints. Compare the direct rate with both using direct-minus-conditional differences. |

The fixed-rate benchmark assumes the assessed response rates carry over to direct decisions. A direct rate outside both endpoints challenges that assumption. Interference can be nonzero while the direct rate stays inside the bracket. Report both comparisons and their uncertainty.

For the provided matched design, resample persona IDs with replacement and retain all six records for each selected ID. This preserves answer pairs and cross-condition links. A 95% interval is a property of a repeated-sampling procedure under its assumptions. For model outputs, the interval describes the chosen resampling scheme and tested grid; it does not quantify uncertainty about human customers.

## Persona-Cluster Bootstrap: A Short Reference

A cluster is the six-record block belonging to one fictional persona. With 24 complete personas, one bootstrap draw selects 24 persona IDs with replacement and carries every selected persona’s six records into the calculation. If a persona is selected twice, its whole block contributes twice. For example, a three-persona draw might select P2, P2, P1; P3 is absent from that draw. Do not drop repeated selections or sample the six conditions separately.

Recalculate F differences, q, the direct and assessed comparison, and bracket contrasts from each draw. The supplied starter uses 95% pointwise percentile intervals for the main statistics and 97.5% intervals for each of the two bracket contrasts. The latter adjustment targets approximately 95% simultaneous coverage for that pair only. Check the draw count and seed recorded in your run. Sparse subgroups can leave intervals unavailable; adding bootstrap draws does not create new response information.

This procedure preserves dependence within the tested persona grid. It does not turn fictional descriptions into a representative sample of customers. Use the Project Audit Starter for the shared audit and keep the individual M3A2 practice separate. In your defense, be ready to point to the persona ID, condition, denominator, and saved input behind a result.

## Report and Log Templates

## Report Outline

1. Decision and recommendation: name the company action, owner, and condition for review.

2. Design: identify the model setup, persona grid, questions, conditions, sample sizes, coding, and departures from Project Part 1 (M2A2).

3. Results: provide counts, answer tables, main effects, q, direct and assessed rates, interference, bracket contrasts, and intervals. Interpret them against the frozen rules.

4. Rival and scope: report the rival check, state the evidence tier, and identify what a human validation study would need to establish.

5. Revision: explain one retained or changed judgment and the evidence supporting it. Link the detailed logs and reproducible notebook.

## Agency and Consumer Interests in a Recommendation

The following is an illustrative paragraph about the same invented retailer. It describes a possible Tier 2 finding, not collected evidence: “In our model panel, the order of convenience and privacy questions changed the enablement rate under the saved prompts. We recommend that the product owner test a screen that lets people review both considerations and decline or revise their choice. Our agency criterion is whether users can act on reasons they endorse and can effectively revise or refuse the recommendation. A human comparison would need to examine understanding, reasons for choosing, and whether the controls work in practice. Higher enablement alone would not establish improved consumer welfare. That claim also requires evidence about benefits, privacy costs, and how users value those consequences. Review the interface decision after that human comparison.”

Adapt the reasoning to your own decision. State the affected person, the control or reason that matters, the outcome used to judge benefit, and the evidence needed. This interpretation uses the existing project results and adds no collection arm.

## AI Attribution Log Entry

Copy this entry for each substantive use. Link the full prompts and outputs when they are lengthy. Model calls used as audit data may be grouped by a recorded batch, provided every call remains traceable.

Date and task: [response]
Tool provider and model version: [response]
Settings and prompt or raw-file reference: [response]
Output used and location in submission: [response]
Member who used the tool and member who checked the result: [response]
Verification and sources checked: [response]
What you changed or rejected and why: [response]

## Contribution Record Entry

Task and date: [response]
Member responsible: [response]
Work produced and file or commit: [response]
Member who checked the work and result of the check: [response]
Decisions agreed by the team: [response]

Record substantive contributions as the work proceeds. All members review the final submission and prepare to explain the full audit. The contribution record supplies evidence for reflection, peer engagement, and instructor review. It is not a separate graded item. The confidential teammate evaluation is worth 4%; submit it only through the instructor-only Canvas assignment. Ratings do not automatically adjust team scores, and commit counts do not determine grades.

### GitHub Reviews

Use issues or the contribution log to assign substantive work and a reviewer. Commit the frozen plan before collection, document reviews of code and interpretation, and record paired work even when one person commits. Commit counts do not determine understanding or grades. Keep raw records and graded work in the approved private team repository; inspect notebook outputs before committing.

## Revision Record Entry

Date and stage before or after relevant results: [response]
Original claim or design choice and version: [response]
Evidence or feedback prompting review: [response]
Revised or retained judgment and reason: [response]
Consequence for the client recommendation: [response]

## Notebook and File Setup

Open M1_4_Project_Audit_Starter.ipynb. Its default mode uses labeled simulated demonstration data so you can check the workflow without an API key. For your project, switch to the model-data mode and supply your collected JSON file. The notebook stops if required conditions or records are missing. A successful demonstration run is still Tier 1.

## Analysis Record Template

The input file is a JSON list of interview records. Use the following fields for each record. The notebook creates a clearly labeled example file that you can inspect; the example is simulated and cannot serve as your Tier 2 submission.

| Field | Value |
| --- | --- |
| interview_id | Unique text identifier for this condition interview |
| persona_id | Same identifier for the same fictional persona across all six conditions |
| condition | One of the codes under Six Conditions for the Audit |
| A and B | 0 or 1 when asked; null when not asked |
| F | 0 or 1 in every condition |
| raw_file | Relative path to the saved raw interview JSON file |

## Repository Submission Check

Keep the completed main-run folder intact so each raw_file path resolves from interviews.json. Rerun the analysis from saved records; submission does not require new API calls. In the approved private repository, include the frozen Project Part 1 plan, executed notebook and outputs, report/deck, and attribution, contribution, and revision logs. The README names the evidence tier, input path, software, and run steps. Verify that the instructor has access and submit the repository URL plus exact commit identifier in Canvas.

Before committing, inspect the staged changes for keys, personal data, unintended raw outputs, and named teammate evaluations. Set up .gitignore with the private team repository before the first student commit. An ignore rule does not remove a file already tracked. Use the GitHub Student Workflow for the commit and review steps. The one-persona sample in 06_Python/examples/one_persona_dry_run shows the output layout using offline constructed responses only; it cannot be submitted as model evidence.

## Suggested Repository Contents

Keep the team’s frozen proposal and questions, persona grid, model-data JSON, raw interview records, executed notebook, result tables, report, slides, attribution log, contribution record, and revision log in clearly named folders in the approved private submission repository. Add a README that identifies the evidence tier, software, input file, and steps for rerunning the analysis. Use a commit identifier to identify the submitted version.

The analysis uses Python and NumPy and makes no API calls. Collect with the Lumen Collection notebook, then keep the completed main run folder together. Set DATA_FILE in the Project Audit Starter to interviews.json and complete its metadata and frozen thresholds. Dry-run and pilot records are labelled and cannot serve as main project data. Use the Lumen Collection Guide for setup and troubleshooting.

## Pilot and Plan Approval

Submit the dated frozen plan in Canvas as an ungraded upload by Sunday of Module 4 and save the same version in the private team repository. Nathan Yang reviews the plans and aims to respond within 24 hours of the deadline. Early submissions are welcome. Wait for his approval before starting main collection in Module 5.
