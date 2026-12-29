---
name: kugamon-account-contact-sync
description: Work with Kugamon Account & Contact Sync, the free Salesforce app (namespace kugadd) that keeps Account and Contact addresses, phone and fax in step. Set it up, switch each sync on or off for the org or for one record, fill blank addresses on existing records, mass-update one Account's Contacts, find Contacts that no longer match their Account, and explain why an address did or didn't change. Use when users ask about "Account Contact Sync", "address sync", "the Kugamon address app", "kugadd", the "Contact Address Manager" button, the Account/Contact Sync Configuration page, "Disable Account to Contact Sync", "why didn't the shipping address copy", "why did this Contact's mailing address change", "the phone isn't copying to the Contact", or before a data load or mass update that touches addresses in an org with this app installed.
version: '0.2.1'
status: Beta
---

# Kugamon Account & Contact Sync

A free Salesforce managed package (namespace `kugadd`, listed under Installed Packages as **Kugamon Account/Contact Sync**). The Account is the source: its addresses, phone and fax are copied to its Contacts, and its Billing Address to its own Shipping Address. Nothing is ever copied from a Contact back to the Account. It works on its own, without any other Kugamon package.

| From the Account | To | When it is on |
|---|---|---|
| Billing Address | the Account's Shipping Address | On after install |
| Billing Address | each Contact's Mailing Address | On after install |
| Shipping Address | each Contact's Other Address | On after install |
| Phone | each Contact's Phone | **Off** until an admin switches it on |
| Fax | each Contact's Fax | **Off** until an admin switches it on |

## The rule that explains almost everything

The automatic sync writes a target only when it is **blank**, or when it **still equals the Account's old value**. An address that somebody made different is left alone. So a Contact follows its Account until it gets an address of its own.

**The Contact Address Manager is the exception.** It writes the address you see on the page to every Contact you choose, **over whatever they had**, including Contacts that are opted out of the sync.

Every case, tried one by one: `references/sync-rules.md`.

## Contents

**Start here** · Package Detection (and Package versions) · Rules · Settings

**Workflows** · 1: Set Up an Org · 2: Switch a Sync On or Off · 3: Fill Blank Addresses on Existing Records · 4: Update One Account's Contacts Together · 5: Explain Why an Address Did or Didn't Change · 6: Find Contacts That Don't Match Their Account · 7: Make a Contact Follow Its Account Again · 8: Before a Data Load

**Troubleshooting** · Common Issues

**Reference files**: read one when the task needs it.

| File | Read it for |
|---|---|
| `references/sync-rules.md` | What is copied when, case by case |
| `references/setup.md` | The Configuration page step by step, page layouts, the Contact Address Manager |
| `references/fields.md` | The fields the app adds, with API names and defaults |
| `references/queries.md` | Ready-to-run SOQL |
| `references/troubleshooting.md` | Symptoms, causes and fixes |

---

## Package Detection

