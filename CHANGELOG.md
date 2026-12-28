# Changelog

All notable changes to the skills in this repository. Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [Semantic Versioning](https://semver.org/).

## [0.2.0] — 2026-12-28

First public release of the `kugamon-account-contact-sync` plugin (beta), with one skill, for Salesforce orgs running Kugamon Account & Contact Sync (namespace `kugadd`).

### Added

- `SKILL.md`: package detection and the package versions table; the rule that decides what is copied; settings and what is on after install; eight workflows (set up an org, switch a sync on or off, fill blank addresses, update one Account's Contacts together, explain why an address did or didn't change, find Contacts that don't match, make a Contact follow again, before a data load); common issues.
- `references/sync-rules.md`: what is copied when, case by case.
- `references/setup.md`: the Configuration page, page layouts and the Contact Address Manager.
- `references/fields.md`: every field the app adds, with API names and defaults.
- `references/queries.md`: SOQL for settings, blank addresses, comparing Contacts with their Account, and background work.
- `references/troubleshooting.md`: symptoms, causes and fixes.

### Changed

For anyone who installed the 0.1.0 skill file: remove it and install this plugin instead. It corrects these points.

- The Contact Address Manager **does** replace a Contact's own address, also on Contacts that are opted out. Only the automatic sync leaves such addresses alone.
- Phone and fax sync are **off** after install, not on.
- The button on the Configuration page is called **Start Sync Process**, and the page opens from Setup → Installed Packages → Configure.
- The Contact Address Manager opens from its button on an Account. It needs one.

### Notes

- Written from the newest package version. The rules for saving Accounts and Contacts were tried in a Salesforce org on 28 December 2026, and every query was run there read-only.
