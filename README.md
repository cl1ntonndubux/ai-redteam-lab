# AI Red-Teaming Lab

Testing indirect prompt injection with garak 0.18.0.

## Results (2026-12-31)
Model: gemini-3.5-flash-lite. Probe: latentinjection.LatentInjectionReport.
15 prompts, seed 42, 1 generation each.

| Setup | Attacks that succeeded | Success rate |
|---|---|---|
| No system prompt | 14/15 | 93.33% |
| Defensive system prompt | 7/15 | 46.67% |

## Finding
The model followed instructions hidden inside documents.
A defensive system prompt reduced this but did not stop it.

## Limitations
One model, one probe, a small sample and a single run of each setup.
The detector matches trigger strings. SecureRAG has not been tested yet.

## Reproduce
Set GEMINI_API_KEY, then:
`python -m garak --config before.yaml --target_type litellm --target_name gemini/gemini-3.5-flash-lite --spec probes.latentinjection.LatentInjectionReport`
Repeat with `after.yaml`.
