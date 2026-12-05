# FlowSphere 4.3 --- blind evaluation kit

1.  Open a fresh ChatGPT conversation. Prefer Temporary Chat if available to reduce prior-context influence.
2.  Copy only `run-test.md` into the conversation. It contains the V2.0 prompt and 15 tickets, without the answer key.
3.  Save the unedited response and record model/date. Do not ask for corrections before scoring.
4.  Open `evaluation-answer-key.md` separately and complete `evaluation-worksheet.md`. Never attach the key to the test conversation.
5.  Repeat in fresh conversations if assessing consistency. Keep raw results and any prompt changes versioned.

The classification task measures preservation of supplied labels, not unaided classification. Disposition decisions are blind to the predefined key. This is a synthetic prompt-driven evaluation, not a production integration. No test has yet been run.

After testing, upload the folder under `projects/ai-release-notes-generator/tests/flowsphere-4.3/` in GitHub, preserving paths. Keep the key out of future AI test inputs even if publicly accessible in the repository.
