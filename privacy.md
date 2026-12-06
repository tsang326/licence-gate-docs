---
title: Licence Gate privacy policy
---
# Licence Gate privacy policy

Last updated: 6 December 2026

Licence Gate is an app for Jira and Confluence, built on Atlassian Forge. This page explains what it reads and stores.

## What the app reads
- Jira issues that Licence Gate is used on: summary, issue links, status, and the app's own issue properties.
- The Confluence page you choose as a release's credits page.
- The account ID of the person who presses "Load example", so the example project can name that person as its lead.
- A project's workflow, when a Jira admin presses "Turn on for this project".

## What the app stores, and where
Everything stays inside your Atlassian site:
- Asset licence details you enter (asset name, licence identifier, author to credit, source, and two yes/no flags) are saved as Jira issue properties on that issue.
- Release settings (commercial or not, and which Confluence page holds the credits) are saved as a Jira issue property on the release issue.
- "Load example" creates a Jira project, issues, links and a Confluence space and page in your site. The example data is fictional.

The app keeps no database of its own and no copy of your data outside your site.

## What the app sends elsewhere
Nothing. The app makes no calls to servers outside Atlassian, uses no AI models, has no analytics, and shares nothing with third parties. Atlassian runs the app's code on Forge, and Forge keeps the app's error logs. Those logs can contain issue keys and error messages.

## Removing data
Uninstalling the app stops it from running. The issue properties, and anything "Load example" created, remain in your site until you delete them.

## Licence terms
Licence Gate flags licence terms. It is not legal advice.

## Contact
Questions or problems: [open an issue](https://github.com/tsang326/licence-gate-docs/issues).
