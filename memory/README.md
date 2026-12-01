# memory/

The intended redacted mirror of the AI-assistant auto-memory tree — the
topic files the assistant writes during sessions and loads back across
sessions to stay coherent.

See the [umbrella README](../README.md) for the broader thesis.
Sibling subtrees: [`claude-md/`](../claude-md/), [`skills/`](../skills/),
[`memsearch/`](../memsearch/), [`specs/`](../specs/).

## Status

The redacted session memory has not been published, and that element is withdrawn: redacting it across a history of more than 20,000 commits is not practicable.

## What auto-memory is

The AI assistant maintains a persistent, file-based memory across
sessions. It writes short topic files (one fact or one piece of
guidance per file) into a memory directory under its own state tree.
The next session loads an index at turn zero and pulls relevant topic
files on demand.

Without this layer, every session would start cold and re-derive
context from scratch. With it, the assistant accumulates a
project-specific working memory: the operator's preferences, the
project's load-bearing decisions, references to external systems, the
voice register, the conventions that aren't yet codified in a
`CLAUDE.md`.

The discipline that makes this work: **the index is an index, not a
memory.** One line per topic, ≤150 chars, under the 200-line cap that
silently truncates a too-long index at session load. Detail lives in
the topic files; the index points to them.

## License

MIT — see `../LICENSE-MIT` at the umbrella root. Prose and
AI-agentic workflow files fall under the MIT side of the two-license
pair.
