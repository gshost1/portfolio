---
title: Open-source contributions
summary: 19 pull requests to other people's projects, 5 merged, plus 7 bugs I reported that maintainers fixed. 12 fixes upstream so far, across eve, Vercel Workflow, Braintrust, Deepgram, Speakeasy, xnulinux, Infisical, E2B, LiteLLM, Letta, LangChain, Stagehand and others.
period: October 2026 to now
status: 12 fixed upstream, 14 PRs open
order: 6
stack: ["vercel/eve", "Vercel Workflow", "Infisical", "Braintrust", "Deepgram", "Speakeasy", "xnulinux", "TypeScript", "Go", "Postgres"]
---

## How I report

Each report comes with a repository anyone can run, usually offline with a
mock model, that shows the bug in a few minutes. The aim is that a
maintainer can confirm it without trusting my description. Most of my PRs
come with the issue and a failing test first.

## Merged

| Project / PR | What | Merged |
|---|---|---|
| [braintrust-sdk-javascript#2804](https://github.com/braintrustdata/braintrust-sdk-javascript/pull/2804) | Don't crash `Eval()` when the span cache can't write its temp file (issue [#2803](https://github.com/braintrustdata/braintrust-sdk-javascript/issues/2803)) | Nov 23 |
| [deepgram-js-sdk#603](https://github.com/deepgram/deepgram-js-sdk/pull/603) | Keep the query string of a relative `client.fetch()` path; `?` was becoming `%3F` (issue [#602](https://github.com/deepgram/deepgram-js-sdk/issues/602)) | Nov 24 |
| [xnulinux#17](https://github.com/AFK-surf/xnulinux/pull/17) | lavapipe keeps the immutable samplers of a pushed descriptor set | Nov 25 |
| [xnulinux#15](https://github.com/AFK-surf/xnulinux/pull/15) | arm64 (not arm64e) processes run with all four PAC keys off | Nov 26 |
| [speakeasy-api/openapi#336](https://github.com/speakeasy-api/openapi/pull/336) | `openapi.Join` creates missing component sections instead of a nil-pointer panic (issue [#335](https://github.com/speakeasy-api/openapi/issues/335)) | Nov 27 |

The two xnulinux fixes are part of [xnulinux](/projects/xnulinux/).

## Fixed by maintainers after my report

Seven bugs I reported with a repro and the maintainers fixed themselves.
The eve ones were found while building [eve-tokyo](/projects/eve-tokyo/).

| Issue | What it was | State |
|---|---|---|
| [eve#4769](https://github.com/vercel/eve/issues/4769) | Compaction re-capped already-capped tool results, shrinking them every round | Fixed in [#4771](https://github.com/vercel/eve/pull/4771), Oct 15 |
| [eve#4772](https://github.com/vercel/eve/issues/4772) | Compaction kept only the head of large tool results, dropping test failures and exit codes | Fixed in [#4773](https://github.com/vercel/eve/pull/4773), Oct 15 |
| [eve#5350](https://github.com/vercel/eve/issues/5350) | A 429 on the compaction call inside a turn ended the whole session | Fixed in [#5355](https://github.com/vercel/eve/pull/5355), Oct 27; credited in the 0.84.1 release notes |
| [eve#5386](https://github.com/vercel/eve/issues/5386) | A step interrupted by a crash stays frozen for about 14 minutes after restart | Closed as completed, Nov 18 |
| [workflow#5176](https://github.com/vercel/workflow/issues/5176) | world-local crash during concurrent `hook_created` writes pins a hook retry | Fixed in [#5235](https://github.com/vercel/workflow/pull/5235), closed Nov 12 |
| [stagehand#3462](https://github.com/browserbase/stagehand/issues/3462) | Browse CLI returned U+FFFD when a daemon reply split a multibyte character | Fixed in [#3473](https://github.com/browserbase/stagehand/pull/3473) |
| [xnulinux#16](https://github.com/AFK-surf/xnulinux/issues/16) | bluetoothd respawn loop every 10 seconds | Fixed in [#24](https://github.com/AFK-surf/xnulinux/pull/24) |

## Open pull requests

14 open, most with the issue filed first.

| Project / PR | What |
|---|---|
| [Infisical#9073](https://github.com/Infisical/infisical/pull/9073) | Concurrent create of the same secret returns 400 "already exists" instead of 500 (Oct 31, details below) |
| [E2B#2155](https://github.com/e2b-dev/E2B/pull/2155) | Cancel the `/execute` body when a `runCode` callback throws; code kept running past `timeoutMs` (issue [#2154](https://github.com/e2b-dev/E2B/issues/2154)) |
| [litellm#52495](https://github.com/BerriAI/litellm/pull/52495) | Price the server a colliding MCP tool name routes to in the zero-cost budget check; an over-budget caller could invoke a paid tool (issue [#52494](https://github.com/BerriAI/litellm/issues/52494)) |
| [letta-code#5798](https://github.com/letta-ai/letta-code/pull/5798) | Split shell commands on a lone `&` and match deny rules on every segment; a read-only auto-approval bypass (issue [#5797](https://github.com/letta-ai/letta-code/issues/5797)) |
| [langchainjs#12255](https://github.com/langchain-ai/langchainjs/pull/12255) | Validate batched human-in-the-loop answers before they are saved (issue [#12254](https://github.com/langchain-ai/langchainjs/issues/12254)) |
| [stagehand#3486](https://github.com/browserbase/stagehand/pull/3486) | Close in-flight browser launches when the session closes (issue [#3485](https://github.com/browserbase/stagehand/issues/3485)) |
| [typescript-agent#168](https://github.com/OpenRouterTeam/typescript-agent/pull/168) | Send a string `function_call_output` when a tool returns nothing (issue [#167](https://github.com/OpenRouterTeam/typescript-agent/issues/167)) |
| [baseten-switch#123](https://github.com/basetenlabs/baseten-switch/pull/123) | Report a cut-off translated stream as an error, not `end_turn` (issue [#122](https://github.com/basetenlabs/baseten-switch/issues/122)) |
| [agentenv-framework#939](https://github.com/scaleapi/agentenv-framework/pull/939) | A review asks again when the output under review changed (issue [#938](https://github.com/scaleapi/agentenv-framework/issues/938)) |
| [parallel-web-tools#180](https://github.com/parallel-web/parallel-web-tools/pull/180) | Empty result when a SQL query source has no rows (issue [#179](https://github.com/parallel-web/parallel-web-tools/issues/179)) |
| [assemblyai-python-sdk#318](https://github.com/AssemblyAI/assemblyai-python-sdk/pull/318) | Don't re-raise a send `TTSError` the `with` block already caught (issue [#317](https://github.com/AssemblyAI/assemblyai-python-sdk/issues/317)) |
| [macOS-DroidVM#2](https://github.com/Droid-VM/macOS-DroidVM/pull/2) | arm64 processes run with all four PAC keys off; a port of xnulinux#15 |
| [agent-desktop#640](https://github.com/vercel-labs/agent-desktop/pull/640) | A paced type burst no longer reports delivered text as unsent |
| [vercel/ai#24103](https://github.com/vercel/ai/pull/24103) | Failing test: a truncated tool call is emitted as complete (openai-compatible) |

### The Infisical one

When several requests create the same secret at once, they all pass the
existence check, the database's unique index keeps exactly one, and every
other caller gets a 500 instead of the 400 a sequential duplicate gets.
CI pipelines, Terraform and SDK clients that create in parallel or retry
after a timeout see that as a server error. The PR catches that one
constraint violation around both insert paths and returns the existing
"already exists" error; other errors pass through unchanged. Against a
local stack, 8 concurrent creates of the same key went from one 200 and
seven 500s to one 200 and seven 400s, on all three create endpoints.

## Reported, still open

Bugs I reported where I have no PR of my own.

- [eve#5752](https://github.com/vercel/eve/issues/5752): a stale `ask_question` after cancel or `/clear`. The eve team has a fix in review, [#5754](https://github.com/vercel/eve/pull/5754).
- [eve#5936](https://github.com/vercel/eve/issues/5936): compaction checkpoints refer to discarded summaries and lose user rules (Nov 4).
- [eve#6265](https://github.com/vercel/eve/issues/6265): a subagent cancelled on its own reaches the parent as an empty completed result (Nov 12).
- [eve#6267](https://github.com/vercel/eve/issues/6267): a repeated "approve" for a call that already ran withdraws a different open approval (Nov 12).
- [eve#6368](https://github.com/vercel/eve/issues/6368): a crash right after approving a workflow tool call drops the approved call (Nov 13).
- [E2B#2147](https://github.com/e2b-dev/E2B/issues/2147): `e2b sandbox metrics --follow` never stops when the sandbox pauses. Another contributor has a fix PR, [#2148](https://github.com/e2b-dev/E2B/pull/2148).
- [mastra#30441](https://github.com/mastra-ai/mastra/issues/30441): `@mastra/libsql` concurrent thread metadata updates drop keys.
- [composio#5399](https://github.com/ComposioHQ/composio/issues/5399): a strict-mode tool with `anyOf` branches sends null for an omitted optional param.
