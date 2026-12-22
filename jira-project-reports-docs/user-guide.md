---
layout: default
title: User guide
---

[Home](./) · [User guide](./user-guide.html) · [Product guide](./product-guide.html) · [Troubleshooting](./troubleshooting.html) · [Release notes](./release-notes.html) · [Support](./support.html)

# Project Reports for Jira Cloud – User guide

*Last updated: 21 December 2026 · Rahul Savaikar*

## Add the gadget

1. Open a dashboard you own (or create one), then select **Edit**.
2. Select **Add gadget**, search for **Project Reports for Jira Cloud** and add it.
3. The gadget opens its settings. Fill them in and select **Save**.

To change the settings later, edit the dashboard, open the gadget's menu (**⋯**) and select **Configure**.

## Settings

Each option has a short instruction under it in the gadget too. The basics (which issues, the title, the period and customer reporting) are at the top; everything else is under **Advanced settings**, and the defaults suit most reports.

| Setting | What it does |
|---|---|
| **Which issues** | **Projects**: tick one or more projects (any Jira project you can browse, service projects included), and optionally narrow them with JQL such as `updated >= -12M` (under **Advanced settings**). **Saved filter**: pick one of your filters, or one shared with you. **JQL query**: any JQL that works in Jira's issue search. Select **Check** to see roughly how many issues match; if Jira rejects the query, Check shows Jira's reason. |
| **Gadget title** | Shown at the top and on exported images. |
| **Open on** | The view the gadget shows first: Management, Customer or Issues. |
| **Default period** | Last 4 weeks, 3, 6 or 12 months, this year, **custom dates** (a From day and, if you like, a To day, both counted in full; without a To day the report runs up to today), or all loaded issues. Viewers can change it on the gadget, custom dates included. Their choice, and their *Trend by*, is remembered in their own browser after a refresh, for them only, until someone saves a different default period, dates or *Trend by* here. |
| **Trend by** | Week or month buckets for the trend chart. |
| **Show time in work** | Time in work counts from when work started (the first move out of *To Do*, such as to *In Progress*) to resolved. It reads each issue's history, so turn it off if a very large report loads slowly. |
| **Customer reporting – Group by** | The field that names your customer or organisation: a custom field such as "Customer", or Component, Label, Fix version and so on. |
| **Extra columns in exports** | Up to 20 more fields to add to the CSV and Excel exports. The fields you chose are listed below the list: select **×** on one to remove it, or **Clear all** to remove them all. |
| **Comments and attachments in exports** | Adds comments (author, date, text) and attachments (file name, size, author, date and a link into Jira) to the exports. They load only when you export. **Leave out internal and restricted comments** is on by default; keep it on for customer exports. |
| **Refresh automatically** | Reloads the issues every 15, 30 or 60 minutes while the dashboard is open. |

**Tip:** to keep the *Created* and *Resolved* figures complete, limit by `updated` rather than `created` in your JQL. An issue created before the period but resolved in it still counts as resolved.

## The three views

Each view has its own tab colour: **Management** is blue, **Customer** is purple and **Issues** is orange. The open tab is filled with its colour.

- **Management**: a one-line summary (for example *Last 3 months: 20 created, 4 resolved. 16 open now, 6 of them overdue.*), key-figure tiles, the trend chart and breakdowns.
  - *Created* and *Resolved* show the change from the previous period, such as *▲ 2 vs previous period*. The previous period is as long as the one you chose and ends where it starts; for the last 3 months it is the 3 months before, up to the same day.
  - Click *Created*, *Resolved*, *Open now*, *Overdue* or *Unassigned* to see those issues in the Issues view. **Show all issues** there returns to the full list.
  - Breakdowns by status, issue type, priority, assignee and your customer field come first; component, fix version, label, sprint and parent/epic are under **More breakdowns**. A breakdown where every issue has the same value is left out. A breakdown shows its first ten values; when it has more, select **Show all** at its top to see them all and **Show fewer** to go back. Click a bar to filter by it, and click it again to clear the filter.
  - The filter boxes above take several values: open one and tick what you want. An issue is shown when it has any of the ticked values in every filter you use, for example status *Open* or *In Progress*, and priority *High*.
  - The trend starts at the first week or month that has issues.
- **Customer** (named after your group-by field): first a table with one line per customer (issues, open, created and resolved in the period, overdue, typical time to resolve) and the created and resolved trend for all of them. Click a line, or tick one or more customers in the list, to see a report for just those: tiles, trend and issue list, with a line per customer when you chose several. Your choice is also a filter on **Management** and **Issues**. Tick **All (summary)** or select **Clear filters** to see everyone again.
- **Issues**: the issue list with search. Overdue due dates are shown in red. Click a key to open the issue, or middle-click or Ctrl+click it (Cmd+click on a Mac) to open it in a new tab.

## Languages

The gadget follows your own Jira language: English, Norwegian, German or Arabic. To change it, choose a language in your Atlassian account's language settings; other languages show the gadget in English. In Arabic the gadget, its chart and the PNG export read right to left.

## Exports

Each view has **Export: CSV · Excel · PNG**. Exports contain the issues that the current filters, period and customer leave on screen.

- **CSV**: UTF-8 and comma-separated. It opens correctly in Excel, Google Sheets and Numbers. Cells that could run as spreadsheet formulas are neutralised.
- **Excel**: an *Issues* sheet, plus *Comments* and *Attachments* sheets when those are switched on.
- **PNG**: an image of the view with its title, the period, the filters and the date, ready to paste into a slide or an e-mail. For **Management** it holds the breakdowns you see on screen, so open **More breakdowns** first to include those too. Each breakdown lists up to ten values.
