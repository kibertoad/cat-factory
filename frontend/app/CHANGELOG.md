# @cat-factory/app

## 0.330.1

### Patch Changes

- 739bde5: The tab bars in the GitHub panel, the prompt-fragment library and guided review are now Nuxt UI `UTabs` (the default pill style) instead of rows of buttons. They now have the tab roles and keyboard support: one tab stop for the row, and Left, Right, Home and End move between tabs. Guided review's thread tabs had `role="tab"` before, but the arrow keys did nothing. There the arrow keys now move focus and Enter or Space opens the thread, because opening one loads it, and a review with many threads scrolls its tab row instead of wrapping it. A new CI guard, `scripts/check-frontend-tabs.mjs`, refuses a template that states `role="tablist"`, `role="tab"` or `role="tabpanel"` itself.

## 0.330.0

### Minor Changes

- f1549d0: A step whose capability credential is missing now parks instead of failing.
  
  - A dispatch that throws the new `CapabilityCredentialMissingError` parks the step on a capability
    credential wait recording the key, the subject that declared it, its label, the onboarding
    instructions and what the agent observed. The run panel shows them, links to the
    capability-credentials panel, and any member resumes once the key is stored; a premature resume
    is refused with `capability_credential_still_missing`.
  - `PipelineStep.credentialWait` is now a union on `subject` (`personal`, `capability`). A wait
    persisted before this release decodes as `unrecorded` rather than being read as personal: it
    cannot be resumed (`credential_wait_unrecorded`), and its run must be restarted. Internal break.
  - A new `project-definition` capability-credential subject resolves from the credential store
    only, never from the deployment's environment.
  - Public API: `capability_credential_missing` and `credential_wait_unrecorded` join the
    unanswerable-wait reasons (OpenAPI 1.95.0, SDKs regenerated).
- 146fad0: A project task's outcome body over the effective inline threshold is now offloaded to the
  account's blob store, for every project kind, through one `ProjectOutcomeStore` that holds the body
  as opaque JSON and leaves decoding to the kind's module. The body is an `outcome` artifact anchored
  on the project's root block, exempt from the age-based retention sweep and reclaimed with the
  project. Deleting the board that homes a project another board still mounts now carries the
  artifacts anchored on its blocks to the board it is re-homed to, instead of purging them with the
  board. A body that cannot be offloaded and is over the runtime's own row ceiling is refused with
  `outcome_too_large_for_inline`; an offloaded body that cannot be read is refused with
  `outcome_body_unavailable` (503).
  
  The create-project form lists the definitions of the picked kind the account can pin
  (`GET /workspaces/:workspaceId/project-kinds/:kind/definitions`), each with a one-line summary its
  kind's module writes (`ProjectKindModule.definitionSummary`), and renders the picked definition's
  inputs, so a kind that pins a definition can be created from the board. Every project refusal
  reason has translated copy. A research revision now records the text of the ad-hoc questions it
  answers, so a later `clarify` or `refresh` task can ask them again.
  
  The public run-evidence surface lists and serves only the artifact kinds it documents, so an
  `outcome` artifact never appears as run evidence.
- A project opens from its frame on the board, whatever its kind: the pinned definition and version,
  the reader its kind contributes, the outcome history with where each body lives (inline, in content
  storage, or unavailable), and whether each credential the definition declares is stored for the
  board. A kind's reader is contributed to the new `projectViews` app slot through
  `registerAppModule`, keyed by the kind id; a kind with none shows its newest outcome per stream.
  The research kind's reader shows coverage per topic, every question with its current answer,
  evidence and caveats, and run-level learnings, and "Start follow-up" adds a `research` task with a
  mode, ad-hoc questions and the questions to revisit, and starts it.
  
  New app routes: `GET /workspaces/:workspaceId/projects/:projectId/view` and
  `.../outcomes/:outcomeId` (member), and the outcome-storage tiers at
  `GET`/`PUT /workspaces/:workspaceId/outcome-storage-policy` (`settings.manage`, the board's tier or
  a project it mounts) and `/accounts/:accountId/outcome-storage-policy` (account members). An
  offloaded outcome body the content storage cannot serve is reported as unavailable in the project
  view instead of failing it. The research kind's view gains the text of the ad-hoc questions its
  revisions answered.
- 2665cce: A project task now runs, through one engine path for every project kind, and research is the
  first kind that uses it.
  
  - A project kind ships a `ProjectKindModule`, its code half: how its definitions validate, how a
    task is planned and its agent briefed, how a parked dispatch's checkpoint folds into the reply,
    and which artifacts an outcome references. `ProjectKindModuleRegistry` is a new option on
    `start()`, `startLocal()` and the Worker, defaulting to the built-in kinds' modules, and the
    default definition registry validates exactly those kinds.
  - The engine's `ProjectStepController` does the rest for every kind: it refuses a changed or
    missing pinned definition, claims the task's outcome sequence when it first starts, fixes the
    kind's plan on the step (`PipelineStep.project`), hands the agent the kind's brief
    (`AgentRunContext.project`), parks on a credential the agent asks for with its partial output
    kept on the step, and records one outcome per task, inline.
  - The platform ships a built-in `research` kind (`defaultProjectKindRegistry()`, which now pins a
    definition with `definition: 'required'`), the `research` task type (refused under a service with
    `task_type_requires_project`), the `project-research` pipeline purpose and the `pl_research`
    pipeline. Its `project-researcher` agent runs on the `ui` image as the new `container-project`
    surface, dispatching the harness's `project` job.
  - New refusals: `project_not_pinned`, `project_definition_changed`,
    `project_task_already_recorded` and `outcome_too_large_for_inline`, plus the research kind's own
    `research_nothing_to_ask`.
  - The input gate does not judge a research task's description: its brief is the definition.
  - The board's create-project form hides a kind that requires a definition until it can collect one.
  
  Public API 1.96.0: the task-type vocabulary gains `research`. SDKs regenerated.
- 391c2ca: A task can link projects as read-only context. Every dispatch of the task reads each linked
  project's current result, rendered by its kind's module (the new optional
  `ProjectKindModule.renderContext`) or, for a kind that renders none, as the newest outcome of each
  stream. It is summarised in the prompt's linked-context index and given in full as a
  `project-<name>.md` file in `.cat-context/`. A research project contributes its folded findings
  with coverage. The step records which outcome it read (`contextProjects`).
  
  A link is admitted only for a project of the task's organization (`project_link_invalid`) that has
  a result to read, meaning at least one outcome (`project_has_no_result`). Links are made on the board's task inspector, over
  `/workspaces/:workspaceId/blocks/:blockId/projects`, over the public
  `/api/v1/tasks/{taskId}/projects` routes, with the create-time `projects` field, and through an
  initiative item's `spawn.projects`. Public API 1.98.0; SDKs regenerated.
  
  Links live in a new `task_project_links` table on D1 (`0117_task_project_links.sql`) and Postgres,
  and are dropped when either the task or the project is deleted. `ProjectRecordRepository` gains the
  batched `listOutcomesOfProjects` and `projectsWithOutcomes` on both runtimes. The research-projects
  initiative tracker is now ADR 0069.

### Patch Changes

- 3c05abf: The create-task form offers linked projects. A project picked there is linked once the task is
  created, the way staged context documents are; a project with no result yet is refused then and
  the task is kept.
