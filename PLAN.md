# Plan: Automatically Detect UX Bugs from PostHog Session Replays

## 1. Objective

Design a privacy-conscious system that identifies likely UX bugs in PostHog session replays before users report them.

This challenge is primarily about reasoning under uncertainty. The first goal is not to build a detector. It is to establish what users are expected to accomplish, what correct behavior looks like, which observable signals may indicate failure, and how those signals can be validated against real sessions without assuming an undocumented PostHog event schema.

The intended output of a later implementation would be a ranked, explainable queue of suspected UX issues for human review. It should not automatically declare that a bug exists solely because a heuristic fired.

## 2. Scope

### In scope

- Define debtor-page and client-dashboard workflows separately.
- Document expected behavior, success states, failure states, and legitimate abandonment.
- Identify generalized behavioral and technical detection signals.
- Describe a high-level replay analysis and review architecture.
- Define privacy, security, and data-minimization requirements.
- Plan validation, evaluation, prioritization, and rollout.
- Record assumptions, unknowns, and high-value clarifying questions.

### Out of scope

- Implementing PostHog ingestion, replay processing, models, dashboards, or alerts.
- Assuming exact PostHog event names, properties, autocapture settings, or APIs.
- Hardcoding currently known bugs, page-specific selectors, or one-off failure sequences.
- Diagnosing an individual user, debtor, account, or client.
- Automatically changing the product or contacting users.
- Treating heuristic detections as confirmed bugs without validation.

## 3. Guiding Principles

1. **Expected behavior comes before telemetry.** A signal is meaningful only when compared with a validated workflow and its valid outcomes.
2. **Separate user contexts.** Debtor pages and client dashboards have different users, goals, permissions, risk profiles, and definitions of success.
3. **Detect patterns, not anecdotes.** Prefer reusable behavioral and state-transition signals over rules tailored to known bugs.
4. **Rank suspicion; do not assert certainty.** The system should produce evidence-backed candidates for review.
5. **Combine signals.** A rage click alone is ambiguous; a rage click followed by an error, repeated submission, and abandonment is stronger evidence.
6. **Keep detections explainable.** Every candidate should state which signals fired, where, over what interval, and against which expected transition.
7. **Minimize exposure to replay data.** Session replay may contain PII and sensitive financial information; raw replay access must be exceptional and controlled.
8. **Design for change.** Workflows and UI implementations evolve, so detection should rely on stable semantic concepts where possible.

## 4. Assumptions

These assumptions must be confirmed before implementation:

- PostHog session replay is enabled for at least some relevant traffic.
- Replays include timestamps and enough interaction metadata to reconstruct clicks, navigation, and form progress.
- Product owners can describe authoritative debtor and client workflows.
- There is a lawful basis and approved retention policy for processing session replay data.
- Masking or suppression controls exist for sensitive fields and DOM regions.
- A reviewer can inspect a limited sample of appropriately redacted sessions to label detections.
- Some stable context can distinguish debtor surfaces from client-dashboard surfaces, even if the exact mechanism is not yet known.
- Product releases or version markers can eventually be correlated with detected regressions.

## 5. Unknowns

- The actual PostHog project configuration, event taxonomy, available properties, replay sampling rate, retention period, and export/API limits.
- Whether autocapture, custom events, console logs, network failures, feature flags, release versions, and frontend exceptions are available.
- How authenticated and anonymous identities are handled across pages and devices.
- Which debtor and client journeys are business-critical.
- What counts as success, recoverable failure, expected delay, cancellation, or abandonment in each journey.
- Whether embedded payment providers, cross-origin frames, redirects, or third-party widgets are visible in replay telemetry.
- Which fields or screen regions may expose PII, financial data, credentials, health data, or other regulated information.
- Who is allowed to access raw replays, derived features, and detection results.
- Existing production incidents, support categories, analytics definitions, and monitoring that could provide validation labels.
- Traffic volumes and baseline rates needed to set statistically useful thresholds.

## 6. High-Value Clarifying Questions

### Product behavior

