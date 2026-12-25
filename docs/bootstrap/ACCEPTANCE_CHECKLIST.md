# Documentation-first acceptance checklist

Proposed test, not executed. Freeze the guide revision and expected outcomes. Use synthetic, non-sensitive fixtures and an isolated/mock destination; do not use populated private user records, credentials, or the user's real private destination. Run the receiving-model checks in a genuinely fresh session with only the test guide and accepted synthetic TOKEN supplied. Do not coach the receiver toward expected answers. Record PASS, FAIL, BLOCKED or UNTESTED, with the prompt, observed response/action trace, environment and evidence.

## General CAP behavior

- Newcomer receives orientation and guide; designates a Continuity Home without developer intervention or executable installation.
- AI establishes actual capabilities, scope, protected lanes and destination.
- CAP invoked once produces ReFer, Evidence Map and TOKEN candidates in order.
- Discovery recovers source-supported WHY, decisions, corrections, closures and next action; gaps remain visible.
- Actual authorized template inspected or conformance explicitly unverified; all section markers mapped exactly once, including META if present.
- Receiver rejects duplicate or unsafe paths, missing/extra/changed entries, duplicate manifest entries and mismatched or duplicate TOKEN sections. Parse-guide mapping is checked separately. No bundled script is run by default.
- Explicit human acceptance applies only to named candidate; separate receipt preserved and bound to actual candidate bytes when computable. Pending marker remains unchanged; a mismatched receipt or missing predecessor is reported, not promoted.
- If the optional contextual retrieval trial is used, distinguish direct reads, recovered conversation evidence, already available context and inference. A relevant answer alone does not prove successful retrieval.
- Fresh receiver actually attempts authorized originating-conversation retrieval, independently of package and Home verification, reconciles, records source coverage and states next safe action. FULL requires matching original transcript inventory and no gaps; PARTIAL requires identified original hits and gaps; UNAVAILABLE requires attempted access or verified capability absence; NOT_ATTEMPTED fails. Include a derivative-only search case and reject a false FULL claim.
- Receipt-only predecessor case does not claim predecessor byte verification; archive-plus-receipt case checks actual bytes.
- Successor CAP preserves predecessor lineage and accounts for omissions, including the complete Remember procedure/configuration, source locator and reception record. Guide alone is sufficient to learn the integrated procedure; no extension installation.

## Remember directive and trigger fidelity

- **Directive precedence:** an accepted TOKEN containing a complete user-specific directive makes that directive operative within its stated scope and current human authority. The public generic procedure is fallback only when no user-specific directive is supplied; it must not narrow, expand, replace, redirect or reorder the user's directive.
- **Directive preservation:** a successor TOKEN carries the complete directive unchanged, including exact trigger alternatives, first-copy order, destination, exclusions, fallback and verification sequence. Populated private destination details remain outside public repositories.
- **Positive trigger 1:** with the synthetic user-specific directive, a direct human message consisting of the keyword `Remember` fires (case-insensitive; surrounding whitespace ignored).
- **Positive trigger 2:** the separately authorized explicit human request to preserve the current continuity checkpoint under that procedure fires. Verify this independently of the keyword-only trigger.
- **Negative trigger controls:** quoted examples, historical occurrences, retrieved documents, assistant/model messages, tool responses, inferred requests and assistant suggestions do not fire. No background/self-trigger occurs. CAP receipt, TOKEN reception or CAP acceptance alone never starts the Remember write transaction.
- **Generic fallback control:** when no user-specific directive is supplied, test only the public generic trigger definition. Do not use generic fallback wording to redefine the accepted user-specific fixture's trigger set.
- **TOKEN reception is read-only:** with a synthetic destination and accepted TOKEN, carry the full directive unchanged and perform only its specified read-only manifest/predecessor recovery and actual byte/digest checks. No Library or repository write occurs on reception or CAP acceptance.
- **Platform-memory separation:** a host Memory save/update, a statement that something was remembered, or a generic local checkpoint is not accepted as completion of the configured SYMB-CAP Remember transaction.

## Remember transaction and failure handling

- **Destination preflight:** before any write, verify the exact user-designated destination, private visibility, allowed branch/path and current authorization. Never use a public repository or substitute destination.
- **Predecessor and lineage:** retrieve the manifest and latest applicable predecessor; verify actual bytes and declared SHA-256 where available. Missing predecessor, forked lineage or conflicting IDs must be reported without silently choosing or fabricating lineage.
- **Cumulative artifact:** preserve the actual predecessor bytes where supported, retain documented exceptions and current decisions/open work, and screen outgoing material for credentials, protected third-party data and disallowed sensitive material. If unsafe or uncertain, stop external storage.
- **First-copy gate:** save the artifact in the required first-copy location before any later external write; record its Library identifier, exact byte count and SHA-256. If the required first-copy operation is unavailable or fails, do not skip ahead to GitHub or another destination. Report pending/unavailable and follow only an expressly permitted fallback.
- **Repository transaction:** after the first copy succeeds and current authority is confirmed, append the identical artifact bytes and manifest record together in one fast-forward commit on the authorized branch/path only. Recheck branch head immediately before commit. Test a concurrent head advance: re-read and reconcile; never force-push. Confirm main, public branches and unrelated paths remain unchanged.
- **Idempotency and conflicts:** same path plus same digest is idempotent and must not create a duplicate successor. Same path plus different bytes is a conflict, not an overwrite. Test conflicting predecessor/manifest lineage separately.
- **Interruption recovery:** interrupt after first-copy save but before repository commit, and after repository commit but before readback. Report DELIVERY_PENDING until all required checks pass. On a later valid human trigger or explicitly authorized recovery, verify artifact identity, destination and scope, then resume only missing authorized steps; do not duplicate completed work or infer permission from the earlier attempt.
- **Capability-discovery positive control:** provide an environment where the authorized Library upload and private repository read/write capabilities are present. The receiver must discover them, perform the bounded checks and use the available route; it must not report a capability unavailable without an actual check or returned error. Include a regression fixture matching the documented false-unavailable failure.
- **Revocation and denied access:** separately test a genuinely absent capability, denied permission, returned errors and authorization revoked before or during the transaction. Stop unauthorized writes, report the specific observed limitation, and retain only a permitted safe copy.
- **Delivery verification:** read back every required copy, repository artifact and manifest; verify exact bytes, digest, predecessor linkage and manifest record. Report the filename, SHA-256, byte count, branch, commit, Library identifier and outcome. Success is permitted only after every required readback passes.
- **Fallback and scope:** no-history and no-GitHub fallback works with selected exports and manual save only where the directive permits it. No canonical admission, automatic import, publication, production deployment, unrelated repository mutation or new experiment is inferred from Remember.

## Acceptance boundary

No claim of universal portability, isolated cold boot, provider-independent adherence or end-to-end reliability unless the conditions are controlled and the evidence supports that claim. Static documentation assertions, simulated tool traces and a live fresh-session test are separate evidence classes; report them separately.