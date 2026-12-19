# TalentBridge CV Screening Workflow (n8n + AI)

An n8n automation that takes in job applications, checks for duplicates, uses AI to read each CV against the job requirements, and sorts every applicant into a review queue. A recruiter makes every final decision.

Built as the capstone project for the Incubator Hub AI Automation Training, by a team of seven that I led.

**Demo video:** [Watch on Loom](https://www.loom.com/share/7e489e871f52430798a083de7c746b0b)

![Workflow diagram](images/workflow_diagram.png)

---

## The problem

TalentBridge Recruitment (a fictional company) is hiring a Customer Support Associate. Its staff read every CV by hand, compare it with the requirements, type details into a spreadsheet and build a shortlist. With many applicants this is slow and inconsistent, and duplicate or incomplete applications slip through.

The job has four requirements:

1. A secondary-school qualification or higher
2. Customer-facing or administrative experience
3. Clear written communication
4. Availability for the stated work arrangement

## How it works

The system is four connected n8n workflows that share two data tables.

| Workflow | What it does |
| --- | --- |
| `Checking for duplicates` | Application form with a PDF CV upload. Looks up the email; a repeat applicant gets a "duplicate application" email and stops there. A new applicant is saved, gets a confirmation email, and is passed on. |
| `Reading the CV` | Extracts the PDF text. Google Gemini checks it against the four requirements and returns three lists: evidence found (with proof from the CV), evidence missing, and points that need a closer look. |
| `Capstone-Routing` | Puts each applicant in one queue: **Meets stated criteria**, **Needs human review** or **Missing information**. Anything unclear falls through to human review. Saves the result to the `candidates` table. |
| `Recruiter Review` | A form where the recruiter picks Shortlist, Reject or Request info and must write a reason. The record is updated with the decision and the time. |

### What the AI is allowed to do

- It reads and organises evidence from the CV and the form. It does not decide who is hired.
- Every point it records comes with proof or a reason, so a person can check it.
- It is told not to guess. A vague claim ("customer service experience" with no dates) is flagged for review.
- It checks only the four job requirements and ignores age, gender, marital status, religion and other personal details. The `candidates` table has no columns for them.

## Test results

Seven fictional applicants went through the live form with PDF CVs.

| Applicant | Test case | Result |
| --- | --- | --- |
| Daniel | Meets all requirements | Meets stated criteria; shortlisted |
| Grace | CV lists age, religion and marital status | Meets stated criteria; personal details ignored |
| Amara | Strong CV, start date in the future | Needs human review (availability flagged) |
| Zainab | No availability given | Missing information |
| Chiamaka | Vague experience, no dates or employers | Needs human review |
| Samuel | Form says full-time, CV says weekends only | Needs human review (mismatch flagged) |
| Peter | No relevant experience | Needs human review, then rejected by the recruiter |
| Duplicate | Same email submitted twice | Duplicate email sent; no new record |
| Recruiter form | Decision without a reason | Form will not submit |

## Errors we hit and how we fixed them

| Error | Cause | Fix |
| --- | --- | --- |
| `Form Title is required` | Form title left empty | Added a title |
| `Workflow was changed by someone else` | Same workflow open in two tabs | Closed one tab, saved again |
| `Problem submitting response` | Test form had stopped listening | Run the workflow before each test submission |
| `Provided parameter is not a string or binary data object` | PDF step pointed at the wrong file name | Set it to the form's file field, `CV_upload_` |
| `expects a binary file 'CV_upload_', but none was found` | The duplicate lookup replaced the form data, so the CV was dropped | Added a Code step that passes the original form answers and CV forward |
| `At least one value has to be added under 'Values to Send'` | A Google Sheets step had no columns mapped | Mapped the columns |
| `Model output doesn't fit required format` | The AI did not always return all three lists | Retry on fail, plus a prompt rule to always return all three lists |

The main lesson: open the Executions log of the workflow that actually failed. An error shown in one workflow often started inside another.

## Repository contents

```
workflows/        the four n8n workflow JSON files
test-data/        fictional test CV PDFs, one per test case
images/           workflow diagram, workflow screenshots and error screenshots
docs/             project documentation (PDF)
```

## Run it yourself

1. In n8n, import the four JSON files from `workflows/` into one project.
2. Create two data tables, `Talentbridge_applications` and `candidates`. Column names for `candidates` are listed in the full documentation.
3. Add three credentials: Google Gemini, Google Sheets and Gmail. Re-select them in the nodes that use them.
4. In `Reading the CV` and `Capstone-Routing`, check that the first node is "When Executed by Another Workflow", and re-select the target workflow in each Execute Workflow node.
5. Run `Checking for duplicates`, open the test form, and submit one of the CVs from `test-data/`.

No credentials or real personal data are included in this repository. All applicants and CVs are fictional.

## Limitations

- Duplicates are matched by email only.
- The AI can misread a messy CV, which is why a person checks every result.
- The reference number in `candidates` differs from the ID in the confirmation email.

## Team

Built by Group 92, Incubator Hub AI Automation Training (December 2026). Team lead: Johnpaul Ehiemere ([@jpce-1](https://github.com/jpce-1)).
