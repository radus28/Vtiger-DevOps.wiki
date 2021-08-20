## Introduction

Vtiger had 3 Types of API
1. [REST API](https://www.vtiger.com/docs/rest-api-for-vtiger#/Rest_API_Manual) -  Standard API
2. Mobile API - Built on the top of REST Api with User based Authentication instead of AccessKey to enable mobile sign in
3. Soap API - Used specifically in [Customer Portal](https://help.vtiger.com/article/139809657-Using-the-Customer-Portal)

### Rest API

`$username = 'admin'; // You may use any user`

`$accessKey = 'VAerAV6pxxxdexX8'; // Obtain from CRM > My Preference > Access Key  (Use admin user to get all privileges`

`$endpointurl = 'http://localhost/YOUR-PATH/webservice.php'; // You crm url prepended with webservice.php`

`/**`

 `* Getting challenge token - Challenge response authentication to avoid eavesdropping`

 `*/`

`$ws_url = "{$endpointurl}?operation=getchallenge&username={$username}";`

`$response = getResponseFromURL($ws_url);`

`$resobj = json_decode($response);`

`$token = $resobj->result->token;`

`/**`

 `* Authentication (Login)`

 `*/`

`$preparedkey = md5($token . $accessKey);`

`$postlist = array(`

    `'operation' => 'login',`

    `'username' => $username,`

    `'accessKey' => $preparedkey`

`);`

`$loginresponse = getResponseFromURL($endpointurl, $postlist);`

`$sesobj = json_decode($loginresponse);`

`$session = $sesobj->result->sessionName;`

`$userId = $sesobj->result->userId;`

`/**`

 `* Create example : Contacts module`

 `*/`

`$data = [];`

`$data['firstname'] = 'too tt';`

`$data['lastname'] = 'I';`

`$data['email'] = 'jpg@image.io';`

`$data['phone'] = '12457889';`

`$data['assigned_user_id'] = '19x1';// note prefix '19x'`

`$params = array("sessionName" => $session, "operation" => 'create',  "element" => json_encode($data), "elementType" => 'Documents');// Final parameters`

`$response = getResponseFromURL($endpointurl, $params);// Note 'getResponseFromURL()' is just a custom method used with php / cURL.`

`$created = json_decode($response);`



