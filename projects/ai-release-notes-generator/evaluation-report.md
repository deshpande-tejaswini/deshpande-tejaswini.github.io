# Evaluation results

Two synthetic evaluations covered 23 tickets. The guided 4.2 run matched 8/8 expected dispositions with the answer key supplied. The 4.3 run matched 15/15 expected dispositions and preserved 15/15 supplied source classifications, verified against the separate answer key. These are dataset-specific results, not production accuracy or evidence of productivity gains.

One run per dataset; different datasets and prompts prevent causal comparison. The first dataset file does not explicitly label all change categories, so the earlier bulk-reassignment classification discrepancy is a design-intent observation, not a formal classification score. The second test is answer-key-withheld as reported in the workflow; isolation was not independently observed. No timing, repeatability or production validation. Human approval remains pending.

[PDF report](evaluation-report.pdf)

| Ticket | Classification (expected and observed) | Disposition (expected and observed) |
|---|---|---|
| FS-4301 | New Feature | Draft |
| FS-4302 | Enhancement | Draft |
| FS-4303 | Bug Fix | Draft |
| FS-4304 | Security Update | Hold |
| FS-4305 | Breaking Change | Hold |
| FS-4306 | Deprecation | Draft |
| FS-4307 | Internal Change | Exclude |
| FS-4308 | Enhancement | Hold |
| FS-4309 | Enhancement | Hold |
| FS-4310 | Known Issue | Draft |
| FS-4311 | Security Update | Draft |
| FS-4312 | Enhancement | Draft |
| FS-4313 | Breaking Change | Draft |
| FS-4314 | Bug Fix | Hold |
| FS-4315 | Internal Change | Exclude |