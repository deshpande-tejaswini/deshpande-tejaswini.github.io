# AI-Powered Release Notes Generator

**FlowSphere 4.2 | Enterprise SaaS | Independent portfolio demonstration**

## Executive summary
Engineering tickets often lack consistent terminology, customer impact and publication details. This project demonstrates a prompt-driven workflow that converts synthetic tickets into customer-facing drafts and a separate editorial review report. It requires only a standard conversational AI interface and manual review; it is not an integrated Jira application or autonomous publishing system.

## Approach
1. Collect and sanitize engineering inputs.
2. Apply the reusable master prompt and classify each change.
3. Draft confirmed customer-facing changes; hold incomplete or sensitive items.
4. Reconcile every ticket against the editorial report.
5. Obtain product, engineering and editorial approval before publication.

## Reproduce the demonstration
Open [master prompt](master-prompt.md) and paste it into a new ChatGPT conversation. Append [sample tickets](sample-jira-tickets.md). Save the response and compare it with [sample AI output](ai-generated-release-notes.md). Use the [validation checklist](validation-checklist.md) and [evaluation report](evaluation-report.md). Repeat with fresh conversations to assess consistency.

## Deliverables
- [Synthetic source dataset](sample-jira-tickets.md)
- [Reusable master prompt](master-prompt.md)
- [Illustrative manual-style baseline](manual-release-notes.md)
- [AI-generated sample and editorial report](ai-generated-release-notes.md)
- [Quality and governance checklist](validation-checklist.md)
- [Evaluation protocol and results template](evaluation-report.md)
- [Video demonstration script](demo-script.md)

## Leadership and governance
The proposed documentation lead owns style rules, review criteria and escalation. Product owners confirm user impact and availability; engineering verifies behavior; security reviews security disclosures; editorial reviewers approve language and traceability. AI output is never automatically published. Use only authorized, sanitized data in approved tools.

## Results and limitations
The included sample demonstrates four draftable changes, three held changes and one excluded internal change. This is a single assistant-generated example, not a separately executed or independently validated benchmark. No time savings, production adoption or accuracy rate is claimed. The manual-style example is AI-authored and cannot serve as a measured human baseline. Future work: run timed comparisons, repeat tests, refine prompts and evaluate approved integrations.

All product details and tickets are fictional. No employer or customer data is used.
