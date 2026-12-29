# Troubleshooting

Start with the settings and the record itself: `queries.md`, One Contact and its Account.

## An address or number didn't change

| Symptom | Cause | Fix |
|---|---|---|
| Phone or fax never copies | Both are off after install | Uncheck *Disable Account Phone to Contact Sync* or the fax one in the settings |
| Phone or fax stopped after the Contact sync was switched off and on again | Switching everything off on the Configuration page also checks the phone and fax boxes | Uncheck them |
| One Contact didn't follow the Account | It has an address of its own: one part differs, often the Country or "St" against "Street" | Decide whether it should follow. If so, clear its whole address and save |
| The same, and the addresses do look equal | The Contact has no Country and the Account does. All five parts must match | Fill in the Country, or clear the whole address and save |
| One Contact never follows | *Disable Account to Contact Sync* is checked on it | Uncheck it. A blank address fills in that save |
| Shipping didn't follow Billing | Shipping was already different, or *Disable Billing/Shipping Address Sync* is checked on the Account | Copy Billing to Shipping once: from then on it follows |
| None of an Account's Contacts changed yet | More than 20 Contacts: they change in the background | Wait a few minutes, and look at Background work in `queries.md` |
| They still haven't changed | The org has a long queue of background jobs. In an older version: background Apex code changed the Account, or 100 or more background jobs were on hold | If the queue is empty and they are still behind, update the Contacts with the Contact Address Manager. Changing the Account again doesn't reach them: they no longer match it |
| Some of the Contacts changed, others not | The others have their own address, are opted out, or couldn't be saved: a validation rule, a required field, a duplicate rule. **The app shows no message for those** | Update one of them yourself and read the error. After fixing the cause, update them once: they no longer match the Account, so they don't follow until then |
| Nothing changes when a certain user saves | That user can't see the Contacts, or can't edit the address fields | Check sharing and field access |
| A Contact moved to another Account kept the old address | That is how it works: the address isn't blank | Clear the whole address and save |
| A Contact has no Account | There is nothing to copy from | Link it to an Account. Blank addresses fill in that save |

## An address changed and shouldn't have

| Symptom | Cause | Fix |
|---|---|---|
| A cleared address came back | A blank address is filled again | Check *Disable Account to Contact Sync* on the Contact, then clear it |
| A Contact's own address was replaced | Somebody chose it in the Contact Address Manager | Restore it from field history, a backup or an export. Checking *Disable Account to Contact Sync* doesn't protect it from that page |
| A Contact's Country was replaced or cleared | It had only a Country, which counts as blank, so it takes the Account's address, even an empty one | Fill in the rest of the address too, or opt the Contact out |
| Many Contacts lost their address | The Account's address was cleared, and they had the same one | Put the Account's address back: blank Contacts fill again |
| Shipping changed with Billing | They were the same, so Shipping follows | Check *Disable Billing/Shipping Address Sync* on the Account |

## The Configuration page

| Symptom | Cause | Fix |
|---|---|---|
| "A batch process is already running." | The org has 100 or more background jobs on hold, from any app | Try again later |
| Start Sync Process takes hours | It works through one record at a time | Let it finish, or fill records in batches yourself (SKILL.md, Workflow 3) |
| It finished, and some addresses are still blank | Their Account has no address, or they couldn't be saved. In an older version also: they have only a Country | Save them one by one or in batches, and read the error |
| Contacts lacking only a phone weren't filled | It looks for blank addresses only | Save those Contacts |

## The Contact Address Manager

| Symptom | Cause | Fix |
|---|---|---|
| "No Account is selected." An older version shows an address the Account doesn't have, and no Contacts | It was opened without an Account | Open it with the button on the Account |
| It never finishes loading for one Account | An older version, and the Account's name has an apostrophe in it | Upgrade the app |
| The button isn't on the Account | It was never added to the page layout | `setup.md`, Page layouts |
| The update failed, and no Contact changed | One chosen Contact couldn't be saved, so none was | Read the message, leave that Contact out or fix it |
| A filter doesn't show every match | More than 2,000 match: the page says so. An older version shows the first page of matches only | Narrow the search. In an older version, also raise *Records per page* |
| Select All missed Contacts | It chooses the page you are looking at | Raise *Records per page*, or go through the pages |
| My columns changed | The choice of columns is shared by the whole org | Agree on one set |
| Export CSV is greyed out | The Account has more than 2,000 Contacts | Use Salesforce's Data Export |
| "The filter could not run" in an org with Shield Platform Encryption. An older version stays on "Searching..." | Salesforce doesn't allow that search on an encrypted field | Filter on a field that isn't encrypted |
| The pages look different from this guide | An older version of the app | SKILL.md, Package versions |

## Still stuck

Email [support@kugamon.com](mailto:support@kugamon.com) with the app's version, the Account, the Contact, and what you expected.
