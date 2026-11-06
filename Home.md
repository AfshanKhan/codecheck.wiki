# codecheck — documentation

Reference and deep-dive docs for `codecheck`. New here? Start with the
[README](https://github.com/AfshanKhan/codecheck/blob/main/README.md) for install + first run, then come back for the details.

## Contents

- **[Installation](Installation)** — every install option (dev, standalone,
  wheel/pip, published release) and how to publish a release.
- **[CLI reference](CLI-Reference)** — full `diff` / `audit` flag tables, PR
  reviewing, private-repo credential handling, exit codes, `--help` / `--version`.
- **[Configuration](Configuration)** — the full `config.yaml` schema and
  cloud/local provider setup (Anthropic, Google, Groq, Mistral, Cerebras, OpenRouter,
  vLLM, LM Studio, Ollama).
- **[Architecture & internals](Architecture)** — how the tiers, rules engine,
  house rules, LLM reviewers, aggregator, and reporters actually work; project
  layout; running tests.
- **[Local LLM model guide](Architecture#which-model-to-run-locally-as-of-august-2026)** —
  hardware-tiered model suggestions for the local tier (inside Architecture).
- **[Security](Security)** — what running `codecheck` against untrusted code
  does, what's hardened, and how private-repo credential prompting works. See
  also the top-level [SECURITY.md](https://github.com/AfshanKhan/codecheck/blob/main/SECURITY.md).
- **[Verification status](Verification-Status)** — what's been tested against
  real, live instances vs. what's only expected to work.
- **[Known limitations](Known-Limitations)** — the honest v1 caveats.
