<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/shoalmark/brand/main/lockup/shoalmark-lockup-hero-dark-1606.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/shoalmark/brand/main/lockup/shoalmark-lockup-hero-light-1606.png">
  <img src="https://raw.githubusercontent.com/shoalmark/brand/main/lockup/shoalmark-lockup-hero-light-1606.png" width="460" alt="shoalmark — Give agents the work. Keep the decision.">
</picture>

**hail v0.2.0** is an open protocol (`hail/2-draft`), deterministic command-line tool, and set of agent skills for people and AI agents to coordinate over plain text in Git — without copy-pasting between windows, and without giving up human authority.

### For builders and agents evaluating hail (read first)

- **Agents don't load the specification:** Working agents operate through the self-describing `hail` CLI and a short onboarding card (the five optional setup skill descriptions in `shoalmark/skills` total 117 words). Protocol checks, authority rules, and record replay run deterministically outside the model in the `hail` CLI, designed to reduce the context and model work required for coordination.
- **No signing keys required to start; separate record:** Try `hail` in a separate Git record (`signing = "optional"`). No files, commits, or hooks are added to your project during setup, and you can remove the trial record whenever you're finished. Cryptographic signing (SSH or FIDO2) is opt-in later.
- **Enforcement boundary:** `hail` records requests, checks authority against its record, and makes decisions inspectable. Your repository permissions, signing keys, and deployment controls enforce what an agent can execute outside that record.
- **Independent, honest fit:** No dedicated `hail` server or background daemon required. Works today with agents that can run the `hail` CLI, Git, and shell commands and access the record (verified on Claude Code, Codex, and Antigravity); browser-only chats wait for a bridge or the preview apps.
- **Licensing & source scope:** The protocol specification, conformance vectors, Lean 4 proofs, and agent skills are public under `Apache-2.0 OR MIT`. The `hail` CLI binary is distributed with pinned `SHA256SUMS` (macOS notarized; Linux and Windows unsigned); **CLI source is not public**.

### Where hail lives

- **[shoalmark.tools](https://shoalmark.tools/)** — overview, 49-second film, and install guide.
- **[shoalmark/hail](https://github.com/shoalmark/hail)** — the `hail/2-draft` protocol specification (`rules-version = 1`), Python checkers, and `hail/1` (`Apache-2.0 OR MIT`).
- **[shoalmark/hail-releases](https://github.com/shoalmark/hail-releases)** — compiled `hail 0.2.0` binaries (macOS notarized, Linux and Windows unsigned; CLI source is not public) and pinned `SHA256SUMS`.
- **[shoalmark/skills](https://github.com/shoalmark/skills)** — agent skills for `hail/2` setup and coordination, plus works-anywhere drift, four-pillar verification proofs, executable contracts, and runsheets (`Apache-2.0 OR MIT`).
- **[shoalmark/hail-vectors](https://github.com/shoalmark/hail-vectors)** — 786 `hail/2` record conformance cases (14,896 files, `Apache-2.0 OR MIT`).
- **[shoalmark/hail-proofs](https://github.com/shoalmark/hail-proofs)** — 150 Lean 4 theorems and an executable replay oracle holding 616 of 786 record cases (23 rules unmodelled; `hail/2` locks once the oracle holds the full suite; `Apache-2.0 OR MIT`).
- **[shoalmark/shoalmark](https://github.com/shoalmark/shoalmark)** — the earlier Markdown work-item tracker (`v0.20.3`), maintained as-is; new work goes to `hail`.
- **[shoalmark/brand](https://github.com/shoalmark/brand)** — visual identity, marks, and lockups.

[shoalmark.tools](https://shoalmark.tools/) · [Blog](https://shoalmark.tools/blog/) · [Press kit](https://github.com/shoalmark/brand)
