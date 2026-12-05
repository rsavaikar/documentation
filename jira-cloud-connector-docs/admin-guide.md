---
layout: default
redirect_from: /admin-guide.html
title: Admin guide
---

[Home](./) · [Product guide](./product-guide.html) · [Admin guide](./admin-guide.html) · [For Jira users](./for-jira-users.html) · [Troubleshooting](./troubleshooting.html) · [Release notes](./release-notes.html) · [Support](./support.html)

# Cloud Connector for Jira – Admin guide

*Last updated: 6 December 2026 · Rahul Savaikar*

This guide is for the Jira administrators who set up Cloud Connector for Jira on their site. Each partner needs the same steps on its own site; plan about 15 minutes with the partner's admin.

## 1. Install and pair

<p>
  <a href="./install.html" style="display: inline-block; padding: 12px 20px; background-color: #0052cc; color: #ffffff; font-size: 16px; font-weight: bold; text-decoration: none; border-radius: 6px;">Install Cloud Connector for Jira</a>
</p>

1. [**Install Cloud Connector for Jira**](./install.html) on your Jira Cloud site. Sign in with the Atlassian account that administers your site, select the site, review the requested permissions and complete the installation. Your partner installs the app on their site too.
2. **Open the admin page:** Jira settings → Apps → **Cloud Connector**.
3. **Create a connection:** click **New connection** and name it after the partner, for example "Acme Corp". Your partner creates a connection named after you.
4. **Generate a pairing code** on the **Connection** tab and send it **privately** to the partner's admin, for example in a direct message. It contains a shared secret.
5. **The partner pastes the code** into **Or paste the code you received** on their connection and clicks **Pair with this code**.
6. Both pages now show **Paired**. Click **Test connection** on either side; it should report that the partner answered.

A pairing code is valid for 24 hours and works once. **Cancel pairing** revokes a pending code; **Generate new code** replaces it.

## 2. Configure your side

Each admin configures only their own side. Agree with the partner on a few **shared keys** (for example `task`, `bug`, `severity`); each site maps those keys to its own issue types and fields. Every tab has a **Save settings** button.

### Project tab

| Setting | What it does |
| --- | --- |
| Project key | The project this connection syncs; a project can belong to one connection only. If the project's key is changed in Jira later, the connection follows the project and shows the new key |
| Sync label | Optional: only issues with this label are sent |
| Sync description / status / comments | Send and accept these changes |
| Add incoming comments as internal notes | Service Management projects only, on by default: keeps the partner's comments off your portal |
| Sync attachments | Off by default; files flow only when both sites switch it on |
| Largest file to send or accept | 1–25 MB, default 10 MB |

### Issue types tab

Map each shared key to one of your issue types and tick **Sync**. In a Service Management project, also choose the **request type** incoming issues get, so they appear in queues. Optionally pick a fallback type for unmapped keys.

### Fields tab

1. **Add field**, pick a field on your site and give it a shared key, for example `severity`.
2. Choose the direction: **Both ways**, **Send only** or **Receive only**.
3. For select-type fields, click **Values** to map options whose names differ, for example your **Critical** to the partner's **Highest**.
4. Under **Fields per issue type**, choose which fields sync for each issue type.

Supported fields: text, paragraph, number, date, date and time, select, radio, multi-select, checkboxes, priority, resolution and labels. A value the partner sends that your field doesn't have is skipped and listed under **Activity**; the rest of the update still applies.

The field list shows every supported field on your site. Fields on the create screens of your mapped issue types come first; the others are marked *not on a create screen*. You can map those ahead of time, but a field must be on the create screen to fill new issues and on the edit screen to receive updates. Their options aren't known until then, so for a select-type field type the option names under **Values**.

Components and versions (Fix versions, Affects versions, version pickers) match by name: create the same ones on both sites, or map different names under **Values**. A cascading select travels as `Parent > Child`, so map its values in that form, for example `EMEA > Oslo` to `Europe > Oslo`.

