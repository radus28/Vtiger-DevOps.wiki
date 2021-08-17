# Vtiger Links

Links are just a way to add buttons, links and external resources such as CSS or JS into vtiger views.

An entry in `vtiger_links` table is used to add an any of these.

## Example - Detail View More Button

If you go to Detail view, in the top right corner you will find a More drop down button, which has several entries such as 'Delete', 'Duplicate' etc..

To add a custom link an entry should be added into table

`vtiger_links`

Do not forget increment the primary key of it's sequence table which is sequentially increment the primary key field linkid
 `vtiger_links_seq`

Sample SQL to insert a link to page "Mandatory"

`SET @linkid = (SELECT id FROM vtiger_links_seq)+1;`

`INSERT INTO vtiger_links VALUES(@linkid, '0', 'DETAILVIEW', 'SHOW MANDATORY','index.php?module=$MODULE$&view=Mandatory&record=$RECORD$','','0', NULL,NULL, NULL,NULL);`

`UPDATE `vtiger_links_seq` SET `id`=@linkid;`

This will add a More Link to a custom page "Mandatory"

### Columns

* tabid - Specify a tabid of any module from `vtiger_tab` table. Leave 0 to apply to all modules
* linktype - The Type of link as shown below

  * DetailView : Adds DV More button

  * HEADERSCRIPT : To add an .js or .css file in HTML-> HEAD area

  * DETAILVIEWSIDEBARWIDGET - Adding a widget in DV sidebar

  * LISTVIEWSIDEBARWIDGET - Adding a widget in ListView Sidebar

  * DETAILVIEWWIDGET  -  Adding a summary view widget, such as Comments

  * LISTVIEWBASIC - Similiar to DetailView, but add values to List view More button

  * DASHBOARDWIDGET - adding a dashboard

  * DETAILVIEWBASIC - Adds a button directly in Detail view header action area instead of More button



