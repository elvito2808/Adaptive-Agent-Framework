# Continuity, environment compatibility and subscription independence

This is a provider-neutral, repository-based framework, not an installed application or a cross-model dispatcher. The owner's [authority policy](../core/authority-policy.md) and [request loop](../workflows/request-handling.md) remain mandatory in every environment.

## Start or resume

- Identify the actual project and its recorded framework revision (commit/tag resolved to commit), project revision/current state, goal, acceptance criteria, pending decisions/approvals and last verified evidence. Read the recorded version and only necessary files. In a new project, use the [project start/state template](../templates/project/PROJECT-START.md) if useful.
- Compare recorded state with actual files/commit/test observations before acting. A saved report is evidence that a report exists, not proof every claim is true. Preserve accepted results, unresolved gaps and approval boundaries; no restart or duplicated work just because the chat/model changed.
- If the project's recorded framework revision differs from default branch, use the recorded revision. If it is unavailable or revision/goal/authority is materially unclear, ask one focused question or report the affected blocker. Never silently migrate. An authorized update requires compatibility review appropriate to risk and a recorded decision; changes in language, cost, scope or risk/permissions still follow the authority policy.
- At meaningful milestones, update the minimal durable project record with actual project/subject revision and relevant evidence references. A record cannot contain its own not-yet-created commit hash; use a referenced prior/source commit and verify the resulting record commit after saving. Keep framework and project state separate. Re-read after writes and before retrying uncertain effects.
- On a model change, continue from the next evidenced eligible action. Recheck volatile facts such as permissions, network, quota, prices or runtime. Do not equate previous environment capability with current capability. Do not ask the owner to repeat known facts in accessible records.

## Conversation references across sessions

When [SCP](../core/system-principles.md#6-structured-conversation-protocol-scp) references matter for ongoing work, preserve them in the existing minimal project/resume record: project/conversation scope, active task and milestone IDs, pending question IDs with their exact subject and option mapping, relevant decision IDs and status, related references, unresolved ambiguities, and the next eligible action. Keep only the relevant state, not the full transcript. Use the same IDs after model/session changes or context compaction; do not reassign or renumber them. Before acting, reconnect incoming answers or changes to the recorded item; if the mapping is missing and materially affects the result, ask a focused clarification rather than guessing. Maintain the existing approval, evidence, privacy and persistence constraints.

## Capability levels — not product promises

| Level | Observed capability needed | Suitable use |
|---|---|---|
| 1 — Read/think | Access relevant authorized text/files and respond | Research on supplied/accessible sources, goal clarification, analysis and plans; cannot claim execution or saved edits without capability |
| 2 — Execute | Read/write and run local code/tests in authorized environment, as required for task | Development and deterministic checks; verify actual runtime, permissions, dependencies and outputs |
| 3 — Enhanced | Level 2 plus relevant external tools and optional actual delegation | External source checks, coordinated work only when needed and permitted |

Assess each capability separately: read, write, execution, network/source, delegation and confidentiality. Some environments offer partial combinations; do not imply a higher capability than observed. Pick the lowest sufficient environment and use an existing verified tool for missing deterministic work when available. Stop only affected steps for missing required capability. Native skill detection is optional: manual [catalog](../skills/INDEX.md) selection is the portable path. Never claim access to private GitHub from a URL alone.

## Subscription independence / fallback

1. Choose existing authorized resources; no new charges without AUTH-09. Check the actual account/product plan and usable task capabilities at time of use (API and chat are different and free quotas can change). Do not ask for API keys or subscription purchase just to test.
2. Prefer direct authorized repository access. If the environment lacks it, manual use of only the relevant non-sensitive files or task extract may suffice. Keep the framework private and preserve mandatory core rules; never turn an extract into a claim of full framework coverage. Owner authorization is required before external disclosure of confidential information (AUTH-14); minimize data and never send secrets. Do not change repo visibility or permissions to overcome access.
3. In a chat-only environment, provide an honest bounded response and a minimal handoff if implementation/test/write is needed. A separate available authorized execution environment can perform deterministic work. Validate its output and only mark persisted work after actual read-back. No forced automation, new runtime or paid API required.
4. To establish a free fallback, observe actual no-paid-access account/use evidence and run a representative permitted task with known acceptance criteria. Record model/product, date, plan evidence, observed capabilities, task inputs, outputs, limitations and whether any user action was required. A price page, unpaid incremental usage on a paid account, a simulation of missing tools, or an account label without successful task is **not** proof. A sanitized test proves only the capabilities exercised, not private-repository access or all core tasks.
5. If free inference or required capability is unavailable, state the remaining gap and simplest next action. Do not buy, add credentials, expose the repository, or claim a guaranteed fallback. Existing research/planning and deterministic tools may reduce dependency but do not alone establish free AI access.

For a new session, use the pinned version and state. For a transfer to an external provider, check privacy/authorization before sharing; use a minimal synthetic sample for a capability probe where possible. Record tested vs declared capability, not a permanent comparison of providers.

## Strategic context compaction

Adapted from [ECC strategic-compact](https://github.com/elvito2808/ECC/blob/794513ac4b188d2bca645a9e44e258c89c8ba92e/skills/strategic-compact/SKILL.md); [provenance and MIT notice](../skills/EXTERNAL-REFERENCES.md).

- Manage context proactively at logical boundaries, e.g. after a research/plan deliverable is recorded, an accepted milestone, or before changing task/model; compact only when useful (especially under actual context pressure). Do not interrupt a coherent in-progress change for routine compaction or duplicate summaries.
- Before a supported compact operation or session change, persist the minimum authorized resume record in the existing project record: goal, pinned framework and project revision, material decisions/approvals, exact next action, accepted evidence, relevant file references, unresolved gaps and partial changes. Verify the saved state; keep secrets out. If persistence is unavailable, provide the smallest useful handoff and disclose the limitation.
- Use only the host's actually available context/usage indicators and native compaction features, if available. Do not estimate live remaining quota from message length, invoke unsupported slash commands, assume compaction saves subscription quota, install hooks, or claim a compact happened without evidence. If compaction is unavailable, use a fresh authorized session with the compact record when necessary.
- Reload pinned rules and only relevant next-step information; do not reread unchanged material or rerun accepted tests solely because of a context reset. Recheck volatile facts and actual files as needed.
