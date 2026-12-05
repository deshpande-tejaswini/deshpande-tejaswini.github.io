# Project brief: AI-assisted release notes workflow

**Status:** Concept project — not yet implemented or measured  
**Domain:** Fictional enterprise SaaS product  
**Portfolio themes:** Technical documentation, AI workflow design, editorial governance

## 1. Problem statement

Product and engineering teams often share release information in different formats: issue summaries, sprint notes, change descriptions, and defect fixes. Turning these inputs into consistent, user-focused release notes can require repeated clarification, rewriting, and editorial review.

## 2. Proposed workflow

1. Collect approved, non-confidential source inputs.
2. Normalize each change into a structured record: feature, user impact, availability, prerequisites, and supporting reference.
3. Use an AI prompt to draft release-note entries in the approved style.
4. Check every statement against the source material.
5. Have a writer or subject-matter expert review technical accuracy, audience relevance, terminology, and claims.
6. Publish only after the normal product approval process.

## 3. Example input (fictional)

- Change: Users can now filter the appointments list by provider.
- User impact: Staff can narrow the list to appointments assigned to a selected provider.
- Availability: Available to users with appointment-list access.
- Limitation: The filter does not change appointment assignments.

## 4. Example output (draft)

**Filter appointments by provider**

You can now filter the appointments list by provider to find appointments assigned to a specific provider more quickly. The filter changes the list view only; it does not reassign appointments.

**Review note:** Confirm exact permission requirements and supported product versions with the product owner before publication.

## 5. Human review checklist

- Is every statement supported by an approved source?
- Does the entry explain the user benefit without exaggeration?
- Are availability, permissions, and limitations correct?
- Are product terms consistent with the style guide?
- Are steps or prerequisites missing?
- Has the appropriate subject-matter expert approved the content?

## 6. How this case study will be evaluated

Do not claim time savings until the workflow is tested. If measured, record the baseline and assisted drafting time across comparable samples, the number of factual corrections, review rounds, and reviewer feedback.

## 7. Evidence to add

- Sanitized fictional source inputs
- Prompt and prompt version
- AI draft and edited final version
- Review checklist
- Short screen-recorded walkthrough
- Evaluation notes and measured results, if available
