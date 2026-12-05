---
layout: default
redirect_from: /troubleshooting.html
title: Troubleshooting
---

[Home](./) · [Product guide](./product-guide.html) · [Admin guide](./admin-guide.html) · [For Jira users](./for-jira-users.html) · [Troubleshooting](./troubleshooting.html) · [Release notes](./release-notes.html) · [Support](./support.html)

# Troubleshooting

*Last updated: 6 December 2026 · Rahul Savaikar*

Most problems show up as a message on the connection's **Activity** tab. To find one quickly, set **Show** to *Errors only* or type the issue key into **Containing** and click **Search**. Then find the message below.

| Message | What to do |
| --- | --- |
| No transition to "X" on KEY | Your workflow can't move the issue to X from its current status. Add a line on the **Statuses** tab or add the transition to your workflow. |
| skipped priority: "Highest" has no matching option here | The partner sent a value your field doesn't have. Map it under **Fields → Values**. |
| skipped severity: Severity is not on this issue type's screen | Add the field to the issue type's create or edit screen, or remove it from **Fields per issue type**. |
| KEY has no request type | Choose a request type for that issue type on the **Issue types** tab. |
| Skipped incoming issue: issue type "x" is not mapped | Map the shared key on the **Issue types** tab, or set a fallback type. |
| ENG-1 changed to issue type "x", which isn't mapped here | The partner changed the issue's type to one you haven't mapped. Map the key on the **Issue types** tab; the next type change applies. |
| Jira couldn't change KEY to Bug … move it by hand | The two issue types use different workflows or field configurations, so Jira can't change the type in place. Use **Move** on the issue. |
| … wasn't sent: the partner's connector is too old for it | Comment edits and deletes, file deletes and issue type changes need app version 3.1 or later on the partner's site. Ask their admin to update. |
| Not sending comment … the app can't read it (restricted or deleted) | The comment was restricted to a group or role the app isn't in, or deleted, before it could be sent or after an edit. An edited comment the app can no longer read is removed from the partner's issue. |
| Peer rejected … (403): Unknown or unpaired connection | The partner disconnected or deleted its connection. Pair again. |
| Peer rejected … (422): Jira … failed (400). The partner's admin can see why on the Cloud Connector Activity tab | The partner's Jira refused the change, for example a field or transition it doesn't accept. Ask the partner's admin for the reason on their **Activity** tab. |
| Inbound message failed: Jira POST failed (400) (resolution: The selected resolution cannot be chosen during this action.) | The transition to the mapped status doesn't accept the resolution. Current versions of the app pick one the transition allows, so update the app if you see this. Otherwise, allow your default resolution on that transition (workflow properties `jira.field.resolution.include` / `exclude`), or set the resolution with a post function instead of a screen. Then click **Resync now** on the partner's issue. |
| Set resolution "X" on KEY: the transition to "Y" doesn't allow "Z". Map the value under Fields → Values, or allow it on that transition | The partner's resolution Z has no match the transition accepts, so X was set instead. Map Z to one of your resolutions under **Fields → Values**, or allow it on that transition. |
| Your workflow set resolution "X" on KEY instead of the partner's "Y": a post function on the transition to "Z" overrides it | The transition to Z has a post function such as *Update issue field: Resolution*, which replaces the partner's resolution. Remove that post function (Project settings → Workflows → the transition → Post functions) if the partner's resolution should stay. |
| resolution: Resolution is not on this issue type's screen | The partner changed the resolution without a status change, and your edit screen has no Resolution field. Add it to the edit screen, or ignore this if your workflow sets the resolution. |
| Set resolution "X" on KEY: the transition to "Y" doesn't allow the default resolution | Information only: the issue moved, with resolution X. To get a different one, allow your default resolution on that transition. |
| Inbound message failed: Jira POST failed (400) (…: … is required) | The transition to the mapped status has a screen with a required field the partner doesn't send. Remove the screen or the requirement from that transition, or map the status to another one. |
| KEY: Jira refused customfield_10042 from the partner, so that field was skipped; the rest of the change was applied | Your Jira didn't accept the partner's value for that field (the reason follows in brackets). The other fields and the status were updated. Fix the field's configuration or the value map under **Fields → Values**; the field arrives with its next change, or when the partner clicks **Resync now**. |
| Couldn't attach file.pdf to KEY: … Ask the partner to attach it again | A file from the partner couldn't be added, for example because the issue left the connected project or the transfer was interrupted for over a day. Ask the partner to attach the file again. |
| Project key changed from OLD to NEW; syncing continues | Information only: the project's key was changed in Jira, and the connection follows the project. |
| The issue panel couldn't be switched on for KEY, or Couldn't switch on the issue panel for project KEY | The app couldn't mark the project, so the *Partner sync* panel doesn't show on its issues. Syncing is not affected. Save the settings again later; if it persists, [contact support](./support.html). |
| The partner disconnected this connection | Nothing syncs until you pair again; issue links are kept. |
| Partner's connector speaks protocol vN (this site vM) | The two sites run different app versions. Sync continues; newer features wait until both have updated. |
| Skipped file.pdf: over the 10 MB limit | Raise **Largest file to send or accept** on the **Project** tab, on both sites. |
| Attachments are switched off on the receiving site | The partner hasn't switched attachments on; **Check contract** shows both settings. |
| Not sending comment …: it is an internal note | Working as intended: restricted comments stay on your site. |
| Not syncing KEY: it has the security level "X" | Working as intended: issues with a security level never leave your site. |
| Pairing code expired | Codes last 24 hours. Generate a new one. |
| Pairing code has no valid peer URL | The code is incomplete or doesn't come from Cloud Connector. Ask the partner's admin to generate a new code and send it again, copied in full. |

