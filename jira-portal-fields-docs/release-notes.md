---
layout: default
title: Release notes
---

[Home](./) · [Product guide](./product-guide.html) · [Admin guide](./admin-guide.html) · [For portal customers](./for-customers.html) · [Troubleshooting](./troubleshooting.html) · [Release notes](./release-notes.html) · [Support](./support.html)

# Portal Fields for JSM Cloud – Release notes

*Last updated: 8 December 2026 · Rahul Savaikar*

Updates install automatically. If the portal still shows the previous version, press Ctrl+F5. None of these releases needed new permissions.

## 8 December 2026

**Easier for portal customers.**

![The Advanced request report section saying "4 of your requests are waiting for your reply", above the portal's Requests list](./assets/images/portal-waiting.png)
*Example with test data; names blurred.*

- **Waiting for your reply:** the portal section shows how many of the customer's own open requests wait for their reply, for example "4 of your requests are waiting for your reply". One click opens the report showing just those requests. The status filter has a new option, **Waiting for customer**.
- **Status colours** as in the portal's own list: grey for not started, blue for in progress, green for done, and yellow for requests waiting for the customer.
- **SLA labels:** SLA columns show **Met** or **Breached** once the target is reached, the time left while it runs (for example "2h left"), or **Paused**. Pointing at an SLA column heading explains it. CSV and Excel exports use the same words.
- **Remembered filters:** the report opens with the customer's last filters, on any computer. **Clear filters** brings back the standard ones.
- **A more readable table:** summaries get more room, short values such as dates and statuses stay on one line, and **Reference** stays in view when the table scrolls sideways.

![The request report with coloured statuses: Open in grey, Waiting for support in blue and Waiting for customer in yellow](./assets/images/report-status-colours.png)
*Example with test data; names blurred.*

**For administrators:** "waiting for customer" is recognised by status name, such as "Waiting for customer", in English, Norwegian, German and Arabic. See the [Admin guide](./admin-guide.html). The saved filters are stored with each customer's column layout and handled the same way; see the [privacy policy](../privacy-policy.html#portal-fields-for-jsm-cloud).

## 19 November 2026

Jira's settings show the app's logo and its full name, **Portal Fields for Jira Service Management Cloud**, under **Jira settings → Apps** and **Space settings → Apps**.

## 29 October 2026

**Security fixes**

- **Show all requests** never adds requests that have an issue security level. Customers see those only where Jira already lets them.
- CSV exports write cells a spreadsheet could run as a formula as plain text, also in spreadsheets that use `;` as the list separator.
- The app's logs no longer record Jira's error text, which can quote names and values.

## 28 October 2026

**First release**: an **Advanced request report** on the customer portal's Requests page.

- A request list with the fields your administrators choose, such as priority, SLA times and organisations, next to the standard columns. Customers search, filter, sort, choose their columns and export to CSV or Excel.
- Charts: requests by status, created vs resolved, SLA met vs breached and requests by field, each downloadable as PNG, JPG, PDF, CSV or Excel.
- Switched on per service project; Jira decides which requests each customer sees.
- An emergency switch under **Jira settings → Apps** turns the app off on all portals at once.
- Users see a plain message with a reference when something fails, never Jira's error details.
- Column layouts are reported to Atlassian weekly as personal data, and those of closed accounts are erased.
- English, Norwegian, German and Arabic.

---

[Troubleshooting](./troubleshooting.html) · [Support SLA](../sla.html) · [Privacy policy](../privacy-policy.html#portal-fields-for-jsm-cloud) · [End-user terms](./end-user-terms.html)
