---
layout: default
title: Troubleshooting
---

[Home](./) · [User guide](./user-guide.html) · [Product guide](./product-guide.html) · [Troubleshooting](./troubleshooting.html) · [Release notes](./release-notes.html) · [Support](./support.html)

# Project Reports for Jira Cloud – Troubleshooting

*Last updated: 21 December 2026 · Rahul Savaikar*

| Message | What to do |
|---|---|
| *Choose the issues for this gadget…* | The gadget has no settings yet. Edit the dashboard, open the gadget's menu (⋯) and select **Configure**. |
| *Loading issues failed: Jira rejected the query.* | The JQL or filter no longer works, for example because a field or project was renamed. Open the settings and select **Check**: it shows Jira's own reason, such as the field it doesn't recognise. |
| *No permissions to view, or the filter is deleted.* (in red) | The saved filter chosen in the settings was deleted, or it isn't shared with you. Jira gives the same answer for both, so the gadget can't tell which. Ask the dashboard owner to share the filter with you, or to choose another one in the settings. |
| *No filter selected.* (in red) | The settings use a saved filter but none is chosen. Edit the gadget and choose one. |
| *…you do not have permission* / *not found, or not shared with you* | You cannot see the filter or projects chosen in the settings. Ask the dashboard owner to share the filter with you. |
| *Jira is busy* | Jira is limiting requests. Wait a minute and select **Refresh**. |
| *Showing the first 5,000 issues* | Narrow the issues in the settings, for example with `updated >= -12M`. |
| *Some comments or attachments could not be read* | Some issues changed or were deleted after the list loaded. Refresh and export again. |
| The Customer view asks for a field | Choose a **Group by** field under *Customer reporting* in the settings. |
| Time in work is longer than Time to resolve | Both are right, but they count different issues: each tile says how many. Issues resolved straight from *To Do* (often logged after the work was done) count in Time to resolve, usually as *< 1 h*, and not in Time in work. |
| Time in work shows "–" | No issue in the period moved out of a *To Do* status before being resolved, or **Show time in work** is off. |
