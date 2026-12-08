---
title: Licence Gate privacy policy
---
# Licence Gate privacy policy

Last updated: 7 December 2026

Licence Gate is an app for Jira and Confluence, built on Atlassian Forge by Trường Sang Võ. I, the developer, am responsible for how this app handles your data; Atlassian is not. Atlassian's own privacy policy covers Jira, Confluence and Rovo themselves.

## What the app reads
- Jira issues that Licence Gate is used on: summary, status, issue links, project, and the app's own issue and project properties.
- The Confluence page set as a release's credits page, if the app is installed in Confluence.
- Your account ID, when you press "Load example" (to name you as the example project's lead), and when you mark a licence as reviewed, mark an issue as not an asset, or change whether a release is commercial (to record who did it).
- Display names of the people recorded above, looked up from Jira each time the panel, the validator or the Rovo agent shows who did something. Names are not stored.
- A project's workflow, when a Jira admin turns on the block.

## What the app stores, and where
Everything is stored inside your own Atlassian site, as Jira issue and project properties:
- Asset licence details you enter: asset name, licence identifier, author to credit, source, and two yes/no flags. When someone marks a licence as reviewed, their account ID and the date.
- Release settings: commercial or not (with the account ID of who set it, and when), which Confluence page holds the credits, or a credits list typed on the release.
- Issues marked "not an asset", with the account ID of who marked them, and when.
- For each project where the block is on, a note saying so.
- "Load example" creates a Jira project, issues and links, and, when Confluence is available, a Confluence space and page. The example data is fictional.

The app keeps no database of its own and no copy of your data outside your site. Your data therefore stays wherever Atlassian hosts your site, under your site's data residency settings. The app's code runs on Atlassian's Forge platform.

## What the app sends elsewhere
Nothing. The app makes no calls to servers outside Atlassian, uses no AI models, has no analytics, and shares nothing with third parties. If your site has Rovo and you ask the Licence Gate agent about a release, the app returns its verdict (asset names, licence ids, author names and reasons) into that Rovo chat. Forge keeps the app's error logs; they can contain issue keys and error messages, and you can turn off the developer's access to them in admin.atlassian.com.

## Removing data
Uninstalling the app stops it from running. The properties and anything "Load example" created stay in your site until you delete them; deleting an issue or project deletes its properties.

## Changes
If this policy changes in a way that affects what the app reads, stores or sends, I will update this page and its date before the new version of the app is deployed.

## Licence terms
Licence Gate flags licence terms. It is not legal advice.

## Contact
Questions or problems: [open an issue](https://github.com/tsang326/licence-gate-docs/issues).
