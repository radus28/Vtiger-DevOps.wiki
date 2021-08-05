
## Modules

1. Modules are organized into Hierarchical MVC pattern under 'modules' folder
2. Each module can have either one of 
   1. MVC structure 
      1. Models
      2. Views
      3. Actions (Controllers) 
   2. Sub modules

3. Parent module is always **Vtiger**. It works as Base module as well as fallback module.
4. Each Module class  composed of _Modulename_Type_ClassName_.  Example **_Contacts_Save_Action_**
5. When an action or view not found inside specific module folder, it is fetched from Vtiger module as fallback. You can see [How fall back works](http://cdn.radus28.com/media/train/How%20vtiger%20fallback%20module%20works.webm).

![Module Structure](http://cdn.radus28.com/media/train/Module%20Structure.png)

### Entity vs Inventory Modules

Inventory Module is an Entity modules , but logically grouping  modules like "Quotes","Invoice", "SalesOrder" and "PurchaseOrder"  as sub modules.

Inventory Modules have **Line Item block**, which is a special blocks to Include **Products**.

Examples 
* Entity modules - Contacts, Products, Organizations, Opportunities, Projects, vendors
* Inventory modules - Quotes, Invoice, PurchaseOrder, SalesOrder


See __modules/Inventory/actions/Save.php__  which is an Extended class of __modules/Vtiger/actions/Save.php__ as shown below

`class Inventory_Save_Action extends Vtiger_Save_Action { .. }`

Same way __modules/Quotes/actions/Save.php__ is an extended of __modules/Inventory/actions/Save.php__

`class Quotes_Save_Action extends Inventory_Save_Action {..}`

Since Vtiger is the parent module the class hierarchy goes like

> Vtiger -> Inventory -> Quotes | Sales Order | Invoice | PurchaseOrder

For  Entity Modules it is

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