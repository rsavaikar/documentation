---
layout: default
title: Release notes
---

[Home](./) · [Product guide](./product-guide.html) · [Admin guide](./admin-guide.html) · [For dashboard viewers](./for-viewers.html) · [Troubleshooting](./troubleshooting.html) · [Release notes](./release-notes.html) · [Support](./support.html)

# KPI Dashboard Gadget – Release notes

*Last updated: 19 December 2026 · Rahul Savaikar*

Updates install automatically. If a dashboard still shows the previous version, press Ctrl+F5. None of these releases needed new permissions.

## 19 December 2026

**All gadgets: saved filter search.** The settings now list only the filters whose name contains what you typed. Before, typing *Filter for Sales* listed every filter with any of those words in its name.

## 5 December 2026

**KPI Dashboard and SLA Overview: custom dates.** The Month list has a new option, **Custom dates…**, that shows **From** and **To** dates under the filters, for periods such as a quarter or the last six weeks:

- Both days are included, and an empty date means no limit.
- Tickets are dated by the same field as the Month list (the chosen month field, else the assignment date, else the created date).
- Switching from a month starts the dates on that month.
- In SLA Overview the trend shows the months in the period; captions and exports name the dates.
- The dates stay after a page reload or refresh, for each gadget in your browser, until you clear them, press **Reset filters** or choose another month.

**All gadgets: filter dropdowns.** Engineer(s), Organization(s), Status and Priority open as a dropdown under their own button, over the gadget, instead of as a box below the filters. A click outside, Escape or **Done** closes them.

**Partner Case Overview: tiles open their tickets.** Click the number on **High / critical open cases** or **Stale cases** to open those tickets in Jira.

## 24 November 2026

**SLA Overview: three new charts**, for the SLA chosen under **Charts show** (first response, resolution or response after assignment):

- **Open tickets by SLA status:** past target, about to breach, at risk and on track, now.
- **How close to the target:** measured tickets by the share of the target used, from under 50% to over 200%, so near misses stand apart from large breaches.
- **Met vs breached by organization:** the 10 organisations with the most tickets, lowest met % first; **Load more** adds 10, and **Organization(s)** shows only the organisations you choose.

Each chart follows the filters, opens its tickets in Jira when clicked, and exports as PNG.

## 23 November 2026

**All gadgets: choose JSM projects.** A third way to choose the tickets, next to JQL and saved filter: tick Jira Service Management projects in a list, with optional extra JQL such as a date condition. No new permission is needed.

**SLA Overview: the goals Jira applied.**

- **SLA by priority** shows, for an SLA from Jira, the goals Jira applied to those tickets (for example 1–4 h when customers differ), where it said "Jira SLA".
- **SLA by organization** has a **Goal** column for first response and resolution, so each customer's SLA is visible next to its results.
- The settings show target columns only for SLAs on the gadget's own targets; an SLA from Jira gets one line saying its goals come from Jira per customer and priority.

**SLA Overview: choose where the clocks start.** A new setting, **Start the SLA clocks from**, chooses **Created** (default) or **Assignment Date/Time (else Created)** for the gadget's own first response and resolution clocks:

- From the assignment date, first response stops at the first reply the customer could see after it, and resolution runs to the resolved date. Tickets without an assignment date start from created, and the gadget says how many.
- **Response after assignment** stays available whenever an assignment date field is set, also next to Jira SLA fields, with its own targets. It is hidden only when the gadget's own first response already starts from the assignment date, because it would be the same measure. (An earlier update today removed it; this restores it. Check its targets on gadgets saved in between.)
- The settings describe what each SLA actually measures, including when first response and resolution come from Jira SLA fields.
- A line above the figures says where each SLA's clock starts, or that it comes from Jira's own SLA, with a **How SLAs are measured** link to this documentation. The settings have the same link.
- Jira SLA fields still set their own start; the setting is greyed out when both SLAs use them.

**New: SLA Overview gadget.** A third gadget for service-level results:

- **First response** and **Resolution** SLAs, either from your Jira Service Management SLA fields (with Jira's own goals per customer, calendars, pauses and stop conditions) or from targets per priority on a 24/7 or business-hours clock.
- **Response after assignment:** time from the assignment date to the first reply the customer could see, with its own targets. Shown when an assignment date field is set.
- Targets per priority use the priorities of your projects, fetched from Jira.
- Met, breached and median times; open tickets **at risk**, **about to breach** within 4, 8 or 24 hours, and **past target**.
- An SLA trend by month, or by week when a month is selected.
- SLA by priority, by organisation and by engineer, and a list of open tickets past or near their target, with each ticket's Jira status.
- CSV and PNG exports; long lists show 10 rows with **Load more**.

**All gadgets**

- The gadgets now load up to **4,000** tickets, up from 3,000.
- Fixed: choosing the first filter in the **Saved filter** list didn't register, so the settings couldn't be saved with it.

**Fixes in SLA Overview, same day**

- Fixed: the gadget failed to display when a first response or resolution SLA was left as **Not used**.
- Fixed: CSV exports were named, for example, `sla-at-risk.csv-2026-11-23.csv`; they are now `sla-at-risk-2026-11-23.csv`.
- Clicking a point on the SLA trend now also opens months or weeks with no breaches.
- The **Month** filter lists the newest month first, as in KPI Dashboard.

## 19 November 2026

**KPI Dashboard: Black hole tickets.** A new figure for open tickets parked in waiting statuses, such as Waiting for Development, without an update for a set number of days, and how many of them have no linked issue. Set the statuses and days in the gadget's settings; the figure stays hidden until statuses are set.

## 31 October 2026

**KPI Dashboard:** **Tickets by engineer** is split by status.

## 30 October 2026

- Choose each gadget's fields from lists of your own Jira fields, saved by field ID.
- **Tickets by engineer** follows the **Assignment time only** option.
- Use Jira Service Management's own SLA results for first response and resolution in KPI Dashboard.
- The key figures fit on one row on wide gadgets.
- The set-up message points to **Configure**.
- New gadgets start with neutral defaults: no field names or organisation prefixes are filled in, and filters that have nothing to show are hidden.
- Response time labels follow the assignment date setting: without an assignment date field they say "response time", not "response after assignment".
- Partner Case Overview's settings show only what it uses: the partner and customer prefixes.

## 29 October 2026

**Security review fixes**

- Two permissions the app didn't use were removed, so it now asks for less access.
- Error messages no longer quote the gadget's JQL query.
- Settings and filter values are checked before use, and CSV exports write cells a spreadsheet could run as a formula as plain text.

**Settings per gadget.** Field names, organisation prefixes and other site-specific values are set in each gadget's settings instead of being built in, so the app works on any Jira site.

## 16 October 2026

**First release**, with two gadgets for Jira dashboards:

- **KPI Dashboard:** key figures, a monthly ticket trend, tickets by engineer and by organisation, engineer performance, recently resolved tickets and customer satisfaction (CSAT), with filters for month, engineer, organisation, status and request scope.
- **Partner Case Overview:** open cases per customer and by status, high and critical priority cases, stale cases and recently resolved cases, filtered by partner or organisation.

Choose each gadget's tickets with a JQL query or saved filter; Jira decides which of them each viewer may see.

---

[Troubleshooting](./troubleshooting.html) · [Support SLA](../sla.html) · [Privacy policy](../privacy-policy.html#kpi-dashboard-gadget) · [End-user terms](./end-user-terms.html)
