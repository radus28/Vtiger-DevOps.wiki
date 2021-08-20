## Database

Vtiger database is an Enity-Relational database. It is used for

1. Store Entity records
   * vtiger_crmentity - Primary table for Entity modules, which linked it's PK into an FK of Module Tables
   * Module Table - with module name as suffix as vtiger_[MODULE]. Example vtiger_products for Products module and vtiger_contactdetails for contacts. Check Modules' Class to find the tables of modules. Example for Organization `modules/Accounts/Accounts.php`.
2. System configuration (Vtiger settings)
   *  vtiger_settings_blocks ( Keeps top level menu of Vtiger > Settings )
   *  vtiger_settings_fields (settings menu item)
3. Module Configuration
   * vtiger_tabs - Primary Module table
   * vtiger_app2tabs - Sub table to keep parent tabs such as MARKETING, SALES, TOOL etc
   * vtiger_ws_entity - Module representation table for Web services (REST Api).
4. Spefic configuration - Store different configuration such as SMTP, SMS Gateway, mailmanager etc..
   * vtiger_currency
   * vtiger_system - Stores SMTP Outgoing 
   * vtiger_time_zone
   * vtiger_webforms - To generate web forms such as ContactUs, Subscription or Inquiry
   * vtiger_workflow_... - There are several table with this prefix to store all workflow related details
   * vtiger_eventhandler - Handles system events such as after.save, before.save, after.delete
5. Picklist Tables - for drop down values. Example vtiger_invoicestatus is keeping values of Invoice>Status field
6. History - Update history is an extension module  **ModTracker**. Tables related to this are
   * vtiger_modtracker_basic
   * vtiger_modtracker_details
7. Comments - for extension module "ModComments"
   * vtiger_modcomments
8. RBAC - Role based access control
  * Users - vtiger_users
  * Roles - vtiger_roles
  * Groups - vtiger_groups
  * User - Role assignment - vtiger_user2role
  * User - Group assignment - vtiger_user2group
9. Related list and Links
   * vtiger_relatedlist - keeps relation between modules. Example Contacts Tab under Organization detail view
   * vtiger_links - Keeps externally loaded [Links](https://github.com/radus28/Vtiger-DevOps/wiki/Vtiger-Links). 
10. Fields - Definition of each fields by [UITypes](https://wiki.vtiger.com/index.php/510:UI_Types)
   * vtiger_fields - Primary Field definition table
   * vtiger_ws_fieldtype - FieldType/UIType definition
   * ws_entity_referencetype - Reference Field (UIType 10,70 etc) definitions
   * vtiger_blocks - The fields are grouped into fields. Example "General Informatin", "Contact information", "Address Information"
