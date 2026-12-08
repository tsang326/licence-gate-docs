---
title: Licence Gate: install and test
---
# Licence Gate: install and test

Licence Gate stops a game release in Jira from moving to Done while an asset linked to it carries a licence that does not allow the release, or a required credit is missing. It reads the credits from a Confluence page, or from a list on the release issue when the site has no Confluence.

You need a Jira Cloud site where you are a Jira admin. Testing takes about 5 minutes.

## 1. Install

1. Open the Jira installation link: [install in Jira](https://developer.atlassian.com/console/install/39f86b50-1a3d-469f-b45f-4b72eb5520cf?signature=AYABeOHPNTYt0R7%2F0JYt02kcIGYAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBVk7yVMoEAmT8Wy%2FdXXcDLQAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDKVg1MwzjcyYRFgS2wIBEIA7QyLhFT8MG45Kg97yQO%2FMgpBJxE0k%2BcCorTQJTADcYG5J5UCtDnTljBql3Al0V3g5K71lz%2FAqPoq5uoEAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgFlE0fwyOqH9eOOnlrgc%2BhaAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMh3xw603yE0q85ScnAgEQgDsyaVN2e4l4hznc68GLplgLmA%2FbnZlZzwUNFlVqRQwkd7tDx%2BJEYmiJzQa2eihQgSGBHoddwQiHEDU%2BUAAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAX6XJ%2BCHYNVH4ShdpC4g0YsAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAz89X8t2vRDoMyvJgECARCAO%2FAG2lG%2FQCgZrcO%2FY7Cc3BfeIV8jeInpYiDredzqh%2BYqs08ribzqPkvBXctiZlHqkhBxNi%2FLP%2BI9AtqfAgAAAAAMAAAQAAAAAAAAAAAAAAAAAJFEgnDDgqBwsitbcTBdu4H%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADLxcmQ3k8m2rshOxgzGu8JYVFbiqwZHRZ4%2B%2BVzg68eZn7B1iUtbpoWSMYTIUaIHFG6opC5pMsmdgkwHgL3gCir9NVU%3D&product=jira)
2. Choose your site and press **Install**.
3. Optional: if your site also has Confluence, install it there too with [this Confluence link](https://developer.atlassian.com/console/install/39f86b50-1a3d-469f-b45f-4b72eb5520cf?signature=AYABeOHPNTYt0R7%2F0JYt02kcIGYAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBVk7yVMoEAmT8Wy%2FdXXcDLQAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDKVg1MwzjcyYRFgS2wIBEIA7QyLhFT8MG45Kg97yQO%2FMgpBJxE0k%2BcCorTQJTADcYG5J5UCtDnTljBql3Al0V3g5K71lz%2FAqPoq5uoEAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgFlE0fwyOqH9eOOnlrgc%2BhaAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMh3xw603yE0q85ScnAgEQgDsyaVN2e4l4hznc68GLplgLmA%2FbnZlZzwUNFlVqRQwkd7tDx%2BJEYmiJzQa2eihQgSGBHoddwQiHEDU%2BUAAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAX6XJ%2BCHYNVH4ShdpC4g0YsAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAz89X8t2vRDoMyvJgECARCAO%2FAG2lG%2FQCgZrcO%2FY7Cc3BfeIV8jeInpYiDredzqh%2BYqs08ribzqPkvBXctiZlHqkhBxNi%2FLP%2BI9AtqfAgAAAAAMAAAQAAAAAAAAAAAAAAAAAJFEgnDDgqBwsitbcTBdu4H%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADLxcmQ3k8m2rshOxgzGu8JYVFbiqwZHRZ4%2B%2BVzg68eZn7B1iUtbpoWSMYTIUaIHFG6opC5pMsmdgkwHgL3gCir9NVU%3D&product=confluence). The example then writes its credits to a Confluence page. Without this step everything still works; the credits live on the release issue.

## 2. Load the example

1. In Jira, open **Apps → Licence Gate**.
2. Press **Load example**. It creates a company-managed project *Licence Gate Demo* (key LGD) for a fictional game, *Moonlit Orchard*: one release issue, six asset issues linked to it, and one spare CC0 asset that is not linked yet. The authors are invented names; the licences are real SPDX ids. It also turns on the block for LGD (this needs a Jira admin). Each press creates a fresh release, so you can start over.
3. The box under the button names the release issue, for example `LGD-1`, and says whether the block is on. Use that key below.

## 3. Try to ship

1. Open that release issue.
2. Move it to **Done**. Jira refuses with a message like this (the order of the two assets can vary):
   > 2 assets block this release. Forest Tileset: CC BY-NC 4.0: no commercial use, and this release is commercial. | Hero Sprite Sheet: CC BY 4.0: credit to Tomas Reyes is missing from the credits.
3. To see every asset, open the issue's **Details → Apps → Asset licences** section (on some sites it is its own section). The first line says *Cannot ship*, *Can ship, with notes* or *Clear to ship*; the next line says whether the block is on. Each asset shows *Clear*, *Notes* or *Blocks release*, with the reason.

## 4. Fix it and ship

1. Add the credit. With Confluence: open the credits page linked in the panel and add a line naming *Tomas Reyes*. Without Confluence: press **Edit credits list** in the panel, add `Hero Sprite Sheet by Tomas Reyes (CC BY 4.0)`, and save.
2. Remove the non-commercial asset: in **Linked work items**, hover over the *Forest Tileset* row and press the unlink icon at its right end; then press **Link a work item** (the **+** next to *Linked work items*), search for *Meadow*, pick the *Meadow Tileset (CC0 replacement)* whose name ends with your release key, choose any relationship (for example *relates to*; every link type counts), and press **Link work item**. Or press **Mark non-commercial** if this build is a free jam version; the panel then shows who made that call and when.
3. Press **Check again**, then move the release to Done. It goes through.

## 5. Use your own licence

1. Press **Load example** again for a fresh release, so the one you shipped stays shipped.
2. Create any issue in LGD and link it to the new release (any link type). The release now shows it as *Blocks release*: a linked issue with no licence recorded counts as an asset with no licence. Press **Not an asset** if it is not one.
3. Open the new issue's **Asset licences** section. Type a licence id (for example `CC-BY-SA-4.0`, `CC-BY-NC-ND-4.0`, `CC0`, `MIT`, `OFL-1.1`), an author, and tick *We changed this asset* if you like. Save.
4. Press **Check again** on the release. Unknown ids get "needs a person to review it" and block until someone ticks *A person reviewed this licence*; the panel then names who ticked it and when.

## 6. Ask Rovo (only on sites with Rovo)

Open Rovo chat, choose the **Licence Gate** agent, and ask "Can LGD-1 ship?" (use your release key). The agent calls the app's `check-release-licences` action, which returns the same verdict as the panel. The app itself calls no AI model.

## Limits

- Blocking works in company-managed projects. Team-managed projects get the verdict in the Asset licences section, because Jira does not offer app workflow checks there.
- A credit counts when the credits name the author, on one line or across lines (accents and case ignored); for CC licences the app also looks for the licence name or a link on the line that names the author and adds a note when it is missing. It does not check where in the game the credits appear.
- The app's data lives in Jira issue properties. Someone with edit rights who removes them through the REST API also removes the release from the check.
- The licence table covers 14 common licences. Anything else, including a bare "public domain", needs a person to review it.
- Licence Gate flags licence terms; it is not legal advice.

Privacy: [privacy policy](privacy.html). Problems: [open an issue](https://github.com/tsang326/licence-gate-docs/issues).