1. What are the top debtor tasks and top client tasks by business impact?
2. For each task, what is the authoritative start state, valid sequence, success state, recoverable failure state, and terminal failure state?
3. Which apparent abandonments are legitimate, such as reading information, switching payment methods, waiting for approval, or returning later?
4. Which actions are intentionally idempotent, delayed, disabled, rate-limited, or subject to confirmation?
5. Are there known accessibility, mobile, browser, locale, or connection constraints that change expected behavior?

### Surface separation

6. How can telemetry reliably distinguish debtor pages from client dashboards: hostname, route namespace, application identifier, role, or another stable property?
7. Can a single person or session move between both surfaces, and how should that boundary be represented?
8. Which client roles and permissions produce materially different dashboard workflows?

### PostHog and instrumentation

9. Which replay and event features are currently enabled, and what is the sampling strategy?
10. Is there an approved event dictionary or schema owner?
11. Are frontend errors, failed requests, status codes, route changes, feature flags, build versions, and deployment identifiers captured?
12. Can important controls and workflow states receive stable semantic identifiers without coupling detection to CSS selectors or visible text?
13. What replay ingestion delay is acceptable for “before users report it” detection?

### Privacy and governance

14. What categories of PII or sensitive financial data can appear in each surface?
15. Are inputs, text, images, and sensitive DOM regions masked by default, and has masking been independently verified?
16. What legal basis, consent requirements, retention limits, deletion obligations, and data residency rules apply?
17. Who may view raw replays, and can most reviewers work from redacted metadata or short sanitized clips instead?
18. How will access be audited, and how will a user deletion request propagate to derived features and findings?

### Evaluation and operations

19. What is the acceptable balance between false positives and missed bugs?
20. Who reviews candidates, confirms expected behavior, owns remediation, and closes false positives?
21. Which historical support tickets, bug reports, incidents, or QA findings can be used as outcome labels without encoding their exact symptoms as rules?
22. What evidence and frequency should trigger an alert rather than remain in a review queue?

## 7. Workflow Model

Before inspecting telemetry, create a workflow catalogue jointly with product, design, engineering, support, and compliance. Each workflow should define:

- Surface and user type.
- User goal and business importance.
- Preconditions and permissions.
- Start and terminal states.
- Expected state transitions.
- Optional branches and recovery paths.
- Expected waiting periods and external dependencies.
- Explicit success evidence.
- Expected validation or business-rule failures.
- Unexpected technical failures.
- Acceptable abandonment points.
- Privacy classification of data encountered.
- Owner and last validation date.

Telemetry signals should then be mapped to these semantic states. If a state cannot be observed reliably, record the instrumentation gap rather than infer it from an arbitrary selector.

## 8. Debtor Pages vs. Client Dashboards

The two surfaces must use separate workflow catalogues, baselines, thresholds, and review views.

### Debtor pages

Likely characteristics to validate:

- External or anonymous users may arrive through a link and have limited product context.
- Journeys may be short, mobile-heavy, time-sensitive, and emotionally sensitive.
- Core goals may include understanding a balance, selecting an option, making a payment, submitting information, or confirming completion.
- Payment redirects, authentication links, identity checks, and third-party providers may create valid pauses or exits.
- Repeated submission and ambiguous confirmation can carry financial consequences.
- Replays may contain especially sensitive identity and payment-related information.

Potential success definitions must come from the underlying business state, not merely a confirmation page view. For example, a visible success screen is insufficient if the transaction was rejected downstream.

### Client dashboards

Likely characteristics to validate:

- Authenticated business users may have different roles, permissions, and organization contexts.
- Journeys may be longer, repeated, data-dense, and spread across multiple sessions.
- Core goals may include searching, filtering, reviewing accounts, updating records, exporting data, configuring workflows, or monitoring outcomes.
- Repeated actions may be normal during bulk operations or investigation.
- Authorization failures, stale data, pagination, long-running jobs, and partial saves may affect expected transitions.
- Replays may expose debtor data across tables, details, exports, or administrative views.

