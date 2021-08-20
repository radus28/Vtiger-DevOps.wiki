## Introduction

Vtiger had 3 Types of API
1. [REST API](https://www.vtiger.com/docs/rest-api-for-vtiger#/Rest_API_Manual) -  Standard API
2. Mobile API - Built on the top of REST Api with User based Authentication instead of AccessKey to enable mobile sign in
3. Soap API - Used specifically in [Customer Portal](https://help.vtiger.com/article/139809657-Using-the-Customer-Portal)

### Rest API

`$username = 'admin'; // You may use any user`
`$accessKey = 'VAerAV6pxxxdexX8'; // Obtain from CRM > My Preference > Access Key  (Use admin user to get all privileges`
`$endpointurl = 'http://localhost/YOUR-PATH/webservice.php'; // You crm url prepended with webservice.php`

