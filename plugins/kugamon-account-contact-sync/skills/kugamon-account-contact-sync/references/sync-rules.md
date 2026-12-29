# Sync Rules, Case by Case

The cases about saving Accounts and Contacts, and about Update Selected, were tried one by one in a Salesforce org. Start Sync Process and the special orgs at the end are described from how the app is built.

## What "blank" and "equal" mean

- **Blank:** Street, City, State/Province and Zip/Postal Code are all empty. A Country alone still counts as blank.
- **Equal to the Account's old value:** all five parts match, Country included. Upper and lower case don't matter.
- Mailing Address, Other Address, Phone and Fax are judged **separately**. A Contact can keep its own Mailing Address and still follow the Account's Shipping Address.

## Shipping Address, on the Account

Happens in the same save as the change to the Account.

| Situation | Result |
|---|---|
| New Account with only a Billing Address | Shipping is filled from Billing |
| Billing changes, Shipping was the same | Shipping changes with it |
| Shipping has its own address, Billing changes | Shipping stays |
| Shipping is blank and the Account is saved for any reason | Shipping is filled |
| *Disable Billing/Shipping Address Sync* is checked on the Account | Shipping is left alone |

## When a Contact is saved

New, updated or undeleted. Only blank fields are filled, from the Account as it is now.

| Situation | Result |
|---|---|
| New Contact with no addresses | Mailing from Billing, Other from Shipping |
| New Contact with its own Mailing Address | Mailing stays, a blank Other is filled |
| The whole Mailing Address is cleared | It is filled again in the same save |
| Only the Street is cleared | It stays cleared, because the address isn't blank |
| Only a Country is filled in | The address is filled, and the Country is **replaced** by the Account's. If the Account has no address, the Country is cleared |
| A Contact without an Account is linked to one | Its blank addresses are filled |
| A Contact moves to another Account | Its address stays: it isn't blank |
| *Disable Account to Contact Sync* is checked | Nothing is filled |
| That box is unchecked later | Blank addresses are filled in that save |

## When an Account is updated

Only when its Billing Address, Shipping Address, Phone or Fax changes.

| Situation | Result |
|---|---|
| The Contact had the old address | It gets the new one |
| The Contact has an address of its own | It keeps it |
| The Contact's address is blank | It is filled |
| The Contact is opted out | Nothing changes |
| The Account's Billing Address is cleared | Contacts that had the old address are cleared too |
| Phone changes, phone sync is on | Contacts with the old number or none get the new one. A different number stays |

**Up to 20 Contacts** change in the same save. **With more than 20**, counted over all the Accounts in that save, they all change shortly afterwards, in the background. That is also true when background Apex code changes the Account; an older version left those Contacts as they were.

A Contact that was left behind, or couldn't be saved, no longer matches the Account, so later changes to the Account don't reach it. Update it once, and it follows again.

## Start Sync Process

On the Configuration page. It goes once through:

- Accounts with a Billing Address whose Shipping Address is blank,
- Contacts whose Mailing or Other Address is blank.

A Country alone counts as blank, and such a record is filled when there is an address to copy. An older version passes over it. It only fills blanks. It doesn't look for Contacts that lack only a phone or fax.

## Contact Address Manager

It doesn't follow these rules. **Update Selected** writes the values at the top of the page to every chosen Contact.

| Situation | Result |
|---|---|
| The Contact has an address of its own | Overwritten |
| The Contact is opted out of the sync | Overwritten |
| The value at the top is blank | The Contact's field is cleared. If its whole address is now blank and it isn't opted out, the app fills it again from the Account |
| One of the chosen Contacts can't be saved | None of them is changed |

## Special orgs

- **Person Accounts:** phone and fax aren't copied. The Contact Address Manager is for Business Accounts.
- **State and Country Picklists:** the app copies the picklist values.
- Try either one in a sandbox before relying on it: the cases above were tried in an org with neither.
