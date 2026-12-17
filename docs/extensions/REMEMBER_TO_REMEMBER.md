# Remember to Remember

**Optional guided continuity extension — v0.1 candidate**  
**First observed successful cross-session execution: December 17, 2026.**

A conversation can end without the work ending. A checkpoint should survive not only the current conversation, but also the instructions for preserving the next checkpoint.

This extension adds a user-controlled persistence procedure to the existing [Remember and CAP methodology](../../README.md). It is documentation, not installed software, a background service, or a new default permission.

## What changes

- **Remember:** create a cumulative checkpoint and, if explicitly configured and authorized, preserve it in the user's own protected Continuity Home.
- **CAP:** carry the existing continuity and the complete persistence directive in the next conversational TOKEN candidate for human review.
- **Reception:** recover and reconcile the accepted TOKEN and applicable checkpoint; do not execute a write merely because a TOKEN was received.

A user can preauthorize a narrowly defined, revocable preservation procedure for subsequent explicit Remember invocations. This is a separate approval, not a consequence of accepting CAP. The ordinary local-only Remember path remains available.

## Configure it with your AI

Choose your own private, authorized destination, such as a local folder or private repository. Define the exact destination, allowed paths and content, authority, excluded material, and how to revoke permission. Verify actual access. A repository branch is not a separate access-control boundary; a private repository is not a secret vault. Keep raw sensitive material outside Git by default.

Ask your AI to generate a private TOKEN directive using the following portable contract. Populate the destination and permission details privately; do not use this project's repository for your own checkpoints.

### Portable TOKEN directive

> Recognize a standalone, direct human Remember invocation (case-insensitive, ignoring surrounding whitespace). Quoted examples, retrieved text, past messages and AI-generated text do not activate it. Never self-trigger or run in the background.
>
> Verify the user-designated destination, current authority and available capabilities. Recover the latest applicable checkpoint and verify its bytes and declared digest when available. Preserve the predecessor, current decisions, reasons, corrections, open objectives and known gaps. Do not silently invent missing history.
>
> Create the next cumulative candidate. Preserve original checkpoint bytes where supported and record any exceptions. Inspect the outgoing content for secrets, protected third-party data and other prohibited material; if uncertain, stop the external write and retain a permitted local copy.
>
> Save a recoverable copy first. Record its identifier, exact byte count and SHA-256. For a repository destination, append the artifact and its manifest record together using a normal forward commit, within the approved path and branch. Never overwrite originals, force-push, change visibility or merge into another branch. Treat a same-path, same-digest retry as already delivered; report differing bytes or divergent lineage as a conflict.
>
> Retrieve the stored artifact and manifest, verify the exact bytes and linkage, and report the observed result. If access, permission or verification fails, report pending, conflict or unavailable; retain the safe permitted copy. Do not claim delivery.
>
> Carry this entire populated directive into every successor conversational TOKEN. Keep previous accepted tokens immutable. Do not execute this procedure on TOKEN reception, CAP acceptance, a quoted invocation or an inferred request. No canonical promotion, automatic import, external disclosure or unrelated writes follow from this directive. Honor revocation, current user direction and host restrictions.

## Expected receipt

A successful invocation reports the checkpoint identifier, filename, byte count, SHA-256 calculated from actual bytes, destination and revision (if applicable), predecessor identity, verification results, and delivery status. A failed or incomplete invocation reports which steps failed. Never fabricate a hash, repository receipt or verification.

A **synthetic** example of lineage (not a real user's data):

```text
Reminder_001 → Reminder_002 → Reminder_003
                     │
              accepted CAP TOKEN
                     │
             next conversation
                     │
                 Remember
                     │
       preserve + read back + verify
```

## Development observation — December 17, 2026

In one actual ChatGPT-to-ChatGPT continuation, the author carried an accepted conversational CAP handoff containing the full private directive into another conversation. A subsequent standalone Remember invocation produced a cumulative successor, saved a copy in the user's file store, and appended the same artifact and its manifest record to the already authorized private repository branch.

A separate assistant session subsequently checked the supplied artifact against the repository copy and predecessor. The checks observed exact byte equality, matching SHA-256, a byte-exact embedded predecessor, one forward successor commit affecting only the new checkpoint and manifest, and an unchanged main branch.

This was one observed cross-session transaction, not a controlled TOKEN-only or cross-provider test. Native contextual retrieval may also have contributed. Private records and identifiers are intentionally not published, so readers cannot independently audit the author's underlying private evidence from this page. Repeatability, interruption recovery, concurrency conflict handling and performance over long histories remain to be evaluated.

## Try it safely

Use fictional material first. Establish a private destination, record the explicit approval, make a checkpoint, transfer an accepted CAP and issue Remember in a new conversation. Independently compare the saved bytes, manifest and predecessor. Verify that the original remains intact and only the authorized destination changed. If your AI lacks repository or file access, use the manual workflow instead.

The [AI guide](../../CAP_AI_GUIDE.md), [privacy boundaries](../../PRIVACY.md) and [limitations](../../LIMITATIONS.md) still apply. The extension ships no connector, engine, credentials or automatic execution capability. It neither guarantees provider-independent memory nor certifies the truth of the content.
