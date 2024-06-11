# Vtiger Server specification

Following is a beginers checklist for running vtiger 8.2.0 production at level  with moderate traffic and data.
Note, optimizing server such as performance and fault tolerant cannot be assured by this as it should be an evolving procedure.

## Platform stack

* Server platform - EC2 / DigitalOcean / Linode / Azure.  Ubuntu 22.00 / CentOs 9.0 or more is recommended  ( windows server can be used but optimization should be done separatly)
* Webserver - Apache2 / nginx
* PHP > 8.1
* MySQL > 8

### Web server

* Apache - It is better to whitelist firewall or mod_security to 

  * https://<VTIGER_URL>/webservice.php

  * https://<VTIGER_URL>/modules/Mobile/api.php

### PHP 

Make sure below PHP extensions are available 

* bcmath
* bz2
* Core 
* ctype
* curl
* date
* dom
* exif
* fileinfo
* filter
* gd
* hash
* iconv
* imap
* intl
* json
* libxml
* mbstring
* mysqli
* mysqlnd
* openssl
* pcntl
* pcre
* PDO
* pdo_mysql
* Phar
* posix
* readline
* Reflection
* session
* shmop
* SimpleXML
* soap
* sockets
* sodium
* SPL
* standard
* sysvmsg
* sysvsem (If [System V IPC](https://docs.oracle.com/cd/E19455-01/806-4750/6jdqdfltg/index.html) is used )
* sysvshm
* tokenizer
* wddx
* xml
* xmlreader
* xmlwriter
* xsl
* Zend OPcache
* zip
* zlib

### MySQL / MariaDb
Disable Strict Standards in my.cnf/my.ini. 
Remove below values from 'sql_mode'

* `STRICT_TRANS_TABLES`
* `ONLY_FULL_GROUP_BY`

## Hardware requirements

1. RAM - 4GB or more
2. Disk - SSD (NVMe preferred)
3. Server hardware - Use different servers to run MySQL and Web server to get optimized. Example, using AWS
       [EC2](https://aws.amazon.com/ec2/) for Web server
       [RDS](https://aws.amazon.com/rds/) or [Aurora](https://aws.amazon.com/rds/aurora/) for MySQL database

## Scheduled Jobs / CRON

Different vitger functions including sending workflow emails are done through vtiger CRON. It is necessary to schedule CRON  jobs, PHP-CLI too needed.