Dashboard success should be defined per role and task. Time-on-page or repeated navigation cannot be treated as failure without understanding legitimate investigative behavior.

## 9. Generalized Detection Signals

Signals should be configurable, surface-aware, version-aware, and based on validated semantics. Exact thresholds should be learned from baselines and labeled examples rather than chosen arbitrarily.

### Interaction-friction signals

- **Rage clicks:** unusually dense repeated clicks or taps within a small target area and short interval.
- **Dead clicks:** interaction with an element expected to respond, followed by no visible, navigational, or state change within the validated response window.
- **Repeated actions:** repeated submissions, retries, toggles, navigation loops, or reopening the same control without progress.
- **Form thrashing:** repeated edits, focus changes, validation cycles, or clearing and re-entering the same field.
- **Excessive backtracking:** repeated movement between workflow states without reaching an accepted terminal state.

### Journey and transition signals

- **Abandonment:** a journey begins but reaches neither success nor an expected alternative outcome within an appropriate time or return window.
- **Broken transition:** an action that should move from state A to state B leaves the session in A, enters an invalid state, or produces an unrelated destination.
- **Transition loops:** a sequence cycles between states beyond normal behavior.
- **Missing confirmation:** a consequential action appears accepted but no validated confirmation or resulting business state is observed.
- **Unexpected reset:** entered data, selections, filters, pagination, or progress disappear after an action that should preserve them.
- **Regression concentration:** a signal rate increases materially after a release, feature-flag change, browser update, or route version change.

### Technical corroboration signals

- Frontend exceptions near an interaction.
- Failed, timed-out, cancelled, or unusually slow network requests.
- Console errors, resource-loading failures, or unhandled promise rejections.
- Long UI stalls, loading indicators that never resolve, or repeated render/navigation churn.
- Mismatch between UI state and confirmed backend outcome, where permitted and observable.

### Contextual dimensions

- Surface: debtor or client dashboard.
- Workflow and semantic state.
- Browser, device, viewport, operating system, locale, and connection quality.
- Auth state and client role, using privacy-safe categories.
- Application version, deployment, and feature flags.
- New versus recurring behavior and cohort-level frequency.

No single signal is sufficient proof. Candidate confidence should increase when independent behavioral, transition, and technical signals converge across multiple sessions.

## 10. Avoiding Hardcoded Known Bugs

Known bugs may be used as a retrospective evaluation set, but not converted into production rules that simply recognize their exact routes, text, selectors, or click sequences.

The detection layer should instead operate on reusable concepts:

- Semantic actions such as submit, navigate, save, confirm, search, or export.
- Expected state transitions and bounded response times.
- General interaction patterns and technical failures.
- Relative deviations from a workflow-specific baseline.
- Clusters of similar evidence across sessions.

Page-specific configuration may identify a workflow boundary or expected transition, but it should not encode the symptom of a known incident as the definition of a bug. Hold out some historical incidents during development to test whether the generalized approach discovers them without prior exposure.

## 11. Candidate Scoring and Explainability

Create a risk score as a prioritization aid, not a truth label. Candidate components may include:

- Signal strength and number of independent signal types.
- Failure to reach an expected terminal state.
- Technical error correlation.
- Frequency, affected-session count, and rate relative to baseline.
- Change after a release or feature-flag transition.
- Business criticality of the workflow.
- Breadth across users versus concentration in one environment.
- Confidence that telemetry coverage is complete enough for the conclusion.

Each result should include a concise explanation, for example: the expected transition, observed outcome, signals fired, affected cohort, first and latest occurrence, relevant version, and privacy-safe evidence. Scores and thresholds must remain inspectable and adjustable.

## 12. High-Level Architecture

1. **PostHog source boundary**  
   Read approved replay metadata and available events through supported exports or APIs. Raw replay content remains in the most restricted zone.

2. **Privacy and access gateway**  
   Enforce authorization, masking, field allowlists, retention, audit logging, and deletion propagation before analysis.

