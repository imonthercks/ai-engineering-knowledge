# AI-DLC field guide
## Lessons from installing and using AWS Labs AI-DLC with GitHub Copilot

**Baseline:** AI-DLC v2.12.0 · Windows / PowerShell · GitHub Copilot CLI · December 2026  
**Status:** Working field notes, not official framework documentation.  
**Origin:** HomeCanvas HC-DLC-01 (#19), HC-DLC-02 (#20), and interim HC-DLC-03 (#21) findings (as of 2026-12-28).

This guide separates observed behavior from recommendations and open questions. Revalidate commands and defaults when upgrading AI-DLC or changing harnesses. The goal is useful engineering outcomes, not maximizing workflow ceremony.

## 1. Executive summary

- AI-DLC can establish reusable repository knowledge, preserve workflow records and provide deterministic enforcement in addition to model instructions.
- The Copilot harness installed successfully and completed a controlled POC. Its native AI-DLC model policy inherits the Copilot session model and effort. Separately, Copilot CLI 1.0.129 enforced explicit model assignments for dispatched AI-DLC agents in standalone probes; inline roles and native workflow integration remain separate questions.
- Minimal depth does not guarantee minimal cost or artifact volume. Match the workflow to the task and measure actual overhead.
- Always verify the active intent before running any workflow or standalone stage, including in a new Git worktree. A completed intent is not necessarily protected from standalone artifact replacement.
- Treat scope, depth, review, testing, guard policy and deployment authorization as separate decisions.
- Prefer existing valid CodeKB knowledge over repeated full scans. Do not manufacture workflow history just to satisfy bookkeeping.
- Keep human approvals, security boundaries and meaningful independent review while reducing redundant work.

## 2. Installation and initial validation

Use an official pinned release and a dedicated branch. Review installer and generated changes before executing or committing them. The HomeCanvas installation used v2.12.0 and the Copilot harness. Commands observed or used during the exercise include:

```powershell
aidlc --version
aidlc config --pin 2.12.0
aidlc config --harness copilot --dry-run
aidlc config --harness copilot
aidlc doctor
copilot --version
git status --short
```

The installed guidance specified Copilot CLI >=1.0.74 and VS Code >=1.130. Check the pinned release's requirements rather than treating these as permanent minimums. Copilot CLI folder trust and VS Code workspace trust are separate; VS Code also needs its hook setting enabled. A worktree may require its own trust configuration. Interactive Copilot was used; the installed doctor warned that `copilot -p` skips hooks. Do not assume unattended execution has equivalent enforcement.

Inspect `.github/hooks/aidlc.json`, `AGENTS.md`, `.gitattributes`, `.gitignore`, `.vscode/settings.json` and generated configuration. Do not blindly overwrite existing project instructions or CI. The observed hook configuration registered SessionStart, UserPromptSubmit, PreToolUse, PostToolUse, PreCompact, SubagentStart, SubagentStop and Stop.

A successful doctor run establishes installation health, not the effectiveness of every guard. Verify a harmless negative path and inspect the audit evidence. Keep command permissions separate from workflow approvals.

## 3. Observed smoke-test baseline

The task was to create a 24-line documentation file, with no application, infrastructure or CI changes, AWS deployment or commits during the workflow. The POC used five substantive stages plus three initialization stages.

| Measure | Observed result |
|---|---|
| AI-DLC version | 2.12.0 |
| Final doctor | 79 checks passed; zero problems; two source-control warnings before commits |
| Workflow stages | 8/8 approved |
| Sensor executions | 42: 38 passed, 4 failed |
| Persistent learnings in runtime summary | 0, despite learnings enabled |
| Runtime duration | 1,277 minutes wall time, including idle time; not active effort |
| Deterministic guard audit events | Two PLAN_APPROVAL_BLOCKED; one GUARD_STOOD_ASIDE |
| Actual inference cost | Not measured |
| Initial untracked file count | 455, including generated framework and workspace files |

Observed friction: redundant intent questions, nine reverse-engineering artifacts for a documentation task, disproportionate review findings, an elaborate PowerShell acceptance script, a traceability schema validation error and custom composition blockers. These are observations from one run, not proof that every harness or model behaves the same way.

The final smoke-test PR was reported merged. The original approved deliverable was preserved rather than edited after completion to add later findings.

## 4. Choose scope and enforcement independently

The following defaults were directly inspected in installed v2.12.0 scope files.

| Setting | Express | POC | Feature | Security patch |
|---|---|---|---|---|
| Depth | Minimal | Minimal | Standard | Minimal |
| Review cap | None | Advisory | Not specified | Not specified |
| Guard policy | Off | Off | Off | Off |
| Sensors | Off | On | On | On |
| Learnings | Off | On | On | On |
| Summary confirmation | Off | On | On | On |
| Plan approval | Off | Off | On | On |
| Human presence | Retained | Retained | Retained | Retained |
| Deployment | Conditional tail | None | Included | Included |

POC is a feasibility path, not necessarily a good fit for every small task. Express omits reviewers and several safeguards and can include deployment. Feature includes the full lifecycle; security-patch has a targeted path including security requirements and deployment. Do not assume a security-oriented scope automatically enables strict guards.

The installed source distinguishes runtime integrity checks, engine-owned transitions, policy-dependent delegated-agent restrictions and human presence. Guard policy off does not mean all enforcement is disabled. The POC recorded two plan-approval blocking events even though its plan approval setting was off. Both targeted the proposed acceptance-test command. The reason for this discrepancy and whether classification was appropriate remain unresolved. The audit establishes blocking on those attempts, not comprehensive enforcement.

Read-only diagnostics:

```powershell
aidlc config list
aidlc engine config --help
aidlc config flags --show
Get-Content .github/hooks/aidlc.json
```

The engine help exposes per-work depth, test strategy, review, guard policy (strict/relaxed/off), sensors, learnings, summary confirmation and individual guard switches. Use the supported human-authorized configuration path; do not edit runtime state or bypass hooks. Exact review values and the behavior of combined overrides need validation.

### Proposed risk-based postures (not yet validated)

| Work | Analysis and verification | Review and approval |
|---|---|---|
| Documentation / small fixes | Minimal; read and diff; targeted checks | Proportionate review; retain human gates |
| Ordinary features | Standard; unit and integration tests as appropriate | Focused independent review; explicit plan approval |
| Security / AWS infrastructure | Deeper threat and failure analysis; positive and negative tests; sandbox validation | Strict guards, independent review and explicit deployment authorization |

Strict guards are a candidate default to test, not an established HomeCanvas policy. Avoid disabling safeguards merely to reduce cost. Do not use a workflow's deployment stage as authorization to deploy.

## 5. Model policy and harness selection

The installed Copilot harness explicitly reported that every one of its 14 agents inherits the session model and effort. Dry runs of both a balanced preset and an architect-specific effort override stated that these settings change nothing in GitHub Copilot. They can be stored for other harnesses. This is verified for v2.12.0, not a universal claim about future Copilot versions.

```powershell
aidlc config models --show --json
aidlc config models --check
aidlc config models --help
aidlc config models --preset balanced --local --dry-run
aidlc config models --agent architect --effort high --local --dry-run
```

Native role groups in the inspected installation:

- Deciding (9): architect, aws-platform, compliance, composer, design, developer, devsecops, product, quality.
- Reviewing (2): architecture-reviewer, product-lead.
- Writing up (3): delivery, operations, pipeline-deploy.

The CLI exposed thorough, balanced and minimal presets, per-agent model/effort settings and project/local/global targets. Availability of settings in the CLI does not establish support in the selected harness.

In the #19 smoke test, Copilot Fusion was used with MAI Code 2 Flash displayed. Whether Fusion internally rerouted individual prompts or delegated agents was not established. Do not attribute all overhead to the displayed model.

### Copilot CLI subagent routing: standalone verification (HC-DLC-03)

**Observed, December 2026:** Copilot CLI 1.0.129 discovered all 14 project agent definitions, with inherited models and preferred enforcement by default. The local `/subagents` picker supports model selection and required enforcement. Local `copilot help agents` lists `model-policy`, `reasoning-effort`, and `include-custom-instructions` in Markdown frontmatter; the saved settings object uses different property names. Verify spelling against the installed version, not just current web documentation. No generated AI-DLC files were changed.

A separate `COPILOT_HOME` and detached worktree provided configuration isolation; the owner had to authenticate that profile separately. Do not copy credentials, enable blanket permissions or assume worktree isolation is a security sandbox. The following persisted object was inspected under `subagents.agents["aidlc-developer-agent"]` in the isolated `settings.json`:

```json
{
  "model": "mai-code-2",
  "providerId": "copilot",
  "effortLevel": "medium",
  "modelPolicy": "required"
}
```

The architecture reviewer was assigned Claude Sonnet 5.5 with required enforcement and high effort as configured by the owner. Explicit native Copilot dispatches targeted the original AI-DLC agent IDs; the parent session used Fusion High as reported by the owner. The CLI activity and session usage reports together supported these observations:

| Probe | Observed result | Incremental AI credits |
|---|---|---:|
| Developer: synthetic age classifier | `aidlc-developer-agent` dispatched; MAI Code 2 appeared in usage; correct boundary and invalid-input handling by inspection | 7.78 |
| Reviewer: deliberately defective classifier | `aidlc-architecture-reviewer-agent` dispatched; Claude Sonnet 5.5 appeared in usage; both intended defects identified | 11.16 |
| Required-model negative path | With a nonexistent model ID temporarily assigned in isolated settings, native dispatch failed with model unavailable; no retry, no alternate model usage reported | 6.86 |
| Total | Standalone probes only; no file edits reported | 25.80 |

This is $0.258 of credit-equivalent consumption, not necessarily additional charges. The first two probes consumed 261.0k input tokens (167.3k cached), despite very small tasks. The first developer task attributed 6.18 of 7.78 credits to GPT-6.2 Sol and 1.59 to MAI Code 2 (rounding applies); the review added 1.76 and 9.40 credits for GPT-6.2 Sol and Claude Sonnet 5.5 respectively. The negative path incurred parent-model usage only. Large context/orchestration overhead is an observed concern; its exact cause and the relative efficiency of different models on matched tasks are not established. The model/agent activity is stronger than a model's self-identification, but the session-level usage report alone does not prove per-stage attribution, exact reasoning effort or all Fusion internal routing.

**Boundary:** the pinned framework conductor distinguishes inline stages (e.g. Intent Capture, Requirements Analysis and Contract Design) from native subagent stages (e.g. Code Generation and independent review). Copilot subagent model settings do not establish a role-specific pin for inline stages. The owner approved a constrained comparison with inline roles inheriting Fusion and required model pins only for delegated developer/reviewer roles. The matched trial subsequently recorded actual native developer and architecture-reviewer dispatches with required overrides and passing targeted tests; deterministic hook enforcement was independently verified in both configurations. See section 11 for the budget-limited result. Full context parity and other roles/harnesses remain unverified. Keep the managed definitions unmodified; do not substitute new agents or a different harness to simulate success.

OpenCode is a candidate for explicit per-role model selection and AWS Bedrock integration. Verify pinned-version support, actual provider routing, credentials, hooks, resume and isolation before adopting it. Local orchestration and hosted GitHub coding agents are separate execution surfaces; hosted full AI-DLC enforcement has not been validated. A hybrid approach may be useful, but must preserve approved artifacts, permissions and human review.

## 6. Intent isolation and standalone stages

**Observed failure:** running `/aidlc-reverse-engineering` while the completed smoke-test intent was active reused that intent, placed draft CodeKB files under it, appended audit entries and overwrote its original handoff. The handoff was subsequently restored from its committed version and reported to match its original audit hash.

Before any standalone stage:

1. Verify the selected space and intent, including its completion status and associated work item.
2. Establish the intended work context using supported initialization and selection mechanisms.
3. Verify the target branch/worktree and relevant shared knowledge.
4. Stop if the runner would reuse an unrelated or completed intent.

Do not assume standalone means isolated. Preserve audit history and actual provenance. If an artifact is accidentally overwritten, inspect the diff and restore only the affected artifact from its known committed version; do not erase legitimate audit entries.

### Verified worktree preflight and explicit intent creation (HC-DLC-03)

In a clean detached worktree at the merged full-CodeKB baseline, `aidlc engine intent list --json` still selected the completed historical intent. The freshness check returned `SCANNED` (that intent had already published its scan), not evidence of `CURRENT` for new work. `aidlc doctor` also warned about a missing local runtime graph and hook history from another clone, and created a new audit shard under the old intent containing only `GUARDRAIL_LOADED` and `HEALTH_CHECKED`. Inspect and preserve legitimate audit events; do not rebuild the old workflow simply to silence advisory warnings. A reported `.aidlc-version` modification had no content diff (Git line-ending warning).

The supported direct initialization route documented in the pinned `.github/skills/aidlc-init/SKILL.md` then established a separate intent, with no Copilot inference task and no substantive stage run yet. Example (PowerShell; set `$brief` to the complete approved task description, including constraints):

```powershell
aidlc engine intent list --json
aidlc engine intent create --scope poc --depth minimal --test-strategy minimal --arguments $brief --label "freshness classifier"
aidlc engine intent list --json
aidlc engine workspace codekb-scope-diff --repo homecanvas
git status --short
```

Use an agreed scope and label; substitute the actual CodeKB repository identity (here `homecanvas`). On the second listing, the newly created intent was active/in-flight and the original was complete/inactive. The freshness check then returned `CURRENT`, full `./` coverage, with the original scan intent retained as provenance. The status showed expected new-intent and registry changes, the benign previous-intent audit shard, and no CodeKB changes. Set/verify any guard-policy and plan-approval overrides through supported per-intent configuration **before substantive execution**; initialization alone does not enable stricter POC defaults. Resume the new intent with `/aidlc`, not another standalone scan or a repeated initialization request.

Separate Git worktrees are useful for controlled comparisons but are not sufficient to ensure AI-DLC intent isolation. Parallel work, session binding, shared CodeKB/memory updates, emulator ports, credentials and merge behavior still need validation.

## 7. Brownfield knowledge and reuse

The initial smoke-test CodeKB contained nine records derived primarily from documentation. Issue #20 performed a full rescan covering actual application, infrastructure, tests and documentation. Nine updated files were published:

- business-overview.md, architecture.md, code-structure.md
- api-documentation.md, component-inventory.md, technology-stack.md
- dependencies.md, code-quality-assessment.md, reverse-engineering-timestamp.md

The scan recorded source commit `dba71b4` and the smoke-test intent as its actual origin. The source fingerprint was reported valid. The final report said SCANNED for that run; an earlier freshness check reported CURRENT. Preserve the actual status for each check rather than conflating them. AWS operational behavior remained unverified; no tests or AWS operations were run for the scan.

Use a full scan when establishing a comprehensive baseline from stale or partial knowledge. Prefer focused scans for incremental changes, or reuse a valid baseline. Keep implemented and planned capabilities distinct; source inspection does not prove successful deployment, IAM behavior or runtime fidelity.

Custom composition attempts to create a separate baseline-only intent failed: initialization required a plan; an overly broad no-scan constraint conflicted with read-only workspace detection; reuse skipped Reverse Engineering and its approval/lesson steps. No separate Issue #20 intent was created. The substantive baseline was already published, so the recommendation was to document the exception rather than repeat the scan. The merge was subsequently verified in [HomeCanvas PR #26](https://github.com/imonthercks/homecanvas/pull/26), merge commit `8a461e482d69caf5d022cce657185e7df3d2013e`; the full CodeKB is on `main`.

**Prompting lesson:** authorize harmless workspace detection and freshness checks explicitly while prohibiting unnecessary full rescans. Specify desired outcomes rather than forbidding entire classes of required operations.

**Verified reuse path:** after explicit new-intent initialization (section 6), Run A reached Reverse Engineering and offered the native human reuse choice because CodeKB was `CURRENT` and covered `./`. The owner was instructed to choose **Reuse existing knowledge base** to preserve the nine published artifacts. Both matched runs subsequently reported reusing the full CURRENT store, and their final Git status showed no CodeKB changes. An initial instruction to reuse does not replace the explicit native human reuse decision. The precise receipt/hash was not independently inspected. `SCANNED` means the selected run already published a scan; it is not interchangeable with `CURRENT`. If the new intent reports `STALE`, `UNVERIFIED`, `UNKNOWN_SCOPE`, `NO_STORE`, or inadequate coverage, stop and agree on scope before any scan; do not manufacture freshness or overwrite the source fingerprint.

## 8. Memory, knowledge and source control

The installed guidance describes additive organization, team, project, phase and stage memory layers. Put reusable rules at the narrowest appropriate level; avoid copying all rules into every project.

| Destination | Appropriate content |
|---|---|
| Organization memory | Security boundaries, credential isolation, human authorization |
| Team memory | Review/test practices, risk-based depth, cost discipline |
| Project memory | Stack, architecture decisions, project-specific constraints and intent isolation |
| Phase/stage memory | Targeted guidance for that phase or stage |
| CodeKB | Derived repository understanding, source fingerprint and provenance |
| Issue / decision record | Exceptions, unresolved risks, experiments and decisions |

The runtime summary reported zero persistent learnings. Do not assume that discussing a lesson automatically persists it. Inspect the actual records and use supported learning admission or explicitly approved project guidance. The intent-isolation rule was proposed for manual addition to project memory; its persistence was not confirmed.

The generated Git configuration expects shared `aidlc/` records, including memory, CodeKB, intent registry and audit shards, to travel through Git. Local cursors, runtime graphs, scratch state, local settings and diagnostics are ignored by generated rules. Inspect the actual ignore rules after installation. `.gitattributes` marks intent artifacts generated for diff presentation; this does not prove automated review tools ignore them.

Separate installation/configuration changes from workflow evidence where practical. Review all staged files for secrets, account information, local paths, private data and unintended changes. Pattern matching is only preliminary screening. Do not commit credentials or sensitive raw transcripts. Preserve approved artifacts; add later findings to an issue or separate decision record rather than silently rewriting them. Never hand-edit engine-owned runtime state or observation diaries.

## 9. Cost-aware engineering practices

HomeCanvas previously reported roughly $20 spent working on HC-04, largely attributed by the user to Copilot review. Exact attributable billing was not independently measured. Prevent repeated review findings through better design and construction rather than weakening independent review.

- Clarify requirements and failure modes before implementation; reuse answers already supplied.
- Review the design for security, cost, operational ownership and teardown before coding.
- Run appropriate lint, build, unit and integration checks before requesting independent review.
- Batch related corrections; re-review material changes. Escalate repeated unsuccessful cycles to a human instead of looping indefinitely.
- Avoid elaborate acceptance scripts for prose-only deliverables. Read the document and inspect the diff; use tests for behavior.
- Distinguish actual costs from estimates and active work time from elapsed time.

AWS-specific checks learned from earlier HomeCanvas review findings: teardown must not depend on a successful build; inject clients for unit testing; define cache-control and consistency semantics; use least-privilege bootstrap roles; verify budget notification setup; configure API throttling and log retention; account for shared regional API Gateway roles; avoid incompatible CloudFront/API Gateway endpoint topology; manage custom-resource logs. These are review-derived checks, not claims that all defects remain present.

AWS Emulator is useful for local integration tests, but does not establish real IAM, service fidelity or deployed behavior. Use synthetic data, isolated emulator credentials and explicit sandbox authorization. Do not allow local AWS profiles or cached production credentials to become ambient agent authority.

## 10. Metrics and diagnostics

```powershell
aidlc engine runtime summary --json
aidlc doctor
Get-ChildItem aidlc -Recurse -File -Filter '*.md' |
  Where-Object { $_.DirectoryName -match '[\\/]audit$' } |
  Select-String -Pattern 'BLOCKED|DENIED|STOOD_ASIDE|HUMAN_PRESENCE' -Context 3,6 |
  Out-String -Width 240
```

The runtime summary reports workflow stages, elapsed time, sensors, memory and learnings. The installed session-cost skill did not supply actual token or billing costs for Copilot; it explicitly avoided file-size token estimates. Separately, interactive Copilot CLI 1.0.129 `/usage` reported cumulative session AI credits and token usage by model, including cached input and reasoning tokens. Installed CLI help advertises `--usage-output-file <file>` to write final JSON usage statistics per model and per agent when the session ends; include it at the initial launch. The matched trial verified that specifying the option on resume produced cumulative final JSON, including prior session usage and per-agent breakdown. Capture cumulative snapshots and subtract for incremental usage, allowing for rounding; avoid treating credit consumption as incremental billed charges. Record unavailable metrics as unavailable. Count native stage approvals, summary confirmations, tool permissions and redundant questions separately.

**Verified resume budget behavior (Copilot CLI 1.0.129, December 2026):** A session that had consumed 178.8 AI credits refused to resume when launched with a limit of 121 (the rounded remaining allocation), reporting that the session limit must be above 178.8. The resume check includes historic consumption. Preserve the original approved cumulative launch limit when resuming the same session (300 in this example), rather than substituting the remaining amount or treating resume as a fresh allowance. Track remaining experiment-wide credits separately across sessions and probes; interactive `/limits` per-response controls are not an experiment-wide hard cap. The refusal, corrected-limit resume, restored workflow gate and cumulative final JSON were subsequently verified. At 270.6 of 300 credits the CLI warned that the next model call would be final and could not use tools without added headroom; the owner stopped and the final export was 271.44 credits. Budget for a finishing margin below the observed ~90% tool cutoff, and never raise the approved allocation just to complete the workflow.

**Local dispatch evidence:** The isolated Copilot profile's `session-state/<session-id>/events.jsonl` recorded `subagent.started`, `subagent.configured`, `subagent.selected` and `subagent.completed` events. Extract only safe metadata such as `agentName`, `model`, `firstDispatchedModel`, `modelSelectionSource`, `taskModelSource`, `reasoningEffort` and `executionMode`; do not publish raw session transcripts. In the early matched D trial, three completed product-lead dispatches inherited GPT-6.2 Sol at medium effort; neither of the two explicitly pinned roles had a recorded native dispatch at that checkpoint. An aggregate single-model usage report was therefore not evidence of a failed required-model override. At Code Generation the event records showed developer MAI Code 2 and architecture reviewer Claude Sonnet 5.5, both with selection source `configured_required` and matching first-dispatched models. Final per-agent usage corroborated the dispatches. Inspect actual role dispatches before attributing routing success or failure; inheritance is expected for unassigned or inline roles.

An audit event is stronger evidence than a model's claim that it obeyed a gate. Distinguish actual blocks, guards standing aside, ordinary approvals, tool permissions and voluntary compliance. Audit excerpts can contain sensitive material; review before sharing.

## 11. HC-DLC-03 matched evaluation and real-task follow-up (#21)

The authoritative issue supersedes the original OpenCode comparison. Compare only A: Copilot Fusion Standard and D: Copilot Fusion High with required model assignments for delegated developer and reviewer roles (owner-approved constrained D; inline stages inherit Fusion). EXP-01 standalone routing and required-model refusal passed within 25.80 of 50 approved routing credits. EXP-02 trials are concluded for evaluation: A completed; D produced and verified its implementation but remained in flight at the budget stop. No new default is approved. Use separate profiles/worktrees, the same pinned framework and starting commit, identical synthetic task and acceptance criteria, POC/Minimal with advisory independent review and explicitly enabled strict guards and plan approval. Do not reuse a completed intent. The A/D comparison changes Fusion tier and role governance together; do not interpret it as an isolated causal test of either variable.

Measure actual cost or clearly labeled estimates, tokens where available, elapsed and active human time, redundant questions, approval versus permission interactions, artifact counts, sensor failures, review findings, correction cycles, schema errors, final quality and whether useful lessons persist. Include a harmless negative-path approval check and resume test. Establish stop conditions before spending. If task/profile/model differences cannot be controlled, disclose that limitation rather than claiming a causal harness comparison.

**Verified results and proposed practices (December 2026):** Both trials reused current CodeKB, independently blocked a harmless unapproved source write (native denial, audit event and file absence), resumed to approved execution and passed the targeted tests plus the same deterministic external validation matrix. Required model selection worked in native delegated Code Generation and architecture review. D's simpler implementation and broader tests did not require a material correction, but D cost ~5.08× the complete A run before completing the final stage. The main session accounted for ~84% of D's reported credits; the two pinned roles together were ~7%. The comparison changes both Fusion tier and delegation policy, and D is budget-censored; neither savings nor quality can be causally attributed to the routing policy alone. See the [merged project decision record](https://github.com/imonthercks/homecanvas/pull/27) for detailed evidence.

- **Proposed:** Favor the lower-cost locally verified configuration for bounded tasks, with scope and depth proportionate to risk. Use explicit required-model governance when justified for native delegated roles; do not assume inline pins or deploy this as a universal default. The economical orchestrator with pinned specialists was subsequently exercised in 21B (below); the proposed default still requires owner acceptance.
- Enable strict guards/plan approval explicitly when the selected workflow scope defaults them off; one native intent-level setter can preserve managed project configuration. Check actual status and a harmless audit-backed negative path, not conversational pauses alone.
- Minimal POC still generated documentation many times larger than the code/tests. Reduce artifact generation via appropriate scope/depth rather than pruning approved records; archive completed production intents, and preserve summarized evidence for disposable experiments. Keep raw logs and machine-local runtime/profile data out of shared repositories.
- Scoped targeted verification can coexist with mandatory broader Build and Test commands. In a fresh worktree lacking locked dependencies, an unavailable compiler/test runner is an environmental verification gap, not a passing build or automatically an implementation defect. Prepare comparable environments beforehand or retain a recorded owner-approved gap; do not install or weaken scope without approval.

Open questions: context parity across delegated and inline roles, reviewer coverage for other stages, guard friction on larger changes, whether review caps behave as expected; how to compose a baseline-only workflow cleanly; how learning admission works; whether OpenCode supports the desired Bedrock models and per-role routing in practice (not part of this experiment); whether hosted Copilot enforces the same gates; how concurrent intents/worktrees interact with shared state.

### Real-task follow-up: economical orchestration with required specialists (21B)

**Observed, December 2026; pinned AI-DLC 2.12.0 / Copilot CLI 1.0.129.** A separate, owner-approved, bounded real regression-test task used Fusion Standard with the native developer assigned MAI Code 2 (medium, Required) and architecture reviewer Claude Sonnet 5.5 (high, Required); other roles inherited. The native bugfix/Minimal workflow completed with strict guards, plan approval, sensors and summary confirmation enabled. Deployment stages were explicitly skipped through supported stage controls. The owner-run full suite passed 21/21, including 14/14 targeted tests. Both specialists were reported dispatched and appear in aggregate usage; native review artifacts identify the architecture role. Exact resolved model-selection-source fields were not independently inspected for this run (do not conflate prior A/D enforcement probes with fresh enforcement evidence). Proposed provisional local default when specialist review is justified, pending owner acceptance; not universal or hosted policy.

122.65 AIC total against 150 approved, 100 checkpoint, 125 stop target. The reported model split was 43.41 GPT-6 Luna, 33.04 MAI Code 2, 45.54 Claude Sonnet 5.5, 0.65 MAI Code 2 Flash (rounding). Attribution by model is not attribution by role or billed dollars. Independent review found material gaps despite green targeted tests; one code correction and re-review interval cost 38.99 AIC. An earlier requirements correction was also bounded. This was a different real task and workflow from the matched synthetic A/D trials: no causal savings comparison.

Project evidence and decision: [HomeCanvas 21B draft PR #29](https://github.com/imonthercks/homecanvas/pull/29), including requirements, plans, review evidence and owner-provided checks. The following reusable lessons were observed or proposed; do not copy project-specific policy into managed framework files.

- **Focused CodeKB refresh is not cumulative verified coverage.** In a new intent the prior full store returned STALE. The approved nine-path focused refresh succeeded natively and reported SCANNED; the new recorded scope was partial/NARROWER. Previously deep paths/components were demoted to shallow/historical knowledge. Preserve previous publications and provenance; review scope before publishing a narrower store, and never edit fingerprints to assert freshness. If the focused publication is not merged, record that explicitly; the older store is historical, not CURRENT. Decide whether refreshed scope is sufficient for each new task. Do not rerun a full scan by default.
- **Worktree and profile preflight.** Separate working directories do not establish a security sandbox. In the pilot Copilot requested read access to CodeKB in the original checkout, not the task worktree. The actual focused publication changed the task worktree; an existing original-checkout audit shard was observed, with no new original-checkout changes. Cross-worktree read routing remains unresolved. Deny unexpected broad access, inspect both Git statuses and actual paths before allowing narrow access; never grant persistent access merely to silence prompts. A terminal with no `COPILOT_HOME` set looked in the default profile and showed no relevant prior sessions. Restore the isolated environment or return to the original terminal. Use `/session info` and `/usage` before proceeding; do not reset the cumulative budget on resume. Do not make a pilot profile global.
- **Compaction and continuity.** Three observed automatic compactions; checkpoint summaries retained the intent, scope, approval constraints and budget. The final context was 197k/272k; cumulative 40.2m input tokens (38.4m cached) are not context-window size. Elapsed session time included human/idle waits; active time unknown. No compaction-specific cost, delay or cache effect was isolated. Use documented `/context`, `/session checkpoints` and `/usage` to observe at natural gates. Verify critical decisions after compaction against durable stage artifacts rather than trusting a summary alone; only share sanitized observations. Future proposed real-work evaluation: resume durable intent at stage boundaries versus continuous sessions, tracking reloaded context, cost, rework and guard continuity, without added synthetic trials.
- **Review proportionality.** Minimal testing still needs complete deterministic coverage of approved safety contracts, positive and negative controls, portable paths and state restoration. Treat advisory reviews as owner decisions. Batch material findings into one focused correction; re-review material changes, document advisory deferrals, and escalate before repeated cycles or budget exhaustion. Green tests alone are not complete evidence. Preserve actual review and verification provenance; do not artificially force dispatch or weaken guards.
- **Owner-run verification.** Native Build and Test accepted the owner's full-suite, lint, format and diff results, explicitly attributed, after the reviewer independently ran scoped checks. No further specialist dispatched, and native traceability passed. Closure consumed 7.38 AIC. Prefer deterministic commands at natural checkpoints when the owner can run them safely; never characterize owner-reported evidence as a rerun, suppress required checks or imply deployment validation. This single example supports the practice, not a causal cost-saving estimate.
- **Durable evidence vs local internals.** The pilot committed approved requirements, plans, review/traceability and completion state but withheld a large privacy-unreviewed audit shard and the local narrower CodeKB publication. Inspect native audit contents before sharing, preserve local copies and explicitly record exclusions. Keep raw session logs, credentials, local profiles and unrelated data out of Git. Do not manually rewrite managed runtime state to make evidence look complete.
- **Budget and gate decisions.** Stop for owner reassessment at the agreed checkpoint; reserve finishing margin for native gates. Record actual applicability/skip status for build, integration and deployment checks. Native skipped CI stages do not waive repository CI. A complete intent is not a merged PR or authority to deploy.

### Decide when to evaluate cloud workers

If the local harness already supports the next feature, run a small feature unit locally first. Keep human approval, reviewed pull requests and CI. Record the baseline revision, design decision, unit scope and tests so a later comparison can use equivalent work. Separate approval of the design from permission to implement it.

Keep cloud evaluation in a non-blocking backlog item. Revisit it when the team can name a recurring bottleneck and the improvement it wants to measure.

| Observed need | Candidate comparison | Evidence for a decision |
| --- | --- | --- |
| Independent units wait for developer availability | Local execution versus an asynchronous coding agent | Time to accepted change, human supervision, review cycles, repeat defects and cost per accepted unit |
| Similar upgrades recur across repositories | Existing maintenance process versus continuous modernization | Eligible repositories, migration accuracy, test failures, rollback effort and total remediation cost |

Before a pilot, review access, data boundaries, budget and cleanup. Verify the selected host's instruction loading, runtime, approval blocking and resume with a harmless task. If a gate cannot be enforced, keep that decision local. A local feature can proceed under its own approved gates while the hosted option remains unevaluated.

### Validating documentation MCP and an optional skill in Copilot CLI

Start with one public documentation question and one read-only explanation of an existing test. Keep the evidence for each step separate. A tooling check rarely needs a new intent, a knowledge scan or an independent model-routing experiment.

| Question | Evidence to retain | Limit |
| --- | --- | --- |
| Did the server load? | Compare `copilot mcp list` with live `/mcp list` and `/mcp get <name>`. | Registration alone says nothing about connectivity. Server instructions may describe extra tools. |
| What ran? | Record the configured tool names, observed successful calls and authoritative source for the answer. | A successful allowed call cannot prove that other tools are blocked. Token totals cannot identify tools. |
| Is the skill opt-in? | Run `copilot skill list` with and without a temporary skill root, in the same directory and profile. | Check other discovery sources if it remains visible. |
| Did the agent apply it? | Request an explanation only. Check activation, references consulted, repository instructions, changes and cost. | Test the existing harness separately. A good explanation provides no runtime evidence. |

For a local [AWS documentation server](https://awslabs.github.io/mcp/servers/aws-documentation-mcp-server), pin the package and runtime, prepare the cache with approval and launch via a clean environment with an empty home, explicit cache paths and no AWS credentials. Disable metadata lookup and shared AWS profiles. Restrict the tool list to `search_documentation` and `read_documentation`. Offline package resolution still requires outbound HTTPS for live documentation. A separate profile and worktree organize state but do not sandbox a process.

Check the installed client's help before copying this pattern. Copilot CLI 1.0.129 supported a temporary skill root containing one directory per skill. Review the full versioned bundle, including relative references, before discovery. The [AWS installer](https://docs.aws.amazon.com/cli/latest/reference/agent-toolkit/add-skill.html) can install across detected agents by default. Where narrower scope matters, inspect metadata and retrieve individual pinned files into a dedicated directory outside automatic discovery.

```sh
# Set SKILL_ROOT to the reviewed parent directory. Keep the same profile for both checks.
COPILOT_SKILLS_DIRS="${SKILL_ROOT:?Set the reviewed skill root}" copilot skill list
env -u COPILOT_SKILLS_DIRS copilot skill list
```

Markdown can direct an agent to pull images, change credentials, clone repositories or delete earlier results. Retain project controls over execution, endpoint isolation, telemetry, cleanup and any real service tests. Obtain approval before those operations. Revalidate [hosted configuration](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/configure-mcp-servers) separately, including autonomous calls, tool restrictions, network access and gate enforcement.

Record `/usage` per session and `/context` before and after when available. In one CLI 1.0.129 trial the operator reported a 30-credit minimum for `--max-ai-credits`. Check the installed version. A higher technical ceiling never expands a smaller approved allocation. For a soft target, use one bounded prompt and check cumulative usage before continuing. If a hard cap is required and cannot be enforced, stop before inference.

## 12. Quick start checklist for another project

- [ ] Pin and verify the official release; inspect generated changes.
- [ ] Choose a harness based on actual supported capabilities, not generic CLI options.
- [ ] Establish a clean branch/worktree, explicitly verify active intent, and create/select a separate intent if needed before execution.
- [ ] Choose scope, depth, test strategy, review and guard policy independently.
- [ ] Define security boundaries, budget, stop conditions and human approval requirements.
- [ ] Check freshness in the intended active intent; use the native reuse choice when `CURRENT` and coverage fits. Scan only when needed and authorized.
- [ ] Verify hooks with harmless evidence, not just doctor output.
- [ ] Keep documentation and tests proportional to risk.
- [ ] Review shared records for privacy; preserve provenance and audit history.
- [ ] Record decisions and verify useful learning was actually persisted.

## References and provenance

Primary evidence: local v2.12.0 configuration/help outputs, scope files, generated AGENTS.md, state-transition guard source, smoke-test audit excerpts, runtime summary, and owner-supplied Copilot CLI 1.0.129 activity/usage, settings and worktree/intent/CodeKB outputs (December 2026). The #21 interim update also inspected the pinned repository stage definitions and initialization skill, verified PR #26 merge and consulted GitHub's published CLI documentation. Standalone probes and matched trials were performed on the owner's workstation; D stopped at the budget threshold, and project-specific final evidence and proposed decisions are linked in section 11. Raw transcripts, credentials and machine-local profile files are not included.

- [AI-DLC release v2.12.0](https://github.com/awslabs/aidlc-workflows/releases/tag/v2.12.0)
- [AI-DLC documentation](https://awslabs.github.io/aidlc-workflows/)
- [Copilot harness guide](https://awslabs.github.io/aidlc-workflows/guide/harnesses/copilot/)
- [Installation and lifecycle](https://awslabs.github.io/aidlc-workflows/guide/18-install-and-lifecycle/)
- [Workflow profiles](https://awslabs.github.io/aidlc-workflows/guide/workflow-profiles/)
- [Spaces and intents](https://awslabs.github.io/aidlc-workflows/guide/03-spaces-and-intents/)
- [HomeCanvas installation issue #19](https://github.com/imonthercks/homecanvas/issues/19)
- [HomeCanvas baseline issue #20](https://github.com/imonthercks/homecanvas/issues/20)
- [HomeCanvas harness and engineering guidance issue #21](https://github.com/imonthercks/homecanvas/issues/21)

- [Pinned AI-DLC initialization skill](https://github.com/imonthercks/homecanvas/blob/8a461e482d69caf5d022cce657185e7df3d2013e/.github/skills/aidlc-init/SKILL.md)
- [Pinned reverse-engineering stage](https://github.com/imonthercks/homecanvas/blob/8a461e482d69caf5d022cce657185e7df3d2013e/.aidlc/aidlc-common/stages/inception/reverse-engineering.md)
- [Pinned AI-DLC conductor](https://github.com/imonthercks/homecanvas/blob/8a461e482d69caf5d022cce657185e7df3d2013e/.aidlc/aidlc-common/conductor.md)
- [Copilot CLI configuration directory](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-config-dir-reference)
- [Copilot CLI command reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference)
