---
layout: default
title: Release notes
---

[Home](./) · [Product guide](./product-guide.html) · [Admin guide](./admin-guide.html) · [For Jira users](./for-jira-users.html) · [Troubleshooting](./troubleshooting.html) · [Release notes](./release-notes.html) · [Support](./support.html)

# Cloud Connector for Jira – Release notes

*Last updated: 6 December 2026 · Rahul Savaikar*

New features that send something to the partner work only when both sites run the new version. Until the partner updates, those changes are not sent and Activity says why; everything else keeps syncing.

## 6 December 2026 (version 3.1)

**New permission: manage project settings.** Jira asks a site admin to approve this update before it installs. The app uses the permission only to mark connected projects, so the Partner sync panel appears in those projects and nowhere else. Until the update is approved, the site keeps running the previous version.

**Comment edits and deletes sync.** Editing a synced comment updates the partner's copy, marked "(edited)". Deleting it deletes the partner's copy. A comment restricted to a role the app can't see isn't taken back on the partner's site, because Jira doesn't tell the app about it; delete the copy by hand if needed.

**File deletes sync.** Deleting a file you added removes the partner's copy. Deleting your copy of a partner's file leaves their original alone.

**Issue type changes sync.** Changing the type of a linked issue changes the partner's issue to the mapped type. If Jira refuses (for example, a different workflow needs a move), Activity says so and the issue keeps its type.

**Status map per issue type.** Start a line with an issue type in brackets to use it only for that type, for example `[Bug] Resolved = Fixed`. A line for the type wins over a line without one.

**More field types.** Components, fix versions, affects versions and cascading selects (written `Parent > Child`) can be mapped on the Fields tab. Values match by name.

**The Partner sync panel shows only in connected projects.** It no longer appears, empty, on every issue of the site.

**Activity: filters and older messages.** Show only warnings and errors, search by issue key or text, and load older messages.

**More reliable sync:**

- A slow partner no longer causes duplicate issues.
- A field the partner's site refuses is skipped and logged; the rest of the update, including the status, still applies.
- A connection keeps working when its project key changes.
- An issue moved into the connected project syncs right away.
- Field changes no longer wait for large files to transfer.
- The initial sync paces itself to stay within Jira's rate limits, and deleting a connection removes its stored data in the background.
