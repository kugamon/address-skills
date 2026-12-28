# address-skills

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A Claude Desktop / Cowork **plugin marketplace** that ships a single plugin (`kugamon-account-contact-sync`) for Salesforce orgs running **Kugamon Account & Contact Sync**, Kugamon's free app that keeps Account and Contact addresses, phone and fax in step.

This repo **does not install the app or an MCP server**. It assumes you already have a Salesforce MCP server connected to an org with the app installed. The plugin's job is to teach Claude what the app copies, when, and what it leaves alone, so it can set it up, fix addresses and explain them.

The plugin is in **beta** (version 0.2.0).

## Why this plugin

Out of the box, Claude can query and update Salesforce records, but it doesn't know:

- **What the app copies by itself**: Billing to Shipping on the Account, Billing to Mailing and Shipping to Other on its Contacts, and phone and fax once they are switched on
- **What it leaves alone**: an address somebody made different, and any record that is opted out
- **What overwrites anyway**: the Contact Address Manager, on every Contact you choose
- **What surprises people**: a cleared address that comes back, more than 20 Contacts that change a little later, Contacts that are skipped without a message
- **How to look before writing**: counting the Contacts a change will reach, and keeping their old addresses

The plugin encodes this as a Cowork skill. It **checks first** that the app is installed and reads the org's settings before changing anything.

## What it can do

| You want to | The skill |
|------|------|
| **Set up an org** | Walks through the Configuration page, page layouts and a first check |
| **Switch a sync on or off** | For the whole org, or for one Account or Contact |
| **Fill blank addresses** | Counts them, then fills a few or explains how to run the whole org |
| **Update one Account's Contacts** | Shows whose own address would be overwritten before anything is written |
| **Know why** | Works through the reasons an address did or didn't change |
| **Find Contacts that don't match** | Compares each Contact with its Account |
| **Load data safely** | Says what the app will do to the records you load |

## Prerequisites

1. **A Salesforce MCP server** connected to the target org, e.g. [salesforce-mcp-auto-auth-chrome](https://github.com/kugamon/salesforce-mcp-auto-auth-chrome). The skill assumes the agent can describe objects, run SOQL (and Tooling API queries) and update records in the org.
2. **[salesforce-core-skills](https://github.com/kugamon/salesforce-core-skills)**: install this marketplace first. It provides the general Salesforce skills (sf-data for SOQL/DML, sf-metadata, …) that this plugin builds on.
3. **A Salesforce org with Kugamon Account & Contact Sync installed** (namespace: `kugadd`; Installed Packages lists it as Kugamon Account/Contact Sync). No other Kugamon package is needed.

## Repo layout

```
address-skills/                          # repo root = a marketplace
├── .claude-plugin/
│   └── marketplace.json                 # marketplace manifest (lists 1 plugin)
├── README.md                            # you are here
├── CHANGELOG.md
├── LICENSE                              # MIT
└── plugins/
    └── kugamon-account-contact-sync/    # the plugin itself
        ├── .claude-plugin/
        │   └── plugin.json              # plugin manifest
        └── skills/
            └── kugamon-account-contact-sync/
                ├── SKILL.md             # the skill: the rule, settings, workflows
                └── references/          # read on demand: sync rules, setup, fields,
                                         # queries, troubleshooting
```

The marketplace pattern means more plugins can be added under `plugins/<name>/` and registered in `marketplace.json`; the install URL stays the same.

## Install

### Option 1: Cowork "Add marketplace" (recommended)

1. Open Claude Desktop → **Customize** → **Marketplace**.
2. Click **+ Add marketplace** (sometimes labeled **Sync from URL**).
3. URL: `kugamon/address-skills`, or the full URL `https://github.com/kugamon/address-skills`.
4. Click **Sync**. You'll see one plugin: `kugamon-account-contact-sync`.
5. Click **Install**.
6. Restart Claude (Cmd+Q and reopen on macOS) so the skill loads.

### Option 2: Local folder

1. Clone the repo or download the source.
2. In Claude Desktop → **Customize** → **Personal plugins** → **+** → **Local folder**.
3. Pick `plugins/kugamon-account-contact-sync/` (the directory that contains `.claude-plugin/plugin.json`).
4. Toggle it on. Restart Claude.

### Option 3: Manually pin to settings.json

```json
{
  "extraKnownMarketplaces": [
    { "url": "https://github.com/kugamon/address-skills" }
  ],
  "enabledPlugins": ["kugamon-account-contact-sync"]
}
```

## Verify

After installing and restarting, test the skill:

> "Is Kugamon Account & Contact Sync installed in my sandbox, and which syncs are on?"

Claude should look for the app's field on Contact, read the settings record, and say which of the four syncs are on.

## Sample prompts

- "We changed Acme's billing address. Why didn't Jane Doe's mailing address change?"
- "How many Contacts have a blank mailing address, and can you fill them?"
- "Turn on phone sync, and tell me what will happen to existing Contacts."
- "Acme moved offices. Update all their Contacts, but show me first who has a different address."
- "I keep clearing this Contact's address and it keeps coming back."
- "I'm loading 5,000 Accounts tomorrow. What will the address app do?"
- "Which Contacts at Globex no longer match the Account's billing address?"

## Troubleshooting

**"This repository isn't a marketplace — no manifest found at .claude-plugin/marketplace.json".** Make sure you're on `main`; the manifest lives at the repo root.

**Plugin loads but the skill doesn't trigger.** Restart Claude Desktop fully (Cmd+Q on macOS). Skills are loaded at session start.

**Claude says the app isn't installed.** Check that the MCP server is connected to the right org, and that your Salesforce user can see the *Disable Account to Contact Sync* field on Contact.

**You already had a skill with this name.** Remove the older skill file (0.1.0): it has mistakes that this version corrects (see [CHANGELOG.md](CHANGELOG.md)).

## Contributing

This skill is maintained by Kugamon. Outside pull requests aren't accepted, but issues are welcome: if the skill disagrees with how the app behaves, open an [issue](https://github.com/kugamon/address-skills/issues) with the package version and what you saw, or email [support@kugamon.com](mailto:support@kugamon.com).

The MIT license lets you fork and adapt the skill for your own use.

## Related projects

- **[kugamon-skills](https://github.com/kugamon/kugamon-skills)**: Kugamon Quote to Cash and Subscription Management.
- **[rooms-skills](https://github.com/kugamon/rooms-skills)**: Kugamon Rooms, deal rooms in Salesforce.

## License

[MIT](./LICENSE) — © 2026 Kugamon LLC. You are free to use, modify, and redistribute the skills in this repository, including commercially, provided the license and copyright notice are preserved.

The MIT license covers this repository only. Kugamon Account & Contact Sync is a product of Kugamon LLC; use of the package is subject to its own terms. Not affiliated with Salesforce, Inc. or with Anthropic.

## Support

Questions or issues? Contact [support@kugamon.com](mailto:support@kugamon.com).
