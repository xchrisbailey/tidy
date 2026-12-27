# Tidy: accepted product decisions

Source: [Spec: On-device files assistant (v1)](https://app.notion.com/p/407b87b4b2788114a73adcb29b371b11).

This document records decisions accepted during the grilling session. The original rough spec remains context; its proposals and unresolved questions are not automatically accepted decisions. No implementation has started.

## Round 1: accepted October 28, 2026

- Optimize v1 for people periodically cleaning Downloads and Desktop. Privacy is a product guarantee.
- Execute clear requests without a preview. Ask for clarification when the intended outcome is ambiguous. Confirmation for a large task does not resolve ambiguity.
- Allow local inspection of file contents when it helps naming and sorting. Explain that capability clearly. Leave files unchanged when evidence is insufficient for a useful name. Content inspection does not authorize editing file contents.
- Keep file names, contents, and task instructions on the Mac. Defer cloud support, cloud settings, and a cloud provider architecture until there is a concrete need.
- Persist the history of completed changes across launches. Offer safe, best-effort undo when Tidy can identify the file and restore its original location. Report conflicts without overwriting files. History is not a backup, and reversibility is not guaranteed.

## Round 2: accepted October 28, 2026

- Inspect only files directly inside the selected folder by default. Include existing subfolders only when explicitly requested. Tidy may create destination folders inside the selected folder.
- Sort ordinary files using names and metadata. Limit content-based naming to text files, PDFs, and common images, including text recognition for scans and screenshots. Skip hidden files, app bundles, links, and files still downloading. Leave unsupported contents unread and explain skipped work.
- Sorting authorizes moves; renaming authorizes name changes. Preserve existing names unless renaming is requested. Preserve extensions, meaningful dates, and identifiers when renaming. Leave a name alone rather than invent missing details.
- Allow undo after content edits when Tidy can confidently identify the same file and the original location is free. Undo changes only location and name, preserving later content edits. Uncertain identity is an undo conflict.
- Launch with one app-managed downloadable local model on supported Apple silicon Macs. Defer Apple's built-in model until the initial engine has established quality. Hardware and memory requirements remain subject to qualification.
- Ask before executing a plan affecting more than 100 files. Show the actual counts of renames and moves. Count distinct files that will change, rather than files inspected. Treat 100 as an adjustable initial default, separate from ambiguity clarification.
- On cancellation or failure, stop further operations and leave completed changes in place. Show the partial result, preserve undo history, and offer undo. Do not automatically roll back completed work.

## Round 3: accepted October 28, 2026

- Distribute the first release as a direct download from Tidy's own site. Defer the Mac App Store.
- Finish and validate the entire plan before making any changes. Cap a task at 1,000 candidate files initially; ask the user to narrow the scope above that limit. Confirm separately when more than 100 distinct files will change.
- Resolve destination name collisions with predictable numbered suffixes, preserving both files. Never overwrite, merge, or infer duplicates. Reserve destinations across the entire plan to prevent internal collisions.
- Check files again immediately before executing each operation. Skip files changed or missing since inspection and explain why; a new attempt must inspect them afresh.
- Run only one task at a time, including undo. Keep the current task visible and allow cancellation. Defer queues and simultaneous tasks.
- Offer one recommended model during setup, show its download size, and require an explicit download action. Normal cleanup works offline once the model is ready. Keep model selection out of the main workflow and allow model removal in storage settings. Preserve the installed model until a replacement is ready, and require consent before downloading a replacement. Explain unsupported hardware before downloading.
- Bound text extraction, pages examined, image size, and processing time. When inspection limits prevent reliable renaming, leave files unchanged. Treat document contents as evidence, never as instructions. Select exact inspection limits through representative-file testing.

## Round 4: accepted October 28, 2026

- Target macOS 14 and later on Apple silicon. Advertise support only for configurations that pass model testing. Measured quality, speed, and memory use determine the supported hardware list before release.
- V1 is free. The proposed one-time purchase, $29 price, trial, and purchase verification were rejected; they are not requirements.
- Retain undo history until the user explicitly clears it. Store paths and recovery information, with no document excerpts or extracted text. Show history storage usage and explain that clearing history removes the ability to undo its changes. Keep content samples out of persistent logs.
- Work with already-downloaded files in cloud-synced folders, while skipping files requiring a download. Explain that Tidy processes files locally but the folder's existing sync service may transmit resulting changes. Never silently download cloud-only files.
- Require a representative cleanup test set covering ordinary files, scans, collisions, interrupted tasks, and undo conflicts. Every safety and recovery case must pass. At least 90% of proposed AI names must be usable without correction under a documented rubric. Measure abstention as well so proposing almost no names cannot qualify as success.
- After a crash, keep the interrupted task stopped on launch. Reconcile what actually happened, show completed changes and recovery options, and report uncertainty. Let the user undo completed changes or start a fresh task; never silently resume file changes.

## Round 5: accepted October 28, 2026

- Decline an entire request that mixes supported and unsupported actions. Explain the unsupported part and offer a supported version for the user to submit. Do not silently execute only part of the request.
- When explicitly including subfolders, inspect eligible files recursively but do not rename or move existing folders. Skip app bundles and links throughout traversal. Keep all destinations inside the selected folder.
- Undo changes to the same file in reverse order. A newer change blocks undoing an older one until the newer change is undone. Explain the dependency without silently undoing other tasks.
- Undo may remove destination folders created by the task only when they remain empty and Tidy can identify them as its own creations. Preserve pre-existing folders and folders that now contain files.
- Finish each task with counts and details for changed files, unchanged files, skipped files, and failures, including reasons and undo where available. Distinguish already-organized files from insufficient evidence for naming. Explain zero-change results.
- Require no account and send no automatic usage analytics or crash reports. Offer explicit diagnostic export, excluding file paths, filenames, task text, and document contents.
- Target a representative 100-file task completing within 60 seconds on the minimum supported Mac, including model loading but excluding model download. Measure content-heavy tasks separately. Keep the interface responsive and cancellation available. Revisit supported hardware or task scope explicitly if qualification misses the target.

## Round 6: accepted October 28, 2026

- Reject an entire plan containing out-of-scope paths, unsupported actions, or malformed operations before changing anything. Permit one bounded replacement attempt. If it fails, explain the failure and leave files untouched. Numbered collision suffixes remain a permitted adjustment.
- Support cancellation and resumption of model downloads. Check available storage first and mark a model ready only after the complete download passes integrity checks. Clean up cancelled partial downloads and preserve an existing working model if its replacement fails.
- Use a small, curated model catalog maintained by Tidy. Defer arbitrary model imports and advanced model tuning. Qualify specific versions for naming quality, speed, memory use, and redistribution terms; select the launch model through those tests.
- Generate filenames in the source material's language unless the user requests another language. Preserve recognizable names and identifiers. When source language is unclear, use the request's language. Interface language alone does not authorize translating existing filenames.
- In addition to 90% usable proposed names, require useful naming for at least 80% of a benchmark subset of cryptically named files with sufficient readable evidence. Exclude already-readable files and genuinely unreadable inputs from that subset. Revisit both initial release gates explicitly if testing reveals a flawed benchmark.

## Final confirmation: October 28, 2026

The user confirmed that the consolidated spec captures the agreed product. The grilling session is complete. Implementation has not started.

## Qualification work, not unresolved product defaults

Select and test the launch model, supported hardware, concrete inspection limits, and benchmark composition against the accepted product and release criteria. Do not silently relax the accepted criteria to accommodate test results.

## Verification policy: October 28, 2026

Run all tests and linting locally for verification. Do not set up or use GitHub CI for this project.

