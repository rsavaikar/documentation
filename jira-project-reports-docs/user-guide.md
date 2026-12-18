---
layout: default
title: User guide
---

[Home](./) · [User guide](./user-guide.html) · [Product guide](./product-guide.html) · [Troubleshooting](./troubleshooting.html) · [Release notes](./release-notes.html) · [Support](./support.html)

# Project Reports for Jira Cloud – User guide

*Last updated: 18 December 2026 · Rahul Savaikar*

## Add the gadget

1. Open a dashboard you own (or create one), then select **Edit**.
2. Select **Add gadget**, search for **Project Reports for Jira Cloud** and add it.
3. The gadget opens its settings. Fill them in and select **Save**.

To change the settings later, edit the dashboard, open the gadget's menu (**⋯**) and select **Configure**.

## Settings

Each option has a short instruction under it in the gadget too.

| Setting | What it does |
|---|---|
| **Which issues** | **Projects**: tick one or more projects (any Jira project you can browse, service projects included), and optionally narrow them with JQL such as `updated >= -12M`. **Saved filter**: pick one of your filters, or one shared with you. **JQL query**: any JQL that works in Jira's issue search. Select **Check** to see roughly how many issues match; if Jira rejects the query, Check shows Jira's reason. |
| **Gadget title** | Shown at the top and on exported images. |
| **Open on** | The view the gadget shows first: Management, Customer or Issues. |
| **Default period** | Last 4 weeks, 3, 6 or 12 months, this year, or all loaded issues. Viewers can change it on the gadget. |
| **Trend by** | Week or month buckets for the trend chart. |
| **Show time in work** | Time in work counts from when work started (the first move out of *To Do*, such as to *In Progress*) to resolved. It reads each issue's history, so turn it off if a very large report loads slowly. |
| **Customer reporting – Group by** | The field that names your customer or organisation: a custom field such as "Customer", or Component, Label, Fix version and so on. |
| **Extra columns in exports** | Up to 20 more fields to add to the CSV and Excel exports. |
| **Comments and attachments in exports** | Adds comments (author, date, text) and attachments (file name, size, author, date and a link into Jira) to the exports. They load only when you export. **Leave out internal and restricted comments** is on by default; keep it on for customer exports. |
| **Refresh automatically** | Reloads the issues every 15, 30 or 60 minutes while the dashboard is open. |

**Tip:** to keep the *Created* and *Resolved* figures complete, limit by `updated` rather than `created` in your JQL. An issue created before the period but resolved in it still counts as resolved.

## The three views

- **Management**: key-figure tiles, the trend chart and a breakdown for each of status, issue type, priority, assignee, component, fix version, label, sprint, parent/epic and your customer field. Click a bar to filter by it, and click it again to clear the filter. The filter boxes above do the same.
- **Customer** (named after your group-by field): first a table with one line per customer (issues, open, created and resolved in the period, overdue, typical time to resolve). Click a line, or pick a customer from the list, to see that customer's own report: tiles, trend and issue list.
- **Issues**: the issue list with search. Overdue due dates are shown in red. Click a key to open the issue.

## Languages

The gadget follows your own Jira language: English, Norwegian, German or Arabic. To change it, choose a language in your Atlassian account's language settings; other languages show the gadget in English. In Arabic the gadget, its chart and the PNG export read right to left.

## Exports

Each view has **Export: CSV · Excel · PNG**. Exports contain the issues that the current filters, period and customer leave on screen.

- **CSV**: UTF-8 and comma-separated. It opens correctly in Excel, Google Sheets and Numbers. Cells that could run as spreadsheet formulas are neutralised.
- **Excel**: an *Issues* sheet, plus *Comments* and *Attachments* sheets when those are switched on.
- **PNG**: an image of the view with its title, the period, the filters and the date, ready to paste into a slide or an e-mail.
