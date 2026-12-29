# Setup

## The Configuration page

Setup → Installed Packages → **Configure** next to Kugamon Account/Contact Sync. An admin can also open `/apex/kugadd__Configuration`.

| Step on the page | What to do |
|---|---|
| 1. Initialize Account / Contact Sync | **Start Sync Process**, then **Initialize**, fills blank addresses on existing records (`sync-rules.md`, Start Sync Process). Do it **after** steps 3 and 4 |
| 2. Enable Manual Mass Update Feature | Add the **Contact Address Manager** button to the Account page layouts, then **Mark Complete** |
| 3. Account Sync Behavior | *Disable Billing → Shipping Address Sync*, then **Save Settings** |
| 4. Contact Sync Behavior | *Disable All Account → Contact Sync*, *Disable Account Phone → Contact Sync*, *Disable Account Fax → Contact Sync*, then **Save Settings** |
| 5. Minimize Orphaned Contacts | Make **Account** required on the Contact page layouts: a Contact without an Account has nothing to follow. Then **Mark Complete** |

- The switches say **Disable**: on means the sync is off.
- Switching on *Disable All Account → Contact Sync* also switches on the phone and fax ones. They stay on when you switch it off again.
- The progress bar only records what was marked. It doesn't change the sync.

## Page layouts

Setup → Object Manager:

| Object | Add |
|---|---|
| Account | The **Contact Address Manager** button (in Lightning Experience, under Mobile & Lightning Actions; in Salesforce Classic, under Buttons) and the *Disable Billing/Shipping Address Sync* checkbox |
| Contact | The *Disable Account to Contact Sync* checkbox, and Fax and Other Address if people should see what is copied |

The app has no permission sets of its own. Users need edit access to the address fields the sync writes, and to the two checkboxes if they may opt records out.

## The Contact Address Manager

Opened with its button on an Account. It works on that Account's Contacts only.

1. **The values at the top** are the Account's: *Billing → Mailing*, *Shipping → Other*, *Phone & Fax*. Each can be edited, which changes what is written to the Contacts, not the Account.
2. **The switches** decide what is written. Both addresses are on at first, phone and fax off. Switch off anything you don't mean to replace.
3. **The list:** choose Contacts one by one, or with **Select All**, which chooses the page you are looking at, not the whole list. A choice stays when you go to the next page.
4. **Update Selected** writes to the chosen Contacts, over what they had. There is no undo.

Also on the page:

- **Filter** searches all fields or one of the visible columns, and finds up to 2,000 Contacts. An older version shows only the first page of matches, up to the number set in *Records per page*.
- **Columns** shows, hides and reorders columns. The choice is saved **for everyone in the org**.
- **Export CSV** saves the list with the visible columns, for Accounts with up to 2,000 Contacts. Use it to keep the old addresses before an update.
- An Account with more than 2,000 Contacts shows the first 2,000, and says so above the list. Filter to reach the others.
- Opened without an Account, it says that no Account is selected and does nothing. For a Person Account it says that the sync does this work by itself.

**In an org that uses Shield Platform Encryption,** filtering on an encrypted field can fail, because Salesforce doesn't allow that kind of search on encrypted fields. Sorting on one falls back to the date the Contact was created.
