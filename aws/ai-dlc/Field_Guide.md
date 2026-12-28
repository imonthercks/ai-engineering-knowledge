# AI-DLC field guide
## Lessons from installing and using AWS Labs AI-DLC with GitHub Copilot

**Baseline:** AI-DLC v2.12.0 · Windows / PowerShell · GitHub Copilot CLI · December 2026  
**Status:** Working field notes, not official framework documentation.  
**Origin:** HomeCanvas HC-DLC-01 (#19) and HC-DLC-02 (#20).

This guide separates observed behavior from recommendations and open questions. Revalidate commands and defaults when upgrading AI-DLC or changing harnesses. The goal is useful engineering outcomes, not maximizing workflow ceremony.

## 1. Executive summary

- AI-DLC can establish reusable repository knowledge, preserve workflow records and provide deterministic enforcement in addition to model instructions.
- The Copilot harness installed successfully and completed a controlled POC. Its native AI-DLC model policy inherits the Copilot session model and effort; per-agent overrides do not take effect in Copilot.
- Minimal depth does not guarantee minimal cost or artifact volume. Match the workflow to the task and measure actual overhead.
- Always verify the active intent before running standalone stages. A completed intent is not necessarily protected from standalone artifact replacement.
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

Copilot Fusion was used, with MAI Code 2 Flash displayed. Whether Fusion routed individual prompts or delegated agents to other models was not established. Do not attribute all overhead to the displayed model.

OpenCode is a candidate for explicit per-role model selection and AWS Bedrock integration. Verify pinned-version support, actual provider routing, credentials, hooks, resume and isolation before adopting it. Local orchestration and hosted GitHub coding agents are separate execution surfaces; hosted full AI-DLC enforcement has not been validated. A hybrid approach may be useful, but must preserve approved artifacts, permissions and human review.

## 6. Intent isolation and standalone stages

**Observed failure:** running `/aidlc-reverse-engineering` while the completed smoke-test intent was active reused that intent, placed draft CodeKB files under it, appended audit entries and overwrote its original handoff. The handoff was subsequently restored from its committed version and reported to match its original audit hash.

Before any standalone stage:

1. Verify the selected space and intent, including its completion status and associated work item.
2. Establish the intended work context using supported initialization and selection mechanisms.
3. Verify the target branch/worktree and relevant shared knowledge.
4. Stop if the runner would reuse an unrelated or completed intent.

Do not assume standalone means isolated. Preserve audit history and actual provenance. If an artifact is accidentally overwritten, inspect the diff and restore only the affected artifact from its known committed version; do not erase legitimate audit entries.

Separate Git worktrees are a promising approach for parallel work, but session binding, shared CodeKB/memory updates, emulator ports, credentials and merge behavior need validation. Do not assume worktrees alone isolate AI-DLC runtime state.

## 7. Brownfield knowledge and reuse

The initial smoke-test CodeKB contained nine records derived primarily from documentation. Issue #20 performed a full rescan covering actual application, infrastructure, tests and documentation. Nine updated files were published:

- business-overview.md, architecture.md, code-structure.md
- api-documentation.md, component-inventory.md, technology-stack.md
- dependencies.md, code-quality-assessment.md, reverse-engineering-timestamp.md

The scan recorded source commit `dba71b4` and the smoke-test intent as its actual origin. The source fingerprint was reported valid. The final report said SCANNED for that run; an earlier freshness check reported CURRENT. Preserve the actual status for each check rather than conflating them. AWS operational behavior remained unverified; no tests or AWS operations were run for the scan.

Use a full scan when establishing a comprehensive baseline from stale or partial knowledge. Prefer focused scans for incremental changes, or reuse a valid baseline. Keep implemented and planned capabilities distinct; source inspection does not prove successful deployment, IAM behavior or runtime fidelity.

Custom composition attempts to create a separate baseline-only intent failed: initialization required a plan; an overly broad no-scan constraint conflicted with read-only workspace detection; reuse skipped Reverse Engineering and its approval/lesson steps. No separate Issue #20 intent was created. The substantive baseline was already published, so the recommendation was to document the exception rather than repeat the scan. The final commit/merge of #20 was not confirmed at the time of writing.

**Prompting lesson:** authorize harmless workspace detection and freshness checks explicitly while prohibiting unnecessary full rescans. Specify desired outcomes rather than forbidding entire classes of required operations.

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

The runtime summary reports workflow stages, elapsed time, sensors, memory and learnings. The installed session-cost skill did not supply actual token or billing costs for Copilot; it explicitly avoided file-size token estimates. Use provider/harness usage records where available. Record unavailable metrics as unavailable.

An audit event is stronger evidence than a model's claim that it obeyed a gate. Distinguish actual blocks, guards standing aside, ordinary approvals, tool permissions and voluntary compliance. Audit excerpts can contain sensitive material; review before sharing.

## 11. Next experiment: HC-DLC-03 (#21)

Compare A: Copilot Fusion and D: OpenCode with explicit role policies, subject to verifying support and agreeing on a budget. Use isolated worktrees, the same pinned framework version, equivalent starting repository state, the same bounded task and acceptance criteria. Do not reuse a completed intent. Keep the comparison small and do not change multiple variables without recording them.

Measure actual cost or clearly labeled estimates, tokens where available, elapsed and active human time, redundant questions, approval versus permission interactions, artifact counts, sensor failures, review findings, correction cycles, schema errors, final quality and whether useful lessons persist. Include a harmless negative-path approval check and resume test. Establish stop conditions before spending. If task/profile/model differences cannot be controlled, disclose that limitation rather than claiming a causal harness comparison.

Open questions: why plan approval blocked under POC defaults; whether stricter guards add friction; whether review caps behave as expected; how to compose a baseline-only workflow cleanly; how learning admission works; whether OpenCode supports the desired Bedrock models and per-role routing in practice; whether hosted Copilot enforces the same gates; how concurrent intents/worktrees interact with shared state.

## 12. Quick start checklist for another project

- [ ] Pin and verify the official release; inspect generated changes.
- [ ] Choose a harness based on actual supported capabilities, not generic CLI options.
- [ ] Establish a clean branch/worktree and correct intent before execution.
- [ ] Choose scope, depth, test strategy, review and guard policy independently.
- [ ] Define security boundaries, budget, stop conditions and human approval requirements.
- [ ] Reuse valid CodeKB; scan only what is needed.
- [ ] Verify hooks with harmless evidence, not just doctor output.
- [ ] Keep documentation and tests proportional to risk.
- [ ] Review shared records for privacy; preserve provenance and audit history.
- [ ] Record decisions and verify useful learning was actually persisted.

## References and provenance

Primary evidence: local v2.12.0 configuration/help outputs, scope files, generated AGENTS.md, state-transition guard source, smoke-test audit excerpts, runtime summary and user-reported Copilot execution results. No new repository inspection or live tests were performed to produce this guide. Official links below are starting points previously identified during adoption; their current contents were not rechecked for this document.

- [AI-DLC release v2.12.0](https://github.com/awslabs/aidlc-workflows/releases/tag/v2.12.0)
- [AI-DLC documentation](https://awslabs.github.io/aidlc-workflows/)
- [Copilot harness guide](https://awslabs.github.io/aidlc-workflows/guide/harnesses/copilot/)
- [Installation and lifecycle](https://awslabs.github.io/aidlc-workflows/guide/18-install-and-lifecycle/)
- [Workflow profiles](https://awslabs.github.io/aidlc-workflows/guide/workflow-profiles/)
- [Spaces and intents](https://awslabs.github.io/aidlc-workflows/guide/03-spaces-and-intents/)
- [HomeCanvas installation issue #19](https://github.com/imonthercks/homecanvas/issues/19)
- [HomeCanvas baseline issue #20](https://github.com/imonthercks/homecanvas/issues/20)
- [HomeCanvas harness and engineering guidance issue #21](https://github.com/imonthercks/homecanvas/issues/21)