**First step: confirm the app is installed.** Describe `Contact` and look for `kugadd__DisableAccountToContactSync__c`. If it isn't there, the app isn't installed in this org (or your user can't see the field): say so and stop.

**Then read the settings** (one record for the whole org):

```sql
SELECT Id, kugadd__DisableBillingShippingAddressSync__c, kugadd__DisableAccountToContactSync__c,
       kugadd__DisableAccountPhonetoContactSync__c, kugadd__DisableAccountFaxtoContactSync__c
FROM kugadd__Account_Contact_Sync_Settings__c
```

A checked box means that sync is **off**. No record means nobody has saved an Account or a Contact, or opened the Configuration page, since the app was installed; the app creates it then.

### Package versions

Read the installed version when a page looks different from what this skill describes, or when the org uses Shield Platform Encryption. Query the Tooling API, select all rows, and find `SubscriberPackage.NamespacePrefix = 'kugadd'` yourself:

```sql
-- Tooling API
SELECT SubscriberPackage.NamespacePrefix, SubscriberPackage.Name,
       SubscriberPackageVersion.MajorVersion, SubscriberPackageVersion.MinorVersion
FROM InstalledSubscriberPackage
```

| Package version | What it changes |
|---|---|
| `kugadd` 4.0+ | The Configuration page and the Contact Address Manager as described here: five setup steps, a choice of columns, filters, CSV export |
| `kugadd` 4.2+ | A filter on one column looks only in that column; Clear Filter loads the whole list again; sorting works when a field is encrypted with Shield Platform Encryption |
| `kugadd` 4.3+ | Installs in an org that already encrypts names with Shield Platform Encryption |
| `kugadd` 4.4+ | Contacts also follow an Account with more than 20 Contacts that background Apex code changed. Start Sync Process also fills addresses that have only a Country. In the Contact Address Manager a filter finds up to 2,000 Contacts instead of one page of them, a failed filter shows an error, notices appear for more than 2,000 Contacts, for a Person Account and when no Account is selected, and the page opens for an Account with an apostrophe in its name. The newest version |

This skill describes the newest version. "An older version" in the reference files means one from before the change in this table. An org on an older version syncs addresses too. Suggest an upgrade before explaining a page that doesn't match.

---

## Rules

1. **Say what will change before you change it.** A save on one Account can change many Contacts. Count them first (`references/queries.md`, Before a change).
2. **Confirm before writing addresses to more than one record,** before starting the sync process, and before anybody presses **Update Selected**. None of them has an undo.
3. **Keep the old values.** Before a mass update, export the Contacts' current addresses.
4. **Don't fight the sync.** Clearing a Contact's whole address only makes the app fill it again. To keep it blank, opt that Contact out.
5. **Don't edit** Setup Progress or Column Picker Config on the settings record. The app's pages manage them.
6. **Never change the settings record without asking.** It changes the sync for everyone in the org.

---

## Settings

Four switches for the whole org, on the **Configuration** page or on the settings record. **Checked means off.**

| Switch | Field | After install |
|---|---|---|
| Disable Billing → Shipping Address Sync | `kugadd__DisableBillingShippingAddressSync__c` | unchecked (sync on) |
| Disable All Account → Contact Sync | `kugadd__DisableAccountToContactSync__c` | unchecked (sync on) |
| Disable Account Phone → Contact Sync | `kugadd__DisableAccountPhonetoContactSync__c` | **checked** (sync off) |
| Disable Account Fax → Contact Sync | `kugadd__DisableAccountFaxtoContactSync__c` | **checked** (sync off) |

- **Disable All Account → Contact Sync stops phone and fax too.** On the page it also checks their two boxes, and they stay checked when you switch the sync on again: uncheck them if you want them.
- **One record can opt out:** *Disable Billing/Shipping Address Sync* on an Account (its Shipping), *Disable Account to Contact Sync* on a Contact (its addresses, phone and fax). Neither is on a page layout until an admin adds it.

---

## Workflow 1: Set Up an Org

1. Confirm the app is installed, and read the settings (Package Detection).
2. An admin opens the **Configuration** page: Setup → Installed Packages → **Configure** next to Kugamon Account/Contact Sync.
3. **Decide the switches first** (steps 3 and 4 on the page), above all phone and fax, before filling existing records.
4. **Page layouts:** add the **Contact Address Manager** button to the Account layouts, and the two opt-out checkboxes to the Account and Contact layouts.
5. **Fill existing records** (Workflow 3).
6. **Check it:** save a test Account with only a Billing Address, add a Contact with no address, and read both back. Shipping, Mailing and Other should be filled. Delete the test records.

Every step of the page: `references/setup.md`.

## Workflow 2: Switch a Sync On or Off

1. Read the settings and show the user the current state, in words ("Phone sync is off").
2. After a yes, update only that checkbox on the settings record, or have an admin use the Configuration page.
3. Read it back.
4. Say what it doesn't do: switching a sync on fills nothing by itself. Blank fields fill the next time each record is saved.

For one record, check its opt-out field instead.

## Workflow 3: Fill Blank Addresses on Existing Records

1. **Count first** (`references/queries.md`, Blank addresses).
2. **A few records:** save them. Updating a Contact, even with no change, fills its blank addresses from its Account. Updating an Account fills a blank Shipping Address.
3. **A whole org:** an admin presses **Start Sync Process** in step 1 of the Configuration page. It only fills blanks and never replaces an address.
4. **In a large org, run it at a quiet time.** It works through one record at a time, so it can take hours, and every record uses one of the org's [daily asynchronous Apex runs](https://developer.salesforce.com/docs/atlas.en-us.salesforce_app_limits_cheatsheet.meta/salesforce_app_limits_cheatsheet/salesforce_app_limits_platform_apexgov.htm), which other apps share. With hundreds of thousands of blank records, do step 2 in batches instead.
5. Count again. What is left over has an Account without an address, or couldn't be saved. An older version also leaves records with only a Country: save those as in step 2.

## Workflow 4: Update One Account's Contacts Together

Use this when Contacts must take an address whatever they have now, for example after an office move.

1. Show the Contacts and their current addresses, and point out the ones with an address of their own and the ones opted out. **They will be overwritten if they are chosen.**
2. After a yes, either:
   - the user opens the Account, presses **Contact Address Manager**, checks the values at the top, switches on only what should be written (**Billing → Mailing** and **Shipping → Other** are on at first, phone and fax off), chooses the Contacts and presses **Update Selected**; or
   - you update the Contacts' address fields yourself.
3. Read the Contacts back.

Editing the values at the top of the page doesn't change the Account. A value left blank there clears that field on the Contacts.

## Workflow 5: Explain Why an Address Did or Didn't Change

Read the Account, the Contact and the settings together (`references/queries.md`, One Contact and its Account), then go down this list:

1. Is the sync **off** for the org, or is the Contact or Account **opted out**?
2. Does the Contact have an address **of its own**? All five parts must equal the Account's old address, Country included. Upper and lower case don't matter.
3. Did the Account change more than **20 Contacts** in that save? They are updated in the background, usually within minutes. In an older version they were left behind when background Apex code changed the Account.
4. Is it **phone or fax**? Those are off after install, and are never copied for Person Accounts.
5. Could the save have **failed**? A Contact that breaks a validation rule or lacks a required field is skipped, without a message. Update the Contact yourself to see the error. Once skipped, it no longer matches the Account, so it doesn't follow until Workflow 7.
6. Could the user who saved the Account **see and edit** the Contact? If not, it isn't updated.
7. Did somebody use the **Contact Address Manager**? It overwrites. Read the Contact's Last Modified By and date, and its field history if the org tracks it.

## Workflow 6: Find Contacts That Don't Match Their Account

SOQL can't compare a Contact's field with its Account's, so query both and compare them yourself (`references/queries.md`, Compare Contacts with their Account). Sort the result into: blank, equal, different, opted out. **Different isn't wrong:** it is how the app keeps a Contact's own address. Ask before changing any.

## Workflow 7: Make a Contact Follow Its Account Again

Either copy the Account's address to the Contact exactly, all five parts, or clear the whole address and save: the app fills it from the Account in the same save. From then on it follows. The Contact must not be opted out.

A Contact **moved to another Account** keeps its old address until you do this.

## Workflow 8: Before a Data Load

- **Loading Accounts:** every changed Billing or Shipping Address can change the Shipping Address and the Contacts. If that isn't wanted, ask an admin to switch the syncs off for the load, and back on afterwards.
- **Loading Contacts without addresses:** they are filled from their Account. If blanks must stay blank, load them with *Disable Account to Contact Sync* checked.
- **Loading Contacts with addresses:** those are kept. Load all five parts, Country included, or a Contact meant to follow its Account won't.
- **Accounts with many Contacts:** check the Contacts after the load (Workflow 6). With more than 20 they change in the background. A Contact that was left behind no longer matches the Account, so changing the Account again doesn't reach it: update the Contact (Workflow 4 or 7).

---

## Common Issues

| Symptom | Usual cause |
|---|---|
| Phone or fax doesn't copy | Off after install (Settings) |
| A Contact didn't follow the Account | It has an address of its own, or it is opted out (Workflow 5) |
| Shipping didn't follow Billing | Shipping was already different, or the Account is opted out |
| A cleared address comes back | Blank means "fill me". Opt the Contact out |
| A Contact's own address is gone | Somebody used the Contact Address Manager on it |
| Some Contacts updated, others not | More than 20 Contacts (still running), or a validation rule stopped the rest |
| Start Sync Process left some blank | Their Account has no address, or they couldn't be saved. An older version also passes over records with only a Country |

More, with fixes: `references/troubleshooting.md`.
