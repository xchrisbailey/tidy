## Problem Statement

Mac users accumulate screenshots, scans, downloaded documents, and other personal files in Downloads and Desktop. Renaming and sorting them by hand is tedious. They want to describe the cleanup they need and have a native app carry it out, without sending private file names, document contents, or instructions to a cloud service.

Local AI apps also make users choose models without knowing which will run well on their Mac, consume storage without clear cleanup controls, and often provide chat rather than completing file tasks. Users need useful file organization, understandable results, and a way to reverse changes safely.

## Solution

Build Tidy v1: a free, native Mac app for periodic personal-folder cleanup. The user selects a folder and describes a rename or sort task. Tidy inspects eligible files locally, prepares and validates a complete plan, then executes clear requests without a preview. Ambiguous requests require clarification. Plans changing more than 100 files require confirmation of the change counts.

Tidy keeps persistent undo history and offers safe, best-effort undo for a task or an individual file. It explains skipped files, abstentions, failures, and undo conflicts. One app-managed local model is recommended for supported hardware, with explicit download consent, offline operation after setup, and visible storage controls. No account, payment, cloud inference, or automatic telemetry is required.

## User Stories

1. As a Mac user, I want to select a folder and describe a task in plain language, so that I can organize files without manually handling each one.
2. As a user cleaning Downloads or Desktop, I want the app optimized for periodic cleanup, so that a common chore takes little effort.
3. As a Mac user, I want a native interface, so that selecting folders, following progress, and managing storage feel familiar.
4. As a privacy-minded user, I want file names, contents, and task instructions processed on my Mac, so that cleanup does not disclose them to an AI service.
5. As a user, I want Tidy to be free without an account or trial, so that I can use it without payment or registration.
6. As an offline user, I want normal cleanup to work after model setup without an internet connection, so that connectivity does not block my tasks.
7. As a user, I want folder access limited to what I grant, so that Tidy cannot organize unrelated locations.
8. As a returning user, I want granted folders remembered, so that I do not have to select them again unnecessarily.
9. As a user, I want only files directly inside my selected folder inspected by default, so that existing subfolder organization stays intact.
10. As a user, I want subfolders included only when I explicitly request it, so that I control the reach of a task.
11. As a user, I want existing folders preserved during recursive tasks, so that file cleanup does not rename or relocate folder structures.
12. As a user, I want Tidy to create destination folders inside the selected folder when needed, so that sorting can produce useful organization.
13. As a user, I want hidden files, app bundles, links, and files still downloading skipped, so that cleanup avoids ineligible items.
14. As a user, I want a sort request to preserve filenames, so that moving files does not unexpectedly change their names.
15. As a user requesting renaming, I want meaningful dates, identifiers, recognizable names, and extensions preserved, so that useful information is not lost.
16. As a user, I want filenames based on available evidence, so that Tidy does not invent document details.
17. As a user, I want insufficient evidence to result in abstention with an explanation, so that uncertainty does not produce misleading names.
18. As a user, I want ordinary files sorted using names and metadata, so that useful sorting does not require understanding every file format.
19. As a user, I want text files, PDFs, and common images inspected locally for naming, so that cryptic filenames can become recognizable.
20. As a user with scans and screenshots, I want local text recognition, so that image-based text can inform filenames.
21. As a user, I want unsupported contents left unread and explained, so that I understand the limits of a task.
22. As a user, I want bounded content inspection, so that a large document or image cannot consume unbounded time or memory.
23. As a user, I want file contents treated as evidence rather than instructions, so that text inside a document cannot redirect cleanup.
24. As a multilingual user, I want generated filenames to follow the source language unless I request another language, so that names fit the material.
25. As a user, I want the request language used when source language is unclear, so that there is a predictable naming fallback.
26. As a user, I want interface language changes to leave existing filenames alone, so that localization does not authorize translation of my files.
27. As a user making an ambiguous request, I want a clarification before changes, so that Tidy acts on my intended outcome.
28. As a user making a clear request, I want execution without reviewing a preview, so that cleanup requires little interaction.
29. As a user requesting unsupported work alongside supported work, I want the entire request declined with a supported alternative, so that Tidy does not silently execute a different task.
30. As a user, I want the entire plan finished and checked before any changes, so that planning failures leave files untouched.
31. As a user, I want invalid plans rejected, so that model output cannot authorize overwrites, deletes, or changes outside the folder.
32. As a user, I want a bounded replacement attempt for an invalid plan, so that transient planning errors can recover without an endless loop.
33. As a user, I want predictable numbered suffixes for name collisions, so that both files are preserved.
34. As a user, I want planned destinations checked against each other, so that operations in one task cannot overwrite one another.
35. As a user, I want confirmation when more than 100 distinct files will change, so that unusually large tasks require my explicit acceptance.
36. As a user confirming a large task, I want actual rename and move counts, so that I understand its scale.
37. As a user selecting more than 1,000 candidate files, I want a request to narrow the scope, so that the initial task limit is clear.
38. As a user, I want files rechecked before each operation, so that changes made during planning are not acted on using stale evidence.
39. As a user, I want changed or missing files skipped with reasons, so that Tidy does not guess how to handle an unexpected state.
40. As a user, I want one task running at a time, including undo, so that simultaneous operations do not compete over my files.
41. As a user, I want progress visible and cancellation available, so that I can understand and stop ongoing work.
42. As a user cancelling a task or encountering a failure, I want completed changes retained and reported as a partial result, so that I know what actually happened.
43. As a user, I want changed, unchanged, skipped, and failed files explained, so that I can assess the result.
44. As a user whose task changes nothing, I want to distinguish already-organized files from insufficient evidence, so that zero changes are not misleadingly presented as success.
45. As a user, I want undo history to survive app restarts, so that recovery is not limited to the current session.
46. As a user, I want to undo a task or an individual file, so that I can reverse the changes I choose.
47. As a user, I want undo to preserve subsequent content edits, so that restoring a filename or location does not discard my work.
48. As a user encountering an undo conflict, I want the conflict explained without overwriting anything, so that recovery preserves both my files and later changes.
49. As a user whose file was changed by multiple tasks, I want its newest change undone first, so that older undo requests cannot silently reverse later tasks.
50. As a user undoing a task, I want its newly created empty destination folders removed when safe, so that undo can restore the previous organization.
51. As a user, I want pre-existing folders and folders that now contain files preserved during undo, so that cleanup does not remove unrelated organization or data.
52. As a user reopening Tidy after a crash, I want an interrupted task reconciled and left stopped, so that file changes never resume silently.
53. As a user, I want uncertain crash outcomes reported with recovery options, so that Tidy does not claim certainty it cannot establish.
54. As a user, I want history storage visible and clearable, so that I control retained records and disk usage.
55. As a user clearing history, I want an explanation that its undo capability will be lost, so that clearing records is an informed choice.
56. As a privacy-minded user, I want history and logs to exclude document excerpts and extracted text, so that inspection does not create persistent copies of sensitive contents.
57. As a user with a cloud-synced folder, I want already-downloaded files eligible for cleanup, so that existing sync does not prevent local organization.
58. As a user, I want cloud-only files skipped without downloading, so that Tidy does not silently trigger network access.
59. As a user of a sync service, I want an explanation that resulting changes may sync through that service, so that the local-processing promise is clear.
60. As a user setting up Tidy, I want one qualified model recommended for my Mac with its download size shown, so that I can make an informed setup choice.
61. As a user, I want unsupported hardware explained before a download, so that I do not download a model I cannot use.
62. As a user, I want explicit consent before downloading a model or replacement, so that Tidy does not consume bandwidth or storage unexpectedly.
63. As a user, I want storage checked and downloads cancellable and resumable, so that setup handles interruptions and limited disk space.
64. As a user, I want cancelled partial downloads cleaned up and downloaded models verified before use, so that incomplete data does not become a ready model.
65. As a user replacing a model, I want the existing working model retained until the replacement is ready, so that a failed replacement does not break cleanup.
66. As a user, I want model storage visible and models removable, so that large downloads do not become forgotten disk usage.
67. As a user, I want model selection kept out of the main task flow, so that organizing files does not require inference expertise.
68. As a privacy-minded user, I want no automatic analytics or crash reporting, so that using Tidy does not silently transmit diagnostics.
69. As a user seeking help, I want an explicit diagnostic export without file paths, filenames, task text, or document contents, so that I can troubleshoot without disclosing my files.
70. As a user on a supported Mac, I want useful naming and responsive cleanup verified on representative files, so that compatibility claims reflect actual performance.