**Nothing syncs at all?** Check that both connections show **Paired**, that **Check contract** shows no missing keys, and that the issue's type is mapped and ticked (and carries the sync label, if you set one).

**A change didn't arrive?** Look under **Activity → Failed changes** and click **Retry**, or use **Resync now** in the issue's panel. Click **Reload** at the top right of the Activity tab to see whether the retry went through.

**The Activity tab shows old events?** It doesn't update by itself. Click **Reload** at the top right of the tab; refreshing the browser page instead takes you back to the first connection.

**Looking for an older event?** The tab shows 30 at a time: click **Show older messages** below the log. Events are kept for 30 days.

**No Partner sync panel on an issue?** The panel shows only in connected projects. Check that the issue's project is the one on the connection's **Project** tab; if it is, save the settings once to switch the panel on again.

**A field didn't sync, with no warning under Activity?** The field isn't part of the contract on one side. Run **Check contract**: the field's key must be *mapped* on both sites, and **Values flow** must point the way you expect (*both ways*, or *to peer* / *from peer*). If it says *to peer* only, the partner's direction is **Receive only** or yours is **Send only**. Also check that the key is chosen under **Fields per issue type** on both sites; **Check contract** doesn't compare those.

**Mapped a field, but linked issues still show the old value?** Updates carry only the fields that changed. Values set before the mapping was saved arrive the next time that field changes, or right away when you click **Resync now** on the sending side's issue.

**Can't find a field in the list?** Every supported field on your site is listed, those on your mapped issue types' create screens first. Fields of unsupported types (users, groups) and fields Jira fills itself (Created, Updated) aren't offered. Click **Reload fields from Jira** after creating a field.

**No options under Values?** Jira only lists a select field's options when the field is on a create screen of your mapped issue types. Add it to the screen and click **Reload fields from Jira**, or type the option names with **Add option**.

**Still stuck?** [Contact support](./support.html) with the exact message from the Activity tab.

---

[Support SLA](../sla.html) · [Privacy policy](../privacy-policy.html#cloud-connector-for-jira) · [End-user terms](./end-user-terms.html)
