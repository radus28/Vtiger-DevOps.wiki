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
  3. Then loading Handlers, which is either a Controller or View class. Refer [MVC and Module structure](https://github.com/radus28/Vtiger-DevOps/wiki/MVC-and-Module-Structure)
  4. Finally routes to relevant Handler, which will response with contents via [Smarty Templates](https://www.smarty.net/)









