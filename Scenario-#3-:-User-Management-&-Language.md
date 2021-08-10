## Create Users

1. Create Roles
   1. Sales (Allow Org, Contacts, Products, Services, Quotes, SalesOrder and Invoices)
   2. Accounts (Allow Products, Organizations, SalesOrder and Invoices)
   3. Directors (Allow All modules)
2. Create 3 Users to each of these roles with emails
   1. sale@ut.lk  (Timezone UTC+5.30)
   2. accounts@ut.lk (Timezone UTC+5.30)
   3. director@ut.lk (UTC)
3. Set Directors Language to en_gb (British english)

## Privileges

* Records under role Sales can be accessed ReadOnly by Accounts
* Records of Accounts and Sales can be access by Director role (Read/Write)

