---
layout: default
title: Product guide
---

[Home](./) · [User guide](./user-guide.html) · [Product guide](./product-guide.html) · [Troubleshooting](./troubleshooting.html) · [Release notes](./release-notes.html) · [Support](./support.html)

# Project Reports for Jira Cloud – Product guide

*Last updated: 21 December 2026 · Rahul Savaikar*

## How the figures are calculated

| Figure | Definition |
|---|---|
| Created | Issues created in the period, with the change from the previous period. |
| Resolved | Issues with a resolution date in the period, with the change from the previous period. |
| Open now | Issues whose status is not in the *Done* category. |
| Overdue | Open issues whose due date is before today. |
| Unassigned | Open issues with no assignee. |
| Time to resolve | From created to resolved, for issues resolved in the period. Shown as the typical (median) value, with the average and the number of issues beside it. Under a day, it is shown in hours, such as *< 1 h* or *5 h*. |
| Time in work | From when work started — the first move out of a *To Do* status, such as to *In Progress* — to resolved, for issues resolved in the period. Shown the same way. Issues that never left *To Do* before being resolved are left out, so it can count fewer issues than *Time to resolve* and even be longer. |
| Trend | Created and resolved issues for each week (starting Monday) or month, and how many were open at the end of each. |

The figures are calculated from the issues that the gadget's settings select and that the viewer may see, with the filters on screen applied.

## Requirements

Jira Cloud. Works with Jira Software projects and with service projects. Sprint breakdowns need Jira Software's Sprint field.

## Security and privacy

- The app reads Jira as the person viewing the dashboard, so issue security, project permissions and filter sharing all apply.
- Permission scope: `read:jira-work` only.
- Runs on Atlassian: there are no outbound calls and no remote back end.
- No issue data is stored. The gadget's settings are saved by Jira with your dashboard. The period and *Trend by* you pick on the gadget are remembered in your own browser.
- Error messages never quote your JQL or field values.

## Limits

- Up to 5,000 issues for each gadget. Narrow the issues if the gadget says it reached the limit.
- The on-screen issue list shows 200 issues, PNG tables show 60 rows, and CSV and Excel exports contain all of them.
- Up to 500 comments for each issue in exports.
