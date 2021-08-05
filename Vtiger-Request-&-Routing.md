## How routing works
As a web app, it is  routed through URLs.  
* Every request calls _index.php_
* Each URL is composed of any combination of below components
  * module (mandatory) - the element/module to load
  * view (Optional) - If a view is requested
  * action (Controllers)(Optional) - ONLY to perform an action, example, Save , delete, update. 
  * app - It can be parent module (Parenttab). Example,  MARKETING, SALES, SUPPORT
  * mode(Optional) - a sub mode to actions or views.
  * record (Optional) - To load a Single record view such as edit / detail view 

Examples of URL
1. _/index.php?module=Accounts&view=List&app=MARKETING_ -
   
 - Loads Organizations (Accounts) Listview

2. _/index.php?module=Contacts&view=Detail&record=16&app=MARKETING_ - 

 - Loads Contacts Detailview

3. _/index.php?module=Contacts&view=Detail&record=16&mode=showDetailViewByMode&requestMode=summary&tab_label=Contact Summary&app=MARKETIN_G 

- shows Summary view of Contacts (Alternative to Detailview)

4. _ /index.php?module=Contacts&view=Edit&record=16&app=MARKETING_ 

- Loads edit view of a contact record

The route begins at index.php code block

` include_once 'config.php';`

`include_once 'include/Webservices/Relation.php';`

`include_once 'vtlib/Vtiger/Module.php';`

`include_once 'includes/main/WebUI.php';`

`$webUI = new Vtiger_WebUI();`

`$webUI->process(new Vtiger_Request($_REQUEST, $_REQUEST));`

This includes config.php at the top and that includes _**config.inc.php**_ . Then call 'process' function of vtiger_webui class.

### config.inc.php
This is the default configuration file. Open the file to change below primary configurations

`$dbconfig['db_server'] = 'localhost';`

`$dbconfig['db_port'] = ':3306';` 

`$dbconfig['db_username'] = 'admin';`

`$dbconfig['db_password'] = '&60V#444a?zp1zF';`

`$dbconfig['db_name'] =$dbn;`

`$dbconfig['db_type'] = 'mysqli';`

`$dbconfig['db_status'] = 'true';`

Then set 

`$site_URL = ' site url starts with https://'`

and 

`$root_directory= 'app directory absolute path.Eg /var/www/html/mycrm/'`

### WebUI.php
The classes used to route any requests into vtiger app

1. Find the file at ~/includes/main/WebUI.php 
2. Go to process() method. This method handles
  1. Login validation
  2. HTTPS validation
  3. Then loading Handlers, which is either a Controller or View class
  4. Finally routes to relevant Handler, which will response with contents via [Smarty Templates](https://www.smarty.net/)

## Modules
![Module Structure](http://cdn.radus28.com/media/train/Module%20Structure.png)
1. Modules are organized into Hierarchical MVC pattern under 'modules' folder
2. Each modules have MVC structure (Models, Views, Actions) OR Sub modules
3. Parent module is **Vtiger**. It works as Base module as well as fallback module.
4. Each Module type composed of _Modulename_Type_ClassName_.  Example **_Contacts_Save_Action_**
5. When an action or view not found inside specific module, it is fetched from Vtiger module. You can see [How fall back works](http://cdn.radus28.com/media/train/How%20vtiger%20fallback%20module%20works.webm).

### Entity vs Inventory Modules

Inventory Module is an Entity modules , but logically grouping  modules like "Quotes","Invoice", "SalesOrder" and "PurchaseOrder"  as sub modules.

These Inventory Modules have **Line Item block**, which is a special blocks to Include **Products**

Examples
* Entity - Contacts, Products, Organizations, Opportunities, Projects, vendors
* Inventory - Quotes, Invoice, PurchaseOrder


Check __modules/Inventory/actions/Save.php__ it is an Extended class of __modules/Vtiger/actions/Save.php__ as shown below

`class Inventory_Save_Action extends Vtiger_Save_Action { .. }`

Same way __modules/Quotes/actions/Save.php__ is an extended of __modules/Inventory/actions/Save.php__

`class Quotes_Save_Action extends Inventory_Save_Action {..}`

Since Vtiger is the parent module the class hierachy goes like

> Vtiger -> Inventory -> Quotes | Sales Order | Invoice | Purchas Order

For other Entity Modules it is

> Vtiger ->  Contacts | Leads | Organizations | .....

### Settings

Now time to check Settings module ..

* This is a module only accessible to "Admin" users
* This is organized into several sub modules as shown below

![Settings module Structure](http://cdn.radus28.com/media/train/Settings%20Modules.png)

* Each of these sub modules handles different functions of the App Settings, such as
  * CRON Tasks
  * Workflows
  * SMS configuration
  * Outgoing mail configuration








