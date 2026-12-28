# Field Reference

## On records

| Object | Label | API name | Default | What it does |
|---|---|---|---|---|
| Account | Disable Billing/Shipping Address Sync | `kugadd__DisableBillingShippingAddressSync__c` | unchecked | When checked, this Account's Billing Address is never copied to its Shipping Address. Its Contacts still follow it |
| Contact | Disable Account to Contact Sync | `kugadd__DisableAccountToContactSync__c` | unchecked | When checked, the sync never writes this Contact's Mailing Address, Other Address, Phone or Fax. The Contact Address Manager still can |

With Person Accounts, the Contact field also appears on the Account as `kugadd__DisableAccountToContactSync__pc`.

## Settings: `kugadd__Account_Contact_Sync_Settings__c`

A custom setting with one record for the whole org.

| Label | API name | Default | What it does |
|---|---|---|---|
| Disable Billing/Shipping Address Sync | `kugadd__DisableBillingShippingAddressSync__c` | unchecked | Checked: no Account's Billing is copied to Shipping |
| Disable Account to Contact Sync | `kugadd__DisableAccountToContactSync__c` | unchecked | Checked: nothing is copied to any Contact, phone and fax included |
| Disable Account Phone to Contact Sync | `kugadd__DisableAccountPhonetoContactSync__c` | **checked** | Checked: Phone isn't copied |
| Disable Account Fax to Contact Sync | `kugadd__DisableAccountFaxtoContactSync__c` | **checked** | Checked: Fax isn't copied |
| Column Picker Config | `kugadd__ColumnPickerConfig__c` | | The Contact Address Manager's columns. Don't edit |
| Setup Progress | `kugadd__SetupProgress__c` | | The steps marked complete on the Configuration page. Don't edit |

The org setting and the record's own checkbox both have to allow a copy.

## Standard fields the app writes

| Object | Fields |
|---|---|
| Account | Shipping Street, City, State/Province, Zip/Postal Code, Country |
| Contact | Mailing Address and Other Address (all five parts), Phone, Fax |