Issues that are already linked pick up a newly mapped field the next time that field changes, or when you click **Resync now** in the issue's Cloud Connector panel.

**Resolution** is always offered under **Add field**, even though it isn't on create screens. Map its values under **Values** where names differ, for example your **Fixed** to the partner's **Done**. An incoming resolution is set with the status change when the transition asks for one; without a status change, it needs Resolution on your edit screen. A cleared resolution (for example when the partner reopens the issue) is left to your workflow.

### Statuses tab

Map the partner's statuses to yours, one per line, for example `Resolved = Done`. **Load partner statuses** fetches their names for you. An issue only moves if your workflow allows that transition.

If your issue types use different workflows, start a line with one of your issue types in brackets to use it only for that type, for example `[Bug] Resolved = Fixed`. A line for the type wins over a line without one.

If the transition's screen asks for a **Resolution** and you mapped **Resolution** on the **Fields** tab, the app sets the partner's resolution, translated through **Values**. Otherwise it sets your default resolution. When the transition doesn't allow the default (workflow properties `jira.field.resolution.include` / `exclude`), it sets **Done**, or the first resolution the transition allows, and notes this under **Activity**. Transitions whose screen needs other fields filled in can't be completed automatically; remove the screen or the requirement from those transitions, or map the status to another one.

## 3. Check and go live

**Check contract** (Connection tab) asks the partner what it has mapped and shows both sides: issue types and fields marked *mapped* or *missing*, which way each field's values flow, and whether both sites accept files. Fix anything flagged before you start; keys mapped on only one side don't sync.

From now on, new and changed issues sync on their own. To bring over **existing issues**:

1. Under **Sync existing issues**, enter JQL to choose them, for example `status != Done AND created >= -90d`. It is always limited to this connection's project; leave it empty for all issues.
2. Click **Count issues** to check the JQL and see how many match.
3. Click **Start initial sync** and confirm. Issues are created on the partner's site in the background, oldest first, with their files and public comments, about 20 a minute so that neither site's Jira is overloaded. **Refresh** shows progress; **Cancel** stops it.

Issues already linked are left alone. An issue moved into the connected project from another project is created on the partner's site right away.

## 4. Run and maintain

- **Activity tab:** the connection's events, kept for 30 days, newest first, including warnings such as skipped values or missing transitions. **Show** narrows the log to warnings and errors, or errors only; **Containing** finds the messages with a word, such as an issue key or a file name (click **Search**); **Clear filter** shows everything again. **Show older messages**, below the log, loads the next 30. **Reload**, at the top right of the tab, fetches the latest events and failed changes of this connection with the same filter; you stay on the same connection and tab, and any unsaved settings are kept. Don't refresh the browser page: that takes you back to the first connection. Use **What do these messages mean?** below the log, or see [Troubleshooting](./troubleshooting.html).
- **Failed changes:** issues whose change the partner never received are listed above the activity log with the last error. **Retry** sends the whole issue again; temporary problems, such as the partner being down, are retried automatically every hour for a day.
- **Several partners:** create one connection per partner, each with its own project. Partners never see each other's issues.
- **Updates:** the two sites may run different app versions for a while; they keep syncing at the newest version both understand, and the Connection tab says if a feature waits for the partner to update.
- **Disconnect** stops all exchange immediately and tells the partner. Issue links are kept, so pairing again resumes the same issues. **Delete** removes the connection and stops all exchange at once; its stored data (links, settings, log) is removed in the background over the next few minutes.
- **Uninstalling** the app tells paired partners and removes its stored data from your site.
- **Issue panel:** the *Partner sync* panel appears only on issues of connected projects. The app marks each connected project for this when you save the connection's settings; if Jira refuses, the save shows a warning and syncing still works.

---

[Support SLA](../sla.html) · [Privacy policy](../privacy-policy.html#cloud-connector-for-jira) · [End-user terms](./end-user-terms.html)
