# Cloud Connector for Jira – documentation site

Source of the public documentation for **Cloud Connector for Jira**, published with GitHub Pages at
<https://rsavaikar.github.io/documentation/jira-cloud-connector-docs/>.

| Page | File |
| --- | --- |
| Home | `index.md` |
| Product guide | `product-guide.md` |
| Admin guide | `admin-guide.md` |
| Install | `install.md` |
| For Jira users | `for-jira-users.md` |
| Troubleshooting | `troubleshooting.md` |
| Release notes | `release-notes.md` |
| Support | `support.md` |
| End-user terms | `end-user-terms.md` |

Each page is a Markdown file with a `layout: default` front matter. The site title, theme and plugins are shared by all apps and set in `_config.yml` at the repository root, because GitHub Pages reads it only there. Pushing to `main` republishes the site within a few minutes.

The pages used to live at the repository root. Each page's `redirect_from` line sends the old address (for example `/documentation/product-guide.html`) to the new one, so links already in the app and on the Marketplace keep working. Keep those lines. The old home address, `/documentation/`, is now the Silverfox Labs landing page, which links here.

The Support SLA and privacy policy are shared by all apps: `sla.md` and `privacy-policy.md` at the repository root, with a section per app. The old addresses in this folder redirect there.

Support: [support@rahulsavaikar.atlassian.net](mailto:support@rahulsavaikar.atlassian.net)
