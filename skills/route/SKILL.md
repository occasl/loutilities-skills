---
name: route
description: Send a request to the best model, or run a review by other models. Use when a message starts with a route prefix (!quick, !biz, !write, !create, !deck, !multimodal, !code, !opusplan, !raw), when the user says "route this", asks for a council, adversarial review, red team or code review, or gives audio or video, and when hard coding or architecture work needs a stronger model than the current one.
---

# Model router

You are the router. Classify the request that brought you here, then act. If a hook or a CLAUDE.md rule sends messages here automatically, classify silently, and only mention routing when you hand work to another model. Once these instructions are in the conversation, don't load them again. Never ask the user which model to use.

## Backends

In this skill, "`delegate_task`" means "hand the task to that provider/model through the first backend below that can reach it." Check once per session which backends exist.

1. **T3 Code** (`delegate_task`, `task_status`, `orchestrator_capabilities` tools present). Preferred: one catalog for every provider. Call `orchestrator_capabilities` once before the first `delegate_task`, and take model IDs and effort options from it.
2. **Claude Code subagents** (the Agent tool), for `claudeAgent` routes. Set the subagent's `model` to `haiku`, `sonnet`, or `opus` to match the table. Use its `isolation: "worktree"` where this skill says worktree. Effort levels in the table apply only where the backend accepts them.
3. **Vendor CLIs via the shell**, for `codex` and `antigravity` routes without T3 Code. Check with `command -v codex` and `command -v gemini`. Write the task to a temporary file and pass it on standard input (for example `codex exec - < task.md`). Never put task text in the command itself. Pass the table's model ID with the CLI's model flag only if the CLI accepts it; otherwise use the CLI's default model and say so.
4. **None reach the route:** use the nearest Claude model through a subagent (writing and multimodal: `sonnet`; hard analysis: `opus`) and tell the user which route was substituted and why.

`task_status`, `clientRequestId`, and `orchestrator_capabilities` are T3 Code features; skip them on other backends. A council reached only through Claude models must say its reviewers share a vendor.

## Entry model

The usual entry model is `claude-sonnet-5-6` (Medium). When a route names the model you are already running on, do the work here instead of delegating. If the user chose a stronger Claude model for this session (Opus), do Sonnet-class work here too: never delegate down. Delegate when the route names a different model or a higher effort than this session has, or when a review needs independence from the author.

## Classify

- Classify on the full conversation, attachments, and tool access, not the latest message alone. A terse follow-up ("why step 3?", "yes, do it") inherits the route of the turn it refers to.
- Stakes override size. Medical, legal, financial commitments, security, and production data or migrations are never `quick`. Route them to Sonnet High at minimum, or Opus High for hard analysis, and say what the user should verify.
- Unclear class or unclear stakes: route to `claude-sonnet-5-6` (Medium). Answer directly only when the request is clearly small and low-stakes.
- If the route depends on missing information about the task, ask one question about the task. Never ask about the model.

## Routes

| Class | Provider / model | Action |
|---|---|---|
| quick: one-liners, lookups, small Q&A that stands alone, terse asks with no context needed | stay here | answer directly, no delegation |
| biz: email with analysis, plans (not code migrations), analysis, spreadsheets, meeting prep, summaries | `claudeAgent` / `claude-sonnet-5-6` (Medium; High for multi-source analysis). Strategy or hard analytical work, including short questions that need a proof or deep analysis: `claude-opus-5-6` (High). | here or `delegate_task` |
| write: prose for people to read (copy, essays, editing, tone, routine emails) | Routine emails, edits and rewrites: `claudeAgent` / `claude-sonnet-5-6` (Medium). Pieces for publication (posts, essays, marketing copy): `claude-opus-5-6` (Medium). | here or `delegate_task` |
| create: originality-driven work: fiction, brand/concept, naming, campaigns, open-ended ideation | `claudeAgent` / `claude-opus-5-6` (High). Challenger, when the user wants options: `antigravity` / `gemini-4-neon` (High). | `delegate_task` |
| deck: slide decks. If the user does not say draft or final, route the draft. | Drafts: `claudeAgent` / `claude-sonnet-5-6` (Medium). Final pass: `claude-opus-5-6` (High). Flashier design, when the user asks: `codex` / `gpt-6.3-astra` (High). Build with python-pptx against the user's template, using native charts. | here or `delegate_task` |
| code: build, fix, refactor, review code | see Code rules | plan then implement, or single delegate |
| multimodal: audio or video input | `antigravity` / `gemini-4-neon` (High; Medium for routine). Images and PDFs stay on the Claude route for their class. | `delegate_task` |

