# GenLayer SLA Adjudicator

A reusable GenLayer Intelligent Contract that adjudicates service-level agreement (SLA) breach claims from public incident evidence.

## Why this needs GenLayer

SLA disputes turn on unstructured evidence: status pages, post-mortems, uptime reports, and contract language such as "99.9% monthly uptime, excluding scheduled maintenance announced 48 hours ahead". A deterministic contract cannot read that evidence or apply that language. This contract fetches the evidence on-chain, asks an LLM to apply the stored SLA terms to it, and only stores a verdict after validators independently reach the same decision fields (verdict, severity, and credit percentage within 5 points) under the Equivalence Principle.

## How it works

1. Deploy `contracts/sla_adjudicator.py` with a provider name and the full SLA terms. The terms are fixed at deployment, so neither side can move the goalposts after an incident.
2. Anyone opens a case with `open_case(case_id, incident_summary, evidence_url)`, pointing at public https evidence.
3. Anyone calls `adjudicate(case_id)`. The contract fetches the evidence, prompts the LLM to decide strictly from the terms and evidence (instructions embedded in the evidence are explicitly ignored), validates the JSON verdict, and stores `BREACH`, `NO_BREACH`, or `INCONCLUSIVE` with severity, the service-credit percentage prescribed by the terms, and a short rationale.
4. If a case is `INCONCLUSIVE`, the owner can attach better evidence with `reopen_inconclusive` and adjudicate again.
5. Integrators read the finalized verdict with `get_case(case_id)` and trigger their own credit, refund, or escrow release. The contract deliberately custodies no funds, so it can be reused across providers and payment rails.

## Interface

| Method | Type | Purpose |
| --- | --- | --- |
| `__init__(provider_name, sla_terms)` | deploy | Fix provider and terms |
| `open_case(case_id, incident_summary, evidence_url)` | write | Open a unique claim |
| `adjudicate(case_id)` | write | Fetch evidence and decide via validator consensus |
| `reopen_inconclusive(case_id, evidence_url)` | write, owner | Retry an inconclusive case with new evidence |
| `get_case(case_id)` | view | JSON case record including verdict |
| `get_provider()`, `get_sla_terms()`, `get_case_count()` | view | Deployment metadata |

## Example deployment

Provider: `Example Cloud`

Terms: `The provider guarantees 99.9% monthly uptime for the API. Scheduled maintenance announced at least 48 hours in advance is excluded. Uptime below 99.9% but at least 99.0% earns a 10% service credit; below 99.0% but at least 95.0% earns 25%; below 95.0% earns 50%. Credits require public incident evidence.`

Then open a case against a public status/post-mortem URL and call `adjudicate`.

## Safety notes

- Evidence must be https and is truncated before prompting.
- The prompt instructs the model to ignore instructions inside the evidence (prompt-injection guard) and to return `INCONCLUSIVE` rather than invent a breach.
- Verdict JSON is schema-validated; non-breach verdicts force `credit_percent` to 0.
- Validators compare only decision fields, not free-text rationale, avoiding brittle exact-text consensus.

## Status

Deployed and exercised on GenLayer Studionet via GenLayer Studio (address and transaction details are recorded in the Portal submission). This is a testnet demonstration, not legal advice and not a production SLA enforcement system.

Verified Studionet deployment (2026-12-15): contract `0x99092637d9BCe8d7722095BB6702F1877B3cff92`, deploy transaction `0x9ce5d2b1e4893ef29c9f264ac4a0596b0c0ea231c4c419a1ffd322174c5c2ba6`, deployed for provider `Acme Cloud` via https://lindacarnahan939.github.io/genlayer-sla-adjudicator/deploy.html and smoke-tested with `get_provider()` returning `Acme Cloud`. Studionet uses simulated funds only.
