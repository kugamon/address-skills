# Query Library

Replace the text in angle brackets. In a very large org, add a filter or a `LIMIT`.

## Settings and opt-outs

```sql
SELECT Id, kugadd__DisableBillingShippingAddressSync__c, kugadd__DisableAccountToContactSync__c,
       kugadd__DisableAccountPhonetoContactSync__c, kugadd__DisableAccountFaxtoContactSync__c, LastModifiedDate
FROM kugadd__Account_Contact_Sync_Settings__c
```

```sql
-- Contacts opted out of the sync
SELECT Id, Name, Account.Name FROM Contact
WHERE kugadd__DisableAccountToContactSync__c = true ORDER BY Account.Name LIMIT 200
```

```sql
-- Accounts whose Shipping Address doesn't follow Billing
SELECT Id, Name FROM Account
WHERE kugadd__DisableBillingShippingAddressSync__c = true ORDER BY Name LIMIT 200
```

## Before a change

```sql
-- How many Contacts could follow this Account
SELECT COUNT() FROM Contact
WHERE AccountId = '<Account Id>' AND kugadd__DisableAccountToContactSync__c = false
```

```sql
-- The current addresses, to keep before a mass update
SELECT Id, Name, kugadd__DisableAccountToContactSync__c, Phone, Fax,
       MailingStreet, MailingCity, MailingState, MailingPostalCode, MailingCountry,
       OtherStreet, OtherCity, OtherState, OtherPostalCode, OtherCountry
FROM Contact WHERE AccountId = '<Account Id>' ORDER BY Name
```

## One Contact and its Account

```sql
SELECT Id, Name, LastModifiedDate, LastModifiedBy.Name, kugadd__DisableAccountToContactSync__c, Phone, Fax,
       MailingStreet, MailingCity, MailingState, MailingPostalCode, MailingCountry,
       OtherStreet, OtherCity, OtherState, OtherPostalCode, OtherCountry,
       AccountId, Account.Name, Account.LastModifiedDate, Account.LastModifiedBy.Name,
       Account.kugadd__DisableBillingShippingAddressSync__c, Account.Phone, Account.Fax,
       Account.BillingStreet, Account.BillingCity, Account.BillingState, Account.BillingPostalCode, Account.BillingCountry,
       Account.ShippingStreet, Account.ShippingCity, Account.ShippingState, Account.ShippingPostalCode, Account.ShippingCountry
FROM Contact WHERE Id = '<Contact Id>'
```

## Blank addresses

```sql
-- Contacts with a blank Mailing Address whose Account has a Billing Address
SELECT COUNT() FROM Contact
WHERE AccountId != null AND kugadd__DisableAccountToContactSync__c = false
  AND MailingStreet = null AND MailingCity = null AND MailingState = null AND MailingPostalCode = null
  AND (Account.BillingStreet != null OR Account.BillingCity != null OR Account.BillingPostalCode != null)
```

```sql
-- Contacts with a blank Other Address whose Account has a Shipping Address
SELECT COUNT() FROM Contact
WHERE AccountId != null AND kugadd__DisableAccountToContactSync__c = false
  AND OtherStreet = null AND OtherCity = null AND OtherState = null AND OtherPostalCode = null
  AND (Account.ShippingStreet != null OR Account.ShippingCity != null OR Account.ShippingPostalCode != null)
```

```sql
-- Accounts with a Billing Address and a blank Shipping Address
SELECT COUNT() FROM Account
WHERE kugadd__DisableBillingShippingAddressSync__c = false
  AND ShippingStreet = null AND ShippingCity = null AND ShippingState = null AND ShippingPostalCode = null
  AND (BillingStreet != null OR BillingCity != null OR BillingPostalCode != null)
```

```sql
-- Contacts with only a Country (an older version's Start Sync Process passes over them)
SELECT Id, Name, MailingCountry FROM Contact
WHERE AccountId != null AND kugadd__DisableAccountToContactSync__c = false AND MailingCountry != null
  AND MailingStreet = null AND MailingCity = null AND MailingState = null AND MailingPostalCode = null
LIMIT 200
```

To see the records instead of the number, replace `COUNT()` with the fields and add a `LIMIT`.

## Compare Contacts with their Account

SOQL can't compare a Contact's field with its Account's. Read both sides, then compare all five parts without regard to upper and lower case:

```sql
SELECT Id, Name, kugadd__DisableAccountToContactSync__c,
       MailingStreet, MailingCity, MailingState, MailingPostalCode, MailingCountry,
       Account.Name, Account.BillingStreet, Account.BillingCity, Account.BillingState,
       Account.BillingPostalCode, Account.BillingCountry
FROM Contact
WHERE AccountId != null AND MailingStreet != null
ORDER BY Account.Name, Name LIMIT 2000
```

## Large Accounts

```sql
-- Accounts with more than 20 Contacts, which are updated in the background
SELECT AccountId, Account.Name, COUNT(Id) FROM Contact
WHERE AccountId != null AND kugadd__DisableAccountToContactSync__c = false
GROUP BY AccountId, Account.Name HAVING COUNT(Id) > 20 ORDER BY COUNT(Id) DESC LIMIT 50
```

## Background work

```sql
-- The app's background jobs, newest first (needs permission to view setup)
SELECT Id, Status, JobItemsProcessed, TotalJobItems, NumberOfErrors, CreatedDate, CompletedDate, ExtendedStatus
FROM AsyncApexJob
WHERE JobType IN ('BatchApex', 'Queueable') AND ApexClass.NamespacePrefix = 'kugadd'
ORDER BY CreatedDate DESC LIMIT 20
```
