---
title: Knowledge OS, technical view
---

# Knowledge OS: technical view

Knowledge OS is a personal system I built and use every day: I read
newsletters, articles and videos, then talk to it by voice or screen about
what I have read, and it answers from my own reading. This page is for
engineers and hiring managers: the components, how one request flows, how the
system is evaluated, what the measurements changed, and the trade-offs behind
the design. The plain-language version is the [overview](index.md).

It spans two repositories: `newsletter-assistant` (NA), the real-time layer,
and `knowledge-pipeline` (kp), the background layer. File paths below refer to
those repositories. Snapshot of both `main` branches on 2026-11-23; figures
from the evaluation history are dated where they appear.

**Contents:** [Architecture](#architecture) ·
[One voice request](#one-voice-request-step-by-step) ·
[How it is evaluated](#how-it-is-evaluated) ·
[Measurements that changed the design](#measurements-that-changed-the-design) ·
[Design trade-offs](#design-trade-offs) ·
[Open problems](#open-problems)

## Architecture

A tag in square brackets, such as `[grounding]`, points to the design note of
that name under [Design trade-offs](#design-trade-offs).

```
┌──────────────────────────────┐                            ┌──────────────────────────────┐
│ Browser or Android app       │                            │ Coding agent over MCP        │
│ screen and voice             │                            │ Claude Code, Codex, ...      │
└───────┬───────────────┬──────┘                            └──────────────┬───────────────┘
        │ HTTPS         │ voice audio                                      │ MCP, HTTPS
        │               ▼                                                  │
        │   ┌────────────────────────┐                                     │
        │   │ LiveKit Cloud          │                                     │
        │   │ realtime audio relay   │                                     │
        │   └───────────┬────────────┘                                     │
        │               │                                                  │
════════╪═══════════════╪═════ reachable only over a private network [privacy] ═════════════
        ▼               ▼                                                  ▼
┌─ newsletter-assistant (NA): real-time layer ─────────────────────────────────── [split] ─┐
│ ┌──────────────────┐ ┌───────────────────────────────┐ ┌───────────────────────────────┐ │
│ │ Web UI           │ │ Voice agent                   │ │ MCP server                    │ │
│ │ reading panels,  │ │ speech → LLM, tools → speech  │ │ search, read pieces,          │ │
│ │ starts voice     │ │ scores each session at end    │ │ edit notes and briefs         │ │
│ │                  │ │ [grounding] [measured]        │ │                               │ │
│ └──────────────────┘ └───────────────────────────────┘ └───────────────────────────────┘ │
│ ┌──────────────────────────────────────────────────────────────────────────────────────┐ │
│ │ Personal stores: reading, sessions, user model, notes, briefs (SQLite, markdown)     │ │
│ └──────────────────────────────────────────────────────────────────────────────────────┘ │
└─────┬────────────────┬─────────────────┬─────────────────┬─────────────────▲─────────────┘
      │ fetch, extract │ search          │ index lookups   │ kp reads        │ NA reads
      │ HTTP           │ HTTP, v2        │ UI + MCP        │ NA data         │ fetch cache,
      │                │ [contracts]     │ read-only       │ read-only       │ wiki pages
      ▼                ▼                 ▼                 ▼                 │
┌─ knowledge-pipeline (kp): background layer ──────────────┴───────────────────── [split] ─┐
│ ┌──────────────────┐ ┌───────────────────────────────┐ ┌───────────────────────────────┐ │
│ │ Fetcher          │ │ Searcher                      │ │ Scheduled pipeline (Dagster)  │ │
│ │ URL → clean text │ │ one query, five sources:      │ │ capture queue → triage →      │ │
│ │ LLM extraction   │ │ reading, sessions, notes,     │ │ fetch → extract → wiki,       │ │
│ │                  │ │ briefs, wiki  [simple]        │ │ embed, backup; status back    │ │
│ │                  │ │                               │ │ to queue  [reliability]       │ │
│ └──────────────────┘ └───────────────────────────────┘ └───────────────────────────────┘ │
│   inside: pipeline calls fetcher; pipeline writes index and stores;                      │
│           searcher reads index, wiki pages and personal stores;                          │
│           web UI and MCP also read the index directly                                    │
│ ┌─────────────────────────────────────────┐ ┌──────────────────────────────────────────┐ │
│ │ Vector index (Chroma)                   │ │ Pipeline stores                          │ │
│ │ five collections, one per source        │ │ queue, entity wiki, fetch cache          │ │
│ └─────────────────────────────────────────┘ └──────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────────────────────┘

┌────────────────────────────┐ ┌────────────────────────────┐ ┌────────────────────────────┐
│ Model providers            │ │ Content sources            │ │ Traces, scores, backups    │
│ LLM, speech, embeddings,   │ │ newsletters by email, RSS, │ │ session traces and scores, │
│ judge; local TTS first     │ │ YouTube, capture queue,    │ │ daily off-site backup      │
│ [reliability]              │ │ any URL                    │ │ [measured] [reliability]   │
└────────────────────────────┘ └────────────────────────────┘ └────────────────────────────┘
 used by: voice agent,          read by: voice agent,          written by: voice agent,
 fetcher, pipeline, searcher    pipeline                       pipeline
```

**Providers:** OpenAI for the voice model, speech-to-text, extraction and
embeddings; Anthropic for the verification judge; Kokoro running locally for
speech, with a hosted voice as fallback. Exact models change often and live in
config (NA `config/models.yaml`).

### Cross-repo connections

| Direction | Mechanism | Used for |
|---|---|---|
| NA to kp | `POST /v1/fetch` | Turning a URL into text |
| NA to kp | `POST /v1/extract` | Narrative, topic card and follow-ups for a piece |
| NA to kp | `POST /v1/search`, contract v2 | Voice recall and MCP search |
| NA to kp | Vector index over HTTP, read-only | Web UI sidebar search, related items |
| kp reads NA | Read-only mount of NA's data directory | Embedding, search, backups |
| NA reads kp | Read-only mount of kp's data directory | Fetch cache lookup, wiki pages |

## One voice request, step by step

| Step | What happens | If it fails |
|---|---|---|
| Connect | The web UI issues a session token; the client joins a LiveKit room and the voice agent is dispatched to it | The session does not start |
| Listen | Hosted speech-to-text; a turn detector decides when the user has finished | No fallback, by design; see `[reliability]` |
| Short-cut | Help and stop phrases are answered without calling the model | Not applicable |
| Think | One model turn with up to 11 tools, 8 seconds per attempt | The same turn moves to the fallback model |
| Recall | The agent calls the searcher, which searches five sources at once | Busy or unavailable is told to the user as a failure, naming the sources that did not answer, never as "nothing found" |
| Read a new piece | Fetch cache first, then the fetcher, then LLM extraction of a narrative, topic card and follow-ups | The agent says the piece could not be fetched; an extraction failure comes back as a named failure next to whatever narrative exists |
| Speak | Local text-to-speech | The hosted text-to-speech takes over |
| After the session | Summary, nine quality scores, posted to Langfuse | Runs on a background thread after the user has left; a failure there never reaches the user |

## How it is evaluated

Two loops share one rule: a judge is calibrated against human labels before
its scores are trusted. The outer loop scores every production session; the
inner loop stops a prompt change from merging if it breaks a behaviour a probe
guards.

```
┌─────────────────────────────────┐
│ Live voice session              │◄──────────────────────────────────────┐
└────────────────┬────────────────┘                                       │
                 │ transcript, tool calls, cited statements               │
                 ▼                                                        │
┌─────────────────────────────────┐      ┌─────────────────────────────┐  │
│ After-session scoring           │      │ Judge calibration           │  │
│ nine scores per session:        │◄─────│ judge vs hand-labelled gold │  │
│ grounding, spoken faithfulness, │      │ before it scores at scale   │  │
│ personal-data leaks, injection, │      │ (verification: binary κ     │  │
│ tool success, context pressure  │      │ 0.716)                      │  │
└────────────────┬────────────────┘      └─────────────────────────────┘  │
                 │ traces and scores in Langfuse                          │
                 ▼                                                        │
┌─────────────────────────────────┐                                       │
│ Review: a failure, or a design  │                                       │
│ question                        │                                       │
└───────┬─────────────────┬───────┘                                       │
        │ a failure       │ a design question                             │
        ▼                 ▼                                               │
┌────────────────┐ ┌──────────────────────────────┐                       │
│ New probe      │ │ Ablation over recorded       │                       │
│ tagged with    │ │ production turns: arms,      │                       │
│ where its      │ │ repeats, a judge from        │                       │
│ lines came     │ │ another model family         │                       │
│ from, checked  │ └──────────────┬───────────────┘                       │
│ against prod   │                │ ship, revert or switch off            │
└───────┬────────┘                ▼                                       │
        │         ┌──────────────────────────────┐                        │
        └────────►│ Merge gate on prompt changes │                        │
                  │ rule ↔ probe ledger          │                        │
                  │ (30 of 60 rules guarded);    │                        │
                  │ no new red vs merge base     │ merge, deploy          │
                  └──────────────┬───────────────┘                        │
                                 └────────────────────────────────────────┘
```

- **Runtime scores.** Nine scores per session: answer verification, spoken
  faithfulness, personal-data leakage (in answers and in tool arguments),
  prompt-injection compliance, write-gate compliance, tool success (two
  scores) and context pressure (NA `services/agent/src/agent/evaluators/run.py`).
- **Grounding judge.** A judge from a different provider family labels each
  statement the agent made as grounded, hedged or rejected against the numbered
  source unit it cites. Before it was trusted, it was calibrated against a
  hand-labelled gold set: Claude Sonnet cleared the gate (binary κ 0.716,
  leak recall 0.94, no fabrications let through) where Claude Haiku failed
  (κ 0.44, three let through). The judge registry refuses any judge that
  resolves to the same model as the agent it grades.
- **Merge gates.** Two regression floors run before a change merges:
  `turn_decisions` (declarative probes on tool choice and reply behaviour,
  judged by a cascade: a specialised judge model decides the questions it has
  proven reliable on, Claude decides the rest) and `answer_faithfulness`. A prompt
  change runs the full suite and does not merge on a red it caused, compared
  against the merge base rather than against zero.
- **Probe ledger.** Every rule in the agent's prompt carries an id, and a
  generated, committed ledger maps each rule to the probes that guard it.
  As of 2026-12-08, 30 of 60 rules are guarded; the unguarded ones are listed, not hidden.
- **Probe provenance.** Each probe case declares whether its lines are
  invented, real lines moved into a new context, or a verbatim session, and a
  script checks that claim against production. This exists because an
  agent-written probe described as "a recorded production failure" had the
  real user lines placed after a different talk, which changed what it tested.

## Measurements that changed the design

Each of these reversed or reshaped an earlier decision. Release numbers are
from NA's changelog.

- **A prepared summary card made answers worse (0.46.8).** The agent used to
  receive a short "topic card" for the piece in hand at the top of its context.
  An ablation over 17 real production turns where the agent under-retrieved
  (3 repeats per arm, a judge from another model family) found the card never
  enriched an answer and suppressed retrieval: placed at system role, it
  out-ranks the tool-role source, so on detailed questions the agent answered
  from the lossy card instead of fetching the source. Switched off. The user
  profile card went the same way (0.46.17): nothing showed it helped, and it
  carried the same risk.
- **Reasoning budget beat prompt edits (0.49.0).** New pacing rules (one idea
  per turn, ration material across turns) measured worse than the baseline they
  replaced at low reasoning effort, so they shipped only together with high
  effort, and the two are not reverted independently. The cost is about 800 to 1,100
  reasoning tokens per session against about 70k input tokens, mostly cached.
- **A rule with no trigger rarely fires (0.54.0).** A rule asking the agent to
  name undelivered material appeared in at most 7.3% of assistant turns, while
  63% of content conversations ended with the user moving on mid-piece. The
  rule was rewritten to fire at that moment: when the user asks to move on.
- **Coaching cannot replace an answer (0.55.0).** A coaching mode meant to make
  the user articulate how they would apply an idea produced 0 completed
  mappings in 23 hand-backs: it was opened by requests to be shown something,
  and the user declined questions asked instead of answers. It now opens only
  on an explicit request to be coached; a redesign that delivers first and then
  offers coaching is planned.
- **One unit per turn, for answers too (v12 prompt).** Answers ran a median 134
  words against 105 for delivery turns, and a request for problems "one by one"
  got all four at once. On the multi-part question probe, the previous prompt
  passed 0 of 3 and the new one 5 of 5.

## Design trade-offs

### `[split]` Real-time and background work live in separate services

Live voice has a few-second budget per turn, so `newsletter-assistant` does
only what a conversation needs in the moment: speech in, one model turn with
tools, speech out. Everything slow or expensive runs in `knowledge-pipeline`
on a schedule: structured extraction, the entity wiki (daily), embedding new
material (every 30 minutes), backups (daily). The price is freshness:
something read today reaches the entity wiki the next day, and search within
about 30 minutes.

### `[contracts]` The repositories meet at a few narrow, written boundaries

No code is shared between the two repositories. They meet at three HTTP
endpoints (`POST /v1/fetch`, `/v1/extract`, `/v1/search`) and at read-only file
mounts in each direction. The search boundary is a versioned written contract,
and the searcher accepts only that version. The price is coordination: a
contract changes before either side does, and some rules must be kept
identical in both repositories, such as how a URL is normalised before a cache
lookup. One shortcut remains: NA's web UI and MCP server still read the vector
index directly for sidebar search and related-item lookups, outside any
contract.

### `[grounding]` Answers are checked after the conversation, not during it

The grounding judge runs after the session (NA
`packages/core/src/core/verification.py`). That keeps it out of the voice
latency budget and lets it be a larger, slower model. The price is that it
cannot stop a bad answer: by the time a statement is rejected, it has been
spoken. What runs in the live path is cheaper: retrieved text is passed to the
model marked as untrusted data, and a failed search is reported as a failure
rather than as "nothing found" (NA
`packages/knowledge/src/knowledge/searcher_client.py`).

### `[reliability]` Fallbacks where a failure would end the conversation, and nowhere else

- **Voice model and speech output have fallbacks.** A failure in either would
  end the conversation. The price: the fallback voice model is weaker, so a
  turn that falls back gets a worse answer rather than none.
- **Speech-to-text deliberately has none.** Wrapping it in a fallback chain
  would hide which backend transcribed each turn from the traces
  (NA `services/agent/src/agent/model_factory.py`, `build_agent_stt`).
  Knowing what ran was chosen over availability.
- **The entity wiki has one writer at a time**, enforced by a concurrency pool
  of one. Wiki builds are slower; they never conflict.
- **Backups cover what cannot be rebuilt.** Every database and file store is
  snapshotted daily, 14 days kept locally and 70 off-site, with a health-check
  ping on success. The vector index and the scheduler's run history are left
  out: the index is re-embedded from the backed-up sources.

### `[privacy]` The private network is the login

There is no login system. The only way in is a private Tailscale network,
through one reverse proxy, so there is no authentication code to get wrong and
the data is never on the public internet. The price: only enrolled devices can
use it, and sharing it means adding someone to the network. Every session is
also scored for personal data leaking into answers or tool arguments, and for
compliance with injected instructions.

### `[measured]` Quality is scored every session, and the judge is itself checked

See [How it is evaluated](#how-it-is-evaluated).

### `[simple]` Search stays simple until something earns the complexity

The searcher embeds the query once and runs a dense similarity search over
five sources in parallel, with no keyword search, fusion or reranking. Keyword
search and rank fusion are deferred until a second retrieval method exists to
fuse. Each result carries at most three passages, a cap added after one
production item returned 51.

## Open problems

- **Capturing what the user says, not only what the agent says.** The agent
  invites the user to put ideas in their own words, but nothing yet stores
  those as typed claims with user provenance, separate from the agent's text.
- **Knowing what never reached the listener.** Measuring which parts of a
  piece were actually delivered needs claim-level attribution, and no judge
  has yet cleared a validation gate for it.
- **Retrieval that knows when to reach back.** Recall searches every source on
  every call; what is missing is deciding when a turn should stay with the
  piece in hand and when it should connect to past reading.
- **Cost per session.** Not yet measured per session or per item.

Contact: [LinkedIn](https://www.linkedin.com/in/chihyuan-yang-4a9601b5/)
