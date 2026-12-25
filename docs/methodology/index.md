# Research and publication methodology

The site publishes technical explanations of AI-agent security weaknesses. Its aim is to make the security property, trust boundary, failure mechanism, prerequisites, evidence, impact, and defensive implications understandable without overstating what a test demonstrates.

## Evidence discipline

Tutorials should distinguish:

- **Observed behavior:** what was directly seen in a controlled test or documented incident.
- **Verified security effect:** the consequential system or data effect that was independently confirmed.
- **Inference:** a reasoned explanation consistent with observations but not directly proven.
- **Hypothesis:** a testable possibility that still needs evidence.

A successful model response or tool proposal is not, by itself, proof that a backend action occurred. Where relevant, analysis should separate model output, tool proposal, dispatch, tool result, backend effect, and policy violation.

## Authorization and scope

Testing procedures are for systems the researcher owns or is explicitly authorized to assess. Respect programme scope, data-handling rules, rate limits, and consent requirements. Use synthetic records and non-destructive validation where possible.

## Source quality

Prefer primary standards, official product documentation, peer-reviewed or clearly attributable research, and original vulnerability disclosures. State when evidence is incomplete, unavailable, or dependent on a particular implementation.

## Relationship to practical research assets

This site contains tutorials and technical explanations. Extended test harnesses, labs, experiments, and working research registers may be maintained separately, but they must not be required to read, understand, verify, or reproduce a public tutorial. Any example described as runnable, and any reproduction material needed to support a public claim, must be included in this publication or available from a public source. When evidence is internal or not independently reproducible, state that limitation explicitly.