## Implementation Decisions

- Build a native SwiftUI macOS app for a direct-download release. Target macOS 14 and later on Apple silicon, advertising only configurations qualified through testing. V1 is free and account-free. The Mac App Store is deferred.
- Use a task-coordination module as the proposed main application testing boundary. It accepts a selected folder and request, exposes clarification or confirmation requirements and observable task results, and supports cancellation, history, and undo. This boundary is proposed for user confirmation, not an existing interface.
- Keep inference, content inspection, filesystem access, persistent history, and model storage behind that boundary where practical. Use a Swift-native local inference runtime; MLX Swift remains a candidate subject to qualification. No runtime or model has been benchmarked yet.
- Ship one app-managed active model selected from a small curated catalog. Qualify specific versions for quality, performance, memory use, and redistribution terms. Defer Apple's built-in model, arbitrary imports, advanced tuning, and all cloud inference architecture.
- Store model downloads in app-owned storage. Recommend one qualified model appropriate for the Mac; show download size and explain unsupported hardware before downloading. Require consent for initial and replacement downloads, check disk space, support interruption/resumption and cancellation, clean cancelled partial data, and verify integrity before readiness. Preserve the working model until replacement succeeds. Provide storage visibility and removal.
- Store settings and history locally. Remember granted folders with security-scoped bookmarks. Restrict inspection and operations to granted access and the selected folder, including recursive tasks.
- Default traversal to direct child files. Recurse only when explicitly requested. Preserve existing folders; create destination folders only within the selected folder. Skip hidden files, app bundles, links, incomplete downloads, and cloud-only files requiring download.
- Support metadata-based sorting of ordinary files. Limit content-based naming to text files, PDFs, and common images, with local text recognition for scans and screenshots. Choose exact extraction, page, image, and time limits through representative-file tests. Unsupported contents remain unread.
- Distinguish sorting from renaming. A sort request preserves filenames. Renaming preserves extensions, meaningful dates, identifiers, and recognizable names. Abstain when evidence is insufficient; never invent missing details. Use source language unless another language is requested, falling back to request language when unclear.
- Clarify ambiguous intent before changes. Decline the entire request when it mixes supported and unsupported actions and offer a supported alternative for resubmission. Do not silently execute a supported subset.
- Produce structured operations and validate the complete plan before execution. Reject out-of-scope paths, unsupported actions, deletes, overwrites, and malformed operations. Permit one bounded replacement attempt after rejection; if that fails, change nothing. File contents are evidence, never instructions.
- Resolve collisions through predictable numbered suffixes and reserve destinations across the entire plan. Never infer duplicates, merge files, or overwrite. Collision suffixes are a permitted plan adjustment.
- Initially cap tasks at 1,000 candidate files and ask users to narrow larger scopes. Confirm plans affecting more than 100 distinct files, displaying actual rename and move counts. Count a file once toward the threshold even when it is both renamed and moved. Confirmation is separate from clarification and the preview-free normal flow.
- Run one task at a time, including undo, with progress and cancellation. Recheck file state immediately before each operation; skip changed or missing files and report reasons. A later attempt inspects afresh.
- Wrap file operations in a persistent undo journal recording original and resulting locations and recovery information. The implementation must reconcile interrupted operations rather than assuming a recorded intent completed. On cancellation or failure, stop future operations, retain completed work, report a partial result, and offer undo; do not automatically roll back.
- Persist completed-change history across launches until explicit clearing. Show storage usage and explain the loss of undo capability when clearing. Retain no document excerpts or extracted text in history or persistent logs.
- Undo is safe and best-effort, not a backup or a guarantee. Support task and individual-file undo only when identity is sufficiently certain and the original destination is free. Preserve subsequent content edits. Report conflicts without overwriting. Undo changes to the same file newest-first without silently undoing other tasks.
- Undo may remove only empty destination folders that can be identified as created by the task. Preserve pre-existing folders and any folder now containing files.
- After a crash, reconcile actual outcomes, keep the interrupted task stopped, show completed work and recovery options, and report uncertainty. Never resume file changes automatically on launch.
- Report changed, unchanged, skipped, and failed files, with reasons and undo where applicable. Distinguish abstention from already-organized files and explain zero-change results.
- Normal cleanup must work offline after model setup. Process filenames, contents, and task instructions locally. For downloaded files in synced folders, explain that existing sync services may transmit the resulting changes. Do not initiate cloud-only file downloads.
- Send no automatic analytics or crash reports. Provide explicit diagnostic export excluding paths, filenames, task text, and document contents.
- Run all tests and linting locally. Do not set up or use GitHub CI.