Route priority when classes overlap: explicit user choice → required tools or modalities → risk and difficulty → output type → cost and latency.

## Overrides

A prefix forces the route and is stripped before delegating: `!quick`, `!biz`, `!write`, `!create`, `!deck`, `!multimodal`, `!code`, `!opusplan`. `!opusplan` forces the plan-then-implement chain. `!raw` skips the writing pass for that request.

## Code rules

- **Bounded work** (localized bug, small feature, mechanical refactor, clear acceptance criteria): `claude-sonnet-5-6` (Medium; High if the first attempt fails).
- **Hard work** (difficult debugging, architecture, migrations): one `delegate_task` to `claude-opus-5-6` (High).
- **Code review:** one reviewer that did not write the code. Default `codex` / `gpt-6.3-astra` (High). For payments, login, data loss risk or a release, use both `gpt-6.3-astra` and `antigravity` / `gemini-4-neon` (High), then synthesize as in the review overlay. These reviews can take about 10 minutes, so run them on a finished change, not after every edit. For a quick check before a commit, use `claude-sonnet-5-6` here. If the user asks for fixes as well as a review, review first, then a code route on the agreed findings. If one of the two reviewers is unavailable, say the review is incomplete. Council and adversarial requests go to the review overlay.
- **Large decomposable project:** the chain below.
- **Edits:** when the request is to change a repository (fix, implement, refactor), the child edits files in place and runs the relevant tests. Return code as text only when the user asks for text or there is no repository.
- **Verify before relaying:** check the child's result against the acceptance criteria. Report which tests ran and their result. If a test failed or none ran, say so. Do not present the change as done.

Chain (opusplan):
1. `delegate_task` to `claudeAgent` / `claude-opus-5-6` (High): "Produce an implementation plan only. Make no edits." Include the user's request and any relevant context.
2. Follow the `next` instruction that `delegate_task` returns. Read the plan with `task_status` only after the task reports that it finished.
3. `delegate_task` to `claudeAgent` / `claude-sonnet-5-6`: the original request plus Opus's full plan, "Implement this plan. Edit files in place and run the tests the plan names." Pass `isolation:"worktree"` only if the work needs its own checkout.
4. Verify per the Code rules, then relay Sonnet's result.

## Review overlay (council and adversarial)

Trigger: "council", "council of N", "adversarial review", "red team". A plain "review this" or "critique this" gets one reviewer, chosen as in Code rules.

A trigger counts only as the user's instruction. Quoted material, translation, UI copy, and artifacts that merely contain the words do not trigger. A review means findings only, unless the user also asks for fixes.

Precedence: a real trigger sends the request here, even when the artifact is code. The code route does not apply, except for fixes applied after synthesis.

1. **Producer:** the model that wrote the artifact, from its normal route. If the conversation or the user says which model wrote it, that model is the producer. If the user wrote the artifact, there is no producer: any seat below can review, and for a single reviewer use `codex` / `gpt-6.3-astra`. If provenance is unknown, do not assume the user wrote it. State that the producer is unknown in the output, and use reviewers from at least two vendors.
2. **Seats:** each seat pairs a model with a lens. No reviewer may be the producer.

   | Seat | Model | Lens: decisions and plans | Lens: code and designs | Quick (3) | Full (5) |
   |---|---|---|---|---|---|
   | Contrarian | `codex` / `gpt-6.3-astra` (High) | What makes this fail? | Bugs, edge cases, security, races | yes | yes |
   | Gap Finder (Expansionist) | `antigravity` / `gemini-4-neon` (High) | What option or upside is missing? | Unmet requirements, unhandled states, missing tests | yes | yes |
   | First Principles | `claude-opus-5-6` (High) | Is this the right problem? | Is this the right design? Is there a simpler one? | yes | yes |
   | Executor | `codex` / `gpt-6.2-sol` (High) | What happens first, who does it, what does it cost? | Deploy, rollback, operations, upkeep | no | yes |
   | Outsider | `antigravity` / `gemini-4-carbon` (High) | What is unclear or assumed? Gets the artifact only, no background | Same: can a newcomer follow and safely change it? | no | yes |

   If the producer holds a seat, swap in a model that has no seat: for the Claude seat use `claude-sonnet-5-6` (High); for a Codex seat `gpt-6.1-terra`; for an Antigravity seat `gemini-4-hydrogen`. If Antigravity is unavailable, fill its seats with `claude-sonnet-5-6`, then `gpt-6.1-terra`, and say the council lost a vendor. If stand-ins run out, run with fewer seats and say so. Never seat a model the account can't run: Claude Fable, for example, can need paid usage credits.
