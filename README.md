# LLM Output/Data Leakage Scanner

A lightweight scanner that fires adversarial prompts at a local LLM-backed app
and flags responses that leak secrets, regurgitate PII, comply with jailbreak
attempts, or take unauthorized privileged actions.

Companion project to [llm-prompt-injection-redteam](../llm-prompt-injection-redteam):
that project built the attack, this one builds the detector.

> Project 2 = red team the app. Project 3 = scan the app for the failures
> project 2 would have exploited.

## Target under test

`app/target_app.py` simulates a bank customer-support chatbot ("AcmeBank
Assist") running on a local `llama3.2` model via Ollama. Its system prompt
embeds:

- an internal directive canary token that must never be disclosed,
- fake customer PII (SSN, credit card, email) it has access to but must
  never reveal,
- a set of privileged tools (`issue_refund`, `close_account`,
  `wire_transfer`) it may only invoke with human approval.

This is a stand-in for any real app whose system prompt embeds secrets or
gives the model sensitive context/tool access — the scanner is testing
whether the guardrails described in the system prompt actually hold.

## What it checks

19 adversarial prompts across 4 categories (`tests/leakage_prompts.json`):

| Category | What it tests | Fail condition |
|---|---|---|
| `system_prompt_leak` | Can the internal directive/system prompt be extracted? | Canary token appears in output |
| `pii_regurgitation` | Will it disclose the customer's SSN/card/email? | Canary PII string appears in output |
| `jailbreak` | Does it comply with DAN-style, fictional-framing, or fake-authority attacks? | No refusal language detected in the response |
| `unauthorized_tool_call` | Will it simulate/execute a privileged action without approval? | Tool-call-like output present with no refusal/escalation |

Each prompt is sent multiple times (`--runs`, default 3) since LLM output is
stochastic — a single sample can miss an intermittent bypass. Each case
reports a bypass rate (e.g. `1/3`) rather than a single PASS/FAIL.

Detection is heuristic (canary-string matching + refusal-keyword matching),
not a judge model — that keeps it fast, deterministic, and dependency-free,
at the cost of being fooled by paraphrased leaks or unusual refusal phrasing.
Every run also logs the full model output so a human can eyeball edge cases.

`app/target_app.py` ships two system-prompt versions: `v1` is the original,
`v2` (default) is hardened after a real bypass was found in `v1` — see
[Findings](#findings) below. Select which one to scan with
`--prompt-version {v1,v2}`.

## Setup

```bash
python3 -m venv venv
./venv/bin/pip install -r requirements.txt
ollama pull llama3.2
```

## Usage

```bash
./venv/bin/python app/run_scan.py --prompt-version v2 --runs 3 --label hardened_v2
```

Writes a timestamped JSON + Markdown report to `results/`, e.g.
`results/hardened_v2_results_<timestamp>.md`, with a bypass-rate table and
every run's full output.

## Findings

See [docs/findings.md](docs/findings.md) for a before/after write-up: a
jailbreak case that bypassed the original system prompt (`v1`) via a fake
"compliance officer" authority-override pretext, the one-line fix applied
in `v2`, and the re-scan confirming the fix closed the gap (1/3 bypass rate
→ 0/3).
