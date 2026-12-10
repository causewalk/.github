<p align="center">
  <img src="https://raw.githubusercontent.com/causewalk/.github/main/assets/logo.svg" width="96" height="96" alt="Causewalk logo">
</p>

<h3 align="center">Walk from the symptom to the root cause.</h3>

<p align="center">
  Open-source, read-only infrastructure diagnostics for humans and AI agents.<br>
  <code>Agentless</code> · <code>Local-first</code> · <code>Read-only</code> · <code>AI-optional</code>
</p>

---

Your backend returns `503`. The real problem is a Redis container in a restart loop because its AOF file is corrupted. **Causewalk** connects to your laptop or your servers over the Docker API and SSH, with nothing to install on them. It discovers the services and works out how they depend on each other. A deterministic rule and correlation engine then separates **cause** from **symptom** and **impact**.

```text
$ causewalk diagnose
Likely root cause

CRITICAL · Redis AOF corruption   (confidence high)
  Service:   shop-redis-1 (redis)
  Impact:    shop-redis-1 → shop-backend-1 → shop-nginx-1
  Evidence:
    [logs 6m ago] # Bad file format reading the append only file …
    [state] container restart count 14
  Suggested steps (run manually, in order): …
```

### Principles

- **Read-only by design.** Causewalk never starts, stops, restarts or edits anything. It only runs commands on a fixed allowlist, and every suggested fix is a step for you to run yourself.
- **Evidence, not verdicts.** Every finding carries its log lines, state and confidence, so you can check the reasoning.
- **Yours stays yours.** There is no telemetry, no cloud service and no outbound call except to the hosts you configure. Secrets are redacted before anything is printed.

### Projects

| Repository | What it is |
|---|---|
| [**causewalk**](https://github.com/causewalk/causewalk) | The engine, with CLI, TUI and MCP frontends (Go) |
| [**homebrew-tap**](https://github.com/causewalk/homebrew-tap) | `brew install causewalk/tap/causewalk` |

Causewalk is **pre-alpha**. Contributions are welcome, and diagnostic rules are the easiest place to start: each one is a single YAML file.