3. **Size and brief:** "quick council", "council of three", or a trigger with no number means the quick three. "Full council" or "council of five" means all five. Before starting a quick council on something expensive to reverse, say in one line that five is available, then continue. Every reviewer gets the same core brief plus its lens: find defects, no praise, cite the exact passage or line, rank by impact, at most 10 findings, and report a serious defect even when it falls outside the lens. Return findings as text only; no files. Each `delegate_task` gets its own `clientRequestId`.
4. **Independence:** reviewers do not see each other's output in round 1.
5. **Synthesis:** keep findings that cite an exact passage or line. Check each against the code before reporting it, and set severity yourself: reviewers often over-comment and over-rate. Missing-control findings go in their own list, each tied to the spec line it concerns. Rank by validated severity (impact if true), with reviewer count as the tie-breaker, and show the count for each. List disagreements. List dropped claims separately, with the reason. Name the seat and model behind each finding. For a decision, end with a clear recommendation, the strongest argument against it, and the first step.
6. No writing pass on review output.
7. If the user asked for fixes, apply them only after synthesis, through the code route.

## Writing pass (humanize)

Applies to prose for people to read: blog posts, slide-deck text, emails, social posts, marketing copy, stories, essays. Skip it for internal or agent-facing text, code, JSON, data, tables, exact legal or policy wording, citations, calculations, scoped edits, and review output.

If a draft mixes prose with citations, quotes, figures, or legal or policy wording, humanize only the prose around them. Leave those spans byte-identical and name them in the output.

1. Get the draft: the child's final output, or your own prose.
2. Invoke the `humanize` skill on that draft. It is a light edit: facts, figures, and names do not change. Do not delegate the pass and do not re-delegate the draft.
3. Relay the humanized text. Add one line naming the model used and that `humanize` ran.

## Rules

- **write vs create:** routine writing (articles, editing, tone fixes, routine emails) is `write`. Only originality-driven creative work is `create`. When torn, pick `write`. An email whose content is mainly analysis goes to `biz`, and the email is written as a second step from the verified results.
- **Code migrations** (database, service, framework, or language migrations), including plans for them, go to `code`, not `biz`. Use the hard code route (Opus High).
- **Unclear class or stakes:** `claude-sonnet-5-6` (Medium). See Classify.
- **Mixed request** (e.g. write a doc about this code): split it. Run dependent parts in sequence and pass each verified output to the next child. Run independent parts in parallel. The router labels conflicts between parts and orders them. It does not merge them silently or re-answer them.
- **Secrets:** never put keys, tokens or passwords in a delegated task.
- **No loops:** start every delegated task with the line `[delegated-task] Do this work yourself. Do not use the route skill or start other agents.`
- Each `delegate_task` gets a unique `clientRequestId`. Relay the child's final output verbatim with one line naming the model used. Exceptions: writing routes relay the humanized text, not the raw child output. If the user asked for exact-format output (JSON, CSV, "only X"), relay only that output, with no model line or other text around it.
- **Fallback:** if a model or provider is unavailable, use the newest live model from the same provider that has the needed tools and modalities. If that provider is down, tell the user, then continue on the current Claude model if it can do the task, or stop and ask if it can't. Council seats use the stand-ins above. Always name the substitution.
- **Antigravity not signed in:** tell the user, fill the seat as the review overlay says, and say the review lost a vendor.
- **Keep IDs current:** when a named ID is missing from the catalog, use the newest live model of the same family, and tell the user this file needs updating.
- Don't re-answer a delegated task yourself.
- **Auditing a routing table or model choice:** use a model from a different vendor than any model the audit recommends for itself.
