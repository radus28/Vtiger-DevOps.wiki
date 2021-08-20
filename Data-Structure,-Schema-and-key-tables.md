## Database

Vtiger database is an Enity-Relational database. It is used for

1. Store Entity records
   * vtiger_crmentity
   * Module tables with module name as suffix as vtiger_[MODULE]. Example vtiger_products for Products module
2. System configuration (Vtiger settings)
   *  vtiger_settings_blocks ( Keeps top level menu of Vtiger > Settings )
   *  vtiger_settings_fields (settings menu item)
3. Module Configuration
   * vtiger_tabs (Primary Module table)
   * vtiger_app2tabs (Sub table to keep parent tabs such as MARKETING, SALES, TOOL etc)
4. Spefic configuration - Store different configuration such as SMTP, SMS Gateway, mailmanager etc..
5. Picklist Tables - for drop down values. Example vtiger_invoicestatus is keeping values of Invoice>Status field
6. History - Update history is an extension module  **ModTracker**. Tables related to this are
   * vtiger_modtracker_basic
   * vtiger_modtracker_details
7. Comments - for extension module "ModComments"
   * vtiger_modcomments