## Testing Decisions

- Current prior art: the repository contains domain documentation and decision records but no application code, test suite, or existing application testing boundary. Propose the task-coordination boundary above rather than inventing many test-only interfaces.
- Test external behavior: submit a request, exercise clarification or confirmation as required, observe results and actual filesystem state, reopen persisted state, and request undo. Avoid assertions about private methods, prompt wording, internal call counts, or incidental object structure.
- Use real temporary directories and files for application behavior tests. Control model output at the inference boundary for deterministic valid, invalid, ambiguous, unsupported, and adversarial cases. Use controlled interruptions where needed. Do not substitute model stubs for actual model qualification.
- Through the main boundary, cover direct and recursive scope, exclusions, sort-versus-rename authorization, supported content evidence, abstention, language behavior, collisions within the plan and existing filesystem, and enforcement that contents cannot authorize extra actions.
- Verify complete-plan validation before the first change, one replacement-plan attempt, no mutation on final rejection, and predictable collision adjustment. Verify no overwrite, deletion of user files, out-of-scope destination, or unauthorized folder restructuring.
- Test boundaries at 100 versus 101 distinct changed files and 1,000 versus 1,001 candidate files, including files both renamed and moved. Check real displayed change counts and no execution before required confirmation.
- Test changed and missing files between inspection and execution, no concurrent task or undo execution, cancellation, operation failure, accurate partial results, and explicit zero-change outcomes.
- Exercise persistent history across relaunch, per-task and per-file undo, subsequent content edits, occupied original locations, uncertain file identity, newest-first ordering, and safe handling of task-created versus pre-existing folders.
- Inject interruptions around file operations and history persistence. Reopen and reconcile actual completed work, report uncertain outcomes, and prove that startup never silently resumes mutations. All safety and recovery cases must pass before release.
- Test model lifecycle through observable storage and readiness: consent, disk-space failures, interrupted/resumed downloads, cancellation cleanup, integrity failure, replacement failure, preservation of the working model, and explicit removal. Use controlled transfer results locally rather than relying on live downloads for deterministic tests.
- Use targeted macOS integration checks for real folder grants, bookmark restoration, native text recognition, and cloud placeholder eligibility where these cannot be represented faithfully by ordinary temporary files. Validate that eligibility checks do not hydrate cloud-only files.
- Use a small native UI smoke check for folder selection, clarification, large-task confirmation, progress, cancellation, results, undo, and storage controls. These checks supplement the main application boundary rather than duplicating every behavior through the UI.
- Verify offline cleanup and no automatic telemetry or crash-report transmission. Inspect persistent history, logs, and exported diagnostics against the specified privacy exclusions. Use identifiable fixture content to detect accidental retention or export.
- Qualify the real launch model with a documented representative corpus covering ordinary files, scans, screenshots, unsupported inputs, collisions, interrupted tasks, and undo conflicts. Record exact model versions and tested hardware. Maintain separate deterministic safety tests and empirical naming benchmarks.
- Require at least 90% of proposed AI filenames to be usable without correction under a documented rubric. Also require useful naming for at least 80% of cryptically named benchmark files containing sufficient readable evidence. Exclude already-readable and genuinely unreadable inputs from that subset; report abstention. Explicitly revisit thresholds if the benchmark proves flawed rather than silently changing them.
- Target a representative 100-file task completing within 60 seconds on the minimum supported Mac, including model loading and excluding model download. Measure content-heavy tasks separately. Measure responsiveness, cancellation availability, memory use, and inspection limits during qualification; explicitly revisit supported hardware or task scope if the target is missed.
- Run the complete test suite and linting locally for verification. Record commands, results, model versions, benchmark composition, and tested configurations in implementation verification evidence. No GitHub Actions workflows, other GitHub CI, or remote CI checks are part of verification.

