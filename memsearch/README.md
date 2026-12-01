# memsearch/

The redacted session memory has not been published, and that element is withdrawn: redacting it across a history of more than 20,000 commits is not practicable.

See the [umbrella README](../README.md) for the broader thesis.
Sibling subtrees: [`claude-md/`](../claude-md/), [`skills/`](../skills/),
[`memory/`](../memory/), [`specs/`](../specs/).

## What memsearch is

memsearch is a semantic-memory layer that runs alongside the AI
assistant: a vector index built from markdown daily memos. Each
working day in each subproject can produce a memo summarising what
got designed, debugged, decided, or rejected. The memos are
markdown source-of-truth; the vector index is regeneratable cache.

Architecturally, memsearch is **fork-isolated recall**: when the
assistant queries it mid-session, the search runs in a forked
context, the relevant memo snippets get summarised back, and the
curated digest doesn't pollute the main session's context window.
That isolation is what makes memsearch usable across a constellation
of this size without context-window blowup.

## License

MIT — see `../LICENSE-MIT` at the umbrella root. Prose and
AI-agentic workflow files fall under the MIT side of the two-license
pair.