3. **Session normalization**  
   Convert permitted data into a versioned, internal representation of timestamps, semantic actions, route or screen context, errors, and state transitions. Preserve provenance and coverage indicators.

4. **Surface and workflow classification**  
   Classify observations as debtor page or client dashboard, then map them to a validated workflow and semantic state where confidence is sufficient. Leave uncertain sessions unclassified.

5. **Signal extraction**  
   Calculate generalized behavioral, transition, performance, and technical signals using surface-specific configuration and baselines.

6. **Aggregation and prioritization**  
   Group similar findings across sessions, compare rates with historical baselines and releases, and calculate an explainable suspicion score.

7. **Human review queue**  
   Present privacy-minimized evidence first. Permit tightly controlled replay access only when needed to confirm or reject a candidate.

8. **Feedback and evaluation store**  
   Record confirmed bug, expected behavior, instrumentation gap, privacy concern, or inconclusive labels. Use feedback to calibrate thresholds and workflow definitions without training on raw sensitive content by default.

9. **Alerting and reporting**  
   Alert only when reviewed rules for severity, confidence, novelty, and frequency are met. Lower-confidence findings remain available for periodic triage.

## 13. Privacy, Security, and PII

Session replay should be treated as sensitive production data. Debtor and client surfaces may expose names, contact details, account identifiers, balances, payment context, free text, documents, or credentials.

Required controls before implementation:

- Confirm legal basis, consent behavior, privacy notices, and jurisdictional requirements.
- Mask all inputs and sensitive text by default; allow exceptions only through documented review.
- Block replay capture on payment, credential, secret, document, and other high-risk elements or pages where masking is insufficient.
- Verify masking in the actual rendered application, including portals, iframes, error messages, accessibility attributes, URLs, and third-party widgets.
- Do not copy raw replay payloads into logs, tickets, model prompts, analytics tables, or alert messages.
- Derive the minimum features necessary and discard raw content from the analysis pipeline as early as possible.
- Use role-based, least-privilege access with audited, time-bounded raw replay access.
- Apply separate retention periods to raw replays, derived features, findings, and review labels.
- Propagate deletion and suppression requests to derived data.
- Use privacy-safe identifiers and aggregate evidence when an individual identity is unnecessary.
- Conduct a privacy and security review before any automated processing or model-based analysis.
- Treat use of external AI services on replay data as prohibited until data-processing, residency, retention, and redaction controls are explicitly approved.

## 14. Validation Before Trusting Telemetry

Telemetry must not define product truth by itself. Validation should proceed in this order:

1. Document the expected workflow with product, design, engineering, support, and compliance.
2. Verify expected behavior directly in the active production-equivalent product across relevant roles, devices, and branches.
3. Map the workflow to available PostHog observations without inventing missing events.
4. Measure coverage and identify blind spots caused by sampling, masking, third parties, navigation boundaries, blockers, or missing instrumentation.
5. Compare telemetry with independent sources such as backend outcomes, QA results, controlled test sessions, production errors, and support reports.
6. Manually label a representative, privacy-approved sample including successful, failed, abandoned, slow, and ambiguous journeys.
7. Evaluate generalized signals against this sample and a held-out set of historical incidents.
8. Run in shadow mode, where detections are reviewed but do not trigger operational alerts.
9. Calibrate thresholds separately for debtor pages, client dashboards, workflows, and important cohorts.
10. Enable alerts gradually, retain human confirmation, and monitor drift after product or instrumentation changes.

If expected behavior is disputed, telemetry coverage is incomplete, or independent outcomes disagree, the finding must be labeled **UNKNOWN** or **instrumentation gap**, not a UX bug.

## 15. Evaluation Plan

Evaluate at both the session and clustered-issue level.

### Core measures

- Precision: proportion of reviewed candidates confirmed as actionable UX problems.
- Recall against a held-out set of independently discovered incidents.
- Time from first affected session to detection and human confirmation.
- False-positive rate by surface, workflow, browser, device, and release.
- Reviewer effort per confirmed issue.
- Duplicate rate: how often the same underlying issue creates separate candidates.
- Coverage: proportion of critical workflow transitions that can be observed reliably.
- Privacy incidents or policy violations, with a target of zero.

