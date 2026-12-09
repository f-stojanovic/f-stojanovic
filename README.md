# Filip Stojanović

Backend engineer, nine years, most of it Symfony and payments. I build the layer
that makes probabilistic systems safe to ship: evals, guardrails, observability.

The last year has been agentic engineering in production. Of 1,465 commits I
shipped in nine months, 849 were co-authored with a coding agent, and the share
went from 0% to over 90% within three months.

**AI infrastructure**

- [agent-evals](https://github.com/f-stojanovic/agent-evals) - an eval harness for
  LLM agents. Continuous scores, an immutable baseline enforced as a CI gate, and
  a semantic scorer whose calibration failed, recorded rather than quietly dropped.
- [voice-check](https://github.com/f-stojanovic/voice-check) - a style guide
  compiled into checks, deployed and public. Two agents, OpenTelemetry spans with
  cost per step, and `agent-evals` pinned as a dependency grading its output.
  [Live](https://voice-check-m8b7.onrender.com)
- [said-once](https://github.com/f-stojanovic/said-once) - a Claude Code plugin
  that gives the agent a project memory. Rules said in passing are recorded with
  who, when and why, end by themselves when a branch merges or a date passes, and
  are blocked in code the second time they are broken. Plain Node, no
  dependencies, no model calls of its own, with its known limits listed rather
  than hidden. [Demo](https://youtu.be/ygr8QiZxasc)

Belgrade; open to remote.
