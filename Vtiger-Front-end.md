## Vtiger frontend
Front end is developed with following components

 * HTML - Using Smarty 3.1. Refer [https://www.smarty.net/](https://www.smarty.net/) 
    * Loaded from `libraries/Smarty/`
    * Files from `/layouts/v7/modules`
 * CSS 
    * Bootstrap v2.0.1  from `libraries/bootstrap/` AND `layouts/v7/lib`
    * Custom.css - Extended stylesheet from `layouts/v7/resources`
 * JS - JQuery 1.7 from `libraries/jquery/` AND `layouts/v7/lib`
 * Images - from `layouts/v7/resources/images` and `test/logo`.
 * Template Cache - `test/templates_c`, this folder should have sufficient permission such as 0755.

## How template works

Here is a simple code extract from back end view modules/Products/views/SubProductQuantityUpdate.php

`        /**`

         `* `

         `* @param Vtiger_Request $request the PHP $_REQUEST object sanitized and converted into vtiger_request object`

         `*/`

         `public function process(Vtiger_Request $request) {`

		`$moduleName = $request->getModule();// get the module Requested from`

		`$recordId = $request->get('record');`

		`$relId = $request->get('relid');`

		`$currentQty = $request->get('currentQty');`

		`$viewer = $this->getViewer($request);// Getting the Smarty Object`

		`$viewer->assign('MODULE', $moduleName);`

		`$viewer->assign('RECORD_ID', $recordId);`

		`$viewer->assign('REL_ID', $relId);`

		`$viewer->assign('CURRENT_QTY', $currentQty);`

		`$viewer->assign('USER_MODEL', Users_Record_Model::getCurrentUserModel());`

		`$viewer->view('QuantityUpdate.tpl', $moduleName);// calling relevant template from the Module path`

	`}`

Check `layouts/modules/Products/QuantityUpdate.tpl'

`<div id="quantityUpdateContainer" class="modal-dialog modal-sm">`

	`<div class="modal-content">`

		`{include file="ModalHeader.tpl"|vtemplate_path:$MODULE TITLE={vtranslate('LBL_EDIT_QUANTITY', $MODULE)}}`

		`<form class="form-horizontal" id="quantityUpdate" method="post" action="index.php">`

			`<input type="hidden" name="module" value="{$MODULE}" />`

			`<input type="hidden" name="action" value="RelationAjax" />`

			`<input type="hidden" name="src_record" value="{$RECORD_ID}" />`

			`<input type="hidden" name="relid" value="{$REL_ID}"/> `

			`<div class="modal-body">`

				`.....`
					
## How CSS works

* Main CSS - Boostrap (libraries/Bootstrap)
* Custom CSS - layouts/v7/resources/custom.css
  ** Most of the elements uses classes from this file with combination of Bootstrap. Example
 `btn addButton btn-default module-buttons`
  Here 'btn' is from Bootstrap, while 'module-buttons' from custom.css
* CSS files are loaded in the same way JS files are loaded into pages. Refer below

## How JS is working

* JS files organized into same MVC Structure
* Loaded in 3 ways
  * Global - Refer layouts/v7/modules/Vtiger/Header.tpl
  * Module Specific -  Refer vtiger_links table
  * Function/View Specific -  Refer modules/Vtiger/views/Basic.php -> getHeaderScripts() 
* Located into `layouts/modules/MODULE-NAME/resources` . Refer vtiger/resources folder
* Global JS objects
  * App - layouts/resources/application.js
  * Helper - layouts/resources/helper.js


