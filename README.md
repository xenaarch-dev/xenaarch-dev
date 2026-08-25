## Padmaja — CS/AI student building agent infrastructure

Three projects, all related, each a dependency of the next:

**[xenarch-guard](https://github.com/xenaarch-dev/xenarch-guard)** — C++ CLI sandbox for confining agent tool calls. Kernel-enforced filesystem and network restrictions via Linux Landlock (ABI 7) and seccomp-bpf. The problem: every team running LLM agents with shell access has this problem; almost nobody has shipped a clean answer. This is that answer for the single-process case.

**[agentkit](https://github.com/xenaarch-dev/agentkit)** — Framework-agnostic eval harness and trace viewer. Run suites of agent tasks, score outputs, diff runs to catch regressions, inspect traces. Adapter-based — bring your own agent, no bundled LLM calls.

**[xenarchos](https://github.com/xenaarch-dev/xenarchos)** — YAML-defined skill runner built on the two above. Skills run through a confirm gate, confined by xenarch-guard, recorded as agentkit run artifacts. `agentkit diff` catches a skill silently regressing after an edit or environment drift.

---

Linux / Python / C++ · WSL2 · Landlock · seccomp-bpf

## Writeups

- [How I built a kernel-enforced sandbox for LLM agent tool calls](https://dev.to/xenaarchdev/how-i-built-a-kernel-enforced-sandbox-for-llm-agent-tool-calls-fm6)
- [Building a framework-agnostic eval harness for LLM agents](https://dev.to/xenaarchdev/building-a-framework-agnostic-eval-harness-for-llm-agents-f5j)
- [xenarchos: a confirmed, sandboxed, auditable skill runner](https://dev.to/xenaarchdev/xenarchos-a-confirmed-sandboxed-auditable-skill-runner-built-on-two-open-source-dependencies-efp)
