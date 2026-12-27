# Tidy

Tidy helps people rename and sort files on their Mac through plain-language requests.

## Language

**Task**:
A user's request to rename or sort files in a chosen folder, together with the resulting changes.
_Avoid_: Job, cleanup run

**Plan**:
The proposed set of file renames and moves for a task.
_Avoid_: Task, preview

**Operation**:
An individual rename or move of a file.
_Avoid_: Task

**Undo history**:
The remembered record of changes Tidy completed, available for attempting to reverse those changes.
_Avoid_: Backup

**Undo conflict**:
A circumstance that prevents a recorded change from being reversed safely, such as an occupied original location or a file that can no longer be identified.

**Sort**:
Organize files into folders without changing their filenames.
_Avoid_: Rename

**Rename**:
Change a file's name while preserving its extension and meaningful identifying information.
_Avoid_: Sort

**Partial result**:
A task outcome in which some changes completed before execution stopped, with completed changes remaining in place.
_Avoid_: Rollback

**Candidate file**:
A file within a task's scope that is eligible for inspection, whether or not the resulting plan changes it.
_Avoid_: Changed file

**Qualified model**:
A local model that meets Tidy's release criteria on a supported Mac configuration.
_Avoid_: Downloadable model

**Interrupted task**:
A task whose execution stopped unexpectedly before its final result could be established.
_Avoid_: Failed operation

**Abstention**:
A decision to leave a candidate file unchanged because there is insufficient evidence for a useful rename.
_Avoid_: Successful rename

**Skipped file**:
A file Tidy did not process because an eligibility rule, changed state, or access restriction prevented it.
_Avoid_: Abstention