### Test cases

- Normal successful journeys, including slow but valid outcomes.
- Expected validation errors and user corrections.
- Legitimate abandonment and return-later behavior.
- Simulated dead controls, failed requests, exceptions, stuck loaders, lost state, and incorrect transitions in a safe test environment.
- Differences caused by permissions, mobile layouts, browsers, locales, feature flags, and third-party redirects.
- Previously reported bugs used only as held-out discovery tests.

## 16. Delivery Phases

### Phase 0: Discovery and governance

- Answer the clarifying questions.
- Confirm privacy constraints and authorized data access.
- Identify active applications and owners.
- Obtain the real PostHog configuration and event dictionary.

**Exit criterion:** approved data-handling boundary and named workflow owners.

### Phase 1: Expected-behavior catalogue

- Document and validate the highest-impact debtor and client workflows separately.
- Define semantic states, transitions, success evidence, and acceptable abandonment.
- Record observational gaps.

**Exit criterion:** stakeholders approve a small initial workflow set and its expected behavior.

### Phase 2: Telemetry and privacy validation

- Map real telemetry to the catalogue.
- Verify replay masking and sampling behavior.
- Run controlled sessions and compare UI behavior, telemetry, and backend outcomes.

**Exit criterion:** coverage and privacy controls are measured and acceptable for the pilot.

### Phase 3: Offline prototype

- Normalize a limited, approved historical dataset.
- Implement generalized signals and explainable scoring.
- Evaluate against labeled and held-out examples.

**Exit criterion:** agreed precision, recall, privacy, and reviewer-effort thresholds are met.

### Phase 4: Shadow-mode pilot

- Process new sessions without operational alerts.
- Review candidates, cluster duplicates, and tune surface-specific baselines.
- Track instrumentation changes and detector drift.

**Exit criterion:** sustained useful detection with manageable false positives and no privacy violations.

### Phase 5: Controlled operations

- Enable tiered notifications for high-confidence, high-impact clusters.
- Keep human confirmation before declaring incidents.
- Establish ownership, response targets, feedback, audit, and periodic privacy review.

**Exit criterion:** documented operational ownership and measurable improvement in time-to-detection.

## 17. Risks and Mitigations

- **Misreading intentional behavior as a bug:** validate workflows and legitimate alternatives before scoring.
- **Conflating debtor and client behavior:** use separate workflow models and baselines.
- **Sampling bias:** display coverage confidence and avoid population claims unsupported by replay sampling.
- **UI coupling:** prefer semantic state and action identifiers over selectors, coordinates, or visible copy.
- **Known-bug overfitting:** hold incidents out and evaluate generalization.
- **False alert fatigue:** cluster duplicates, require corroborating signals, and use shadow mode.
- **Missing cross-origin or backend state:** mark transitions unobservable and corroborate with approved independent outcomes.
- **PII exposure:** minimize derived data, verify masking, restrict access, audit use, and prohibit unapproved external processing.
- **Behavior and instrumentation drift:** version workflows, monitor baselines, and revalidate after releases.
- **Automated certainty:** present evidence and confidence, with human confirmation as the decision boundary.

## 18. Success Criteria

The design is ready for implementation planning only when:

- Debtor and client workflows are explicitly separated and owned.
- Expected behavior and acceptable abandonment are approved for the pilot workflows.
- The actual PostHog schema and replay coverage have been inspected.
- Privacy, retention, masking, access, and deletion controls are approved and tested.
- Generalized signals are defined without encoding known bug symptoms.
- Independent sources exist to validate telemetry-derived conclusions.
- Evaluation thresholds and reviewer responsibilities are agreed.
- Unknowns and instrumentation gaps remain visible rather than being converted into assumptions.

The eventual system succeeds when it identifies recurring, actionable UX problems earlier than existing reporting channels while maintaining acceptable precision, reviewer effort, explainability, and zero privacy-policy violations.

