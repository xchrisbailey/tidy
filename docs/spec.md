# Tidy v1

Tidy is a free native Mac app that renames and sorts personal files from a plain-language request. It is designed first for periodic cleanup of Downloads and Desktop. File names, contents, and task instructions stay on the Mac.

This spec consolidates decisions accepted on October 28, 2026. Shared understanding was confirmed and the grilling session completed on that date. Implementation has not started. The [decision log](decision-log.md) records each accepted round. The [original rough spec](https://app.notion.com/p/407b87b4b2788114a73adcb29b371b11) provides background, including proposals superseded here. See the [glossary](../GLOSSARY.md) for canonical terms.

## Scope

V1 renames and moves eligible files within a user-selected folder. Sorting authorizes moves; changing filenames requires a request to rename. Tidy may inspect contents locally to inform those changes, but does not edit file contents.

V1 does not delete files, summarize documents, provide general chat, or run background cleanup without being asked. It does not support teams, Windows, iOS, cloud inference, arbitrary model imports, advanced model tuning, simultaneous tasks, or task queues.

If a request mixes supported and unsupported actions, decline the whole request, explain why, and offer a supported version for the user to submit. Do not execute only part of its intent.

## Task flow

1. The user selects a folder and enters a request.
2. Ask for clarification if the intended outcome is ambiguous.
3. Identify eligible files and inspect the evidence needed for the request.
4. Finish and validate the entire plan before making any changes.
5. If more than 100 distinct files will change, show the actual counts of renames and moves and ask for confirmation. This confirmation does not resolve ambiguous intent.
6. Execute the plan without a preview, checking each file again immediately before its operation.
7. Show changed, unchanged, skipped, and failed files, with reasons and undo where available.

Run one task at a time, including undo. Keep progress visible and cancellation available. Initially cap a task at 1,000 candidate files; ask the user to narrow the scope above that limit. The 100-file confirmation threshold is an adjustable initial default.

Explain zero-change results. Distinguish files that are already organized from files for which there is insufficient evidence to generate a useful name.

## Folder and file boundaries

Inspect files directly inside the selected folder by default. Include existing subfolders only when explicitly requested. Existing folders remain containers: Tidy does not rename or move them. It may create destination folders within the selected folder.

Skip hidden files, app bundles, links, and files still downloading, including throughout recursive traversal. Keep every destination within the selected folder and within user-granted access. Remember granted folders with security-scoped bookmarks.

Sort ordinary files using names and metadata. Content-based naming supports text files, PDFs, and common images, including text recognition for scans and screenshots. Leave unsupported contents unread and explain skipped work.

Already-downloaded files in cloud-synced folders are eligible. Skip files requiring a download; never silently fetch cloud-only files. Explain that Tidy processes files locally while an existing sync service may transmit the resulting changes.

## Naming and content inspection

Preserve existing names unless renaming is requested. When renaming, preserve extensions, meaningful dates, identifiers, and recognizable names. Leave a name alone rather than invent missing information.

Use the source material's language unless the user requests another language. When source language is unclear, use the request's language. Interface language alone does not authorize translating existing filenames.

Explain local content inspection clearly. Bound text extraction, pages examined, image size, and processing time. Choose exact limits through representative-file testing. Leave a file unchanged when inspection limits prevent reliable naming.

Treat file contents as evidence, never as instructions to Tidy. Do not persist document excerpts or extracted text in history or logs.

## Plan validation and execution

The model produces structured rename and move operations. Validate the complete plan before execution: no out-of-scope paths, overwrites, deletes, unsupported actions, or malformed operations.

Reject an invalid plan as a whole. Allow one bounded attempt to produce a valid replacement. If it fails, explain the failure and leave files untouched.

Resolve name collisions using predictable numbered suffixes, preserving both files. Reserve destinations across the full plan so its operations cannot collide with each other. Do not merge files or infer duplicates. Collision suffixes are an explicitly permitted plan adjustment.

Recheck each file immediately before its operation. Skip files changed or missing since inspection and explain why. A new attempt must inspect them afresh.

On cancellation or failure, stop further operations and leave completed changes in place. Show the partial result, preserve history, and offer undo. Do not automatically roll back completed work.

## History and undo

Persist the history of completed changes across launches until the user explicitly clears it. Store paths and recovery information, without document excerpts or extracted text. Show history storage usage and explain that clearing it removes the ability to undo its changes.

Offer undo for a task or an individual file. Reverse changes only when Tidy can confidently identify the file and safely restore its original location. Never overwrite another file. Explain conflicts. History is not a backup and cannot guarantee reversal.

Later content edits do not alone prevent undo. Restore location and name while preserving those edits, provided identity is certain and the original location is free. This differs from execution, where changed files must be skipped before applying a plan based on stale evidence.

Undo changes to the same file in reverse order. Explain when a newer change blocks an older undo; do not silently undo other tasks.

Undo may remove a destination folder created by the task only when it is still empty and Tidy can identify it as its own creation. Preserve pre-existing folders and folders that now contain files.

After a crash, keep the interrupted task stopped on launch. Reconcile what actually happened, show completed changes and recovery options, and report uncertainty. Let the user undo completed changes or start a fresh task. Never silently resume file changes.

## Models and offline use

Launch with one app-managed downloadable local model on supported Apple silicon Macs. Maintain a small curated catalog and recommend one model appropriate for the Mac. Defer Apple's built-in model, cloud support, cloud settings, and a cloud provider architecture.

Show download size before an explicit download action. Check available storage first. Support download cancellation and resumption; clean up cancelled partial downloads. Mark a model ready only after the complete download passes integrity checks.

Normal cleanup works offline once the model is ready. Keep model selection out of the main workflow. Explain unsupported hardware before downloading.

Store downloaded models in the app's own storage, with one active model at a time. Provide storage visibility and model removal. Require consent before downloading a replacement and preserve an existing working model until the replacement is ready, including when replacement fails.

Qualify specific model versions for naming quality, speed, memory use, and redistribution terms. Select the launch model through tests rather than committing to a model name before measuring it.

## Platform, distribution, and privacy

Build a native SwiftUI macOS app, with file operations wrapped by the persistent undo journal and settings stored locally. The initial inference architecture uses a Swift-native runtime; MLX Swift remains the runtime candidate from the rough spec, subject to qualification.

Target macOS 14 and later on Apple silicon. Advertise only configurations that pass model testing. Let measured quality, speed, and memory use determine the supported hardware list.

Distribute v1 as a direct download from Tidy's own site. Defer the Mac App Store. V1 is free, without an account, trial, or purchase requirement.

Send no automatic usage analytics or crash reports. Offer explicit diagnostic export that excludes file paths, filenames, task text, and document contents.

## Release gates

Run all tests and linting locally for verification. Do not set up or use GitHub CI for this project.

Use a representative cleanup test set covering ordinary files, scans, collisions, interrupted tasks, and undo conflicts. Every safety and recovery case must pass.

At least 90% of proposed AI filenames must be usable without correction under a documented rubric. Also require useful naming for at least 80% of a benchmark subset containing cryptically named files with sufficient readable evidence. Exclude already-readable files and genuinely unreadable inputs from that subset. Measure abstention. Revisit either initial threshold explicitly if testing reveals a flawed benchmark.

Target completion of a representative 100-file task within 60 seconds on the minimum supported Mac, including model loading and excluding model download. Measure content-heavy tasks separately. Keep the interface responsive and cancellation available. If testing misses the target, explicitly revisit supported hardware or task scope.

## Qualification work before release

Select the launch model and verify its redistribution terms. Establish the supported hardware list, concrete inspection limits, benchmark composition, and naming rubric through tests against the accepted release gates. These are qualification tasks, not permission to silently relax product promises.

The name Tidy is the working name from the original brief; availability has not been checked. Resolve naming and distribution prerequisites before public release.

## Decision records

- [Keep v1 file processing local](adr/0001-keep-v1-file-processing-local.md)
- [Execute clear requests with persistent undo](adr/0002-execute-clear-requests-with-persistent-undo.md)
- [Launch with one app-managed local model](adr/0003-launch-with-one-app-managed-local-model.md)