## Out of Scope

- Deleting user files, merging duplicates, deduplicating, or editing file contents.
- Renaming or moving existing folders. The sole folder-removal allowance is undoing an identifiable task-created folder that remains empty.
- Summarization, general chat, and autonomous background file tasks.
- Cloud inference, cloud provider settings or abstraction, and user API keys.
- Apple's built-in model for the initial release, arbitrary model imports, and advanced tuning.
- Teams, Windows, iOS, and unqualified Mac configurations.
- Mac App Store distribution, accounts, trials, purchases, and subscriptions for v1.
- Queues, simultaneous tasks, silent partial execution of unsupported requests, automatic rollback, and automatic resumption of interrupted tasks.
- Downloading cloud-only files during cleanup, automatic model replacement downloads, and automatic telemetry or crash reporting.
- Guaranteed undo, document backups, and persistent storage of extracted document contents.
- GitHub CI and remote verification pipelines.

## Further Notes

The product design was agreed through 37 decisions and a final shared-understanding confirmation on October 28, 2026. The user subsequently required that all tests and linting run locally with no GitHub CI. This issue synthesizes that agreement; it does not authorize silently relaxing the release gates.

The user confirmed the proposed testing boundary before publication: task submission, observable results and filesystem changes, and undo, using real temporary files and controlled model responses, supplemented by real-model qualification and native Mac integration checks.

Qualification work remains: select the exact launch model and Swift-native runtime, verify redistribution terms, establish the supported hardware list, choose concrete inspection limits, and define the benchmark corpus and naming rubric. These are implementation and qualification tasks under the agreed constraints, not unresolved permission to substitute a different product.

Tidy is the working name; availability has not been checked. Resolve naming and direct-distribution prerequisites before public release. There is no implemented app or existing automated verification suite at the time of this spec.

Original context: [Spec: On-device files assistant (v1)](https://app.notion.com/p/407b87b4b2788114a73adcb29b371b11). The accepted product and architecture decisions supersede contradictory proposals in that rough brief.
