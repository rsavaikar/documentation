---
layout: default
title: Release notes
---

[Home](./) · [User guide](./user-guide.html) · [Product guide](./product-guide.html) · [Troubleshooting](./troubleshooting.html) · [Release notes](./release-notes.html) · [Support](./support.html)

# Project Reports for Jira Cloud – Release notes

*Last updated: 21 December 2026 · Rahul Savaikar*

Updates install automatically. If a dashboard still shows the previous version, press Ctrl+F5.

None of these releases needed new permissions.

## 22 December 2026 – 1.4.8

- **Fixed: custom dates lost after a refresh.** The period, custom dates and **Trend by** you pick on the gadget now stay after you refresh the gadget or the page. They are remembered in your own browser, per gadget, so other viewers still see the default from the settings. When someone saves a different default in the settings, that one applies again.

## 21 December 2026 – 1.4.7

- **Fixed: opening an issue in a new tab.** A middle-click or Ctrl+click on an issue key opened a page saying *Invalid URL*. It now opens the issue in a new tab; a normal click still opens it as before.

## 21 December 2026 – 1.4.6

- **Clear message for an unusable filter:** when the saved filter is deleted or not shared with the viewer, the gadget now says so in red: *No permissions to view, or the filter is deleted.* Jira answers the same for both cases, so the gadget can't tell which. With no filter chosen, it says *No filter selected.* Before, both showed *No issues match*.

## 21 December 2026 – 1.4.5

- **Remove extra export columns easily:** in the gadget settings, the fields chosen under **Extra columns in exports** are shown below the list, each with an **×** to remove it, and **Clear all** removes them all. This also removes a field that no longer appears in the list.

## 21 December 2026 – 1.4.4

- **Clearer time tiles:** a time under a day is now shown in hours, such as *< 1 h* or *5 h*, instead of *0.0 d*. **Time to resolve** and **Time in work** also say how many issues they are based on, since Time in work leaves out issues that never left *To Do*.

## 21 December 2026 – 1.4.3

- **Expand and collapse long breakdowns:** a breakdown with more than ten values, such as Assignee or Label, shows the first ten and a **Show all** button with the full count. **Show fewer** collapses it again.

## 20 December 2026 – 1.4.2

- **Tab colours:** each tab now has its own colour, so the views are easier to tell apart: Management is blue, the Customer view (named after your group-by field) is purple and Issues is orange. The colours follow Jira's light and dark themes.

## 20 December 2026 – 1.4.1

- **Fixed: breakdowns missing from the PNG export.** The image of the Management view only had Status, Issue type and Assignee. It now has every breakdown on screen, including those under **More breakdowns** when they are open.

## 20 December 2026 – 1.4.0

- **Report on several customers at once:** the list in the Customer view (named after your group-by field, for example Reporter) now has tick boxes. Tick several to see their combined figures, trend and issues, with a line for each.
- **Trend in the summary:** **All (summary)** now also shows the created and resolved chart, on screen and in the PNG export.
- **One choice for all views:** the customers you tick stay selected when you open Management or Issues, where they appear as a filter.

## 20 December 2026 – 1.3.2

- **Customer view works again when you pick one customer:** clicking a line in the table, or choosing from the list, left the gadget empty. It now opens that customer's report, whichever field you group by (for example Reporter).
- **Issues follows your choice:** open **Issues** from one customer's report and it shows that customer's issues. **Clear filters** shows all of them again.

## 20 December 2026 – 1.3.1

- **Large Excel exports finish again:** an export with a lot of text, for example one that includes comments, could stay on "Preparing export…" and never finish. It now completes normally.

## 20 December 2026 – 1.3.0

- **Choose several values in a filter:** Status, Issue type, Priority, Assignee and the other filters are now lists with tick boxes. An issue is shown when it has any of the ticked values in every filter you use.
- **Custom dates without an end date:** only **From** is needed. Leave **To** empty and the report runs up to today, also on later days.

## 19 December 2026 – 1.2.2

- **Saved filter search:** the settings now list only the filters whose name contains what you typed. Before, typing *Filter for Sales* listed every filter with any of those words in its name.
- When no saved filter matches, the list now says so.

## 18 December 2026 – 1.2.1

- **Custom dates:** until both days are chosen, the report covers all loaded issues and says so, with *Choose both dates* beside the date boxes.

## 18 December 2026 – 1.2.0

- **Custom dates:** choose a From and a To day as the period, in the settings or on the gadget.
- **One-line summary** above the key figures and on PNG exports, such as *Last 3 months: 20 created, 4 resolved. 16 open now, 6 of them overdue.*
- **Better or worse at a glance:** *Created* and *Resolved* show the change from the previous period.
- **Click a figure to see its issues:** *Created*, *Resolved*, *Open now*, *Overdue* and *Unassigned* open those issues in the Issues view.
- **Less to read:** breakdowns where every issue has the same value are hidden, the less used ones sit under **More breakdowns**, and the trend starts at the first week or month with issues.
- **Simpler settings:** the basics are at the top and the rest is under **Advanced settings**.

## 18 December 2026 – 1.1.1

- **Settings check:** an unknown field or project in the query is now reported with Jira's reason, for example *Field 'x' does not exist*, instead of "Works. About 0 issues".

## 18 December 2026 – 1.1.0

- **Languages:** the gadget now speaks Norwegian, German and Arabic as well as English, following each person's Jira language. Arabic reads right to left, including the chart and the PNG export.
- **Clearer time figures:** *Lead time* is now **Time to resolve** (from created to resolved) and *Cycle time* is **Time in work** (from when work started, such as the first move to *In Progress*, to resolved). Each tile shows the typical value with the average beside it, and a short explanation sits under the tiles. Export columns are renamed to match.
- **Settings check:** when Jira rejects a query, **Check** now shows Jira's own reason, so you can see what to fix. Only the person editing the gadget sees it.

## 18 December 2026 – 1.0.1

- **Issues tab:** long issue types, assignees and status names wrap, so the due and updated dates stay visible in a narrow gadget.
- **Grouping by a built-in field** such as Issue Type or Status no longer shows its breakdown, filter and export column twice.
- **PNG export:** number headings line up with their numbers.
- New pages: [Support](./support.html) and [End-user terms](./end-user-terms.html), and a section in the [privacy policy](../privacy-policy.html#project-reports-for-jira-cloud).

## 18 December 2026 – 1.0.0

**First release of Project Reports for Jira Cloud**, a dashboard gadget for management and customer reporting on Jira projects:

- **Choose the issues** by project list (with optional extra JQL), saved filter or JQL. Results follow each viewer's own Jira permissions.
- **Management view:** key figures (created, resolved, open, average and median lead and cycle time, overdue, unassigned), a weekly or monthly trend, and breakdowns by status, type, priority, assignee, component, fix version, label, sprint and parent that filter the report when clicked.
- **Customer view:** issues grouped by a field you choose, such as a customer field, with a report for each group.
- **Issues view:** the matching issues, with search, opening in Jira when clicked.
- **Exports:** CSV, Excel and PNG with the standard fields, time tracking and any extra fields you pick. Comments and attachment details (name, size, author, date and link, not the file) can be added to CSV and Excel.
- Settings are in the gadget's edit view, with a short hint under each option.
- The app runs entirely on Atlassian and sends no data elsewhere.