- c153f58: A project pins a definition of its own kind when it is created. A project kind declares whether
  its projects pin one (`definition: 'required' | 'optional'`), and creating such a project takes a
  `definition` field naming the key, an optional version (the highest by default) and the values for
  the definition's `inputs`. The project records the definition's version and content hash. The
  refusals are `project_definition_required`, `project_definition_not_accepted`,
  `project_definition_not_found` and `project_definition_inputs_invalid`.
  
  Definitions are read through one port, `ProjectDefinitionSource`, keyed by kind: the ones a
  deployment registers in code on a `ProjectDefinitionRegistry` (a new option on `start()`,
  `startLocal()` and the Worker, constructed with each kind's spec validator) composed with an
  account's stored ones. A mothership-mode node reads the registered ones from the mothership over
  `GET /internal/project-definitions` and refuses with `project_definitions_unreachable` when it
  cannot.
  
  A project task's outcome sequence number is claimed per task (`reserveTaskSeq`), so a replayed or
  retried start keeps its place; a taskless outcome still takes `reserveSeq` from the same order.
  Adds the `project_task_seqs` table on D1 (`0116_project_task_seqs.sql`) and Postgres.
- 1d12bc8: Projects reach the public API (OpenAPI 1.97.0), for every project kind: list the project kinds and
  read each one's JSON Schemas, publish and read a kind's definitions, create projects and link
  services, create and run tasks under a project (`PublicProjectTask` under
  `/api/v1/projects/{projectId}/tasks`), read a project's outcomes and the view its kind computes, and
  resume a run parked on a missing capability credential
  (`POST /api/v1/runs/{runId}/credential/resume`). A definition's spec, an outcome's body and a
  project's view are opaque in the spec. The `/api/v1/tasks/{taskId}` operations that answer a
  `PublicTask` refuse a project task with `task_owned_by_project`; the run projection and the event
  stream serve both.
  
  A `ProjectKindModule` may now declare `view` (its reading of a project's outcomes) and `schemas`
  (the valibot schemas of its spec, outcome body and view); the research kind declares both.
  Publishing goes through `ProjectDefinitionPublisher`, which validates the spec with the kind's
  module through the new `validateProjectDefinition`. `ProjectRecordRepository` gains a batched
  `listPins` on both runtimes. The SDKs are regenerated.
- Updated dependencies [f1549d0]
- Updated dependencies [c153f58]
- Updated dependencies [146fad0]
- Updated dependencies
- Updated dependencies [1d12bc8]
- Updated dependencies [2665cce]
- Updated dependencies [391c2ca]
  - @cat-factory/contracts@0.385.0

## 0.329.0

### Minor Changes

- aa80dd3: Show projects on the board. A project root renders beside service frames with its kind, its
  linked services and its task swimlanes, and without the service-only actions. The toolbar's
  Projects menu creates a project (when the deployment registers a kind) and mounts one of the
  account's projects onto the board; a project's linked services are edited from its root, and
  the add-task form offers only the task types the project's kind takes, opening on the kind's
  default pipeline for each. A refused project write names the project rule it broke.

### Patch Changes

- fec22dc: Generalize the board mount and the block and run owner stamp from services to mounted subjects,
  ahead of projects. Internal break, with no behaviour change:
  
  - `WorkspaceMount.serviceId` is now `subjectId`, on the internal board snapshot and the mount
    routes. The SPA ships with the same release.
  - The `workspace_services` table is now `workspace_mounts` (`service_id` to `subject_id`), and
    `blocks.service_id` and `agent_runs.service_id` are now `owner_id`. Migrations rename them in
    place on D1 (`0113_mount_subjects.sql`) and Postgres.
  - Kernel ports: `BlockRepository.listByOwners`/`setOwner`/`insert(…, ownerId)` and
    `findById(s)`'s `ownerId`, `ExecutionRepository.listByOwners`,
    `BootstrapJobRepository.listByOwners`, `WorkspaceMountRepository.listBySubjectIds`/
    `countBySubjectIds`/`removeBySubjects`, and `MountRehome` (was `ServiceRehome`).
  - Mothership mode: these port methods are the `/internal/persistence` method names, and the mount
    record's `subjectId` is what the `serviceMount` scope rule reads, so a node and its mothership
    must run the same build. A node one build behind gets `unknown_method` on every board that
    mounts a service, and its mount writes are refused. Update the nodes together with the
    mothership.
- 6b25215: Add projects: account-owned peers of services, mounted onto boards and holding tasks under a
  `project` root block. A deployment registers project kinds on the new `ProjectKindRegistry`
  (`projectKindRegistry` on `start()`, `startLocal()` and the Worker overrides); a kind decides
  which task types a project takes. New workspace routes create a project, link it to services,
  and mount or unmount it; the board snapshot carries `projectCatalog` and `projectKinds`.
  
  Internal breaks: `WorkspaceMount` gains a required `subjectKind`, `blockTypeSchema` and
  `blockLevelSchema` gain `project`, and the public, blueprint and fragment surfaces now take
  `serviceFrameTypeSchema` (the same values they accepted before). Migrations add the `projects`
  and `project_service_links` tables and `workspace_mounts.subject_kind` on D1 (`0114_projects.sql`)
  and Postgres.
  
  The workspace-delete re-home plan now keeps only subjects in the board's own account and mounted
  on it, so deleting a seeded board can no longer re-home another board's service that shares a
  frame id.
- Updated dependencies [fec22dc]
- Updated dependencies [20f9af0]
- Updated dependencies [6b25215]
- Updated dependencies [aa80dd3]
- Updated dependencies [fc07533]
  - @cat-factory/contracts@0.384.0

## 0.328.1

### Patch Changes

- ef28454: A failed load no longer looks like an empty or switched-off feature. Only the module-off 503 (the
  unreasoned `unavailable` envelope) now means "not enabled"; any other failure, an outage 503
  included, shows a new `LoadFailedState` with a retry in the consensus,
  requirements-review and brainstorm windows, the foundational-services, skill-library,
  observability, release-health and environment-handler surfaces, the account deployment settings,
  the observability incident tools, the board members roster (whose skeleton no longer stays up for good), the service spec window
  (which now reads the anchor diagnostics), the GitHub installation list and the repo tree browser.
  The add-task modal reports a failed documents, issues or fragments load, and the operator
  dashboard shows its failure through the same state and says when there is no active account
  instead of showing a blank body. The integrations hub keeps the observability row, with a failed
  badge, when its read fails.

## 0.328.0

### Minor Changes

- 86e1b94: Built-in pipelines accept approval checkpoints, and a producer with a companion can pause before the companion runs, after it, or both.
  
  - `PUT /workspaces/:ws/pipelines/:id/approvals` replaces a pipeline's `gates` and the approval half of each step's gate configuration. The request names the chain it was composed against (`agentKinds`) and is refused when the stored chain differs. It is accepted on built-ins, which still refuse every other structural edit. A workspace may add checkpoints to a built-in but not remove one its catalog definition ships and the row carries. The write is held to the checkpoint rules only, so a row breaking an unrelated structural rule still takes a checkpoint. The two refusals carry `details.reason` (`approvals_chain_stale`, `approvals_builtin_checkpoint_locked`, from contracts' `PIPELINE_APPROVALS_REFUSAL_REASONS`), which the SPA words in every locale.
  - A reseed keeps the checkpoints a workspace added, matched to the same step by kind and occurrence rather than by position. A checkpoint the new definition refuses, or whose step left the chain, is dropped and logged, and the pipeline health dialog names it. An approver policy the new definition refuses is dropped on its own, keeping the checkpoint on the default approvers.
  - The workspace snapshot gains `pipelineCatalogApprovals`, the checkpoints each catalog pipeline ships.
  - A human approval gate on a companion whose producer can be skipped (estimate-gated, or carrying a run condition) is now refused at save and at run start, as a gate on the skippable step itself already was. A stored custom pipeline with that shape, which only the API could produce, will be refused at its next start until the gate is moved.
  - The pipeline builder's checkpoint control on a producer with a companion offers four placements instead of a toggle that only ever gated the producer, and switching the companion off moves its checkpoint onto the producer. A built-in's library row opens an approval checkpoints dialog. Neither control offers a checkpoint the estimate or a run condition could skip past.

### Patch Changes

- Updated dependencies [86e1b94]
  - @cat-factory/contracts@0.383.0

## 0.327.2

### Patch Changes

- 525796a: Copy fixes across the SPA. Model, role, provider, severity, document kind, block type and report
  row ids now show as their labels, and the integrations hub names the connected source-control
  provider instead of always saying GitHub. Markdown in the backend misconfiguration screen, the
  local k3s hint, guided review rationales, preflight remediations and agent config descriptions
  renders as Markdown. Count copy has real plural forms in every locale. A few English strings built
  in code moved to the catalog, em-dashes are gone from the named SPA copy, and the fragments intro,
  the tour announcement and the checkpoint banner now say the right thing.

## 0.327.1

### Patch Changes

- ad0dcbf: Stop the pipeline and risk-policy pickers from jumping while the pointer moves over their options. The popover panel now has a fixed height, so hovering a row with a longer preview no longer resizes and repositions it.

## 0.327.0

### Minor Changes

- 71dd42a: A run whose personal subscription credential lapses now parks instead of failing.
  
  - When a step's dispatch cannot lease the run's personal-subscription activation (it expired, typically because a requirements review or another park ran past its 12h lifetime), the step parks on a credential wait (`PipelineStep.credentialWait`) and the run goes `blocked`. The run panel and the step detail show a notice whose button rides the cached personal password, or prompts for it, re-mints the activation through `POST /executions/:executionId/credential/resume`, and re-dispatches the same step.
  - The engine recognises the refused lease in one place, around every call that can dispatch a step, so it covers every path that advances a run. The approve, request-changes, resolve-decision and resolve-exceeded routes no longer re-mint the activation themselves, and the SPA no longer sends the personal password on those calls.
  - Public API: `credential_lapsed` joins the unanswerable-wait reasons a run's decision list reports (OpenAPI 1.93.0, SDKs regenerated). `credential_wait_not_parked` joins the conflict reasons.

### Patch Changes

- Updated dependencies [71dd42a]
  - @cat-factory/contracts@0.382.0

## 0.326.0

### Minor Changes

- 0883cfa: A requirements re-review is held to a bar: a new finding must be `high`, or follow up on an answer the previous round gave. The reviewer's user prompt lists that round's answers (each under a ref such as `A1`) and dismissals and asks for a `followsUp` citation (`requirement-review` prompt v8). The engine resolves each citation against the refs it handed out, drops what clears neither half, and records the count as `findingFloor.followUpSuppressed`. A kept follow-up carries the answered finding's title as `followsUpOn`, which the review window shows. Clarity and brainstorm re-reviews are unchanged.
  
  `incorporate` takes an optional `after`: `rereview` (the default, unchanged) or `proceed`, which folds the answers in and settles the review on the result with no reviewer pass, advancing the run. The review window replaces "Incorporate answers" with "Incorporate and re-review" and "Incorporate and proceed". The three `/api/v1` incorporate decisions accept the same field, `PublicRequirementsFindingFloor` gains `followUpSuppressed`, and `PublicReviewFinding` gains `followsUpOn`: the OpenAPI surface is 1.93.0, and the SDKs are regenerated.

### Patch Changes

- Updated dependencies [0883cfa]
  - @cat-factory/contracts@0.381.0

## 0.325.0

### Minor Changes

- 534264e: Review effort levels and a challenge queue for the PR deep review.
  
  - A review task takes an effort level (`low`, `medium`, `high`, `xhigh`, `max`; `high` by default) on `taskTypeFields.reviewEffort`. A risk policy carries `postImplementationReviewEffort` (default `high`) for the post-implementation reviewer. The level sets the findings cap, whether unconfirmed findings are reported, whether each finding gets a verification pass, and the pr-reviewer's slice fan-out. The default `high` now runs a verification pass, so a default review spends more than before.
  - Challenged findings queue: at most three investigators run at once, the rest read `queued`, and selection stays editable while they run. Resolve and dismiss wait for the queue to drain. Public API: `queued` joins the PR review finding challenge status (OpenAPI 1.92.0, SDKs regenerated).
  - Internal break: the step field `pendingChallenge` is replaced by `challengeJobs`. A challenge in flight on an existing run when this deploys is dropped: the review returns to awaiting selection with that finding still marked `investigating`, so it cannot be challenged again, while the rest of the review resolves normally.

### Patch Changes

- Updated dependencies [534264e]
  - @cat-factory/contracts@0.380.0

## 0.324.0

### Minor Changes

- 69f364e: A risk policy now sets how verbose a requirements review is. `requirementFindingFloor` is the lowest severity the reviewer raises (`high`, `medium` or `low`). It defaults to `medium`, so `low` findings are no longer raised on existing policies either. `requirementFloorProgression` (null by default) moves that floor with the task estimate. Below `mediumFrom` only `high` is raised, from `mediumFrom` `high` and `medium`, and from `lowFrom` everything, read against the highest of the estimate's complexity, risk and impact. With no estimate on the task, the fixed floor applies. The reviewer prompt names the floor (`requirement-review` prompt v7), the engine drops anything returned below it, and each pass records the floor, where it came from and how many findings it dropped on `RequirementReview.findingFloor`. The review window shows that record, and the risk-policy editor gains the controls.
  
  `reviewItemSeveritySchema` moves to the new `requirement-finding-floor` module of `@cat-factory/contracts` and is still exported from the package root. Migration: D1 `0112_requirement_finding_floor`, plus a Drizzle migration on Node, adds `requirement_finding_floor` and `requirement_floor_progression` to `merge_threshold_presets` and `account_risk_policies`, and `finding_floor` to `requirement_reviews`.
  
  A requirements decision read through `/api/v1` carries the same record as `findingFloor` (`PublicRequirementsFindingFloor`, null on a review recorded without one), so a headless caller can tell a filtered review from one that found little: the OpenAPI surface is 1.91.0, and the SDKs are regenerated.

### Patch Changes

- Updated dependencies [69f364e]
  - @cat-factory/contracts@0.379.0

## 0.323.0

### Minor Changes

- 7c1214e: A task's refined requirements can be written into the description of the tracker issue(s) it came from, replacing it; every tracker keeps the previous description in its history. The requirements review window has an "Update linked issues" button, and a new workspace writeback setting, `writebackRequirementsToDescription` (off by default), does the same automatically when a requirements review settles and the run moves on. The write is idempotent by content: an issue already holding the document is left alone and reported `already_current`. The last outcome per issue is recorded on the review (`issueWriteback`) and listed in the window, and counted on `writeback.requirements_description`. Jira receives ADF, now with nested lists, code blocks, quotes, emphasis and links, sized against Jira's 32,767-character field limit; that converter also improves the Jira tickets the platform files and every Jira comment it writes.
  
  New internal route `POST /workspaces/:workspaceId/blocks/:blockId/requirement-review/update-linked-issues`, two conflict reasons (`refined_requirements_unavailable`, `no_linked_issues`), a new `IssueWritebackProvider.writeRefinedRequirements` port method, an optional `TaskSourceWritebackAdapter.replaceDescription` (implemented for Jira, Linear, GitHub Issues and GitLab Issues) and an optional `replaceIssueBody` on the GitHub and VCS client ports. `RequirementReviewRepository` gains `recordIssueWriteback`.
  
  The tracker writeback's exactly-once marker for comments is now one generic table, `writeback_posts`, replacing `review_question_posts`: the migration (D1 `0111`, a Drizzle migration on Node) copies the parked-review question markers over and drops the old table, and `reviewQuestionPostRepository` becomes `writebackPostRepository` on `IssueWritebackService` and the persistence RPC. Its claim answers `claimed`, `posted` or `held` in one statement. The same migration adds `tracker_settings.writeback_requirements_to_description` and `requirement_reviews.issue_writeback`.

### Patch Changes

- Updated dependencies [7c1214e]
  - @cat-factory/contracts@0.378.0

## 0.322.0

### Minor Changes

- dbbcfd9: Images can be attached to a task as context, when creating it or later from the inspector (up to six per task). They are stored as `context` artifacts in the account's binary-artifact storage, at the workspace that homes the task (so a task under a shared service keeps one set whichever board attached them), kept for as long as the task exists, moved with it when it is dragged into a service homed elsewhere, and removed with it. The retention sweep reclaims any whose task no longer exists. Only a task takes images: an upload naming another block is refused with `task_image_block_not_task`.
  
  The agents that work on the task are shown them as real image input wherever their model path accepts images: an inline step attaches them to its model request, the requirements, clarity and brainstorm reviewers do the same, and a container step on an image-capable CLI gets them as files under `.cat-context/task-images/`. Where a step cannot carry an image (a text-only model, an undeclared model, a Pi or Codex container, the ambient text-only inline path, a consensus panel or a delegated executor) its prompt names the images and states why they were withheld.
  
  `GET /api/v1/runs/{runId}/artifacts` can now list a `context` artifact (task-scoped) beside screenshots, references and assets: the OpenAPI surface is 1.90.0. The executor image is 1.164.0, which parses the new `taskImages` job field and reports it on the capability handshake.

### Patch Changes

- Updated dependencies [dbbcfd9]
  - @cat-factory/contracts@0.377.0

## 0.321.8

### Patch Changes

- 67c2058: The account settings panels on the Team tab (model access policy, run credential policy, platform alerts, content storage) no longer save over an account config they do not have. A save replaces the whole account config, so a save after a failed load deleted every other account setting, and a save after the active account changed copied the previous account's settings over. The account settings store now records which account its view belongs to, clears the view when a load fails, sends one request for overlapping loads, and merges each panel's change through one `saveConfigPatch` that refuses when the view is not that account's. The model access policy and run credential policy panels hide their editor and show a notice while the settings are not loaded.
- 09ccd89: Contracts exports `AGENT_CONFIG_VALUE_MAX_LENGTH`, the stored limit of one agent config value. The add-task form and the task inspector now draw agent config fields with one shared component, and a text field stops at that limit.
- 86757f5: The pipeline builder's binary output picker no longer drops a step's formats, generation options and candidate comparison when another of its settings is edited. The draft store keeps every field of the selection and drops only empty values (`undefined`, `null`, a blank string or an empty list), and the save applies the same rule to a selection loaded for edit.
- 09ccd89: The bootstrap form goes back to "From a reference architecture" when the architecture list loads after the form opened, unless you chose From scratch yourself.
- 09ccd89: Detect from repo in the service test-infrastructure section now proposes a config and saves it only when you click Apply, instead of replacing the saved provisioning at once.
- 09ccd89: The document interview window's header badge says Failed on a failed run, not "Awaiting answers".
- 09ccd89: The environment wizard's exposed port field now says that detection does not read ports, so the 80 it starts at is a value to check.
- 31f32a1: A gate parameter's declared default now reaches the gate. The new contracts helper `effectiveGateConfigFields` fills every parameter a step leaves unanswered (absent, a blank string or an empty multi-select) with the default the gate declared, and every reader goes through it: pipeline save and run admission validate its result, the engine freezes it onto the gate state, and the pipeline builder renders it. The builder still stores only what the author chose, so a default the deployment changes later reaches existing pipelines.
  
  A `required` gate parameter with no value and no default is now refused at pipeline save and at run admission (start, retry and restart), also when the step carries no gate configuration at all. The refusal is a 422 with `details.reason: 'gate_config_fields_invalid'` and a `problems` list; the reason is exported as `GATE_CONFIG_REFUSAL_REASONS` and the SPA shows translated copy for it. The builder also shows a hint for such a step before save.
  
  Boot now refuses a descriptor field whose declared default breaks its own rules (for example a number outside `min`/`max`) with `<surface>_field_default_invalid`, because every door fills defaults in and such a default would refuse every creation for a value the caller never sent.
- 09ccd89: The guided review window keeps its "out of date" warning after a failed session refetch until the session itself loads again; a thread loading no longer clears it.
- 09ccd89: The task inspector shows Stop only while the run can still execute, not on a done or failed run.
- 09ccd89: Editing a saved Kubernetes environment connection no longer asks for the token again to save: a blank field keeps the saved token. Test connection still needs the token typed, and the field help says so.
- 09ccd89: The board, account, default provider and role menus mark the current item with a check again.
- e7e552f: The infrastructure attempts drawer for a run now shows its first load: the attempts, the error or the empty state. Before, it kept its placeholder rows until a later poll, and a finished run never updated. The drawer also keeps its rows when a background poll fires during that load, when a second drawer for the same run closes, and when its host switches it to another run.
- 09ccd89: Opening the risk policy picker focuses the chosen policy, so the preview shows that policy instead of the workspace default.
- 09ccd89: The task inspector's agent configuration shows a field for text and number options (for example the Ralph loop's validation command and iteration cap), not only a label.
- Updated dependencies [09ccd89]
- Updated dependencies [31f32a1]
  - @cat-factory/contracts@0.376.0

## 0.321.7

### Patch Changes

- be8825e: Seven selects no longer throw when they render or open. Each gave its "no value" row (inherit, not set, the default) the value `''`, which Reka's `SelectItem` and `ComboboxItem` refuse. The row now carries a non-empty sentinel from `utils/selectNone.ts`, and each select binds through `selectNoneModel`, which maps it back to the empty value, so what is stored and sent does not change. `DescribeWorkModal` and `ConsensusGroupsSection` move from their own sentinels to the shared one. A workspace metadata `select` field whose options include `''` or `__none__` is dropped and named in the console, like a malformed key. The task module picker's unused placeholder copy is removed. A new guard, `scripts/check-frontend-select-values.mjs`, refuses a select item with `value: ''`.

## 0.321.6

### Patch Changes

- dff3a0d: A disabled API key no longer marks its provider as configured in the SPA. A new member-readable route, `GET /workspaces/:ws/configured-providers`, serves the direct providers a run can reach, from the same resolution the model catalog and the run-start guard use, so it also counts account-scoped keys and leaves out a gateway with no base URL. The model providers hub and the OpenRouter panel read it, and show a turned-off key as "Key disabled" with a way back to the key list instead of a form to paste a second key.
- 563c56a: The focus view shows the Run pipeline menu for a task beside the dry-run badge or switch, where before the dry-run control replaced it. An initiative no longer gets the menu: it keeps only Run planning, like the inspector. The menu locks and names the reason the same way the inspector does (no run permission, or unmerged dependencies), and its trigger shows the dry-run mode. The assistant no longer opens an added service frame in the focus view; it selects it on the board.
- 72096e5: Failures shown inline in a panel now read the same as the failure toasts: a translated description
  first, with the server's own message and the request ID behind "Show details", and a "Copy
  details" button. This covers the sites listed in #2420: the settings connection tests, GitLab
  connect, the MCP authorize screen, the audit log and usage, the inspector detect buttons and context
  pickers, and the PR review, bug fishing, fork decision, follow-up, bug hunt, sandbox, platform
  observability, provisioning log and environment wizard stores. A few sibling surfaces still show
  raw text and follow separately.
- 89bf0f6: Show a failed load or action as an error toast instead of an unhandled rejection: the Kaizen screen and the run window's Kaizen section, Resume anyway on the spend banner, the merge track record beside the class rules, the repository search, and a refused judge choice. A failed Kaizen overview or merge track record now says it could not be loaded instead of showing empty history, a Kaizen 503 that carries an outage reason is reported rather than read as "not configured", and repeated search or Kaizen failures replace one toast instead of stacking new ones.
- 6220716: The MCP OAuth callback page now says why the backend refused a grant. It read the error from a field the API client does not set, so every refusal showed the same generic line. The page now renders the refusal through the shared inline `FailureMessage`: translated copy for the status class or reason, the backend's message behind "Show details", and "Copy details". Each reason the grant can be refused with has its own copy, and the page says to start the connection again where that helps.
- 48fcc3d: My setup now loads its rows when it opens, so the GitHub token, local runner and personal
  subscription badges show what you have connected. Before, the modal mounted already open and its
  load never ran, so each row showed only what another screen had loaded.
  
  A row for one of these per-user connections, in My setup, the Model providers hub and the
  Integrations hub, now says "Checking…" while its status loads and "Couldn't load" when the load
  fails (a server error, an outage or no connection), instead of "Not connected". A signed-out
  caller or a module the deployment has not configured still reads as nothing connected. The
  notification routing panel now treats an outage 503 as a failed load too, where before any 503
  read as "not configured".
- fa0ba67: The SPA no longer offers writes the backend refuses for the caller's role. In the follow-up window,
  the follow-up's Dismiss is off for a board viewer, like its siblings. The add-task form refuses a
  viewer whichever surface opened it, and the describe-work dialog turns More kinds and Attach context
  off for a viewer, with the read-only reason as the title. The account Team tab hides Invite, Revoke,
  and the email sender's Connect and Disconnect from anyone who is not an account admin, and titles
  the invitation list "Invitations" for them. The MCP consent screen offers only the boards where the
  person holds the permission an approval needs, and says so when there are none.
  
  `WORKSPACE_ROLE_PERMISSIONS` and `permissionsForRole` move from `@cat-factory/kernel` to
  `@cat-factory/contracts`, so the SPA reads a board's `viewerRole` with the same map the backend
  enforces. Kernel re-exports both, so its imports do not change. Contracts also adds
  `MCP_AUTHORIZATION_APPROVE_PERMISSION`, which the consent controller and the consent screen both
  read.
- 4766095: Draw the bars in the Reports spend trend and the Operator dashboard outcome trend (#2395). Both charts now share one column component: the minimum height applies once per column instead of to each segment, so columns stay to scale and in rank order; a segment with no value is not drawn; and the rounded corners follow whichever segment is at the top or bottom.
- Updated dependencies [dff3a0d]
- Updated dependencies [fa0ba67]
- Updated dependencies [6220716]
  - @cat-factory/contracts@0.375.0

## 0.321.5

### Patch Changes

- 454843c: A run that cannot start because of a setup gap now shows the fix button only to someone who can
  make the fix. This covers the bespoke toasts (no AI provider, no content storage, an incomplete
  service environment, no handler for the provision type, a failing deployment integration) and the
  mapped ones with a fix (no runner pool, no GitHub connection, a blocked or unsatisfiable model, an
  environment that cannot provision or connect). Everyone else gets the same toast, with one more
  sentence that names who can fix it: a board admin, an account admin or the deployment operator.
  This uses the same rule as the setup cards. The fix opens through the shared setup remedies, and
  every one of these toasts can be copied with its request id.

## 0.321.4

### Patch Changes

- bc3ff19: Fix the component story lane failing random files in CI. A `Loading` story's response now answers at
  once with a body that never ends, instead of never returning, so msw's service worker no longer
  holds an event open until Chromium stops it and fails every request it was passing on. The stories
  go back to msw 2.15, whose worker does not hold events open either (mswjs/msw#2801).

## 0.321.3

### Patch Changes

- 95b0338: Fix the component story lane failing random files in CI. A `Loading` story's response now answers at
  once with a body that never ends, instead of never returning, so msw's service worker no longer
  holds an event open until Chromium stops it and fails every request it was passing on. The stories
  go back to msw 2.15, whose worker does not hold events open either (mswjs/msw#2801).

## 0.321.2

### Patch Changes

- Updated dependencies [e9b24a1]
  - @cat-factory/contracts@0.374.0

## 0.321.1

### Patch Changes

- e318526: The command palette names the kind of each source it offers to connect or manage: "Connect Linear
  (documents)" and "Connect Linear (tracker)" instead of "Connect Linear" twice, and "Connect Figma
  (designs)" for a design source. Linear is both a document source and a task source, and the two are
  separate connections that open different dialogs.
  
  The palette keys `layout.commandBar.cmd.sourceConnect` and `sourceManage` are removed. A layer that
  overrides them must move its copy to the six new keys: `documentSourceConnect`,
  `documentSourceManage`, `designSourceConnect`, `designSourceManage`, `taskSourceConnect` and
  `taskSourceManage`. The old keys are no longer read, so an override left on them has no effect.

## 0.321.0

### Minor Changes

- 162a89b: A failed run shows one failure block per task view: a title, a one-line cause, one action, and a
  Details toggle. The cause line is translated SPA copy keyed by the failure's `kind` and `reason`,
  and it says if a retry will probably work. The action is Retry, the setting a refusal names
  (the same copy and fix as its toast: connect a repository host, configure AI, configure storage,
  set up the runner pool), or a new run of the failed run's pipeline when the run's saved state
  cannot be read; Retry is then inside Details. An environment failure leads with Retry and shows
  the environment setup beside it. A single-job run (a service bootstrap, an environment config
  repair) has its own cause lines where a kind means something different. The backend's message, its per-kind hint and the full output are inside Details only.
  The board card and the queue card show the title and the action only. The "Read a failure" tour
  follows the block's one action. The inspector no longer
  repeats the block in its header for a task or an initiative, the focus view now shows it under
  the run's summary, and the lists of earlier failures show the cause line with the rest behind
  Details.

## 0.320.1

### Patch Changes

- 3438f7f: Mobile-friendly layout fixes at 375px (initiative slice B): stop the desktop-first layouts
  that clip, collapse, or hide their content on a phone.
  
  Fulfils goal #1 of the mobile-friendly frontend initiative ("nothing broken at 375px") by
  restacking the fixed-column layouts that had no breakpoint. Every change follows an existing
  good-citizen pattern (P-1 restack / P-6 reflow); no new responsive system is introduced.
  
  - **BlockFocusView (B1).** The full-screen focus overlay used a hard `grid-cols-[1fr_300px]`
    with no breakpoint, so at 375px the main pipeline column collapsed toward zero width. It now
    restacks to a single scrolling column below `lg` (`grid-cols-1 … lg:grid-cols-[1fr_300px]`,
    with the container scrolling vertically on mobile and clamping to the docked two-column form
    on wide screens). The two panels scroll internally only from `lg` up, so on a phone they size
    to their content and the page scrolls as one column, and the header wraps instead of pushing
    the run and close buttons off screen.
  
  - **Non-collapsing `grid-cols-2` forms (B2).** Budget, workspace task-limit, risk-policy, and
    bootstrap-architecture forms hard-coded `grid-cols-2`, cramming two number inputs side by
    side at 375px. They now start single-column and opt into columns at a breakpoint
    (`grid-cols-1 sm:grid-cols-2`); the risk-policy 4-up grids collapse fully on phones while
    keeping their density on wide (`grid-cols-1 sm:grid-cols-2 lg:grid-cols-4`). The same input
    pairs in the Add Task modal (bug fields, doc fields, pipeline and merge policy), the
    environment wizard's review step and the GitHub open-PR form stack on a phone too.
  
  - **Kaizen table (B3).** The grading-history table was wrapped in `overflow-hidden`, clipping
    columns on narrow screens; it now uses `overflow-x-auto` like every other table so it scrolls
    horizontally instead.
  
  - **Side rails that hid instead of restacking (B4).** The Brainstorm window's action rail
    (which carries the primary proceed / incorporate / re-run controls) and the Test-report
    window's metadata rail were `hidden lg:flex`, making those actions and the outcome summary
    unreachable on a phone. Both now restack below the main column below `lg`. The Brainstorm
    rail is a bottom action bar copying the `RequirementsReviewWindow` reference (informational
    stats collapse, the actions stay), capped at half the viewport with its own scroll and hidden
    while the session offers no action. The Test-report window scrolls as one column below `lg`,
    the metadata following the report, so its tall metadata section cannot squeeze the report to
    zero height. The `AgentStepDetail` table-of-contents rail was verified redundant on mobile (a
    jump-nav duplicating headings already in the scrollable prose), so it stays hidden below `lg`;
    only its stray `md:` breakpoint is normalized to the `lg` cutoff.
  
  No user-facing copy added, so no i18n/locale changes.

## 0.320.0

### Minor Changes

- afe22b9: The run deep link (`?ws=…&block=…&run=…`) lands on the run instead of only selecting its task: the
  canvas switches from the queue if needed, the camera centres on the task's card at the zoom where a
  task's pipeline steps render, and with no `view` (or `view=run`, new) the task's focus view opens on
  its running pipeline. `view=outcome`, `observability` and `test-evidence` open those windows as
  before, now with the task brought into view too. The queue's "Show on board" takes the same path,
  so it zooms in on the task rather than only centring its service.

## 0.319.2

### Patch Changes

- 5c17395: Dependency refresh, direct and transitive (the lockfile is re-resolved from scratch), held to the
  24h `minimumReleaseAge` window.
  
  Majors, each taken because its whole peer group could move together:
  
  - **Vitest 5** (`vitest`, `@vitest/coverage-v8`, `@vitest/browser`, `@vitest/browser-playwright`
    at `5.0.5`), now that `@cloudflare/vitest-plugin@1.4.4`, `@storybook/addon-vitest`,
    `@nuxt/test-utils` and `vitest-browser-vue` all accept `^5`. The Worker suite turns Vitest 5's
    new default `fsModuleCache` off: the Workers pool inlines every warm module into one WebSocket
    reply, and this suite's graph (~80MB) exceeds workerd's message limit (`1009 Message is too
    large`).
  - **msw 3**, for the component stories. `onUnhandledRequest` became `onUnhandledFrame`, which
    also receives WebSocket frames, and the bundled `mockServiceWorker.js` is regenerated.
  - **happy-dom 21** for the SPA's unit tests.
  
  The Workers test pool moves to `@cloudflare/vitest-plugin@1.4.4`, which pins `wrangler@4.151.1`, so
  the Cloudflare stack moves with it: workerd `1.20261012.1`, miniflare `5.20261012.1-beta`,
  `@cloudflare/workers-types` `5.20261012.1` (the resolved workerd's date) and esbuild `0.28.2`
  (the version wrangler and the plugin now pin, so the scoped esbuild overrides follow).
  
  Also the Vercel AI SDK family as one set (`ai@7.0.142`, `@ai-sdk/anthropic@4.0.81`,
  `@ai-sdk/openai@4.0.95`, `@ai-sdk/openai-compatible@3.0.70`, `@ai-sdk/amazon-bedrock@5.0.117`,
  `@ai-sdk/provider@4.0.28`), the Vue family at `3.5.44`, `@nuxt/ui@4.12.0`, `pinia@4.1.0`,
  `storybook@10.6.2`, `undici@8.12.2`, `pg-boss@12.38.0`, `@aws-sdk/client-s3@3.1152.0`,
  `@hono/node-server@2.1.5`, `@playwright/test@1.64.1`, and the root toolchain (`turbo@2.11.8`,
  `oxlint@1.88.0`, `oxfmt@0.73.0`, `knip@6.41.0`).
  
  Held: the frontend stays on TypeScript 6 (TypeScript 7 ships no classic compiler API for
  `vue-tsc`); `@nuxt/fonts` stays on 0.14 because `@nuxt/ui@4.12.0` depends on `^0.14.0`; Drizzle
  stays on `1.0.0-rc.4`, still its `rc` tag; `nuxt@4.6.2` is inside the window.
- Updated dependencies [5c17395]
  - @cat-factory/contracts@0.373.1

## 0.319.1

### Patch Changes

- 76176b8: The package no longer ships component stories or their shared fixtures: `files` excludes
  `app/stories` and `app/**/*.stories.ts`, which the private `@cat-factory/storybook` package
  in `frontend/storybook` renders.

## 0.319.0

### Minor Changes

- 83f6b0c: A personal API key can follow its person's workspaces. Minted with `followsMemberships: true`
  (beside `actsAsSelf: true`, and no `workspaceIds`), it reaches every workspace that person can act
  in, resolved on each call: joining a workspace grants it on the next call and leaving takes it
  away, with nothing to re-mint. In each workspace its scope is lowered to what the person's role
  there allows (`read` for a viewer, `decide` for a member, `admin` for an admin), and on account-level
  routes it acts with `read`, so it can never do more over `/api/v1` than its person can in the app.
  That is also why anyone with `runs.execute` may mint one, list it and revoke it; an account admin
  manages anyone's.
  
  `followsMemberships` is new on a listed or minted key (whose `workspaceIds` is then `[]`), on
  `GET /api/v1/me` and on `GET /api/v1/directory/reach`, which answer the reach as of the call.
  OpenAPI 1.89.0. The API tokens window offers "My workspaces (follows my memberships)", the default
  for a personal token, and `?newApiKey` takes `reach=memberships`. New migrations: D1
  `0110_public_api_key_follows_memberships.sql`, Drizzle
  `20261016160143_public_api_key_follows_memberships`.

### Patch Changes

- Updated dependencies [83f6b0c]
  - @cat-factory/contracts@0.373.0

## 0.318.0

### Minor Changes

- edd42af: An integration can now send a person to mint their own API key. `?newApiKey=1` opens the API tokens
  window with the create form filled in from `label`, `scope` and `runsAsSelf=1` (the personal
  identity, where someone is signed in to bind it to), and `ws` pins the board. Nothing is minted
  until the person clicks create, and signing in first keeps the link.

## 0.317.2

### Patch Changes

- 5194075: An add-repository link (`?addRepo=<owner>/<name>`) now opens the add-service window with the
  repository selected. Two things lost it. Signing in from the link reloaded to a bare path, because
  the board consumed the link as the session landed and the reload read the URL after that: every
  sign-in form now reads where to return to before it signs in. And the window typed the repository
  into its picker before the picker mounted, which Nuxt UI's menu clears on mount: it is now typed in
  once the menu has mounted.

## 0.317.1

### Patch Changes

- Updated dependencies [f702a8e]
  - @cat-factory/contracts@0.372.0

## 0.317.0

### Minor Changes

- b3a13d3: An integration can now send a person to add a service for a repository. `GET /api/v1/deployment`
  (`client.deployment.get`) answers where the deployment serves its web app, to any `read` key with
  no workspace named. The app opens the add-service window with the repository searched for and
  selected from `?addRepo=<owner>/<name>`, with optional `provider` and `ws` to name the host and
  pin the board. Signing in first keeps the link.

### Patch Changes

- Updated dependencies [b3a13d3]
  - @cat-factory/contracts@0.371.0

## 0.316.0

### Minor Changes

- 6f574e9: API keys gain a `webhooks` scope between `read` and `write`: everything `read` can do, plus
  registering and removing push endpoints. The directory webhooks (`/api/v1/directory/webhooks`,
  still for a key reaching every workspace) and the notification webhooks
  (`/api/v1/notification-webhook[s]`) now need `webhooks` instead of `admin`, so a sync integration
  can follow changes with a key that cannot author or delete work. Every key that could manage
  webhooks before still can. OpenAPI 1.86.0.
  
  The API token form names each scope by its API name (`read`, `webhooks`, `write`, `decide`,
  `admin`), so the screen, the docs and the refusal messages agree. "Full access" is now "Admin".
  
  The token form always shows the Workspaces picker, in basic and advanced mode. It is disabled for
  anyone who is not an account admin, with a line saying so, because only an account admin may mint
  a key that reaches other workspaces.

### Patch Changes

- Updated dependencies [6f574e9]
  - @cat-factory/contracts@0.370.0

## 0.315.9

### Patch Changes

- 8749655: The API token scope picker now says what each level includes. Each label names the level it builds on (Write includes Read, Decide includes Write, Full access includes Decide), and the help text lists what every level adds, including Decide, which it previously left out: answering a run's human decisions, which a token also needs to start a pipeline that can stop for one. Updated in every locale.

## 0.315.8

### Patch Changes

- Updated dependencies [96e7e3d]
  - @cat-factory/contracts@0.369.0

## 0.315.7

### Patch Changes

- 85050fe: Render every full-bleed takeover inside one shared `TakeoverShell`, so focus stays inside an open takeover and Escape closes only the top overlay. The step reader, the model configuration takeover, the observability, reports, operator dashboard and Kaizen panels, and the artifact lightbox now use it. The safe-area guard also refuses a full-screen root class named outside its owning shell. Every Nuxt UI menu, select, popover and modal now holds a place on the shared overlay stack while it is open, so Escape in an open dropdown inside a takeover closes the dropdown, not the takeover. The block focus view no longer closes on the Escape that closes a window or takeover opened over it.

## 0.315.6

### Patch Changes

- f3e31b4: The model configuration opened from the pipeline builder now takes clicks. It shows once the builder has closed, and the builder comes back with its draft when the model configuration closes. Before, the builder stayed open under it and took every click.

## 0.315.5

### Patch Changes

- df137d3: Selecting a service frame no longer reads the GitHub repos, pull requests and issues twice. The inspector asks for the projection when the frame opens, and concurrent callers share one read. A connected workspace with no linked repos counts as loaded, so the inspector does not read it again on every open. The store records what the projection was loaded for (the workspace and its connection), so a failed load, a board reset, a disconnect and a reinstalled App each make the next request read again. One generation counter decides whether a read may land: an older read that finishes last, a read for a board you left, a read that finishes after a disconnect, and a read that started before a direct write (saving linked repos, opening or merging a pull request) no longer overwrite newer rows. The loading flag clears as soon as the projection is cleared. The add-service-from-repo, bootstrap and GitHub panel surfaces still re-read on open, and share a read that is already running. A failed read on frame open now shows the standard error toast.

## 0.315.4

### Patch Changes

- 9fd2cd4: Modals open at one of three named widths instead of a width picked per dialog.
  
  A new `AppModal` wraps `UModal` with a required `size` from `utils/overlaySize.ts`: `prompt` (448px)
  for confirmations, decisions and one- or two-field dialogs, `form` (576px) for forms, lists and
  hubs, and `wide` (672px) for card lists with an action beside each paragraph, tabbed forms and three
  pickers in a row. 46 modals move onto it. 13 keep their width, 31 move by one Tailwind step, and two
  short dialogs (review friction, AI preset mismatch) narrow from 576px to 448px. The nine workbench
  surfaces keep their own widths until #2359 decides their shell, each with a `workbench-width-ok:`
  comment. `scripts/check-frontend-geometry.mjs` refuses a raw `UModal` without that waiver, and an
  `AppModal` that names its own width utility or reads its classes from a variable. An `AppModal`
  bound `:fullscreen` drops its width while fullscreen.

## 0.315.3

### Patch Changes

- Updated dependencies [58b57cc]
  - @cat-factory/contracts@0.368.0

## 0.315.2

### Patch Changes

- Updated dependencies [918e977]
  - @cat-factory/contracts@0.367.0

## 0.315.1

### Patch Changes

- 4c0eac3: An inbox card that asks a person for something now carries its verb as the primary button ("Answer" for a parked decision, "Review", "Test", "Triage" and so on), and "Mark read" becomes a secondary button. Cards whose own action is already the verb (Merge, Retry run, Acknowledge) are unchanged. A parked agent question now opens the decision window from the inbox, where it can be answered, instead of the read-only step detail; an approval gate still opens the step to approve. Any verb whose window cannot open (its run is not loaded or not parked, as after a Ralph loop or a gate that gave up) says "Open", because it only opens the task. "Mark read" is an outline button beside the verb, so it no longer looks like "Dismiss". The inbox closes when a card opens something. Each type's verb and destination now sit in one route table (`utils/notificationRoutes.ts`), which the title link uses too.

## 0.315.0

### Minor Changes

- 04c1587: Public-API keys belong to an account and reach every workspace in it or a chosen list. A
  workspace-scoped `/api/v1` call names its workspace in the `x-cat-factory-workspace` header, which a
  key reaching one workspace may omit, so every existing key keeps working unchanged. `PublicApiKey`
  and `GET /api/v1/me` gain `workspaceIds`; both mint bodies accept it. Widening a key past the board
  it is minted from takes an account admin, and a key can never mint or revoke one reaching further
  than itself. The header is on the CORS allow-list, so a browser client can send it. The four SDK
  clients take a workspace option. OpenAPI 1.80.0.
  
  Storage break (internal): `public_api_keys.workspace_id` is replaced by `all_workspaces` plus the
  `public_api_key_workspaces` grant table (D1 `0108`, Drizzle `20261009143721` and `20261009143724`),
  backfilled from the old column. The account cap is 200 live keys, where it was 50 per workspace,
  and a key left with no workspace after its boards were deleted holds no slot.

### Patch Changes

- f1b6c9a: `/api/v1/directory/*`: an account's workspaces, users, account memberships, workspace memberships
  and linked repositories as keyset-paged snapshots, plus an ordered change feed whose changes carry
  each entity's current state (or `null` once it is gone), for an integration keeping its own copy in
  sync. A feed cursor older than the new `DIRECTORY_CHANGE_RETENTION_DAYS` (default 30) is refused
  with the new `cursor_expired` conflict reason. OpenAPI 1.81.0.
  
  Internal: the change-row mapping both facades share moves to kernel's `directoryChangeFromRow`.
  The slice 1 `DirectoryChangeRepository` port becomes `DirectoryRepository` and joins
  `CoreDependencies` as a required member, with its reads on the mothership allow-list.
- Updated dependencies [04c1587]
- Updated dependencies [f1b6c9a]
- Updated dependencies [20d4f01]
  - @cat-factory/contracts@0.366.0

## 0.314.0

### Minor Changes

- 66b7fed: Add "Describe new work" (Create → Describe new work, the palette, and the queue view's header): a one-sentence intake that files a feature or a bug from a sentence and a service. The title comes from the first sentence and is shown before submit; the full text is the description. The overrides sit behind one "Change how this runs" disclosure that names the defaults it would use: the pipeline in every tier, and the merge policy and model preset in the advanced tier only, as in the full form. Closing the dialog with typed text asks first. "Add and start" starts through the card's own Start, with the same started, sandboxed and no-pipeline messages. "More kinds" and "Attach context" carry the kind and the overrides into the full form along with the text. The review-debt dialog's "Go review" closes whichever form raised it. Every other kind of task, and context attachments, hand the text to the full "Add a task" form, prefilled. Both forms now share one review-debt friction builder.

## 0.313.0

### Minor Changes

- dc08534: Add a setup checklist (Configuration → Setup checklist, or the palette) for people who can change the workspace setup. It lists every prerequisite for "a task can run and merge" (model, source control, where agents run, test environments, screenshot storage) with its state and one action per row, composed from the probes the setup banners and startup dialogs already read. A row that needs attention says why (unreachable, a missing setting, a rejected or under-scoped token, a broken default preset, or a check that did not answer), and its action opens what the matching banner opens for that cause. A row follows the banners' rule for who may act on it: someone who cannot save the fix sees who can instead of a button. A probe that has not answered shows as checking, never as missing or done, and a failed probe offers "Try again". The banners and dialogs are unchanged. The GitHub store now records why the integration is unavailable (switched off, or the probe failed). The setup banners and the checklist open each fix through one shared map (`useSetupRemedies`), so a row and its banner cannot point at different screens. A token row says whose token it is, and a missing local token says to set `GITHUB_PAT`. A backend that does not report its infrastructure gets a row that says so instead of a spinner.

## 0.312.0

### Minor Changes

- 1f02937: Add a queue view beside the board (issue #2258). The queue lists every task across every service in the column that says what it needs (Needs you, In flight, Ready to merge), and each card carries the one action its state implies. The sidebar's new Views switcher, the palette and a `?view=queue` link move between the queue and the canvas. The SPA opens on the view each person used last; a person who has not chosen lands on the queue. The canvas's decision counter now opens the queue view instead of a dropdown, on every service, and the queue lists a decision or approval on an initiative or a frame too. The queue's Done list follows the workspace's Done-lane settings, as each frame's Done lane does. A click anywhere on a queue card opens the task, and on a wide screen the queue's columns make room for the inspector instead of sitting under it. Starting a tour moves to the canvas, which every tour walks, and the Board basics tour gains a step on the two views. A Board basics tour broken off before this change resumes one step early. The board card and the frame swimlanes share their action and classification code with the queue (`useTaskActions`, `useTaskLaneClassifier`), so a member without `runs.execute` now sees the board card's Start and Merge disabled with the reason, as Retry already was.

## 0.311.3

### Patch Changes

- d474fbe: Make the SPA's three feedback states look the same everywhere: toasts, loading and empty states.
  
  Every toast that is not a failed call now goes through `useActionToast()` (`success`, `info`,
  `warning`, `error`), beside the existing failure funnel. The tone decides the colour, the icon and
  the duration, so all success toasts render identically. Success and info toasts dismiss after the
  default; warning and error toasts stay until closed. Some toasts change tone as a result (an
  uncoloured "disconnected" or "attached" toast is now a green success).
  
  Loading uses the Nuxt UI `loading` prop where a component has one, `USkeleton` rows while an async
  panel or list waits on its first fetch, and the new `common/Spinner.vue` for a bare loading glyph.
  The spinner honours reduced motion. The skeleton fill is `bg-accented` app-wide, because the
  default `bg-elevated` disappears on the `bg-elevated` and `app-950` surfaces many windows paint.
  Empty lists and panels render `common/EmptyState.vue`, which now wraps Nuxt UI's `UEmpty`.
  
  `scripts/check-frontend-feedback.mjs` bans `toast.add(` outside the two toast composables and
  `animate-spin` outside the spinner.

## 0.311.2

### Patch Changes

- e091712: Modals and slideovers use Nuxt UI's default surfaces again: a `bg-default` panel over a `bg-elevated/75` overlay. The app had painted the panel `bg-app-950`, which in the default light theme is the same neutral-100 as the overlay, so the panel blended into the page behind it. The three hand-rolled backdrops (the mobile sidebar, the result window and the failed-chunk notice) follow the same rule.

## 0.311.1

### Patch Changes

- c8d3870: Upgrade `nuxt` to 4.6.1 or later so a cold `nuxt dev` pre-bundles the SPA's dependencies and the
  first page load no longer reloads. The layer's `nuxt` peer range is now `^4.5.2 <4.6.0 || ^4.6.1`,
  so a deployment locked to 4.6.0 gets a peer warning.
  
  Nuxt 4.6.0 broke Vite's dependency scan in any app that uses `@nuxtjs/i18n` (nuxt/nuxt#36473), so
  `nuxt dev` found every dependency while the page loaded and reloaded the page after each batch. The
  peer range only warns: the fix is the `nuxt` upgrade. A deployment that links the layer from a
  workspace, not from `node_modules`, must also add the layer's files as scan entries, because Nuxt
  adds them only for an installed layer. The in-repo frontend deployment
  (`deploy/frontend/nuxt.config.ts`) shows how.
- 1c7d921: Full-screen overlays keep clear of a phone's notch and home indicator, and dragging inside one no
  longer reloads the app.
  
  The result window shell now insets every window by the larger of 1rem and the device's safe-area
  inset on each side, and caps a centered window at the padded height, so a full-height window's
  header no longer sits under the notch. The step detail reader and the model configuration takeover
  pad by the inset alone. `html` and `body` set `overscroll-behavior-y: none`, so a vertical drag
  that reaches the viewport no longer triggers pull-to-refresh, which reloaded the app and dropped the
  open window. Inner scrollers still hand the scroll on to the scroller around them.
- b884a6d: The observability, reports, operator dashboard and Kaizen takeovers and the artifact lightbox pad
  by the device's safe-area inset and cap to the dynamic viewport, so their headers, close buttons
  and bottom edges no longer sit under a phone's notch, home indicator or browser chrome. On a phone,
  the observability and operator dashboard headers put their tabs on a second row, so the close
  button stays on screen. The sidebar drawer pads its top and inline-start insets, and the
  inspector's bottom sheet pads its side insets. A tap in the lightbox's inset strips no longer
  closes it.
  
  Every full-screen overlay now takes its root classes from `utils/safeArea.ts`
  (`FULL_BLEED_TAKEOVER_CLASS`, `WINDOWED_OVERLAY_CLASS`), which replace the exported
  `SAFE_AREA_INSET_CLASS` and `SAFE_AREA_GUTTER_CLASS`.

## 0.311.0

### Minor Changes

- 91dedb6: Setup advisories now go to the people who can act on them. The workspace snapshot carries
  `infraSetupOwners` beside `infraSetup`, naming who can close each gap: a board admin
  (`workspace_admin`), an account admin (`account_admin`) or the deployment operator (`operator`).
  Content storage falls to the operator when the deployment gives an account admin no backend to
  select (`AccountSettingsService.canSelectContentStorage`).
  
  In the SPA, the infra-setup and provider-config cards render only for a caller who can save the
  fix, and never on the designer surface. A caller who cannot act, but whose runs the gap stops (today,
  a missing or unreachable runner pool), gets one compact line instead: it names who can fix it, or
  tells an admin on the designer surface to switch role. A viewer gets nothing. The line honours the
  card's session and permanent dismissals. The default test-environment prompt is also kept off the
  designer surface, and the account-admin check now lives once in the accounts store
  (`isActiveAccountAdmin`).
  
  On the repository-host gate, a caller without `integrations.manage` reads that a board admin can
  connect the host, instead of "this deployment has nothing configured, ask an operator", and the
  gate offers the board switcher without the items that need the board page's dialogs. The AI setup
  dialog sends a member to the direct keys on their own
  "My keys" scope, where their save lands, instead of the workspace pool they cannot write. That
  default follows the active board's grant until the user picks a scope by hand.
  
  The new snapshot field is optional and internal: an older SPA ignores it, and this SPA falls back
  to "a board admin" when a backend does not send it.

### Patch Changes

- Updated dependencies [91dedb6]
  - @cat-factory/contracts@0.365.0

## 0.310.3

### Patch Changes

- 466ce7a: Bring the SPA's buttons in line with the variant policy, and guard "one solid per view".
  
  The three gate windows that offered a solid "send back" action beside a solid "approve" (the
  judge result, human testing, visual confirmation) now render send-back as `warning soft`, so the
  approve stays the one primary.
  
  Twenty labelled destructive actions move to `error soft`: the ones that disconnect, clear, delete,
  discard, reset or remove stored state, including the four confirm-gated Clear buttons on the
  deployment credentials, Discard on a guided-review draft and Destroy environment in human testing.
  The icon-only Delete pipeline button is now `error ghost`. Removing a row or chip from a form that
  is not saved yet stays neutral: it is not destructive.
  
  Twenty-six inline and chrome actions that rendered as primary-coloured ghost buttons (Edit,
  Resync, Refresh, show/hide toggles, file-tree rows) now render neutral, and two cancel buttons
  that rendered in the primary colour now render neutral like the rest.
  
  `scripts/check-frontend-variants.mjs` also refuses two solid buttons under one parent element. A
  `v-if` chain and a `v-for` list count as one button, a renderless component (`UTooltip`,
  `UPopover`, `ClientOnly`, a plain `<template>`) adds no element, and a slot `<template #name>` is
  its own region, so a file holding several forms that each end in a Save still passes.

## 0.310.2

### Patch Changes

- 27a8afd: Delete the SPA's button and badge props that restate Nuxt UI's defaults, and guard against them.
  
  246 `color="primary"`, `variant="solid"` and `size="md"` props on `UButton`, `IconButton` and `UBadge`
  restated Nuxt UI's own default. The defaults are now stated once in `app.config.ts`, where
  `scripts/check-frontend-variants.mjs` (CI) reads them to refuse a value that repeats them.
  
  Nothing changes on screen with the built-in themes (Cat Factory and Mono), which set no button
  defaults. An imported theme whose `style.defaults` sets a button size, variant or colour now reaches
  the controls that used to pin Nuxt UI's value: for example, with `size: 'lg'` the buttons and badges
  that said `size="md"` grow with the rest. That is the intent: a restated default was a value the
  theme could not change.
  
  The defaults stay Nuxt UI's on purpose. A theme document's `style.defaults` replaces the default for
  every control that does not state the prop, so the unstyled group is the one a theme restyles. Keeping
  the primary actions unstyled means a theme with a larger size or a different button variant restyles
  the actions, not every toolbar and icon button. The variant policy (one solid primary per view, the
  secondary, destructive, chrome and size rules) is written down in `frontend/app/README.md`.

## 0.310.1

### Patch Changes

- Updated dependencies [5ec1794]
  - @cat-factory/contracts@0.364.0

## 0.310.0

### Minor Changes

- 5dbc11b: Render every SPA control as its Nuxt UI component instead of a raw HTML element.
  
  Every raw `<button>`, `<input>`, `<select>`, `<textarea>`, hand-built `<table>`, `<details>`,
  `<form>`, `<a href>` and `<datalist>` in the layer, each with its own border, background, hover and
  focus recipe, moves onto `UButton`, `UInput` /
  `UInputNumber` / `UCheckbox` / `URadioGroup` / `USlider` / `UFileUpload`, `USelect`, `UTextarea`,
  `UTable`, `UCollapsible`, `UForm`, `ULink` and `UInputMenu`, so each now follows the theme, the
  focus ring, the disabled state and the size scale.
  
  Four changes go beyond a swap and are visible:
  
  The four hand-built segmented switchers (the observability views, the reports window and
  dimension rows, the operator window row) become `UTabs`, which adds arrow-key navigation and the
  tab ARIA they had none of.
  
  The fork-decision cards were one choice rendered as N independent radios; they become a single
  `URadioGroup variant="card"`, the custom-approach entry included, so the single-selection rule and
  keyboard navigation come from the primitive.
  
  `ImageCompare` hand-rolled a drop zone, a hidden shared file input and its own drag state.
  `UFileUpload` owns all three. The PNG/JPEG guard stays in the component, because `accept` filters
  the picker and a dropped file arrives regardless.
  
  `IconButton` and `CopyButton` wrap their button in a `UTooltip` and keep `aria-label` on the
  button. A `title` never fires on touch, is unstyled and waits about a second, so every icon-only
  button's hint now appears as a themed tooltip, and every icon-only button has an accessible name.
  The tooltip trigger is a wrapper around the button, so it still opens on a disabled one, and
  `class` on `IconButton` lands on that wrapper, the box its parent lays out. A labelled button
  keeps a `title` as a hover hint beside its own name.
  
  A Nuxt UI slot often sets more than the property a site overrides: `UButton`'s padding, text size
  and hover background, `UTable`'s cell padding, colour and `whitespace-nowrap`, `ULink`'s colour.
  Each converted site states the whole box it had, so where the old markup inherited a value the new
  one restates it.
  
  `scripts/check-frontend-primitives.mjs` holds the count at zero, including a raw element rendered
  through `as="button"`, an `:is` binding or `h()`, and an icon-only `UButton` named only by
  `title`. It has no allow-list: the two cases expected to need one (a Vue Flow gesture handle, a
  full-bleed media tile) both converted.

## 0.309.0

### Minor Changes

- 084fb66: Size SPA text through named type steps instead of pixel literals.
  
  The app declares two steps below Tailwind's `text-xs` in `app/assets/css/type.css`, `text-2xs`
  (0.6875rem) and `text-3xs` (0.625rem), and every `text-[Npx]` literal in the layer moves onto a named
  step. All steps are rem, so a theme document's `fontSize` now scales the app's own text the way it
  already scaled Nuxt UI's components. The 11px and 10px sites are exact on the two new steps and
  render unchanged. The four sizes with no step of their own move by a pixel (9px up to 10px, 12px and
  12.5px to 12px, 13px up to 14px). Those four also take the LINE HEIGHT that `text-xs` and `text-sm`
  pair with their size, where the literal paired none, so a 12px block with no `leading-*` tightens
  from 18px lines to 16px.
  
  `common/SectionLabel.vue` becomes the one section eyebrow, replacing six hand-written recipes. The
  recipe is visible wherever a label was not already on it: labels at 9px or 10px grow to 11px, labels
  at `text-xs` or `text-sm` shrink to 11px, labels with no weight gain `font-semibold`, and labels on
  `text-dimmed` render one step darker on `text-muted`.
  
  The colour is a deliberate departure from the most common value. At 11px `text-dimmed` measures
  2.63:1 against a light surface, under WCAG AA's 4.5:1 and under the 3:1 large-text floor;
  `text-muted` is 4.76:1. The SPA's wider use of `text-dimmed` outside this component is unchanged.
  
  `scripts/check-frontend-type-scale.mjs` keeps font-size literals from returning: utilities, CSS
  declarations including the `font:` shorthand, and JS style properties.

### Patch Changes

- 084fb66: Make every corner radius in the SPA follow the theme.
  
  Nuxt UI rebuilds seven of Tailwind's radius steps on top of `--ui-radius`, so `rounded-xs` through
  `rounded-3xl` already tracked a theme document's `radius`. Two spellings sat outside that scale:
  bare `rounded` (and its side and corner forms), which resolves through Tailwind's `--radius`, and
  `rounded-4xl`, which keeps Tailwind's own 2rem. `main.css` now binds both onto `--ui-radius`, so
  every `rounded-*` utility in the SPA follows the theme with no per-site change. Both are declared
  `@theme default` upstream, so the app's own `@theme inline` block wins, and `inline` is what makes
  the utility compile to `var(--ui-radius)` rather than to a value frozen at build time.
  
  Nothing moves on the default `Cat Factory` theme: `--ui-radius` is the same 0.25rem the bare alias
  was inlined as, and 8x it is the 2rem `--radius-4xl` already held. On a theme with a different
  radius the boxes now move with the buttons and cards around them. On the built-in `Mono`
  (`radius: 0.5`) the affected boxes go from 4px to 8px, where before the theme rounded the Nuxt UI
  components and left the app's own boxes behind. Every preset the Nuxt UI theme editor ships carries
  a non-default radius, from 0 to 0.75rem, so an imported theme hit this too.
  
  The raw `border-radius` declarations in the reader-prose styles move onto `var(--ui-radius)`, which
  the `--radius-*` scale cannot be used for: Tailwind emits those variables only where the compiled
  stylesheet graph references them, so one is correct until the last other reference is deleted.
  
  `radius` is now stated on the `Cat Factory` document. It equals the default and writes no CSS,
  which is the point: the number has one visible home.
  
  `scripts/check-frontend-radius.mjs` keeps out what the rebind cannot reach: an arbitrary value
  (`rounded-[10px]`, `rounded-(--x)`) and a raw `border-radius` literal.

## 0.308.0

### Minor Changes

- e3c4b3c: A new built-in `resolve-conflicts` task type points the conflict resolver at an existing open pull request the platform did not open (surface version 1.79.0). The task names it with `fields.prNumber` or `fields.prUrl`, and creation records it as the block's own `pullRequest`, refusing one the run could not push onto with a `422` and an `attached_pr_*` reason: not found, another repository, closed or merged, from a fork, targeting a branch other than the repository's base, or unreadable. When the repository provider fails to answer, creation is refused with a retryable `503` and reason `attached_pr_provider_unreachable` instead of a `500`.
  
  The task is pinned to the new `pl_resolve_conflicts` pipeline, the `conflicts` gate alone, under a new `maintenance` pipeline purpose that only this task type is offered. It parks nowhere, so a `write` key starts it with an empty body. A clean pull request finishes `done` with nothing pushed; one the resolver cannot clear fails the run with a message saying the conflicts could not be resolved automatically and carrying the resolver's last account. A run of a task that attached its pull request finishes `done` without a confirm-and-merge card, and the pre-dispatch input gate does not judge its description. Run admission refuses a pipeline with a merge step for such a task, and a fields patch cannot move its attachment to another pull request while its run is working.
  
  `OpenedPullRequest` gains an optional `crossRepository`, filled by the GitHub and GitLab clients, and `AgentRunContext.block` gains `taskType`, which the container executor reads to skip creating the per-task work branch for an attached pull request. The conflicts gate's give-up message now includes the last resolver attempt's summary.

### Patch Changes

- Updated dependencies [e3c4b3c]
  - @cat-factory/contracts@0.363.0

## 0.307.1

### Patch Changes

- ffe4356: Dependency refresh, direct and transitive, held to the 24h `minimumReleaseAge` window.
  
  The Worker test pool moves from `@cloudflare/vitest-pool-workers@0.22.0` to its renamed successor
  `@cloudflare/vitest-plugin@1.3.7`. The old package is deprecated and receives no further releases;
  the new one exports the same `cloudflareTest`, `readD1Migrations` and `/types` entry, so only the
  import specifiers change. It pins `wrangler@4.148.0`, so the Cloudflare stack moves with it:
  wrangler `4.124.0` to `4.148.0`, workerd `1.20260815.1` to `1.20261006.1`, miniflare to
  `5.20261006.0-alpha`, and `@cloudflare/workers-types` to `5.20261006.1`, the resolved workerd's
  date. esbuild stays on `0.28.1`, which wrangler still pins.
  
  The Vercel AI SDK family moves as one set (`ai@7.0.131`, `@ai-sdk/anthropic@4.0.75`,
  `@ai-sdk/openai@4.0.87`, `@ai-sdk/openai-compatible@3.0.65`, `@ai-sdk/amazon-bedrock@5.0.109`,
  `@ai-sdk/provider@4.0.24`), still one `@ai-sdk/provider` identity across every caller. Also
  `nuxt@4.6.0` with `vue-router@5.4.0`, `@nuxt/ui@4.11.3`, `hono@4.13.13`,
  `@modelcontextprotocol/sdk@1.32.1`, the OpenTelemetry SDK `2.12.0` / `0.223.0`, `pg-boss@12.37.0`,
  `pino@10.4.0`, `@aws-sdk/client-s3@3.1147.0`, `@playwright/test@1.64.0`, and the root toolchain
  (`turbo@2.11.7`, `oxlint@1.87.0`, `oxfmt@0.72.0`, `knip@6.40.0`).
  
  Held: vitest and `@vitest/coverage-v8` stay on 4, because the plugin release inside the window
  peer-requires vitest `^4.1.0`. msw stays on 2 for the same reason: vitest 4's mocker peers
  `msw@^2`. The frontend stays on TypeScript 6, since TypeScript 7 ships no classic compiler API for
  `vue-tsc`.

## 0.307.0

### Minor Changes

- 97175f8: Guided review questions asked with `depth: "deep"` are answered from a read-only checkout of the repository (surface version 1.78.0). A new `guided-review-investigator` container-explore kind runs per question, with its own preset model; `ContainerGuidedReviewInvestigator` dispatches it standalone, the way the environment dry run's prober is dispatched, and files its spend through the same accounting a pipeline step uses. The job clones the target branch with full history, fetches the PR head and checks out the reviewed commit.
  
  A deep answer is driven as a state machine on its message: claim, dispatch, record the dispatch, poll. `GuidedReviewService.runJob` now returns `GuidedReviewJobProgress`, and the Workflow, pg-boss and local `node:sqlite` drivers loop on it within `GUIDED_REVIEW_MAX_PASSES`. Each poll refreshes the claim, so the stale scan never mistakes a live investigation for a dead one; a container still working after 45 minutes is stopped and its question reported failed. `GuidedReviewRepository` gains `recordInvestigation`, `getInvestigation` and `heartbeatMessage` (migration 0106 and its Drizzle mirror).
  
  The two standalone container flows now share one dispatch builder per facade. The single-kind model resolver accepts a job with no board frame, which resolves on the workspace's default preset. The local guided-review queue now wakes at its earliest due job, so a re-queued job can no longer wait for the periodic sweep when a timer fires early. The review window gains a "Deep dive" switch.

### Patch Changes

- Updated dependencies [97175f8]
  - @cat-factory/contracts@0.362.0

## 0.306.0

### Minor Changes

- 0966666: Guided PR review drafts can be edited and posted (surface version 1.77.0). An edit names the `rev` it was made against and is refused `409 draft_conflict` from a stale one; moving a draft is checked against the diff and refused `422 draft_anchor_outside_diff` outside it. Posting publishes the chosen drafts on the pull request as plain review comments under the caller's credential scope, with comment bodies scrubbed of secrets and passed through the host-markdown boundary. Each draft is claimed before the host call and settled with the host's own per-comment answer, so a retried post never publishes a comment twice and a partial post is reported per draft. A post after the pull request moved past the reviewed commit is refused `409 session_stale`.
  
  The optional summary comment posts only alongside a draft the call claimed, so an identical retry after a complete post publishes nothing. Contracts export `isPostableDraft` and `GUIDED_REVIEW_POST_LEASE_MS`, the rule the server claims by and the review window selects by, so a `posting` draft whose poster died is offered for posting again once its lease ends. `ConflictError` gains `draft_conflict` and `session_stale`, translated in every locale. The four SDKs and the MCP server gain `editDraft` and `postDrafts`.

### Patch Changes

- Updated dependencies [a3a10b8]
- Updated dependencies [0966666]
  - @cat-factory/contracts@0.361.0

## 0.305.0

### Minor Changes

- 8766c3f: The SPA gains the guided PR review window. It opens from the sidebar and command palette ("Explore a pull request"), where a linked repository and one of its pull requests are picked, or from a `review` task's inspector on the PR that task targets. The window shows the PR's overview (summary, intent, meaningful changes, consequences, risks, areas worth reviewing) with suggested questions as chips, beside tabbed exploration threads. Each thread waits on its own answer only, so other tabs stay usable, and each can ask for review comment drafts, which are listed read-only with every refused proposal and its reason. A failed overview or answer shows its translated reason, with the raw cause behind a disclosure, and the overview flags a pull request that has moved past the reviewed commit. All copy is translated in every locale.

### Patch Changes

- Updated dependencies [8766c3f]
  - @cat-factory/contracts@0.360.0

## 0.304.0

### Minor Changes

- 0ea28b8: Guided PR review is reachable from the SPA. `/workspaces/:workspaceId/guided-reviews` opens, lists, reads, refreshes and deletes sessions, and its `threads` sub-routes open threads, ask questions and request comment drafts. Writes return at once; the overview and each answer arrive through a new `guidedReview` workspace event, which carries ids only so a member who is not viewing a review learns nothing more than that it moved. The routes are member tier and only a session's creator may change it.
  
  `ExecutionEventPublisher` gains `guidedReviewChanged`, implemented on the Durable Object, Node and fan-out publishers. Thread routes are addressed under their session, and a thread of another session is answered as absent. The SPA gains the API client and a `guidedReview` store that follows the event. A conformance assertion checks every facade wires the module.

### Patch Changes

- 0ea28b8: Guided PR review gets its engine. `GuidedReviewService` opens a session for a linked repository's pull request, generates a structured overview of it, answers questions in independent threads and turns a thread's conclusions into comment drafts. Each of those is background work: the request persists a pending row and returns, and a `GuidedReviewRunner` drives it (a Cloudflare Workflow, a pg-boss queue on Node and standard local, a `node:sqlite` queue on a mothership-mode node), with a sweeper re-waking work whose claim lapsed.
  
  Answers come from an inline model with read tools over the PR pinned to the reviewed commit (`list_changed_files`, `read_diff`, `read_file` on either side, `list_directory`), under a per-job read budget, with file contents scrubbed of secrets. Drafts are kept only where the host could place them (a line inside a diff hunk on that side), and every refused proposal is recorded in the message's `draftReport`. A failure is settled with a reason from a closed vocabulary, which gains `head_moved`: once the PR moves past the reviewed commit, its changed files no longer describe that commit, so the job fails until the session is refreshed.
  
  `ConflictError` gains the `thread_busy` reason, translated in every locale. `fenceVerbatim` is extracted into `@cat-factory/agents`' shared prompt helpers. No routes expose the service yet; they land in the next slice.
- Updated dependencies [0ea28b8]
- Updated dependencies [0ea28b8]
- Updated dependencies [0ea28b8]
- Updated dependencies [0ea28b8]
  - @cat-factory/contracts@0.359.0

## 0.303.4

### Patch Changes

- Updated dependencies [075ff13]
  - @cat-factory/contracts@0.358.0

## 0.303.3

### Patch Changes

- Updated dependencies [57d9db3]
  - @cat-factory/contracts@0.357.0

## 0.303.2

### Patch Changes

- e84b0d5: Add GPT-6.1 Sol and Claude Sonnet 5.5 to the model catalog and the price table, and name the GLM-5.2 gateway cache rate that had fallen below its route.
  
  New catalog entries, each declared only on routes verified to serve that exact model:
  
  - `gpt-6.1-sol` (GPT-6.1 Sol, 2026-09-29): Codex subscription and OpenRouter (`openai/gpt-6.1-sol`), two-band like every OpenAI row at $2 / $10 short and $4 / $15 long per 1M. Codex resolves the slug only from 0.159.0 onward. OpenRouter's `-pro` slug gets no entry: same model, same price, only a reasoning mode.
  - `claude-sonnet-5-5` (Claude Sonnet 5.5, 2026-09-28): Claude Code subscription, AWS Bedrock (`anthropic.claude-sonnet-5-5`) and OpenRouter (`anthropic/claude-sonnet-5.5`), $2 / $10 per 1M like Sonnet 5.
  
  The existing `gpt-6-sol` and `claude-sonnet` entries keep their ids and models, so a block pinned to GPT-6 Sol or Sonnet 5 runs what it ran before.
  
  Price correction, in the safe direction: `openrouter:z-ai/glm-5.2` names its cache read again (0.21 EUR/1M), because the gateway's cached rate moved back above the 0.1x floor its input rate derives.
  
  The SPA's "Enable recommended" OpenRouter set gains GPT-6.1 Sol and Sonnet 5.5.
- e84b0d5: Tool servers (MCP) now run on the Pi harness. `MCP_HARNESS_TRANSPORTS.pi` is `['stdio', 'http']`,
  so a declared server no longer drops as `harness_unsupported` on a Pi run: it is wired into Pi's own
  MCP client through the `mcp.json` the runner image (1.162.0 onward) writes. On Pi an `allowedTools`
  list is enforced rather than advisory.
  
  **Behaviour change for a deployment whose runner pool pins an older image.** Every earlier image
  reported the `mcpServers` capability (for the subscription CLIs) while dropping a Pi run's servers,
  so the handshake could not tell a Pi dispatch it was about to run blind. A Pi dispatch carrying tool
  servers now requires the new `piMcpServers` body capability, and an image that reports a list
  without it REFUSES the run at dispatch, naming the runner image as the fix. Unlike the older
  capabilities, an image (or a runner pool control plane) that reports NO list is refused for it too
  rather than treated as unknown: every such image predates Pi's MCP client, so that run would be
  blind for certain. Move the pool to `cat-factory-executor:1.162.0`, or narrow the affected servers'
  `harnesses` to `claude-code` / `codex` until you do. `HarnessBodyCapability` gains the
  `piMcpServers` member, and `HARNESS_BODY_CAPABILITY_FIELDS` names the body field each member is
  carried in. A body whose `harness` is absent or unrecognised is treated as Pi, as the harness's own
  parser runs it.
  
  Boot validation no longer warns that a server narrowed to `['pi']` can never apply. The step
  detail's `harness_unsupported` copy names every cause a persisted step can carry, in every locale:
  a `harnesses` list that excludes the CLI, an ambient Codex login, and a Pi step recorded before Pi
  could serve tool servers, which only needs a rerun on a current image.

## 0.303.1

### Patch Changes

- c046707: Add the models released since the last catalog sweep, and correct the price rows that had fallen below their route.
  
  New catalog entries, each declared only on routes verified to serve that exact model:
  
  - `claude-opus-5-5` (Claude Opus 5.5, 2026-09-22): Claude Code subscription, AWS Bedrock (`anthropic.claude-opus-5-5`) and OpenRouter (`anthropic/claude-opus-5.5`), $4 / $20 per 1M.
  - `gpt-6-sol` and `gpt-6-luna` (2026-09-22): Codex subscription and OpenRouter, two-band like every OpenAI row. Codex resolves both slugs only from 0.156.1 onward.
  - `grok-4.7` (2026-09-21): direct xAI and OpenRouter, billed exactly as Grok 4.6.
  - `glm-5.3-flashx`, `glm-5.3-prime` and `qwen3.8-max-prime`: faster serving tiers of models already in the catalog, at roughly twice the price, through OpenRouter. Each is its own entry so the speed-for-price trade is made per block.
  
  The existing entries keep their ids and models, so a block pinned to Opus 5, Grok 4.6 or GLM-5.3 runs what it ran before.
  
  Price corrections, all in the safe direction: `openrouter:openai/gpt-oss-120b` had fallen to a quarter of the gateway's listed rate and now names its cache read; `openrouter:z-ai/glm-5.3-flash` names the gateway's higher cache rate; the Workers AI gpt-oss-120b input and Llama 4 Scout output round up to Cloudflare's list instead of just under it.
  
  The SPA's "Enable recommended" OpenRouter set gains Opus 5.5, GPT-6 Sol and Grok 4.7.
- c046707: Dependency refresh, direct and transitive, held to the 24h `minimumReleaseAge` window.
  
  One major moves with it: `layered-loader` goes `16.1.1` to `17.0.0`, whose only change is that
  `getMany` now includes `null` in its return type. Nothing here calls `getMany`, so the caching layer
  takes it with no source change.
  
  The Vercel AI SDK family moves as one set (`ai@7.0.111` with `@ai-sdk/anthropic@4.0.60`,
  `@ai-sdk/openai@4.0.72`, `@ai-sdk/amazon-bedrock@5.0.91`), staying inside the majors
  `workers-ai-provider@4` pairs with. Every member resolves the same `@ai-sdk/provider@4.0.17` and
  `@ai-sdk/provider-utils@5.0.45`, so the provider interface stays a single identity across the proxy
  and the inline callers. Also `@aws-sdk/client-s3@3.1138.0`, `pg-boss@12.33.6`, `undici@8.11.0`,
  `@nuxt/ui@4.11.2`, `turbo@2.11.3`, `oxlint@1.85.0` and `oxfmt@0.70.0`.
  
  Every hold was re-verified at HEAD rather than assumed, and all of them still bind.
  `@cloudflare/vitest-pool-workers@0.22.0` is still its newest release, peer-requires vitest `^4.1.0`
  and pins `wrangler@4.124.0` exactly, so vitest and `@vitest/coverage-v8` stay on 4 and wrangler,
  workerd, miniflare and `@cloudflare/workers-types` stay where they are. The frontend stays on
  TypeScript 6: TypeScript 7 ships no compiler API for `vue-tsc` to load. Drizzle stays on
  `1.0.0-rc.4`, the newest non-snapshot release of its line, and the Vue family pins (`vue@3.5.43`,
  `vue-router@5.3.1`, `esbuild@0.28.1`, `@modular-frontend/core@0.6.0`) are already what their
  consumers need.

## 0.303.0

### Minor Changes

- bc073ab: Delegated executors: a pipeline step can now run in a system the deployment already operates (its own GitHub-Actions loop, job runner or PR bot) while cat-factory keeps the intake, the standards, the CI gate, the merge policy and the notifications around it.
  
  A deployment registers a `DelegatedExecutorDefinition` on the new app-owned `DelegatedExecutorRegistry` and points an agent kind at it with `agent: { surface: 'delegated', executor }`. The executor is handed the same brief the container harness composes, so a workspace's prompt overrides and agreed standards reach both identically; its credentials resolve per call through the existing `ToolSecretResolver` port and never touch the brief.
  
  Each definition declares who creates the work branch its dispatches name. `workBranch: 'platform-creates'` has the engine create it at the base head just before `start`, idempotently, which is what an external CI runner needs: `actions/checkout` on a branch that is not there fails the job before any of the work begins, and a runner that quietly substitutes a branch of its own publishes to a ref the platform never recorded. `workBranch: 'executor-creates'` writes nothing, so a run whose external work never landed leaves no empty ref behind. Either way the branch is the one the rest of the run uses: a task's own apriori working branch when it declared one (probed, never created, exactly as the container dispatch treats it), else `cat-factory/<blockId>`.
  
  Two things the platform states rather than guesses. A delegated step's model calls never reach this deployment's proxy, so the step card says "usage not reported by <executor>" and the run rollups carry `llm.reporting.delegatedStepsWithoutUsage` instead of rendering a zero. And a run stopped while external work is still running records whether it actually stopped: an executor that declares no `cancel` leaves its run alive, and the record says so.
  
  Ships with `@cat-factory/delegation-github-actions` (a `DelegatedExecutor` over Actions: correlation by run name, since `workflow_dispatch` returns no run id) and a runnable example under `backend/internal/example-delegated-executor`. Its `workflow` is a location or a function of the dispatch, so one registration can dispatch against every repository a deployment onboards; the resolver sees only facts a brief and a handle both carry, because `poll` and `cancel` run hours later holding just the handle.
  
  A failure the executor calls `retryable` (a cancelled run, a runner-pool restart, a rate limit) buys one fresh dispatch on an engine-set budget, and everything else is terminal. Registered executors reach their own systems through a fetch the platform has already guarded: the deployment's outbound-URL policy on the first URL and on every redirect hop (the same guard the notification webhook sender uses), a deadline so a hung endpoint cannot hold a poll open indefinitely, and a running byte cap on what one response may return.
  
  Two declaration-time refusals, because neither has a reading under which it does something. A definition whose credentials resolve to the same injection name is refused at registration: the bag an executor is handed is keyed by the name it reads, so one name can carry only one value. And a delegated kind naming an executor this process does not register is refused by name at dispatch rather than falling through to the container harness, which is the mothership-mode case where nothing boot-validates the kinds a node resolves.
  
  Public API 1.75.0, both additive: `AgentFailureKind` gains `delegated_failed`, so an external system's verdict is classified as its own thing rather than as a container that was shut down, and the `llm` totals on the two debug run surfaces gain `reporting`, saying how many of a run's steps ran on an executor that files no usage.
  
  Internals: `AgentSurface` gains `delegated`, `AsyncAgentExecutor.reclaimRun` may return a `RunReclaimReport`, `AgentJobHandle` and `DelegationHandle` carry the run's block (so a poll and a cancel resolve credentials in the scope the dispatch used), and `PipelineStep` gains `delegated` plus `delegatedRetries`. Five new `error.details.reason` values, all additive: `delegated_executor_unwired` (409), `delegated_step_async_only` (409), `delegated_claim_missing` (409), `delegated_executor_failed` (503) and `delegated_work_branch_unprepared` (503, the platform's own VCS write rather than the executor's system).
- 5118fdd: Themes as Nuxt UI theme editor documents, with a theme switch. The Appearance picker gains a
  Theme group with two built-ins: Cat Factory (indigo on slate, the default) and the editor's own
  Mono preset (black on a pure grey neutral, generous radius, Geist). A theme is the sparse document
  the editor (https://ui.nuxt.com/theme) edits and shares, applied at runtime: aliases land on
  `app.config` `ui.colors`, default variants on `ui.<component>`, tokens / radius / fonts on one
  injected stylesheet. The pre-JS loading shell wears the active theme from a per-theme, per-mode
  cache of its computed colours. The built-in faces (Geist, Geist Mono) are self-hosted through
  `@nuxt/fonts`. Importing a user's own theme is the next change.
- cc7d5b7: Import a theme built in the Nuxt UI theme editor (https://ui.nuxt.com/theme). The Appearance
  menu gains "Import a Nuxt UI theme": paste the editor's share link or the raw document JSON, name
  it, and the theme is stored in this browser and applied; the active imported theme can be removed
  from the same menu. A shorthand link that names an editor preset rebuilds from the preset table.
  A name another theme already uses is disambiguated ("Mono (2)") and the dialog shows the name that
  will be saved while the user types. An imported theme's font is applied as a family name only, so
  the deployment provides the face.
- 7c185f1: Light mode and a colour-mode switcher.
  
  Colour mode now follows the visitor's system preference and the new Appearance picker at the
  sidebar bottom (system / light / dark), instead of being pinned dark; the browser chrome follows
  the app's pick, not the OS.
  
  Every colour in the SPA is now a theme token. Status surfaces move from fixed palette shades
  (`text-amber-300`, `bg-rose-950/40`) onto the app's mirrored `app-<alias>-<n>` tokens, whose dark
  value is the exact shade the raw class used and whose light value is the mirrored shade; brand
  accents move from numbered indigo shades onto Nuxt UI's bare `primary` alias (a few shades collapse
  to one per mode); the per-kind identity colours (agent kinds, task types, step kinds) move from hex
  onto mode-adaptive `app-hue-<h>` tokens, while task status, step state and
  verdict colours take the semantic aliases directly (`done` is now the muted grey of a finished
  state rather than a second green one shade from `pr_ready`); the board canvas, the dot grid, the
  prose reader and the status halos ride tokens too. Dark mode is unchanged; light mode renders coherently. `red` and `rose` unify on
  the `error` alias (rose), a small hue shift on the few `red` sites. `scripts/check-frontend-palette.mjs`
  now bans every fixed-palette colour utility, not only slate/indigo.

### Patch Changes

- 1fc4ff1: Dependency refresh, direct and transitive, held to the 24h `minimumReleaseAge` window.
  
  Three majors move with it. The `@toad-contracts/*` family goes `0.x` to `1.0.0`, which redesigns
  how a contract declares a non-JSON response: a status code now carries a media-type content map
  rather than a tagged marker, and the `ContractNoBody` symbol is request-body-only. Every response
  declaring it becomes `noBodyResponse()`, the form that survives; the symbol stays where it already
  meant a request. `@vueuse/core` goes to `15.0.0` and `@openrouter/ai-sdk-provider` to `3.1.0`.
  
  The Vercel AI SDK family moves as one set (`ai@7.0.107` with `@ai-sdk/anthropic@4.0.58`,
  `@ai-sdk/openai@4.0.71`, `@ai-sdk/openai-compatible@3.0.53`, `@ai-sdk/amazon-bedrock@5.0.88`),
  staying inside the majors `workers-ai-provider@4` pairs with, so `@ai-sdk/provider` keeps a single
  identity across the proxy and the inline callers. Also `@aws-sdk/client-s3@3.1136.0`,
  `pg-boss@12.33.2`, `turbo@2.11.2` and `@types/node@26.6.2`.
  
  `vitest` stays on 4: `@cloudflare/vitest-pool-workers@0.22.0` peer-requires `^4.1.0`, so taking
  vitest 5 would leave the Worker suite running against a pool that never declared it.
  `wrangler` and `@cloudflare/workers-types` stay put for the same kind of reason: the pool still
  pins `wrangler@4.124.0`, and the types' version IS the resolved workerd's date.
- 09bd94b: Dependency refresh, direct and transitive, held to the 24h `minimumReleaseAge` window.
  
  The Vercel AI SDK family moves as one set (`ai@7.0.102 → 7.0.106` with `@ai-sdk/anthropic@4.0.57`,
  `@ai-sdk/openai@4.0.70`, `@ai-sdk/openai-compatible@3.0.52`, `@ai-sdk/amazon-bedrock@5.0.87`,
  `@ai-sdk/provider@4.0.17`), staying inside the majors `workers-ai-provider@4` pairs with. Every
  member resolves the same `@ai-sdk/provider@4.0.17` and `@ai-sdk/provider-utils@5.0.44`, so the
  provider interface stays a single identity across the proxy and the inline callers.
  
  Also `@aws-sdk/client-s3@3.1135.0`, `pg-boss@12.33.1`, `knip@6.37.0`, and on the frontend the whole
  pinned Vue family to `3.5.43` with `vue-router` to `5.3.1`.
  
  `wrangler` and `@cloudflare/workers-types` deliberately stay put: `@cloudflare/vitest-pool-workers`
  still pins `wrangler@4.124.0`, and the types' version IS the resolved workerd's date, so moving
  either alone splits the runtime the Worker suite proves from the one that ships.
- facb6a2: Add a fixed white/black rule to the SPA colour-token guard
  (`scripts/check-frontend-palette.mjs`), the lexical half of the #2242 review
  follow-up: `bg-white`, `text-black`, `border-white/5` and the like are invisible
  or wrong in light mode, so they join the existing raw-palette, numbered-alias and
  colour-literal bans. A deliberate exception says why with a `fixed-colour-ok:`
  comment, on the line or the one above. The one in-tree offender, the
  difference-composite canvas in `ImageCompare.vue`, carries that marker. No
  behaviour change.
- c5df391: Route every SPA colour through the Nuxt UI theme so `app.config.ts` actually drives the UI, and
  make the theme light-capable. Greys move from raw Tailwind palette classes (`bg-slate-900`,
  `text-slate-400`) onto Nuxt UI role tokens (`bg-default`, `text-muted`, `border-default`, ...) that
  flip with the colour mode; the five grey shades with no role token use hand-defined `app-*` flipping
  tokens; `text-white` becomes `text-highlighted`; brand accents use the `primary` alias.
  
  Dark mode is unchanged (every role/`app-*` token resolves to the exact shade it replaced; verified
  by pixel-diff against the prior build, with one sub-perceptual `backdrop-blur` toolbar artifact
  noted). `colorMode` shipped pinned dark when this landed; the theme layer is light-capable and the
  stacked follow-up in this release turns light on and adds the colour-mode switch. A new e2e `palette-token-parity` dark-identity test
  and `scripts/check-frontend-palette.mjs` guard against regressions.
- Updated dependencies [1fc4ff1]
- Updated dependencies [bc073ab]
  - @cat-factory/contracts@0.356.0

## 0.302.2

### Patch Changes

- 30d08c7: Take the agent CLIs at their newest, correct the one under-metering price row, and refresh the
  dependency tree.
  
  **Re-verified every catalog route against its serving provider, and the catalog needed nothing.**
  Anthropic, OpenAI, Google, xAI, DeepSeek, Moonshot, Z.ai, Alibaba and Cloudflare Workers AI were
  each read fresh. Every model this catalog selects is still served under the id it names, and every
  frontier launch since the last sweep is already here, so the honest result is no entry added and
  none retired. Claude Mythos 5.1 stays out for the reason it always has: invitation-only through
  Project Glasswing, with no public route to declare. What is new elsewhere is a cheaper or smaller
  tier of something already carried (Gemini 3.5 Flash-Lite, GPT-5.4, Grok 4.3, a `-highspeed`
  variant of Kimi K2.7 Code, `@cf/qwen/qwen3.8-27b` and `@cf/openai/gpt-oss-20b` on Workers AI), and
  a tier nothing here would route to does not earn a catalog entry.
  
  **One price row was metering below what it bills.** `check-openrouter-pins.mjs` reported
  `openrouter:z-ai/glm-5.2` as the single understated pin: the gateway's blend for that slug has
  finished converging on Z.ai's own $1.40 / $4.40 list, which the previous note predicted and the
  numbers had not followed. Understatement is the one direction a budget gate may not sit in, so the
  fresh classes move up to the figures every other GLM-5.2 row already carried. Its named cache rate
  is dropped rather than re-pinned, because the gateway's $0.14/M now IS the 0.1x floor the new input
  rate derives, and the retired 0.21 pin was written against a $0.26/M blend that no longer exists.
  Nothing else moved: 29 of 30 pinned slugs are at or above their live rate, which is the margin the
  table is for.
  
  **Several notes were making claims that had stopped being true**, and in a table where a wrong
  figure looks exactly like a right one, the reasoning is what the next reader checks the figure
  against. Kimi K2.5 has left the Workers AI model index (its row stays, for recorded spend, but it
  no longer "runs on Workers AI"). DeepSeek now documents `deepseek-v4-flash` as retired with the
  legacy name served by `deepseek-flash`, so that row's justification narrows to the historical one.
  Z.ai's GLM-5.3 Flash launch promotion has lapsed, so the row's list price is simply the price. The
  Gemini Flash rate is Google's own discount to 2026-12-31, not the undiscounted rate the note
  claimed, which makes it the one row deliberately below a published number and worth saying so.
  OpenRouter now publishes a cache rate on both Muse Spark slugs, so the reason neither names one
  moves to the half of that argument that still holds, which is about this platform, not about Meta.
  The DeepSeek and Kimi gateway-blend observations are restamped with this sweep's read.
  
  **Agent CLIs.** Claude Code moves to 2.1.274, ahead of the 24h age window, as the Dockerfile's
  standing note allows for those three pins alone. Pi holds at 0.85.1 and Codex at 0.154.0, both
  already newest (Codex 0.155.0 is alpha-only). The two Pi extensions move to 2.10.1, which does NOT
  take that exemption and has aged past the window. The `node:26-trixie-slim` digest is unchanged:
  the tag still resolves to the pinned one. Both harness images bump.
  
  **Dependency refresh.** Direct ranges plus a lockfile re-resolution and a dedupe; no package
  changed major and no name was dropped. Four holds were re-verified at HEAD rather than assumed, and
  all four still bind: `@cloudflare/vitest-pool-workers@0.22.0` is newest and pins wrangler 4.124.0
  exactly, which keeps wrangler, workerd, miniflare and `@cloudflare/workers-types` where they are and
  keeps vitest on 4.x (the pool peers `^4.1.0`, so vitest 5 cannot be taken); drizzle stays on its
  1.0.0-rc line; the frontend stays on TypeScript 6 for `vue-tsc`. Three Docker GitHub Actions move to
  their newest aged releases.
  
  One bump was a source change rather than a number. `@clack/prompts` 1.8.1 respells every prompt's
  result from `Promise<Value | symbol>` to `Promise<Value | typeof CANCEL_SYMBOL>`, and the CLI's
  `bailIfCancelled` was declared `(value: T | symbol): T` so that inference would peel the symbol arm
  off. A unique symbol does not match a wide `symbol` parameter slot, so under the new spelling `T`
  swallowed the union whole and four call sites went back to holding a symbol they thought they had
  been rid of — a typecheck failure here, but the same shape that reaches `.trim()` at runtime when it
  is not. The helper now takes the whole result type and returns `Exclude<T, symbol>`, which is
  indifferent to which spelling a future release uses and is what clack's own `group()` does with the
  same values.

## 0.302.1

### Patch Changes

- 9f8cabc: Re-point the DeepSeek Flash route at the model DeepSeek actually serves, take the agent CLIs at
  their newest, and refresh the dependency tree.
  
  **A retired model behind a live alias.** DeepSeek retired V4-Flash and V4-Flash-Vision-Exp on
  2026-09-10 and made `deepseek-flash` the canonical, unversioned name for V4.1-Flash. The old
  `deepseek-v4-flash` id still resolves, but only as a TEMPORARY compatibility alias onto the new
  model, which is the quietest shape this catalog's failures take: nothing throws and nothing fails
  to dispatch, so the picker went on saying "DeepSeek V4 Flash" while a different model answered, at
  a rate the spend table did not carry, and the route dies outright whenever the alias is withdrawn.
  All three DeepSeek-served arms of the `deepseek` entry (direct, subscription, and the OpenRouter
  one, which must name the same model or the entry straddles two) now name the live model. The entry
  keeps its `deepseek` id: that id is what a workspace persists against a block, and this is the same
  slot following the vendor's own successor, so re-minting it would invalidate every stored pick to
  say nothing new. `acceptsImages` is new on both refs and is a real capability gain rather than a
  correction, since V4.1-Flash folds the vision line back into the main model.
  
  Two adjacent claims were re-read rather than trusted. The 2026-09-10 release note said
  `deepseek-v4-pro` would route to V4.1-Flash from 2026-09-14, which would have silently demoted that
  entry to a cheaper, weaker model; DeepSeek has since decided to keep serving V4 Pro with billing
  unchanged, so it is untouched. And OpenRouter still serves a separate `deepseek/deepseek-v4-flash`
  at a fifth of the price, which this entry deliberately does not keep: it is the retired build, and
  an entry whose direct and gateway arms named different models is the neighbouring-version trap the
  catalog header bans. Both retired price keys stay in the table so historical spend rows keep
  costing correctly.
  
  **No other catalog gap.** Every frontier launch since the last sweep was checked against its
  serving provider and is already here: Claude Fable 5.1, Gemini 3.8 Flash, Muse Spark 1.3 and GPT-6
  Astra. Claude Mythos 5.1 stays out on purpose. It is the same model as Fable 5.1 at identical
  pricing, offered by invitation only through Project Glasswing with no public route on any provider
  this platform reaches, so an entry could only be a re-badge that `effectiveVariant` would pick and
  then fail to dispatch. "Astra Pro" stays out for the reason recorded last time, re-checked here:
  OpenRouter mints a slug for it, but reasoning effort is a parameter on the single `gpt-6-astra` id.
  
  **Agent CLIs at their newest**, ahead of the 24h `minimumReleaseAge` window, as the Dockerfile's
  standing note allows for those three pins alone: Claude Code 2.1.265 to 2.1.270 and Codex 0.153.4
  to 0.154.0 (still above the 0.153.0 floor `gpt-6-astra` needs). Pi holds at 0.85.1, already newest.
  The two Pi extensions do NOT take that exemption and hold at 2.9.0: 2.10.0 published three hours
  before this change and has not aged past the window. Both harness images move to the newest
  `node:26-trixie-slim` digest that has (node 26.8.2), and the executor image tag rolls to 1.158.0
  with the deploy image at 0.6.8.
  
  **Dependency refresh**: direct ranges plus a lockfile re-resolution, 31 resolved names moved, no
  package name dropped. `pg-boss` 12.31.0 brings `rrule-temporal` and `temporal-spec` in as new
  transitive deps, the only additions. A `pnpm dedupe` follows the bump because the partial
  re-resolution left `@types/node` resolved at two patch versions. Four holds are unchanged and were
  re-verified at HEAD rather than assumed: `vitest` at 4.1.11 and `wrangler` at 4.124.0
  (`@cloudflare/vitest-pool-workers` 0.22.0 is still newest, peers `vitest: ^4.1.0` and pins that
  wrangler exactly), `@cloudflare/workers-types` at 5.20260815.1 (the resolved workerd's date, which
  that pool pins), and frontend TypeScript at 6.0.3 (vue-tsc 3.3.11 reaches for
  `typescript/lib/tsc`, absent from TS 7's exports map). pnpm moves 11.24.0 to 11.26.0, staying on
  its major. WireMock holds at 3.13.1, still its newest non-prerelease. Actions: `setup-java` v6.0.0
  to v6.0.1 and `zizmor-action` v0.6.3 to v0.6.4; every other pinned action is already newest.
- Updated dependencies [9f8cabc]
  - @cat-factory/contracts@0.355.1

## 0.302.0

### Minor Changes

- 69fc66c: Watch a run that works in chunks: an SSE decision channel, bug-fishing verbs, and a step-boundary
  webhook event
  
  Three of the platform's longest operations work in CHUNKS. A PR deep review slices a diff, reviews
  the slices in parallel and aggregates. A bug-fishing expedition dispatches one read-only pass per
  angle per territory, recording each catch as it lands. A requirements review iterates. Each runs for
  minutes to tens of minutes, and none of it reached the stream: an SSE frame is emitted when the RUN
  projection changes, and what those operations move through lives on step state the projection does
  not carry. A seventeen-minute review produced no frame at all and then one `decision` at the park,
  while the public-API guide told a caller to poll the decisions endpoint for exactly the progress the
  stream could not give it.
  
  `GET /api/v1/runs/{runId}/decision-events` streams that decision list: a `decision-state` frame
  carrying the same payload `GET /api/v1/runs/{runId}/decisions` answers, pushed whenever it changes,
  so a slice reporting, a challenge verdict landing or an expedition's angle settling arrives without
  polling. Its own endpoint rather than a `?decisions=true` flag on the run streams, and that is the
  decision worth reading: a query parameter added to an existing operation is emitted as a positional
  argument ahead of the trailing options bag, so `client.tasks.stream(taskId, options)` becomes
  `client.tasks.stream(taskId, query, options)` and Go's `Stream(ctx, taskID)` grows an argument, which
  is an in-place retype of four released clients. A new operation is additive, and it is the better
  shape anyway: keyed by RUN like the list it streams, so one endpoint serves a board task and a
  headless job where the flag needed adding to two. The frame carries the WHOLE list, never a subset,
  because an empty `decisions` that means "nothing is being asked" and one that means "this payload was
  narrowed" are opposite facts. What it does reduce is the model-authored PROSE inside the list, which
  is where the volume is: over-long strings are clipped to a preview and `truncated: true` reports the
  clip, the same bargain `publicRunStep.truncated` strikes on the run streams. The point read still
  serves every field whole.
  
  `bug-fishing` joins the decision surface as a fourteenth kind, with the three verbs the app already
  drives: mark findings to be addressed (one bug-fix task per mark), dismiss one, finish triaging. A
  parked expedition used to arrive in `unanswerable[]` as a `curation_gate` saying the marking had to
  happen in the app, while the step's own approval gate WAS offered, so a `decide` key could end an
  expedition with everything it caught unacted on but could not act on any of it. Both shipped curating
  kinds are now answerable; `curation_gate` keeps a narrower population, a curating kind a deployment
  registered itself. All three verbs refuse an expedition the run has already advanced past
  (`expedition_settled`), which is the one state curation is not accepted in: marking is deliberately
  open while later angles are still being fished, so "settled" is what has to be checked and a stale
  finding id could otherwise be replayed into fix tasks nothing is left to link them to.
  
  The outbound webhook's `runEvents` family gains `run.step_completed`, one delivery per step
  BOUNDARY, opt-in per event like the rest. This is the narrowing of the per-step feed ADR 0030
  rejected, not a reversal: that rejection was about a progress feed the engine emits on every
  container poll, where this fires ten times over a ten-step pipeline. Its `deliveryId` carries the
  step index AND the step's attempt, because it is the one event a single run emits repeatedly and it
  does so along both axes: the family's two-part key would collapse a whole pipeline onto its first
  step, and an index-only key would collapse a step's rework cycles onto its first pass. `step.outcome`
  distinguishes `skipped` from `completed`, because the engine skips a gated step by marking it done
  with no output. The member is APPENDED to the vocabulary rather than slotted in beside the edge it
  belongs with: that list's order is published as a Java enum's `ordinal()` and as a `*_VALUES` array
  in three more clients.
  
  The `/api/v1` spec moves to 1.74.0 and the change is additive throughout. One thing to watch on the
  generated clients: bug-fishing's `confidence` vocabulary is `high|medium|low` and a reviewer
  finding's `severity` is `low|medium|high`, and the SDK emitter's enum signature is value-sorted, so
  two vocabularies spelled the same way collapse onto one type whose name and member order come from
  whichever walks first. Left alone that deleted `PublicReviewFindingSeverity` from four released SDKs.
  The emitter now answers both halves of that: a pin fixes member ORDER as well as the name (and is
  checked to be a permutation of the real set), and a vocabulary that merely coincides can be declared
  DISTINCT, so `confidence` publishes as `PublicBugFishingConfidence` rather than under a name that
  asserts it is a reviewer finding's severity.

### Patch Changes

- Updated dependencies [69fc66c]
  - @cat-factory/contracts@0.355.0

## 0.301.2

### Patch Changes

- Updated dependencies [2cf867d]
  - @cat-factory/contracts@0.354.0

## 0.301.1

### Patch Changes

- Updated dependencies [5dc7506]
  - @cat-factory/contracts@0.353.0

## 0.301.0

### Minor Changes

- b75fa3c: Let a service say, in its own words, how it should be tested
  
  A Tester was handed two things about a service it did not stand up: where to reach it, and which
  credentials its shell carries. Neither says which flows matter, which of the seeded accounts is the
  one to sign in as, what the demo data means, or which flow charges a real card. That knowledge
  exists, it is short, and until now there was nowhere to put it, so every Tester run rediscovered it
  from the repository or guessed.
  
  **Testing context** is a freeform text box on the service frame's inspector, directly beneath the
  sealed test credentials (advanced interface tier, and shown at either tier once a service records
  one, so nobody is left unable to read or clear what their testers are being told). It is stored on
  the service and injected verbatim into every tester prompt for it. The environment self-test's agent dry run is handed the same text through the same renderer:
  a dry run's whole claim is that it predicts what a real Tester will be able to do here, and it cannot
  predict that from a different briefing.
  
  Three decisions worth knowing:
  
  - **It is non-sensitive by contract**, because it is rendered INTO the prompt. Secrets stay in the
    sealed panel above, which never renders a value into a prompt or into telemetry, and this prose
    refers to them by variable name. The panel says so.
  - **The empty case is stated to the agent, never omitted.** A Tester told nothing cannot tell "this
    platform has nowhere to write that down" from "the place exists and nobody filled it in", so it
    either reports no gap at all or reports one against the service. Told, it reports what it had to
    guess at, which is what tells an operator what to type. A tester running on work that sits under
    no service frame is told THAT instead, so an empty field and an absent owner cannot be reported
    as the same neglect.
  - **It is a `blocks` column, not a table**, for the reason `provisioning` and `service_connections`
    are columns: one service-frame-owned value the engine reads off the frame it has already walked
    to. Both runtimes gain the column and a conformance assertion drives the frame-chain walk on both
    stores; the write boundary drops the field on any non-frame block rather than persisting dead data.
  
  Only the two tester kinds are handed it, so every other agent's prompt is byte-for-byte unchanged,
  and a service that records nothing keeps the prompts it had.

### Patch Changes

- Updated dependencies [b75fa3c]
  - @cat-factory/contracts@0.352.0

## 0.300.2

### Patch Changes

- afd09af: Say what the assistant can do here, instead of offering a box that cannot submit
  
  The assistant opened with a narrow three-row box, no examples, and a Run button that stayed disabled
  no matter what was typed. The cause is a trap for every lazily mounted panel in this SPA: the page
  mounts a modal only while its open flag is set, so the component's `open` is already true at setup,
  and the change-only watcher that read `GET /assistant` never fired. Nothing ever read the
  capability, so the store held no actions and `available` stayed false, which the modal rendered as a
  prompt box with a dead button and nothing said about why.
  
  That trap is now closed for the whole SPA rather than at the one site that got reported.
  `onModalOpen(open, fn)` is the shared seam, and every panel that seeds state or issues a read on the
  way in goes through it: `BugHuntModal` and `TaskImportModal` were carrying the same live bug (both
  opened with an unselected picker and never loaded their sources), and four more were one edit away
  from it. The rule is written up where a modal author reads it, in the frontend README.
  
  The reason the failure was invisible is the part worth reviewing. A null capability was carrying
  three different facts (nobody asked, the read is in flight, the read failed), and a fourth answer,
  "read, and this deployment wired no model", was the only one the modal could describe. The modal now
  derives its surface from the ANSWER: an unwired deployment, an empty action catalog and a failed
  read are three panels with three different remedies, and the empty catalog is not folded into the
  unwired case because every submit against it is refused with `assistant_no_actions`.
  
  A read still in flight is deliberately not one of those panels. It shows the box with Run disabled
  and the wait stated beside it, because withholding the box until the read lands drops the characters
  typed in the gap: the assistant is opened from the sidebar and the command palette, where the hands
  are already on the keyboard. A re-open keeps the answer it already holds while the re-read runs, so
  the box does not flash back to a spinner for a fact the store can state.
  
  A disabled Run owes a reason, and it owes it to a reader who cannot see the sentence too: the reason
  line is a live region named by the button. The prompt cap is exported from the contracts package
  (`ASSISTANT_PROMPT_MAX`) rather than retyped in the SPA, and the per-argument cap is now its own
  constant, since pointing both at one number made either unmovable.
  
  The assistant's agent kind now appears in the Model Defaults panel, beside Kaizen and the fixers.
  It already resolved the workspace preset's base model like every other kind (that is now pinned by
  tests rather than assumed); what it lacked was the row an operator pins a different model on, and a
  label anywhere a spend rollup names the kind that spent it.
  
  Worth watching: the capability read carries its own deadline and aborts what it gives up on, because
  the shared client sets no timeout and a stalled read would otherwise leave the modal with no answer,
  no failure, and so no retry either. Its failure is reported by the panel rather than the toast
  funnel, which is a deliberate exception to the funnel rule: the panel is where the retry is, and a
  toast would stack a second non-dismissing copy of the same sentence on every attempt.
- Updated dependencies [afd09af]
  - @cat-factory/contracts@0.351.1

## 0.300.1

### Patch Changes

- Updated dependencies [2ae7e2b]
  - @cat-factory/contracts@0.351.0

## 0.300.0

### Minor Changes

- 6ff632f: Add the in-app assistant: type what you want done, and the platform does it
  
  Everything on the board is reachable, and reaching it means knowing which panel holds it. Putting a
  repository on the board is a modal behind a sidebar entry; filing a task from a ticket is a second
  modal plus a source picker plus a container picker; declaring that one service depends on another is
  a field in a frame's inspector most people never open. Each is several clicks from someone who
  already knows the sentence they would say.
  
  The assistant takes the sentence. It ships with three actions, the ones a request most often is:
  declare that one service depends on another (so both are spun up when either is tested), add a
  service backed by a GitHub or GitLab repository named by its URL, and file a board task from an issue
  URL (GitHub, GitLab, Jira, Linear).
  
  The design decision worth reviewing is that the model does not act. It reads the request, names one
  action from a closed catalog and copies that action's arguments out of the words in front of it;
  everything after that is deterministic. The platform looks the id up in the catalog it rendered,
  validates the arguments through the shared descriptor validator, resolves every name against the
  board itself, and performs the action through the same service the equivalent button calls. So a
  hallucinated action id is a decline, an invented argument key is a dropped key, and a service name
  matching nothing (or matching two) is a question with the candidates attached. Nothing the model
  writes reaches a side effect, a stored row, or the screen.
  
  That last part is also why a turn answers with DATA rather than a chat message: the outcome variant
  carries the ids and titles of what was touched, or the machine-readable reason it could not act, and
  every sentence a person reads is rendered by the SPA from the i18n catalog. Putting the model's own
  explanation on the wire would have made the surface untranslatable and put unreviewed model text on
  screen.
  
  A QUESTION is answered as data too. A turn that could not resolve an argument carries the action it
  was heading for and the arguments it did resolve, so clicking one of the candidates re-runs that
  action with the chosen value in the field the platform named: no model call, nothing billed, and no
  chance of the answer routing somewhere else. The rule that comes with it binds any action added
  later: a candidate has to be a legal VALUE for the field the question names, or the person is being
  offered an answer the next turn refuses.
  
  `BoardService.addServiceFromRepo` now answers with the frame AND the disposition that produced it
  (`created` or `mounted`), an internal signature change with no wire effect. The account-wide dedupe
  answers with a frame either way, and only the operation knows which path it took: a caller comparing
  the returned frame against the board it read a moment ago sees a service homed on another board as a
  fresh import, which is the one case the distinction exists to report.
  
  Two alternatives were considered and rejected. A TOOL-CALLING loop (let the model call the board's
  own methods) would have put the model inside the write path, where a wrong argument is a wrong write
  rather than a wrong question, and would have made "which service did you mean?" unanswerable without
  a second round trip. A DEPLOYMENT-REGISTERED action catalog was left for a later step: every action
  performs a board write through an engine-internal service, the same reading that keeps the `merger`
  step resolver a privileged built-in, so opening the catalog means defining a public, minimal action
  context first. The tracker holds it as a named phase.
  
  Worth watching when reviewing:
  
  - The assistant is member tier and mounts no permission gate, on the same reading as the bug hunt:
    every action it performs is board authoring a member can already do from a button. Each write
    carries the asker's own tier (`blockEditAuthority`), so it is never a way around a policy its user
    is held to.
  - A turn is a billable model call no run start gates, so it answers to the workspace budget
    (`isOverBudget`) before any vendor is reached, and fails closed.
  - `WorkspaceService.snapshot` was refactored (no behaviour change) so that its board composition and
    the two visibility passes are one private method, and a new `boardBlocks` read shares them. That
    keeps exactly one definition of what is on a board while letting a caller that needs only the
    frames skip the workspace's pipelines, executions and three built-in catalogs.
  - There is no conformance group, and the reason is in the doc rather than an omission: the module is
    composed in `createCore` from dependencies every facade already provides, with no port
    implementation, table, migration or cron of its own. Making an end-to-end turn assertable per
    facade needs an `AssistantRouter` seam first, which is on the tracker.

### Patch Changes

- Updated dependencies [6ff632f]
  - @cat-factory/contracts@0.350.0

## 0.299.0

### Minor Changes

- ca5be97: Read one notification row where the engine was reading the whole inbox, and write one review key where the SPA was cloning the record
  
  Five paths on the run loop answered a one-row question by pulling every open notification in the
  workspace and filtering in JS: does a card already point at this parked run, is the workspace-wide
  `budget_paused` card open, and the two "ready for review/testing" clears. Each decoded every open
  card's `body` and `payload` JSON, and each ran per park and per gate pass, so the cost grew with
  whatever humans had not yet actioned rather than with the thing being asked about. They read
  narrowly now, through `NotificationService.findOpenByType` / `clearByType` / the new
  `clearOnBlock` (one find-then-settle for every "the run settled this card itself" path, replacing
  two copies of it in the controllers and the loop inside `clearWaitingDecision`), and through a new
  `NotificationRepository.listOpenByBlock(workspaceId, blockId)` for the park check, served by the
  existing `(workspace_id, block_id, type, status)` index on its leading columns. That one
  deliberately takes no `type`: the caller asks whether ANY card points at the block, so narrowing to
  one would raise a duplicate beside a card of another type.
  
  Two behaviour notes, neither of them cosmetic:
  
  - **`clearByType` settles EVERY open block-less card of its type, not just the newest**, in one
    `UPDATE … RETURNING` (`NotificationRepository.dismissOpenByType`). A block-less card is exempt
    from the partial unique index behind the block-scoped raise, because NULLs are distinct in a
    unique index, so `raise` still de-dupes it with a read-before-write and two writers landing in
    one tick can leave two open rows. The inbox scan this PR removed was healing that on every
    clear; a point-read would have left the second card open forever, escalated red for a condition
    that had since cleared. It returns `Notification[]` (newest first) instead of
    `Notification | null`, which the platform-health and key-drift sweeps read.
  - **`NotificationRepository` gains two required members** (`listOpenByBlock`, `dismissOpenByType`),
    so an out-of-tree implementation of the kernel port stops compiling until it adds them. Both are
    mirrored D1 ⇄ Drizzle with conformance assertions and allow-listed `remote` for mothership mode.
  
  On the SPA side the review-family stores (requirements, clarity, brainstorm, consensus, doc
  interview, initiative) wrote a key by replacing the whole record. That record is a deep reactive
  ref, so the replace is a write to the ref itself, a dependency every reader shares: one review
  event woke every card on the board, not just the one whose review changed. They assign the key
  now, and `requirements.backgroundStage` (the getter every card actually calls) answers the
  pending-recommendation half off the block's own review object rather than a `computed` over the
  record, which tracked every key and kept the fan-out alive on its own.
  `notifications.byBlock` was deleted rather than fixed, its per-block badge having moved to
  `reviewDebtByBlock` some time ago with nothing left consuming it.
  
  The wire shapes, the inbox contents and the rendered UI are unchanged.

### Patch Changes

- 333b967: Meter every two-band model in the band its prompt actually lands in, check the cache classes the
  table DERIVES, take the agent CLIs at their newest, and refresh the dependency tree.
  
  **Six rows were metering a long-context request at half its input rate.** OpenAI bills a request
  whose prompt reaches 272,000 input tokens entirely at roughly double the short rate, with no
  blending, and Gemini 3.1 Pro does the same at 200,000 tokens. Every OpenAI row and the Gemini Pro
  row carried the SHORT band, so a long-prompt run metered at half its input and around 60% of its
  output. The catalog gives all six entries a window over a million tokens, so a container agent
  re-sending a large checkout crosses that threshold as ordinary behaviour, not as an edge case.
  
  **`ModelPrice` now carries both bands, and the meter picks between them.** A two-band row states
  its base rates plus a `longBand` (rates, cache tiers and the threshold), `bandFor` selects on the
  request's total input, and both metering entry points already hold that count: `estimateCost` gets
  `inputTokens`, and `estimateClassedCost` sums the three input classes, because a vendor's threshold
  is stated against the whole request and a 300K prompt served mostly from cache crosses it all the
  same. Ten OpenAI rows, Gemini 3.1 Pro and the three Grok 4.6 rows carry a band, and each band's
  cache tiers derive from that band's own input rate. A caller that cannot see the prompt size, which
  is the telemetry rollup's rate resolver, still gets the DEARER band: of the two answers open to it,
  only that one keeps a budget safe.
  
  Pricing the whole row at the long band instead is worse in both directions the figure is read. A
  short-prompt run meters at roughly double its cost, which on inline judges and estimators is the
  majority of calls and trips a workspace ceiling at half its real spend. The same rows are also the
  picker's informational list price, rendered with no band annotation, so GPT-6 Astra would read
  18.4/69 beside Claude Fable 5 at 9.2/46 while both bill $10/$50 at ordinary prompt lengths.
  `modelCostResolver` stays on the base band for that reason, and the split between `priceFor` (the
  list price a human compares) and `ratesFor` (the rate a budget meters) is now stated at both.
  
  The DYNAMIC per-workspace OpenRouter overlay still folds a model's bands to their maximum
  (`dearestRate`), because which band applies depends on the prompt actually sent and a catalog
  refresh has none to read. So enabling a two-band model in a workspace catalog meters its short
  requests conservatively where the curated row prices each band exactly; carrying the threshold
  through the catalog metadata is what would close that.
  
  **A DERIVED cache rate can understate the live one, and nothing was checking it.** A row names a
  cache rate only where the vendor departs from the `CACHE_*_MULTIPLIER` floor, and
  `check-openrouter-pins.mjs` skipped every unnamed class on the grounds that a derived figure has no
  pin to have drifted. The derived figure is still what the budget meters with, and it follows OUR
  input rate rather than the vendor's cache rate: `openrouter:z-ai/glm-5.3` was metering cache reads
  at 54% of the live rate while the report said "nothing to do", on the class a container agent's
  re-sent prefix lands in every turn. That row now names its rate, and the check compares the
  EFFECTIVE rate for four classes rather than the pinned numbers for three.
  
  Three things keep that from becoming noise. A cache class is compared only where a hit can actually
  land on the route, read out of the contracts `GATEWAY_PREFIX_POLICY` rather than restated, and the
  gate covers a NAMED rate as well as a derived one: a figure no hit reaches is inert however it was
  obtained, which is what `pricing.test.ts` already records for the two Alibaba slugs. The live side
  is read band for band, so a row priced correctly in both bands reports nothing rather than flagging
  its short band on every run. And the pinned THRESHOLD is checked as well, against the lowest
  `min_prompt_tokens` the route publishes: pinned above the live one, every request between the two
  meters in a band the vendor has stopped charging.
  
  Three parser fixes came with it, each of which silenced a comparison rather than breaking one. The
  policy-map and price-row readers count braces and skip comments and strings, where a `[^}]*` match
  ends the policy map at the `{@link}` reference sitting between its entries (leaving every vendor
  declared below that line invisible) and would end a price row at its nested band's closing brace.
  The cache-WRITE class reads `input_cache_write_1h` as a fallback, the order `cacheWriteRate`
  applies on the dynamic path, so a route publishing only the long TTL is compared instead of passing
  by default. And a non-array `overrides` is treated as no bands rather than thrown on, because a
  throw exits 1, which is this script's reserved signal for a pinned route that was withdrawn.
  
  `openrouter:moonshotai/kimi-k2.7-code` is re-pinned from $0.674 / $3.40 to the $0.71 / $3.50 the
  gateway's blend reads today, and its named cache read to 0.18: 0.17 sat under the 0.1748 the
  conversion gives by more than the checker's rounding tolerance. The two Workers AI Kimi rows that
  round the same vendor figures are corrected with it. The DeepSeek alias rows are re-stamped and
  deliberately not moved: both now sit above their live rate, and Pro has swung $0.556 to $1.60 to
  $0.946 across three reads in a fortnight, so chasing that blend down would spend the table's margin
  on noise.
  
  **Every other rate was re-read and is unchanged**, against each vendor's own list rather than
  inferred: Anthropic, the twelve Workers AI partner rows, Z.ai, Moonshot K3 and K2.6, DeepSeek's
  peak bands, xAI, Qwen3.8 Max and Flash. Two prose corrections came out of it. Gemini 3.7 Flash's
  half-rate promotion has lapsed on the gateway, so the row's deliberate over-count against it no
  longer describes anything, and all three Flash routes now serve at the list price the rows carry.
  Qwen3.8 Max is confirmed flat across its whole 1M window, unlike most of the Qwen line.
  
  **No major model is missing.** Everything shipped between 2026-09-01 and 2026-09-04 is already in
  the catalog, and every one of the 27 curated OpenRouter routes is still served at the context
  window it declares. Three re-checked and still not added: GPT-6 Astra Pro carries the same
  $10 / $50 short band, the same $20 / $75 long band and the same 1,050,000-token window as
  `gpt-6-astra`, and OpenAI's pricing page lists no row for it, so an entry could only re-badge a
  model already here; Claude Mythos 5.1 is limited-availability; and Mercury 2.5, the one text model
  the gateway has gained since, is a new vendor family rather than a frontier route.
  
  Pi holds at 0.85.1, Codex at 0.153.4 and both Pi extensions at 2.9.0, each already newest. Claude
  Code goes 2.1.263 to 2.1.265, taking its newest release ahead of the 24h age window as the
  Dockerfile's standing note allows. Playwright holds at 1.63.0 and WireMock at 3.13.1, both still
  newest stable. `node:26-trixie-slim` still resolves to the pinned digest, so no base image moved.
  The executor image tag rolls to 1.156.0, and the DEPLOY image tag to 0.6.6: the dependency refresh
  reaches the deploy harness's own `@types/node` range, which is an image source, and republishing
  over a live tag does not roll a deployment out.
  
  Dependency refresh: direct ranges plus a lockfile re-resolution, 75 resolved names moved, no
  package name added or dropped, and three names that had two copies now have one. `@clack/prompts`
  1.8.0 needed one source change: `isCancel` narrows to a UNIQUE symbol while the prompts still
  return the wide `symbol`, so control flow cannot subtract one from the other. The CLI's single
  cancel seam supplies the second half itself (`isCancel(value) || typeof value === 'symbol'`), which
  narrows to `T` with no assertion and also exits cleanly on a cancel symbol minted by a second copy
  of `@clack/core`, where an assertion would hand that symbol back to a caller about to call `.trim()`
  on it. Four holds are unchanged and were re-verified at HEAD:
  vitest at 4.1.11 and wrangler at 4.124.0 (vitest-pool-workers 0.22.0 is still newest, peers
  `vitest: ^4.1.0` and pins that wrangler exactly), `@cloudflare/workers-types` at 5.20260815.1 (the
  resolved workerd's date), and frontend TypeScript at 6.0.3 (vue-tsc 3.3.11 is still newest and
  calls `require.resolve('typescript/lib/tsc')`, absent from TS 7's exports map). Actions:
  changesets/action v2.1.1 to v2.1.2, the only one that moved.

## 0.298.0

### Minor Changes

- 5f06bfb: Run an environment dry run on the model the workspace picked, and hand it what the tester will get
  
  An agent dry run was dispatched on a model no workspace had chosen. Its facades read the deployment's
  env routing for the tester kinds once, at wiring, and pinned the prober to it for the process
  lifetime, so a workspace running everything on its Claude preset had its dry run dispatched at the
  Node family's Qwen default. The LLM proxy then refused it for having no key configured (`502`), after
  the run had already created a branch and stood a real environment up. The subscription that would
  have served it was never asked for, because the flow only ever knew the proxy branch: a
  subscription-routed model was refused at WIRING, which disabled the whole capability for exactly the
  deployments that had one.
  
  The model is now resolved per dispatch, under the same precedence a pipeline step gets (the frame's
  own pin, then the workspace's model preset entry for the prober's kind, then env routing), through
  the shared `ModelRouter`. The credential that opens it comes from the same `ContainerJobAuthResolver`
  the step executor uses, so a dry run can run on a pooled subscription, a personal one, or the
  developer's own CLI in native local mode. A personal credential is only leasable with its owner's
  unlock, so the start route gates on it exactly as a run start does (428 `credential_required`, minted
  against the run id the dispatch leases against) rather than provisioning an environment and failing
  at the lease. `provision` mode spends no model call and stays ungated.
  
  The dry run also now predicts what a tester step will be handed, which is the only thing it was ever
  claiming. Both are rendered by one module: the frame's test credentials as a three-state brief
  (configured / the platform could not open its own store / this deployment has no store), the
  environment access scheme including the two states the tester's own section used to drop, and one
  list of where to look in the repository for how to operate the service. The tester side of each was
  weaker: a sealed store that would not open reached it as an absent section, which reads as "this
  service has none configured" and sends someone to re-enter secrets that are already there, and an
  unopenable store took the whole dispatch down rather than costing the credentials.
  
  One rule the two held halves of moved with them: the shapes of a success nobody observed (a 200
  carrying an error body, a login page where JSON was expected, a command that printed failures and
  exited 0, a suite that ran zero tests). The prober named the HTTP ones; the tester, whose greenlight
  is what merges a change, had the principle and none of the shapes. Grading and writing deliberately
  did NOT move, because a prober never does either and the second is a security property its dispatch
  shape enforces.
  
  Watch for one behaviour change: a dry run used to run on the deployment's `tester-api` /
  `tester-ui` env routing, and now runs on whatever the workspace's preset names for
  `environment-prober-api` / `environment-prober-ui`, falling back to that same env routing when the
  preset names neither. A deployment that wants a specific model for dry runs sets it on those two
  preset entries. The proxyable check moved with the resolution: it is asked of the RESOLVED model at
  dispatch instead of disabling the capability deployment-wide over a routing entry no workspace had
  chosen.
  
  Three things the dispatch resolves are now PERSISTED on the run row and handed back to every later
  poll (`probe_model`, `probe_subscription_token_id`, `probe_subscription_vendor`), the same rule a
  pipeline step's `recordDispatchAttribution` follows. The poll runs in a fresh process and rebuilds
  its handle from that row: re-resolving the model there answered about the frame and preset as they
  are NOW, so a pin cleared while the container worked stamped the settled report with a model nobody
  ran, and the leased pooled token id has no second source at all.
  
  With it, a settled dry run files what it spent through the same `ContainerJobAccounting` a step's
  poll files through: the per-call rows, the leased token's usage-aware rotation counters and the
  modeled quota cycle. That only binds on a subscription harness, which is why it could not be left
  out: a Pi job is metered by the LLM proxy, but a subscription harness talks to the vendor direct, so
  the whole burn of a subscription-routed dry run was previously absent from the telemetry, from the
  rotation and from the quota window: free and invisible, on the flow whose own admission gate is a
  budget.
  
  Admission now also asks whether the RESOLVED model can be dispatched (409
  `env_test_probe_model_unavailable`, translated in every locale), covering a provider the LLM proxy
  cannot serve and a subscription-only model with no connected credential. Both were knowable before
  anything was created and both used to cost a throwaway branch, a full provision and a teardown to
  discover. The personal-credential unlock moved to LAST among the gates, resolved through a closure
  the service calls after its own refusals, so a dry run that could never have started no longer asks
  for a password first; and the mint now happens before the run row exists and outside the start's
  cleanup path, so an unlock that fails answers `428 credential_required` instead of a `201` carrying
  a failed run that the SPA reads as a finished action.
  
  Two fixes reach beyond the dry run. The modeled subscription quota cycle is now keyed on the VENDOR
  the dispatch resolved rather than the model's provider: the two differ for four of the five
  (`claude`/`anthropic`, `codex`/`openai`, `glm`/`zai`, `kimi`/`moonshot`), so the fold silently
  matched DeepSeek alone and counted nothing for the rest. Expect quota cycles to start reporting
  usage for those vendors. And both facades now compose every container dispatch's credential channels
  through one builder, which is what closes the gap the dry run's own composition had: it omitted
  `resolveAccountId`, so the proxy session token carried no account scope and the account-tier spend
  budget was not enforced for a dry run while it was for every pipeline step.

### Patch Changes

- Updated dependencies [5f06bfb]
  - @cat-factory/contracts@0.349.0

## 0.297.0

### Minor Changes

- 8dc6677: Test whether an agent can actually operate a service's ephemeral environment, before a pipeline finds out
  
  "Test environment creation" answers whether a service's provisioning stands an environment up and
  takes it down again. The expensive failure is the one after that, and it is a GREEN deploy: the
  environment is up, the tester reaches it, and the agent then spends its whole step
  reverse-engineering an auth flow, guessing a base path, or reporting the service as broken because
  nobody told it which credential to send. That is a full run spent to discover a missing sentence of
  configuration.
  
  "Test agent dry run" sits beside it on the same service and buys the same finding for one
  container. It runs the identical lifecycle against a throwaway branch and adds one stage in the
  middle. The environment is handed to an agent (HTTP for a backend service, a browser for a
  frontend frame) together with the frame's sealed test credentials, the provider's own access
  handle and a read-only checkout of the branch the environment was built from. The agent picks a few
  simple but meaningful operations, at least one of which must go through authentication, attempts
  them, and reports each one: what it was, how it was performed, whether it exercised auth, and what
  happened. Then the run tears the environment down and deletes the branch exactly as before.
  
  The report's most valuable field is the one listing what the PLATFORM failed to supply (a
  credential with no reference, an endpoint that could not be discovered, an auth flow that had to
  be reverse-engineered), because each entry is a thing to fix before a real run spends a step on
  it. An operation the agent could not even attempt is a first-class outcome carrying the reason,
  not a failed call, and the failure vocabulary is grouped by whose problem each kind is: "no credential
  was supplied" and "the credential I was given was refused" are different fixes and therefore
  different members.
  
  The verdict is computed by the platform from the agent's per-operation judgements, never read off
  the reply, and it will not call a service operable unless something that worked went through
  authentication: a healthcheck answering 200 proves an ingress exists and nothing about whether an
  agent can work there.
  
  Two things to watch when reviewing. The run's `status` deliberately stays a statement about the
  LIFECYCLE, so a dry run reporting `inoperable` is a SUCCEEDED run that found something. Folding
  the verdict in would make the one interesting outcome indistinguishable from a broken diagnostic
  and leave a real teardown failure with nothing to say. And everything knowable before the first
  side effect is refused there rather than mid-run: a deployment that cannot drive a dry run at all,
  one whose runner backend has no image for THIS frame's surface, a workspace over its spend budget,
  and a frame that already has a self-test running. Each of those otherwise costs a branch, a full
  provision and a teardown to discover.
  
  Internal break: `environment_test_runs` gains `mode`, `probe_surface`, `probe_dispatched_at`,
  `probe_progress` and `probe` on both runtimes, and the start endpoint takes an optional `{ mode }`
  body (absent is the provisioning self-test, so an existing client is unchanged). The reasoning, the
  traps and the wiring: `backend/docs/environment-self-tests.md`.

### Patch Changes

- Updated dependencies [8dc6677]
  - @cat-factory/contracts@0.348.0

## 0.296.6

### Patch Changes

- 636fcf3: Re-verify every curated model route against its serving provider, take the agent CLIs at their
  newest, and refresh the dependency tree.
  
  **A withdrawn route, caught by the pin checker.** OpenRouter has withdrawn the undated
  `qwen/qwen3.8-max` and now serves the dated `qwen/qwen3.8-max-0902` instead. That is the silent
  failure `scripts/check-openrouter-pins.mjs` exists for: nothing throws, `effectiveVariant` keeps
  choosing the gateway for a workspace holding only an OpenRouter key, and every dispatch fails on
  a dead slug. The two entries swap arms accordingly, and the floating entry is deliberately NOT
  re-pointed at the dated slug: following an alias onto a snapshot is the identity the pinned entry
  beside it exists to hold.
  
  **GLM-5.3 gains the two routes it was waiting for.** It shipped subscription-only because Z.ai
  had not yet released the weights; Workers AI picked it up on 2026-08-28 and OpenRouter serves
  `z-ai/glm-5.3` today. Both were read off the serving provider before being declared, and each
  carries that provider's own window rather than the vendor's headline figure: Workers AI
  1,048,576, OpenRouter 1,310,720, the coding plan 1M.
  
  **Qwen3.8 Flash joins the catalog**, on DashScope and OpenRouter. It is the cheapest 1M-window
  entry here that reads images, which is what earns it a curated slot rather than the dynamic
  OpenRouter catalog: it is the natural low-cost tier for the inline steps that reach for
  `glm-flash` today, and a per-token rate is what those steps are chosen on.
  
  **One pinned rate was understating the budget gate.** `openrouter:x-ai/grok-4.6` carried xAI's
  SHORT band ($2 / $6) with its cache tier left to derive, while the direct `xai:grok-4.6` row
  carried the long band as its comment explains. xAI bills a request whose prompt reaches 200K
  tokens entirely at the doubled rate and OpenRouter is a passthrough, so the gateway row now
  matches: a cache read was metering at 60% below the live rate on a route that really does record
  the class (`x-ai` is `auto-prefix` on the gateway). Every other pin came back at or above its
  live rate, and every curated `openrouter` context window matches what the gateway serves.
  
  **Two omissions re-checked rather than assumed.** GPT-6 Astra still declares no `bedrock` arm:
  Codex 0.153.3 did add Astra to the Bedrock picker, so the route demonstrably exists, but neither
  AWS nor OpenAI publishes the model id it addresses, and a `baseModelId` guessed from a
  neighbouring entry is precisely the dead pin repaired above. Still no separate "Astra Pro" entry
  either, though the reasoning has narrowed: OpenRouter has minted its own `openai/gpt-6-astra-pro`
  slug, while OpenAI's model doc states reasoning effort is a parameter on the single `gpt-6-astra`
  id and Codex has no such `--model` slug. A second entry could therefore carry one arm re-badging
  a model already here at byte-identical pricing, and the two-entry shape is for a choice made with
  the price in front of you.
  
  **Agent CLIs.** Pi 0.85.0 -> 0.85.1 and Claude Code 2.1.261 -> 2.1.263 take their newest releases
  ahead of the 24h age window, as the Dockerfile's standing note allows for those three pins. Codex
  holds at 0.153.4 (already newest) and both Pi extensions at 2.9.0. Playwright in the UI image goes
  1.62.1 -> 1.63.0 with `@playwright/test`. The executor image tag rolls to 1.154.0.
  
  **Dependency refresh.** Direct ranges plus a lockfile re-resolution: 56 resolved names moved, no
  package name added or dropped. Four holds are unchanged and were re-verified at HEAD rather than
  restated: vitest at 4.1.11 and wrangler at 4.124.0 (`@cloudflare/vitest-pool-workers` 0.22.0 is
  still the newest and peers `vitest: ^4.1.0` while pinning that wrangler exactly),
  `@cloudflare/workers-types` at 5.20260815.1 (the resolved workerd's date), and frontend TypeScript
  at 6.0.3 (`vue-tsc` 3.3.11 calls `require.resolve('typescript/lib/tsc')`, which TS 7's exports map
  does not carry). Base images are unchanged: `node:26-trixie-slim` still resolves to the digest
  already pinned. GitHub Actions: `docker/setup-qemu-action` v4.2.0 -> v4.3.0, `pnpm/action-setup`
  v6.0.10 -> v6.1.0, `zizmorcore/zizmor-action` v0.6.2 -> v0.6.3.

## 0.296.5

### Patch Changes

- 386c4a2: Add GPT-6 Astra to the curated catalog, take the agent CLIs at their newest, and refresh the
  dependency tree.
  
  **GPT-6 Astra.** OpenAI's new flagship (2026-09-03) joins the catalog as `gpt-6-astra` with a
  Codex subscription arm and an OpenRouter pay-as-you-go arm, a 1.05M window and image input. The
  model id IS the Codex `--model` slug, the same rule the GPT-5.6 tiers already follow. Two shapes
  were decided by checking the routes rather than the announcement:
  
  - **No `bedrock` arm**, even though OpenAI named Bedrock among the launch-day routes. No published
    model card names the Bedrock **id** for Astra, and this catalog declares a flavour only once the
    route is verified to serve that exact model: a declared-but-absent route is selected by
    `effectiveVariant` and then fails at dispatch, with nothing upstream of the dispatch to catch it.
    The arm can be added, additively, when the id lands.
  - **No separate "Astra Pro" entry.** Pro is not a second model or a second API id: it is this same
    `gpt-6-astra` served with `reasoning.mode` set to `pro`, and it exists only inside the ChatGPT
    plans, never on the API or in Codex. An entry for it could only name a route nothing here can
    dispatch.
  
  Astra is priced at $10 / $50 per 1M, the most expensive model this catalog can select on either
  OpenAI route, so it gets its own `openai:` and `openrouter:` spend rows rather than metering
  against the bare provider fallback. Its cached input is $1, the same 0.1x read multiplier the
  GPT-5.6 tiers use, so the derived cache tiers are already exact. The 2x "Fast mode" rate is
  deliberately not modelled: nothing here dispatches it, and a row set to a mode we never request
  would over-meter every ordinary Astra run against the budget gate.
  
  The built-in `mdp_chatgpt` preset deliberately stays on `gpt-5.6-sol` this round. It names a
  vendor rather than a generation and is meant to roll forward as that vendor's flagship moves, but
  Astra is still rolling out per-organization: rolling the preset now would repoint every workspace
  holding it onto a model its subscription may not serve yet, and the failure would land at dispatch.
  It is a one-line roll-forward once the rollout completes.
  
  **Agent CLIs.** Claude Code 2.1.260 -> 2.1.261, Codex 0.153.2 -> 0.153.4 and Pi 0.84.4 -> 0.85.0
  all take their newest releases ahead of the 24h age window, as the Dockerfile's standing note
  allows for those three pins. The Codex pin now also carries a floor the catalog depends on: Astra
  resolves only from Codex 0.153.0 onward, and an older CLI answers `Unknown model` rather than
  falling back, so that coupling is recorded at both ends. Both Pi extensions are already newest at
  2.9.0. The executor image tag rolls to 1.152.0.
  
  **Dependency refresh.** Direct ranges plus a full lockfile re-resolution: 70 resolved names moved,
  no package name added or dropped. Four holds, each on a live constraint rather than caution, and
  the first three are one constraint at three levels:
  
  - vitest and `@vitest/coverage-v8` stay on 4.1.11: `@cloudflare/vitest-pool-workers` 0.22.0 is the
    newest release and still peers `vitest: ^4.1.0`.
  - wrangler holds at 4.124.0 for the sixth round, pinned exactly as a dependency of that same package.
  - `@cloudflare/workers-types` holds at 5.20260815.1, one level further down. Its version encodes a
    workerd DATE and the wrangler above pins `workerd@1.20260815.1`, so moving the types to
    5.20260904.1 would describe a runtime three weeks newer than the one that actually executes: an
    API added in the gap typechecks green and throws in production. That is the whole reason
    `check-cloudflare-runtime-pins` exists, and it is what caught the attempt.
  - TypeScript holds at 6.0.3 on the frontend, where `vue-tsc` resolves `typescript/lib/tsc`, which
    TS 7 no longer exports.

## 0.296.4

### Patch Changes

- Updated dependencies [76e2c1d]
  - @cat-factory/contracts@0.347.0

## 0.296.3

### Patch Changes

- 5c50d30: Cleanup pass with no behaviour change: deletes exports nothing consumed (dead constants, parse
  wrappers, alias schemas, pass-through re-exports and the Worker's compat-shim modules left over
  from the `@cat-factory/server` extraction), drops the `export` keyword from module-local symbols,
  folds duplicated private helpers onto one owner (base64, `scrub`, `sleep`, `withFlag`, the
  per-row busy guard), and removes tests that asserted a constant against its own literal or
  re-implemented the code under test. The SPA's unreachable palette drop handler goes with it.
  
  Internal-surface break, flagged per the compatibility rules: the removed barrel exports
  (`DEFAULT_CI_MAX_ATTEMPTS`, `STANDARD_PHASES`, `isTestingKind`, `isBugFishingPhaseId`,
  `SEALED_SECRET_SOURCE_NAMES`, `TelemetryReadResults`, `LinearFetchLike`, `ENVIRONMENT_BLOCK_TYPE`,
  the contracts `parse*`/`safeParse*` one-liners and the `initiativePreset*`/`taskTypeFieldOption`
  schema aliases) had no consumer in this repository; a downstream import of one of them fails at
  typecheck and should read the underlying helper directly.
- Updated dependencies [5c50d30]
  - @cat-factory/contracts@0.346.2

## 0.296.2

### Patch Changes

- cd220f2: Add five catalog models, take the agent CLIs at their newest, and refresh the dependency tree.
  
  **Five new curated models.** Claude Fable 5.1, Gemini 3.8 Flash, a pinned Qwen3.8-Max-0902
  snapshot, and Meta's Muse Spark 1.3 in both of its commercial tiers. Every route was checked
  against the serving provider's live catalogue before it was declared, which is what decided three
  of the shapes:
  
  - **Claude Fable 5.1** is the first Claude entry carrying subscription, OpenRouter and Bedrock arms
    at once. Bedrock listed `anthropic.claude-fable-5-1` on Anthropic's own launch day rather than a
    generation behind, so the flavour is declared against a verified route. Its OpenRouter slug is
    DOTTED (`anthropic/claude-fable-5.1`) where the API id is dashed; the two genuinely disagree and
    normalising either spelling yields a dead id.
  - **Qwen3.8-Max-0902** is DashScope-only. OpenRouter serves the undated alias and publishes no dated
    slug, and a flavour declared before its route exists is picked by `effectiveVariant` and then
    fails at dispatch. It is a separate entry rather than a repoint of `qwen3.8-max` for the reason
    `claude-opus-4-8` is separate: a block pinned to a snapshot must keep getting that build.
  - **Muse Spark 1.3 ships as TWO entries**, standard and contributor. They are the same model on the
    same route and differ only in what Meta may do with the traffic: the contributor tier costs a
    twelfth on input in exchange for Meta training on the prompts and completions. That is a choice
    an operator has to make with the price in front of them, and one entry could only make it
    silently, so the two prices sit in separate rows and the SPA's "enable recommended" set omits the
    contributor slug.
  
  `meta` joins the OpenRouter vendor-prefix family map beside `meta-llama`, so an account that blocks
  the Meta family blocks Muse Spark too rather than leaving it unclassified.
  
  **The bare `bedrock` price row moved up a tier**, from ~$5/$30 to ~$10/$50 per 1M. A Bedrock ref
  carries the account's own geo prefix, so `priceFor` can only ever match the bare provider key, and
  that row is deliberately set to the frontier tier the catalog can select there. Fable 5.1 moved that
  ceiling; leaving the row behind would have metered every Fable-5.1-on-Bedrock run at half its cost.
  
  **Both runner image tags roll**: the executor to 1.150.0 for the CLI bumps, and the deploy image
  to 0.6.2 because the dependency round moved `@types/node` in its `package.json`, which the image
  builds from. A dep bump inside a harness IS an image-source change, and republishing over a live
  tag does not roll a deployment out.
  
  **Agent CLIs at their newest, ahead of the age window**, as the Dockerfile's standing note allows
  for exactly these pins: Claude Code 2.1.252 -> 2.1.260 and Codex 0.152.0 -> 0.153.2. Pi is already
  at its newest (0.84.4). Both Pi extensions move 2.8.0 -> 2.9.0 and have aged past the window, so
  they take the ordinary route.
  
  **Dependency refresh**: direct ranges plus a lockfile re-resolution, so transitives move to the
  newest release each declared range already admits under the `minimumReleaseAge` gate. 68 resolved
  names move and the re-resolve adds and drops nothing, leaving 1388 names on both sides. Direct:
  the `@ai-sdk/*` line (`amazon-bedrock@^5.0.73`, `anthropic@^4.0.49`, `openai@^4.0.57`,
  `openai-compatible@^3.0.43`, `provider@^4.0.10`), `ai@^7.0.91`, `@aws-sdk/client-s3@^3.1125.0`, the
  `@opentelemetry/*` set (`0.222.0` exporters, `2.11.0` SDK), `@types/node@^26.4.1`,
  `happy-dom@^20.13.2`, `knip@^6.34.0`, `oxfmt@^0.66.0`, `oxlint@^1.81.0`, `undici@^8.10.1`. The AI
  SDK family stays inside the `ai@^7` + `@ai-sdk/*@^4` majors that pair with `workers-ai-provider`.
  
  Three holds, each for a reason rather than for the age window:
  
  - **TypeScript stays at 6.0.3 on the frontend** while the backend is already on 7.0.2. TS 7 was
    tried and reverted: `vue-tsc@3.3.11` resolves `typescript/lib/tsc`, which TS 7 no longer exports,
    so the typecheck dies with `ERR_PACKAGE_PATH_NOT_EXPORTED` before reading a single file. vue-tsc
    is the real gate for `.vue`, so the frontend moves when vue-tsc does.
  - **wrangler holds at 4.124.0 and `@cloudflare/workers-types` at 5.20260815.1** for the fifth round
    running. `@cloudflare/vitest-pool-workers@0.22.0` is still the newest pool and still pins wrangler
    exactly; the types version IS the workerd date that pin resolves.
  - **`@types/node@26.4.0` and `undici@8.10.0` keep a second resolved copy** beside the new ones, held
    by upstream ranges (`@types/pg`, `happy-dom`, `nuxt`, `unifont`) rather than by anything here.
  
  Also re-pins `openrouter:deepseek/deepseek-v4-flash`, the one row `check-openrouter-pins.mjs`
  reported as metering BELOW the live rate. The alias drifted up ~9% since the 2026-09-01 read, and a
  budget gate is allowed to be early but never short.

## 0.296.1

### Patch Changes

- d36d0a8: Reach the bootstrap's reference template the way the clone reaches it, and pre-flight it
  
  Two components disagreed about what "we can read the reference architecture's repository" means.
  The monorepo adoption survey resolved it through `resolveRepoFilesForCoords`, scoped to the
  workspace's PROJECTED repos, while the apply phase cloned it with the installation token. A
  reference architecture is an admin-managed `owner/name`, not a repository the board links, so the
  ordinary case surveyed as unread while the clone worked: every adoption decision showed the
  template as "unverified", which reads to a reviewer as a template with no opinion rather than as a
  template nobody opened. `RepoBootstrapper.resolveReferenceRepo` is now the one answer, and it is
  the bootstrapper's, so the survey and the clone agree by construction.
  
  The same call is a pre-flight. A run naming a reference architecture whose repository the
  connection cannot see is refused before any row is written, with `reference_repo_not_found` (422,
  the entry is wrong) or `reference_repo_unreadable` (503, the provider is down) rather than a job
  row, a provisional board card and a failure a phase later. It also binds the retry, so correcting
  the entry and retrying is the way out with every other value of the run intact.
  
  Two clone bugs fall out of resolving the template properly: a new-repo run scoped its job token to
  the target alone, so a PRIVATE template was uncloneable, and it assumed the template's default
  branch was `main`. Both surfaced as bare git errors. The scope goes through the shared
  `jobTokenRepoIds`, so a template that IS the run's own target is asked for once rather than twice,
  and a mint GitHub refuses (`repository_ids` may only name repositories the installation holds,
  which reading a public repository does not prove) is reported naming the repository to grant.
  
  The bootstrapper is also told which provider its client speaks, so a workspace connected to
  another one is refused as unconnected rather than probed with the wrong credential and reported as
  a reference architecture naming the wrong repository.
  
  Behaviour change worth noting on `POST /api/v1/repos/bootstrap`: it delegates to the same service
  method, so it gains the same refusals, as a 422/503 rather than a `failed` creation in the 201.
  The public surface version moves to 1.68.0 and `backend/docs/public-api.md` documents both.
- Updated dependencies [d36d0a8]
  - @cat-factory/contracts@0.346.1

## 0.296.0

### Minor Changes

- 0f3fb10: Bootstrap runs are legible: their steps are shown, their details are inspectable, and a retry resumes where the run stopped
  
  A repo bootstrap was already a first-class agent run in every way that costs something to build
  (one `agent_runs` table, one retry surface, one stop surface) and in no way that helps a person
  watching one. It rendered as a single "bootstrapping…" bar, so a monorepo bootstrap's three moves
  (survey both repositories → your adoption decisions → write the service and open the pull request)
  were invisible, and the control under that bar said "Retry bootstrap" while the service actually
  resumed at the phase the run reached, carrying the reviewer's settled decisions forward.
  
  The steps are now derived from the run row by one rule in `@cat-factory/contracts` that both sides
  read: the board renders them on the in-progress, parked and failed cards, and
  `BootstrapService.retry` branches on the same function, so the button names the step it resumes
  from and cannot promise one the service does not re-enter at. Where a run GOT to and where a retry
  RESUMES are separate questions, because they differ on one case: a run parked on a plan the
  platform could not produce reached the review, but the retry drops that plan so a fixed deployment
  can produce a real suggestion, and re-surveys.
  
  A bootstrap is also inspectable through the observability panel now, over the same routes and the
  same four sinks as any other run. It had been filing almost nothing: no provided-context snapshot,
  no tool-call trajectory, and its apply phase's model calls keyed on the run's DRIVE id, which no
  run-scoped read asks for. The drive id now addresses the container and nothing else; every sink
  carries the run. The inline monorepo survey tags its loop with the run too and files its own
  context snapshot, so its prompt and its spend read beside the apply's instead of sitting in the
  store outside every read that could find them. What the panel cannot answer for a bootstrap (the
  per-phase rollup and the run's cost, both folded from an execution's steps) it now SAYS, rather
  than hiding the section: beside a list of calls that plainly cost something, a missing cost tile
  reads as a run that cost nothing.
  
  Stopping a bootstrap no longer reports itself as a failure of the step it was stopped in. A stop
  is stored as a failed status with a `cancelled` kind, so a stopped monorepo run used to paint the
  reviewer's own decision step red; it is now its own step state.
  
  Two behaviour changes worth knowing: a bootstrap's model calls are filed under the agent kinds
  that actually ran (`repo-bootstrapper`, `monorepo-adoption-advisor`) rather than under `architect`,
  which changes how new rows group in per-kind spend rollups (the container still resolves its MODEL
  through `architect`'s routing); and `MonorepoAdoptionSubject` gains a required `runId`, so a
  deployment that injects its own `MonorepoAdoptionAdvisor` implementation gets the run id it needs
  to tag its calls with. The two kind strings are exported from `@cat-factory/contracts`
  (`REPO_BOOTSTRAP_AGENT_KIND`, `MONOREPO_ADOPTION_AGENT_KIND`), which is where anything naming
  them should now read them from; `@cat-factory/agents` no longer exports the second.

### Patch Changes

- Updated dependencies [0f3fb10]
  - @cat-factory/contracts@0.346.0

## 0.295.0

### Minor Changes

- 745eae8: Let a bootstrap say how its work should land: a pull request, or a push.
  
  A bootstrap's delivery used to be decided by its target. Landing a service in a monorepo always
  opened a pull request; creating a repository always force-pushed the scaffold onto the default
  branch. Neither is wrong as a default and both are wrong as the only option: a team that wants
  the first commit of a new service reviewed before it becomes `main` had no way to ask for that,
  and a team standing services up in their own monorepo had to review and merge a pull request per
  service to get one there.
  
  `delivery` (`pull_request` | `direct_push`) is now a third axis on the launch form and on
  `POST /workspaces/:ws/bootstrap/jobs`, orthogonal to where the content comes from and where the
  service lands. Omitted, it resolves to the target's own default, so every existing caller is
  unchanged: `direct_push` for a new repository, `pull_request` for a monorepo. It is stored on the
  run, because a retry re-dispatches under it.
  
  Three consequences worth knowing before choosing:
  
  - **`direct_push` into a monorepo publishes as the agent works.** The harness checkpoints
    committed work to whichever branch it is pushing, so a run that faults leaves what it had
    already written on the default branch. A retry resumes on top of it.
  - **`pull_request` for a NEW repository needs a base commit**, since a pull request is opened
    between two commits. A repository with none is refused at pre-flight, naming both ways out.
    Create it with an initial README, or push directly. The modal's own "create repository" button
    now seeds one.
  - **A `pull_request` run does not trigger the initial service mapping.** The mapper clones the
    default branch, which such a run has not written to, so it would map the repository's initial
    README. The service frame says so; run "map service" from the inspector once the pull request
    has merged.
  
  `/api/v1`: a bootstrap job now projects `delivery`, and its already-released `prUrl` is populated
  for a new-repo run that opened one. Read `delivery` for whether a pull request is coming and
  `repoUrl` for which target a run took; the two URL fields are no longer mutually exclusive. Spec
  version 1.68.0, additive, all four SDKs regenerated.
  
  Internal break: `MonorepoBootstrapLeg` no longer carries `branch`/`pr`, and `BootstrapRepoRequest`
  carries a required `delivery` plan instead; `monorepoBootstrapBranch` / `monorepoBootstrapPrTitle`
  are now `bootstrapWorkBranch` / `bootstrapPrTitle`. A bootstrap run also records its `workBranch`,
  so a retry resumes the branch its first attempt pushed instead of opening a second one.

### Patch Changes

- Updated dependencies [745eae8]
  - @cat-factory/contracts@0.345.0

## 0.294.0

### Minor Changes

- e7e1f8c: Bug fishing expeditions: hunt a codebase for the defects nobody has reported yet
  
  Every defect flow the platform had started from a REPORT: `bug-investigator` triages one,
  `pl_bugfix` fixes one, `bug-hunt` picks one off a tracker board. Nothing looked for the defects
  nobody has hit, and those are the ones that surface as an incident rather than as a ticket.
  
  A new `bug-fishing` task type runs the new read-only `bug-fisher` agent over a service's codebase
  once per ANGLE — logic and control flow, failure handling, boundary conditions, concurrency and
  idempotency, state and resource lifecycle, interface contracts, footguns, and conformance with the
  supplied product requirements. One pass told to find everything returns the shallow half of
  everything; a pass told to think only about concurrency reads the same files with a question that
  makes the race visible, and each angle is its own dispatch with a fresh context, so one angle's
  reading never lands on another's transcript. Nothing is written and no pull request is opened.
  
  Triage does not wait for the hunt. A finished angle's findings are final the moment they land, so
  the expedition window offers them while later angles are still fishing, and each finding a human
  MARKS spawns its own bug-fix task — carrying the finding's evidence and reproduction — on the
  pipeline the board configures for spawned fixes (`bugFishingFixPipelineId`, defaulting to the
  built-in bug-fix preset, overridable per batch). The spawned task links back through the new
  `Block.expeditionId`.
  
  Refusals are deliberately loud rather than convenient. A pass that crashes settles THAT angle as
  failed carrying its reason, and so does one that answers unusably (no `result.custom`, or a blob
  the schema rejects), because a phase that silently reported nothing is indistinguishable from one
  that honestly found nothing — and which angles came back empty is the whole thing a human reads.
  A mark whose fix task cannot be created — a pipeline that no longer exists, or one that cannot be
  started on a one-off task — fails with the pipeline named instead of answering 200 and leaving
  somebody waiting for a task that will never appear. Dismissing an id the expedition does not carry
  is refused rather than quietly accepted. And an expedition that caught nothing still parks and
  says so.
  
  Marking is safe against two people at once. Creating the task and recording it after would let two
  markings of one finding each file the same bug and start a run for it, so the finding's spawn
  record is taken as a `pending` CLAIM under the run's compare-and-swap, carrying the block id it is
  about to create, and settled to `spawned` or `failed` behind the work. The consequence for anyone
  reading the state: whether a finding is being fixed is its spawn's `status`, not the record being
  present. A spawned fix is also created the way the create form would have created it — with the
  service's standing standards and the marking user as its creator — so it is held to the same
  standards as the identical bug filed by hand, and the notifications its run raises reach somebody.
  
  The pre-dispatch input gate learned about the type: a bug-fishing task legitimately carries no
  description, because its input is the codebase, so `description_missing` no longer parks one at
  step 0.
  
  Public API: `taskType` gains `bug-fishing` and `NotificationType` gains `bug_fishing_triage`,
  with two new optional notification-payload fields (`phaseCount`, `untriagedFindingCount`). Both are
  additive enum members the SDKs already tolerate; the spec is `1.67.0`.
  
  Internal break: `workspace_settings` and `blocks` each gain a column, and
  `ExecutionServiceDependencies` gains an optional `serviceRepository` plus an optional
  `promptFragmentSource` (the pool a newly created task's default fragments come from, so a spawned
  fix reads the same one the create form does). Both facades ship the migration.

### Patch Changes

- 2364498: Explore the monorepo for a bootstrap's service directory instead of only typing it
  
  Every other repo path the SPA collects can be browsed: the compose file, the manifests, the
  guideline directories, the context documents, the directories an existing monorepo's services
  are pinned to. The one that could not was the bootstrap launch form's **Service directory**,
  which is also the one whose value the run refuses when it is wrong: "it must not exist yet" was
  stated in the field's description and checked nowhere until the API answered
  `monorepo_directory_taken`.
  
  A new directory has nothing in the tree to select, so `RepoTreeBrowser` gains `newDirName`: in
  `dir` mode it picks WHERE that name goes rather than an existing folder, emits the folder plus
  the name (the repo root included), and refuses a folder whose listing already holds it. The
  field keeps the text input as its value, so a typed path still works and a typed leaf survives
  a trip through the tree.
- Updated dependencies [e7e1f8c]
- Updated dependencies [a1802d9]
  - @cat-factory/contracts@0.344.0

## 0.293.1

### Patch Changes

- Updated dependencies [3b11b10]
  - @cat-factory/contracts@0.343.0

## 0.293.0

### Minor Changes

- 9dfd40b: Let the monorepo adoption survey choose what it reads, and record what it read.
  
  The survey behind a monorepo bootstrap's adoption suggestion used to read a DECLARED list of
  files (the root convention files, up to two CI workflows, one probed sibling service) and hand
  them to one model call to judge. What the survey could not see was therefore decided before it
  looked. It could see a sibling's dependency on `@acme/service-base` but not what adopting it
  entails; it could name one sibling but had no shape in which to say the siblings disagree; it
  saw nothing below a sibling's top level; and it read whichever two CI workflows sorted first,
  which is unlikely to be the one that will actually gate the pull request.
  
  The read is now a bounded tool loop. The platform still seeds an opening context (each side's
  root listing and convention files, whichever CI declaration the repository's provider uses
  listed rather than sampled, and the listing of every sibling holding a convention file of its
  own), and the model then asks for what it needs through `list`/`read` tools bound per side over
  the same checkout-free `RepoFiles`. It is still inline: no container, no clone, no runner-image
  change. The prompt is built from the sides that were actually wired, so a run whose reference
  template the workspace never linked is not told it has tools it does not have.
  
  The platform keeps the bookkeeping, which is what keeps the suggestion checkable. Every read,
  seeded or model-chosen, is budgeted (24 model reads, 54 000 characters for the loop), scrubbed
  of secrets and appended to one transcript, and a recommendation citing anything that transcript
  does not hold as read is still dropped and reported. Exhausting a budget is stated to the model
  so the plan can name the areas it ran short on, and reported on the plan so a reviewer can tell
  a thin read from a thin reading.
  
  `AdoptionSurvey` is now that transcript: `reads` replaces `monorepoPaths`/`templatePaths`/
  `unreadablePaths`, `siblingServices` replaces the single `siblingService`, and `exploration`
  carries the budget plus `recordsDropped`, the count of rows the transcript's own cap could not
  hold. `reads` is nullable: the list projection every workspace snapshot is built from withholds
  the transcript once a run is past its review, and says so rather than sending an empty array,
  which is what a survey that read nothing looks like. Internal wire shape, so a plan stored by an
  older build reads back unusable and the run should be retried; nothing about the review, the park
  or the pull request changes.

### Patch Changes

- Updated dependencies [9dfd40b]
  - @cat-factory/contracts@0.342.0

## 0.292.1

### Patch Changes

- Updated dependencies [1c79070]
  - @cat-factory/contracts@0.341.0

## 0.292.0

### Minor Changes

- 8b015a3: Bootstrap a new service INTO an existing monorepo, with a human review of what it adopts.
  
  Repo bootstrap only ever created a service in a repository of its own: clone a reference
  architecture, adapt it, force-push a single commit to a fresh empty repo. That shape is exactly
  wrong for a monorepo, which already holds other people's services: there is no empty target, the
  force-push would destroy them, and the question worth asking is not what the service contains but
  what it should share with everything around it. A bootstrap can now target a DIRECTORY of a
  repository the workspace already has, and it is delivered as a pull request.
  
  That question has no good default, which is why the run stops to ask. The template ships its own
  build tooling, lint config, test runner, CI wiring and layout; the monorepo has answers for the
  same areas, usually different ones. Adopt the template wholesale and the repository grows a second
  toolchain; adopt the monorepo wholesale and the template stops being worth having. So a monorepo
  run is two phases with a person between them: it surveys both sides, proposes per-area
  recommendations, parks on a new `awaiting_review` status, and writes nothing until a human has
  settled every line.
  
  The suggestion is built to be CHECKED rather than trusted. The platform reads a bounded, declared
  set of files through the checkout-free repo port (the root manifests, the CI workflows, and the
  nearest EXISTING sibling service, which is the only thing that says what a service in this
  repository actually looks like), and the model only judges what it was given. A recommendation
  whose evidence names no file the survey read is dropped before it reaches the reviewer, and the
  plan reports the drop rather than quietly shortening: a plan that lost half its lines to invention
  must not look like a monorepo with few conventions. What the survey could not read is reported
  apart from what is simply absent, for the same reason.
  
  Two refusals are load-bearing. A review that leaves a decision unanswered is refused rather than
  defaulted onto the recommendation, because agreeing with a suggestion and never having read it are
  the two things this step exists to tell apart. And an answer naming a decision the plan does not
  carry is refused whole, since the reviewer was looking at a different proposal. Where no model is
  configured, over budget, or unable to read the repository, the run still parks and the reviewer is
  told what the platform could not offer and why. An empty decision list and "the analysis never
  ran" lead to opposite conclusions, and each cause needs a different fix, so each is its own
  reason. The reviewer can settle such a plan anyway: there is nothing to answer, their notes are
  the whole instruction, and the review is the only exit from the park.
  
  The survey's own model call is guarded twice. It answers to the same workspace budget a run start
  does, since nothing else gates it; and it is claimed atomically before the call rather than marked
  after it, because both durable drivers replay and two drives that each saw no plan yet would bill
  twice and leave a reviewer answering a plan that had been replaced underneath them.
  
  The apply phase is an ORDINARY coding job rather than a bootstrap one: the monorepo as the
  writable primary at a work branch, the reference template beside it as a read-only checkout the
  run is structurally incapable of pushing to, and one pull request. Nothing outside the new
  directory is touched beyond the registration the monorepo's own tooling needs, and nothing is
  merged for the reviewer.
  
  The settled decisions ride the pull request as an engine-owned marker region rather than as its
  body. The harness lets an agent-authored description replace the body field-wise, and it asks for
  one whenever the target repository ships a pull request template, so the reviewed decisions (the
  one thing on that PR the agent did not choose) would otherwise be routinely overwritten. The
  region also means every hole in it crosses the host-markdown boundary: a reviewer's note reading
  "fixes #412" would close an unrelated issue on the monorepo when the bootstrap PR merged.
  
  `BootstrapStatus` gains `awaiting_review` and `BootstrapJob` gains `prUrl`, both reaching
  `/api/v1` (surface 1.65.0) because a run started in the app is read through it. `prUrl` is a new
  field rather than a reuse of `repoUrl`: a monorepo run creates no repository, and putting a pull
  request link in a field documented as the created repository's URL would leave an integration
  that clones what it reads cloning a PR. It is additive (the clients tolerate unknown enum values),
  but a poller's terminal test has to change: `awaiting_review` is neither running nor finished, so a
  loop treating "not succeeded and not failed" as "still working" would wait forever on a run that is
  waiting for a person.

### Patch Changes

- Updated dependencies [8b015a3]
  - @cat-factory/contracts@0.340.0

## 0.291.1

### Patch Changes

- Updated dependencies [ec0aba1]
  - @cat-factory/contracts@0.339.0

## 0.291.0

### Minor Changes

- 436f373: Find out whether the container's Docker daemon can actually run a container, instead of telling
  every agent that it can.
  
  The harness appended a line to every agent's system prompt saying `docker build`, `docker run` and
  `docker compose up` work here, on the strength of `docker info` exiting zero. Those are different
  facts. A rootless daemon nested inside a sandbox serves happily while its snapshotter cannot mount
  a single image layer, so a multi-layer `docker pull`, a `docker run` of a single-layer image and
  `docker build` all fail on one EINVAL from `mount(2)`. The same block also tells the agent not to
  spend turns re-checking what it states, which made the claim maximally expensive: in the reported
  run the coder, the reviewer and the tester each disproved it separately, and the tester's
  containerised deployment contract went unverified by anyone.
  
  The reachable case is now split by a real workload. The platform assembles a one-layer image in
  memory from a statically linked binary already in the image, loads it and runs a container that has
  to print a marker, so the check needs no registry, no network and no second image. `usable`,
  `unusable` and a daemon that answered while the check could not be carried out are three different
  lines to the agent, and only the first claims the commands work. The asymmetry runs the other way
  too, deliberately: only the container RUN may produce `unusable`, and only where the DAEMON is what
  refused it, so every failure of the platform's own machinery reports that it could not tell rather
  than condemning a working daemon. That covers the steps before the run (no payload on this machine,
  a daemon whose architecture the payload is not built for, a `docker load` that refuses the archive)
  and the halves of a failed run that are ours rather than the daemon's: docker's exit 126/127, a tag
  that did not resolve, a payload that cannot exec there. The image is built for the architecture the
  DAEMON reports, not this process's, because an external `DOCKER_HOST` need not share one.
  
  The weaker fact still decides one case, and it is the one a stale boot record is read against. A
  check that could not be carried out says whether it reached a daemon on the way past, so a
  warm-pool container whose sidecar came up after the entrypoint's bounded wait is not latched into
  refusing local infra for its whole life: a daemon that merely answered overrules a recorded absence
  exactly as the old `docker version` probe did, and only a check that never reached one leaves the
  record to decide. The stand-up refuses on the resolved verdict and names the cause, and the Tester
  step now carries both facts (`infraSetup.dockerAvailable` and a new `infraSetup.dockerWorkload`)
  because the daemon has two ways to stop a stand-up and they are fixed in different places: a
  reachable daemon that cannot run a container, reported as an absent one, sends an operator to
  restart a daemon that is already up. `GET /health` reports the last measurement beside the boot
  record, since `serving` was never the same word as `usable`.
  
  The check is bounded and cancellable, being on the critical path ahead of the clone: one budget for
  the whole pass rather than a ceiling per command, the job's signal on every command it makes, and a
  measurement cancelled once the last caller waiting on it has gone. It answers rather than throwing,
  whatever happens inside it, because the stand-up that consults it is best-effort by design.
  
  The cause is addressed as well as the claim. The rootless daemon is taken off the containerd image
  store, whose snapshotter mounts or fails with no fallback; the graphdriver path it returns to probes
  overlay2, then `fuse-overlayfs`, then `vfs`, and settles on whichever the sandbox permits. That is
  written as a config key rather than a daemon flag, because an unknown key inside `features` is
  ignored while an unknown flag takes the daemon down at startup. Whether it worked is not assumed
  either way: the platform runs a container and reports what happened.
  
  The image also gains the buildx plugin, without which `docker build` and `docker compose build` fail
  before reading a Dockerfile, and a `docker-compose` shim for the spelling half the world's repo
  scripts still use.

### Patch Changes

- Updated dependencies [436f373]
  - @cat-factory/contracts@0.338.0

## 0.290.1

### Patch Changes

- Updated dependencies [a745ee2]
  - @cat-factory/contracts@0.337.0

## 0.290.0

### Minor Changes

- 92232a6: Let a provider say WHY an environment is not ready yet, so the readiness ceiling stops reporting only its own duration
  
  `judgeEnvironmentReadiness` formatted the provider's `lastError` into its `timed_out` message, and
  `lastError` is structurally always `null` on the one status that can reach that branch. Both
  persistence sites write it on `failed` alone and null it otherwise, so every poll that keeps a
  readiness wait alive cleared it and any poll that would have filled it settled the wait as `failed`
  first. The clause was unreachable, and the platform's whole account of a 20-minute wait was that it
  had waited 20 minutes.
  
  The missing thing was not the clause. `ProvisionedEnvironment` had no channel at all for a
  non-terminal explanation, so a provider that could name the stage an environment was stuck at had
  nowhere to put it. `ProvisionedEnvironment.statusNote` is that channel: one sentence, persisted on
  every provision and every poll whatever the status, surfaced in the step's Environment panel while
  the run is parked, in the run outcome's environment row, and in the `timed_out` failure detail.
  
  **A sibling field rather than `lastError` widened to every status**, which was the cheaper option
  and the wrong one. The note is rendered, and under the error's name a healthy environment
  mid-rollout would show an operator a "last error" it does not have. The two are read by different
  readers for opposite reasons and only one of them is a fault, so each keeps its own column and its
  own label wherever it is shown.
  
  **A recorded fault outranks a note on every reader, and neither is ever dropped for the other.**
  The `timed_out` message states both when both are present, fault first, each under its own label.
  The Environment panel withholds the note whenever a `lastError` is recorded, whatever the status
  (a torn-down environment carries the fault of the failure that preceded it), and says nothing
  beside a status that has already left the state a note describes. And where the run OUTCOME's
  environment row shows one of them, it says which: `OutcomeEnvironment.detailKind` is `fault` or
  `note`, because the two arrive through one slot, read identically as prose, and send a reader to
  opposite conclusions. Public API surface 1.63.0, additive.
  
  **The note is bounded where it is written**, not where it is read: provider-authored prose reaches
  three surfaces, and a code adapter answering with a controller dump would otherwise push each of
  them off screen. A capped note says it was capped.
  
  **The note is the current account, never a log.** It is re-read and rewritten on every poll,
  including back to `null`, so a note a provider stops returning stops being stored and cannot outlive
  the state it described. A deployment whose providers never set one keeps today's behaviour byte for
  byte, including the exact wording of both refusals.
  
  The built-in Kubernetes adapter is the first producer, at the two places it already knew and said
  nothing: which Deployments have not finished rolling out (capped, and the cap says it is capped),
  and a workload that is healthy behind an Ingress no controller has routed yet, where the ceiling
  previously reported a bare twenty-minute wait on an environment that had been up for nineteen of
  them. `IngressAdmission`'s `pending` verdict gained the prose that distinguishes its two causes.
  
  Its FAULT channel had the same hole, one status over, and it is closed here too: a rollout that
  gave up and a namespace that no longer exists were both reported as the generic `Provisioning
  failed` literal, though the reduction computing the verdict was holding the workload's own name.
  Both now name what happened.
  
  Watch for: the new `status_note` column lands as a nullable add on both runtimes (D1 migration 0098
  and the Drizzle mirror), and the deployer's projection comparison is now derived from the projected
  object rather than a hand-listed subset of its fields. During a wait the note is the only field that
  moves, so leaving it off the list would have meant the one update the projection exists to deliver
  was the one it never pushed; the TTL, provision type and engine beside it were already in that
  position, and now a field added to the projection joins the comparison with no second edit.
  
  The Node Drizzle schema's ephemeral-environment tables moved into `db/tables/environments.ts` to
  keep `schema.ts` inside its size budget, re-exported so no importer changes.
- a08d2ad: Diagnose an environment that never became usable, instead of ending the run at the tester
  
  A provisioning failure that no edit in the checkout could fix used to be terminal and
  unexplained: the `deploy-fixer` correctly declines every cause outside `manifest_invalid`, and
  nothing else looked. The run died at the tester with a report saying a human had to look, while
  the facts that explained it sat unread in the provider's own response.
  
  A `deployer` step now investigates such a failure. The platform gathers the evidence it already
  had (the environment record, the WHOLE captured provision-field bag rather than the four fields
  a consuming step is handed, and the run's provisioning timeline), asks the provider for its own
  account through a new optional `EnvironmentProvider.diagnostics` capability, and runs one inline
  model call that names the fault layer and picks one remediation from a list the engine narrowed
  first. The engine performs it and the deployer re-enters its own path, so the provider's next
  verdict is what settles the frame. When nothing is worth trying, the run still fails, but with a
  named cause instead of a tester's guess.
  
  The Kubernetes backend implements the new capability: `describe` reads the namespace phase, the
  Deployments' unsatisfied conditions, every pod through `analyzePodStatus`, the namespace's
  warning events and a log tail from each unhealthy pod, and `remediate` rolls the Deployments the
  `kubectl rollout restart` way. Every other provider is unaffected and degrades to the platform's
  own evidence, which it states rather than presenting as an absence of problems.
  
  Internal break: `EnvironmentProvisioningServiceDependencies` gains an optional
  `readProvisioningLog` and an optional `logger`; both facades wire them through the shared
  container, so nothing outside a hand-built instance is affected.
  
  The provisioning-log operation vocabulary gains `remediate`, and the platform appends one such row
  whenever it asks a provider to repair an environment in place. It is a distinct actor, the way
  `teardown-verify` is: the investigation's own second round rebuilds its timeline from that log, so
  an unlogged restart leaves the next round reasoning about an environment it believes nothing has
  touched. Additive on `/api/v1` (spec `info.version` 1.63.0); the clients tolerate unknown enum
  values, and a consumer that maps `operation` through an exhaustive table gains a member to name.

### Patch Changes

- Updated dependencies [92232a6]
- Updated dependencies [a08d2ad]
  - @cat-factory/contracts@0.336.0

## 0.289.0

### Minor Changes

- dc4a5d9: Import an organisation's Backstage catalog, so triage agents know which services exist and who owns them
  
  The platform knew a great deal about the service being built and, since ADR 0031, about the shared
  capabilities a deployment registered by hand. It knew nothing about the rest of the estate. That
  cost most on the triage path: a bug investigator looking at a cross-service report had the
  repositories it was handed and no record of what else the organisation runs, who owns it, or what
  it exposes, so "which service is this?" was answered from repository names.
  
  Most organisations already record exactly that, in a developer portal. A workspace can now point
  the platform at its Backstage instance and have its components arrive as `workspace`-tier
  foundational services: identity, owner, system, domain and lifecycle composed into the
  description, tags as capabilities, and each API entity's definition stored as one of the service's
  contracts.
  
  **It feeds the EXISTING catalog rather than standing beside it**, which is the decision the rest
  follows from. A parallel mechanism would have meant a second `.cat-context/` directory, a second
  set of trait guidance, a second tiered merge and a second suppression surface, all describing the
  same organisation to the same agents. So an imported service is an ordinary catalog row carrying
  `sourceId: 'service-catalog'`, and the tier merge, the suppression sub-resource, the lazily-read
  contract documents and the SPA's catalog list are untouched.
  
  **Triage agents read it under a new `service-estate` trait, deliberately not the design one.**
  `foundational-catalog` asks its kind to prefer consuming a shared service and to end its reply
  with a machine-read declaration block; both are wrong for an agent whose job is to locate a fault,
  and the second is worse than wrong, because `bug-investigator` and its peers are structured-output
  kinds whose reply IS a JSON object. The estate file states ownership and interface surface and
  asks for nothing back. `bug-investigator` and `on-call` carry it; a deployment's own kind opts in
  through `registerAgentKind({ traits })`. It carries no contract DOCUMENTS: an orientation read
  happens on every triage dispatch, and folding every service's OpenAPI document into one would make
  the prompt scale with the size of the organisation's specs, which is what the catalog/contracts
  split exists to prevent.
  
  **The auth modes are a closed vocabulary of the shapes a self-hosted portal actually runs
  behind**: a static service token, the legacy shared secret (a short-lived HS256 token the platform
  mints per pass), OAuth2 client credentials for an instance behind an IdP or an identity-aware
  proxy, HTTP Basic for a reverse proxy, an explicit header list for a gateway that authenticates on
  its own names, and none at all for an instance reachable only inside a VPN. Free-form headers
  alone would have covered the mechanics and lost every remedy an operator needs when one fails. Two
  details are load-bearing: the legacy secret is base64-DECODED into an HMAC key rather than used as
  UTF-8 (which is what decides whether the token verifies at all, so a secret that is not base64 is
  refused rather than signed with the wrong key), and the header mode takes a LIST because the
  common case needs two: a Cloudflare Access service token is an id plus a secret, and a
  single-pair shape would have sent half a credential.
  
  Reviewers may want to look hardest at three things.
  
  **Widening the URL guard is the ordinary case here, not an exception.** A self-hosted portal
  usually lives on an internal host, so `SERVICE_CATALOG_ALLOW_URL_HOSTS` /
  `SERVICE_CATALOG_ALLOW_HTTP_URLS` exist and are scoped to this integration alone. Redirects are
  followed by hand and re-checked per hop, with the body and `Authorization` dropped on a
  cross-origin one, because the base URL is operator-supplied.
  
  **A partial import must never read as the estate.** An import reports `complete` / `truncated` /
  `empty` coverage plus three skip counts, and stamps `ok` / `partial` / `failed` with a sentence on
  the connection. `empty` is `partial` rather than a healthy import of zero services, because a
  filter that matched nothing is a configuration problem with a remedy. EVERY failure past the
  connection lookup is stamped before it propagates, including one raised before the portal is
  contacted: `lastSyncedAt` is what the autorefresh sweep orders on and it sorts nulls first, so an
  unstamped failure would pin that connection to the head of the stale queue and starve the sweep.
  A failure tombstones nothing: an unreachable portal and an empty one are opposite facts.
  
  **The import YIELDS to a service the workspace already registered by another route**, counting the
  refusal as `skippedConflicts` rather than taking the id over. An upsert there would replace a
  hand-authored row, delete its uploaded contracts and strip any platform capability it was granted,
  and disconnecting would then tombstone the original.
  
  **Two size ratchets moved DOWN, both by splitting.** The Worker's `container.ts` lost its three
  content-library selectors to a new `container-content-library-deps.ts`, the twin of the file the
  Node facade already had, so both facades now hold the same selectors in the same place (874 → 800).
  `orchestration`'s `dependencies.ts` lost the same three libraries' declarations to
  `content-library-dependencies.ts`, which `CoreDependencies` extends (1514 → 1301, under the
  default).
  
  Also in here, because the import needs them: `asyncapi`, `graphql` and `grpc` join the
  contract-format vocabulary, with AsyncAPI indexed (its channels are a parse, not a guess) and the
  other two answering through `operationsAreIndexable` as formats nobody reads. That widened what a
  linked-repository SCAN picks up too, so `detectContractFormat` requires a type-system definition of
  a `.graphql`/`.gql` file and a `service` block of a `.proto` one: the common `.gql` in a repo is a
  client's query text and the common `.proto` is generated message shapes, and neither is an
  interface the service publishes. `ApiContractManifestEntry` gains `sourceSha`, so a sync can decide
  whether a document changed without reading a body. The rendered catalog and estate blocks gained a
  total size cap that states what it dropped, because an imported estate is the first catalog whose
  size is decided by the organisation rather than by this deployment; the catalog's per-service
  heading now reads `id (Name)`, the form the estate block already used.
  
  Four batched repository methods land with it (`upsertMany`, `softDeleteByIds`,
  `replaceForServices`, `deleteForServices`, all on the mothership allow-list): reconciling a
  thousand-service estate one row at a time is two thousand sequential round trips inside one
  request. The `ownerFieldList` scope rule is new beside them, binding every record of a batched
  write rather than the first.

### Patch Changes

- 4d999cb: Treat OpenRouter as the gateway it is, rather than as one more OpenAI-compatible vendor.
  
  **Its own client.** `openrouter` now resolves through `@openrouter/ai-sdk-provider`
  (`openRouterResolver`) instead of the generic `createOpenAICompatible`; every other
  OpenAI-compatible provider is unchanged. The dispatch is made once, in
  `directOpenAiCompatibleResolver`, which both entry points that build a provider from a leased key
  route through.
  
  **Cost and upstream are now RECORDED rather than derived.** Usage accounting is requested on both
  model paths, so `llm_call_metrics` gains `reported_cost_usd` (the gateway's own USD ledger figure)
  and `upstream_provider` (which vendor actually served the call). Both are nullable and null is
  load-bearing: every other cost on the table is derived from the spend price table, so a 0 would
  report an unpriced call as free. **Break:** the two columns are added to the D1 telemetry store, the
  Postgres `telemetry` schema and local mode's SQLite store; existing rows read NULL, which is the
  correct answer for them.
  
  **`supportsStructuredOutputs` is now set** on the generic OpenAI-compatible client for the cloud
  VENDORS. Without it the SDK silently rewrites a schema-carrying request to `{ type: 'json_object' }`
  and drops the schema. Nothing in this repo passes a schema today, so this closes a trap rather than
  changing behaviour. It is withheld from the upstreams nobody here can vouch for: per-user local
  runners (which never come through this path anyway) and the operator-hosted `bifrost` / `litellm`
  gateways, whose model ids are the operator's own aliases and routinely front an Ollama or vLLM
  model that answers a `json_schema` request with a 400.
  
  **The `/models` catalog reads what it was dropping**: the conditional `overrides` pricing bands
  (folded to their maximum), both cache classes and the 1-hour write fallback, `expiration_date` and
  `canonical_slug`. A published cache rate now reaches the spend table instead of the derived
  multiplier, unless it is zero, which cannot be told apart from a placeholder for a class the
  gateway does not bill separately and would meter every cache hit free. A model's withdrawal date
  is shown in the catalog picker.
  
  **Prompt caching is no longer reported as absent for every gateway model.** `providerCachePolicy`
  takes the model, so an `openrouter:deepseek/…` slug resolves to the policy stated for its vendor
  prefix. Those are stated per prefix rather than borrowed from the direct provider of the same
  name, because the two genuinely differ: OpenRouter's Moonshot route caches automatically while our
  direct `moonshot` does not, and its Alibaba route needs explicit breakpoints while direct Qwen
  does not. Anthropic (and now Qwen) behind a gateway stays `none`, because nothing on that path
  sends `cache_control`. **Break:** the rule moved from `@cat-factory/kernel` to
  `@cat-factory/contracts` (kernel re-exports it unchanged) so the SPA can read the same function
  instead of mirroring it in a Vue constant, which had already drifted.
  
  **Two new env vars, because both routing constraints can empty the upstream pool.**
  `OPENROUTER_DATA_COLLECTION` (default `deny`, stricter than the vendor's own) is whether OpenRouter
  may route to a prompt-retaining upstream; `OPENROUTER_REQUIRE_PARAMETERS` (default `true`) is
  whether it must route only to an upstream advertising every parameter the request carries. A pool
  narrowed to nothing is a 404, not a degraded call, so the proxy recognises that refusal and records
  which constraint could have caused it: the gateway cannot say, since our request is the only place
  both are stated.
  
  **New check `scripts/check-openrouter-pins.mjs`** re-reads the live catalogue against the spend
  table's pinned slugs, comparing all three pinned classes: input, output, and the cache-READ rate a
  row names only where the vendor departs from the derived floor (so nothing else follows it when the
  vendor moves). Its runs found four pins metering below the live rate, one
  (`deepseek/deepseek-v4-pro`) by nearly 3x; all four are repinned here.
  
  **Reported cost and upstream are rendered**, in the observability panel's call list: the upstream
  beside `provider:model`, the gateway's own figure in the expanded row. They stay out of the spend
  rollups, which remain derived end to end, because a rollup mixing a measured figure for one
  provider's rows with an estimate for the rest answers a different question per row.
  
  **The inline instrumented provider now REFUSES to stream** rather than passing an unrecorded call
  through. Nothing inline streams today (the recorder hard-codes `streaming: false` for that reason),
  and a streamed call would have reached no sink at all, which downstream is indistinguishable from a
  step that spent nothing.
- Updated dependencies [dc4a5d9]
- Updated dependencies [4d999cb]
  - @cat-factory/contracts@0.335.0

## 0.288.2

### Patch Changes

- 0f426b3: Refresh the dependency tree and the bundled agent CLIs.
  
  **Direct ranges plus a lockfile re-resolution from an empty tree**, so transitives move to the
  newest release each declared range already admits, under the `minimumReleaseAge` gate:
  
  - **Direct**: `ai@^7.0.84 → ^7.0.85`, `@ai-sdk/anthropic@^4.0.45 → ^4.0.46`,
    `@ai-sdk/openai@^4.0.51 → ^4.0.52`, `@ai-sdk/openai-compatible@^3.0.40 → ^3.0.41`,
    `@ai-sdk/provider@^4.0.8 → ^4.0.9`, `@ai-sdk/amazon-bedrock@^5.0.67 → ^5.0.68`,
    `happy-dom@^20.11.15 → ^20.12.0`, `pg-boss@^12.28.1 → ^12.29.0`,
    `layered-loader@^16.1.0 → ^16.1.1`. The whole `@ai-sdk` line and `ai` were named as
    age-blocked by the previous round and have now aged past the window. `layered-loader`
    16.1.1 is 23 hours old and would miss it, but the package is ours and sits on
    `minimumReleaseAgeExclude`, which is exactly the case that list exists for.
  - **Transitives the re-resolve moved**, 32 resolved entries added against 32 removed:
    `zod@4.5.2 → 4.5.4`, `@ai-sdk/gateway@4.0.68 → 4.0.69`,
    `@ai-sdk/provider-utils@5.0.33 → 5.0.34`, `qs@6.15.3 → 6.16.0`,
    `serialize-javascript@7.1.0 → 7.1.1`, `type-fest@5.8.0 → 5.9.0`, `ignore@7.0.6 → 7.0.7`,
    `electron-to-chromium@1.5.416 → 1.5.417`.
  
  The tree is structurally unchanged: 1434 distinct names and 1967 resolved entries on both
  sides, with no name added and none removed. The two-`zod` split the previous round introduced
  holds along the same seam: `@cloudflare/vitest-pool-workers` keeps its hard-pinned `4.4.3` for
  its own config validation, and every app-reachable consumer (the AI SDK family,
  `@modelcontextprotocol/sdk`, `drizzle-orm`) moves to `4.5.4` together, so a schema built in one
  module is still read by the same identity in another.
  
  **The agent CLIs**: Claude Code `2.1.251 → 2.1.252` and Codex `0.151.0 → 0.152.0`, both taken
  at their newest under the Dockerfile's standing exemption from the age window (2.1.252 is 17
  hours old, 0.152.0 is 8). That exemption covers exactly those three pins and is an explicit
  call re-made on each bump. Pi is already newest at `0.84.4`, as are both Pi extensions at
  `2.8.0`, and the extensions are held to the ordinary window regardless.
  
  The executor image tag rolls to `1.145.0` for the two CLI pins, because republishing over a
  live tag does not roll a deployment out. The deploy image is untouched at `0.6.1`: nothing
  under `backend/internal/deploy-harness/` moved.
  
  **Held back by the age window rather than by a compatibility call**, and takeable next round:
  `ai@7.0.87` with `@ai-sdk/openai@4.0.53` and `@ai-sdk/amazon-bedrock@5.0.69` beside it (all
  published late on 2026-08-31), `@aws-sdk/client-s3@3.1123.0`, `knip@6.34.0`, `undici@8.10.1`,
  and the OpenTelemetry line (`@opentelemetry/sdk-*` and `resources` at 2.11.0, the two OTLP
  exporters at 0.222.0).
  
  **Held by a deliberate call**, unchanged: `wrangler` stays at `4.124.0` and
  `@cloudflare/workers-types` at `5.20260815.1` for the sixth round running, because
  `@cloudflare/vitest-pool-workers@0.22.0` is still the newest pool and still pins that exact
  wrangler, and the types are derived from the `workerd@1.20260815.1` it brings. `4.127.1` is
  available and would split the runtime the tests prove from the runtime that ships. Drizzle
  stays at `1.0.0-rc.4`: still only per-commit `rc.5` snapshots. The frontend layer stays on
  `typescript@^6.0.3` while the rest of the tree is on `7.0.2`, which is why sherif ignores that
  name. The `node:26-trixie-slim` base digest and the `searxng` tag in the local compose stack
  are both already the newest published.

## 0.288.1

### Patch Changes

- 332ef26: Refresh the dependency tree, the agent CLIs and the local web-search image.
  
  **Direct ranges plus a lockfile re-resolution from an empty tree**, so transitives move to the
  newest release each declared range already admits, under the `minimumReleaseAge` gate:
  
  - **Direct**: `ai@^7.0.83 → ^7.0.84`, `@ai-sdk/anthropic@^4.0.44 → ^4.0.45`,
    `@ai-sdk/openai@^4.0.50 → ^4.0.51`, `@ai-sdk/openai-compatible@^3.0.39 → ^3.0.40`,
    `@ai-sdk/amazon-bedrock@^5.0.66 → ^5.0.67`, `@aws-sdk/client-s3@^3.1120.0 → ^3.1121.0`,
    `happy-dom@^20.11.12 → ^20.11.15`, `knip@^6.32.3 → ^6.33.0`, `pg-boss@^12.28.0 → ^12.28.1`.
    Every one of these was named as held back by the age window in the previous round and has now
    aged past it.
  - **Transitives the re-resolve moved**, 42 resolved entries added against 43 removed:
    `oxc-parser@0.143.0 → 0.147.0` with its 19 platform bindings, `@ai-sdk/gateway@4.0.68`,
    `@ai-sdk/provider-utils@5.0.33`, `express-rate-limit@8.7.0`, `fastq@1.20.3`,
    `formatly@0.3.0 → 0.7.0` (knip's own range), `ip-address@10.7.0`, `json-rpc-2.0@1.8.0`,
    `open@11.0.2`, `powershell-utils@0.2.1`, `pretty-bytes@7.1.2`, `pretty-ms@9.3.1`,
    `@iconify/collections@1.0.730`.
  
  The tree stays at 1387 distinct names on both sides, and 1614 resolved entries becomes 1613:
  `@oxc-project/types` collapses from three copies to two and `get-tsconfig` from two to one, while
  `zod` gains a second.
  
  **That second `zod` is deliberate and is worth knowing about**, because a duplicated singleton is
  usually a bug here. No workspace package declares `zod`, so every copy of it fills an
  auto-installed optional peer slot, and until now the exact `zod@4.4.3` that
  `@cloudflare/vitest-pool-workers@0.22.0` pins as a hard dependency was the only version in the
  tree, which dragged every other consumer onto it. `zod@4.5.2` has now aged past the window, so the
  peer slots take it and the pool's pin no longer speaks for the whole graph. The split is along a
  seam nothing crosses: `4.4.3` is reachable only from the vitest pool, which uses it to validate its
  own config, and everything app-reachable (the AI SDK family, `@modelcontextprotocol/sdk`,
  `drizzle-orm`) moves to `4.5.2` together, so there is still exactly one `zod` identity in every
  place a schema is built in one module and read in another. Do not "fix" this with a top-level
  override pinning `4.4.3`: that would freeze the whole tree on a decision that belongs to the test
  pool, which is the mistake the `wrangler` note in `pnpm-workspace.yaml` exists to prevent.
  
  **Held back by the age window rather than by a compatibility call**, and takeable next round:
  `ai@7.0.85` and the whole `@ai-sdk` line beside it (`anthropic@4.0.46`, `openai@4.0.52`,
  `openai-compatible@3.0.41`, `amazon-bedrock@5.0.68`) were all published about six hours ago, and
  `happy-dom@20.12.0` misses by two and a half hours.
  
  **The agent CLIs**: Codex `0.150.1 → 0.151.0`, and both Pi extensions `2.7.1 → 2.8.0`. Pi
  (`0.84.4`) and Claude Code (`2.1.251`) are already at their newest. The Dockerfile's standing
  exemption that lets the three CLI pins run ahead of the age window is not exercised this round:
  every version taken here has aged past it on its own, the extensions included, which is the rule
  they are held to anyway.
  
  The executor image tag rolls to `1.144.0` for those pins, because republishing over a live tag does
  not roll a deployment out. The deploy image is unchanged and stays at `0.6.1`: nothing under
  `backend/internal/deploy-harness/` moved, and its `kubectl`/`kustomize`/`helm` pins are managed
  deliberately rather than swept (`kubectl` has a `v1.37.0` available against the pinned `v1.36.4`,
  which is a call for its own change).
  
  **The `searxng` image in the local compose stack takes `2026.8.29-d226b78bc`**, 29 hours old, after
  holding two rounds at `2026.8.22-9fea41204` for tags that kept landing an hour or two short of the
  window. The `node:26-trixie-slim` digest both runner Dockerfiles pin does not move: the tag still
  resolves to `sha256:c0753125` (Node 26.8.1), unchanged since 2026-08-27.
  
  **Standing holds, restated so the next round need not re-derive them**: `wrangler` and
  `@cloudflare/workers-types` do not move for the fifth round running, because
  `@cloudflare/vitest-pool-workers@0.22.0` is still the newest pool and still pins `wrangler@4.124.0`
  exactly, and the types version is the workerd date that pin resolves to. `drizzle-orm` and
  `drizzle-kit` stay at `1.0.0-rc.4`: the only newer publishes are per-commit `rc.5` snapshots, not a
  release to pin against. The frontend keeps `typescript@^6.0.3` against the root's `7.0.2` because
  `vue-tsc@3.3.11` is what pairs with it, so moving it is a Nuxt-toolchain decision rather than a
  sweep. The Java SDK moves nothing: jackson, junit, jspecify and every build plugin are already at
  their newest stable on Maven Central, and Go and Python have no dependencies by design.

<!-- archived-releases -->

Older releases: [`CHANGELOG-ARCHIVE.md`](./CHANGELOG-ARCHIVE.md).
