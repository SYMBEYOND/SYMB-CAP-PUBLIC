# Remember to Remember

**Development history — original v0.1 candidate**  
**First observed successful cross-session execution: December 17, 2026.**

A conversation can end without the work ending. A checkpoint should survive not only the current conversation, but also the instructions for preserving the next checkpoint.

The original extension documented a user-controlled persistence procedure, now part of the [Remember and CAP methodology](../../README.md). It is documentation, not installed software, a background service, or a new default permission.

## Current procedure

The complete [Remember to Remember procedure](../../CAP_AI_GUIDE.md#remember-to-remember--integrated-checkpoint-preservation) is now integrated directly into the standard CAP AI guide. Use it as part of normal setup, without a separate extension or installation. The human's permission for external preservation remains separate, explicit and revocable. The historical development observation below is retained unchanged.

## Development observation — December 17, 2026

In one actual ChatGPT-to-ChatGPT continuation, the author carried an accepted conversational CAP handoff containing the full private directive into another conversation. A subsequent standalone Remember invocation produced a cumulative successor, saved a copy in the user's file store, and appended the same artifact and its manifest record to the already authorized private repository branch.

A separate assistant session subsequently checked the supplied artifact against the repository copy and predecessor. The checks observed exact byte equality, matching SHA-256, a byte-exact embedded predecessor, one forward successor commit affecting only the new checkpoint and manifest, and an unchanged main branch.

This was one observed cross-session transaction, not a controlled TOKEN-only or cross-provider test. Native contextual retrieval may also have contributed. Private records and identifiers are intentionally not published, so readers cannot independently audit the author's underlying private evidence from this page. Repeatability, interruption recovery, concurrency conflict handling and performance over long histories remain to be evaluated.

## Try it safely

Use fictional material first. Establish a private destination, record the explicit approval, make a checkpoint, transfer an accepted CAP and issue Remember in a new conversation. Independently compare the saved bytes, manifest and predecessor. Verify that the original remains intact and only the authorized destination changed. If your AI lacks repository or file access, use the manual workflow instead.

The [AI guide](../../CAP_AI_GUIDE.md), [privacy boundaries](../../PRIVACY.md) and [limitations](../../LIMITATIONS.md) still apply. The integrated method ships no connector, engine, credentials or automatic execution capability. It neither guarantees provider-independent memory nor certifies the truth of the content.
