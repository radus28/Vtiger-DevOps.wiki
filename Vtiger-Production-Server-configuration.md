# Production Server Basics

Below are basic configuration for a Vtiger production level environment.

## Platform

Any relevant Linux distributions suitable to run Production level LAMP stack, such as

* CentOs 7.0
* Ubuntu 20.04

Configuration

* Memory - 6GB (Minimum)
* Disk - 256GB SSD/m.2 or more
* Server Hardware / Cloud platform
 
## MySQL / MariaDb

Either MySQL or MariaDb as the Database Server
* MySQL 8.0 (MySQL Version : 5.1  or upper)
* Mariadb 10

Configuration in my.cnf
 *  storage_engine = InnoDB
 *  local_infile = ON (under [mysqld] section)
 *  sql_mode = empty (or NO_ENGINE_SUBSTITUTION) for MySQL 5.6+


Better keep  strict mode disabled by setting below value

`sql_mode=''`

## PHP

PHP version 7.3 or upper.

_Note, for the moment vtiger has been tested with PHP7.3 and not tested with 7.4. Hope it should work. If not, you have to fix few issue._

Install all relevant PHP libraries that is needed for vtiger

*   php-imap
*   php-curl
*   php-xml
*   mbstring
*   [GD (Image Processing)](https://www.php.net/manual/en/book.image.php)

Adjust php.ini 

*   memory_limit (min. 512MB)
*   max_execution_time (min. 60 seconds)
*   error_reporting (E_ERROR & ~E_NOTICE & ~E_STRICT & ~E_DEPRECATED & ~E_WARNING)
*   display_errors = OFF
*   short_open_tag = OFF
*   Max_input_time 60
*   post_max_size 32MB
*   Upload max_filesize 32MB
*   max_input_vars 3000 

## Apache / nginx

### Apach
Note Apache is recommended by vtiger, but nginx should work. You may have to tweak few things.

* Mod_security - Either disable or configure to access vtiger REST API and 3 party integerations, such as Xero, MyOB, Google, Dropbox etc
* SSL

### Nginx
 Refer 

[ https://discussions.vtiger.com/discussion/191721/installing-vtiger-on-nginx-ubuntu-18]( https://discussions.vtiger.com/discussion/191721/installing-vtiger-on-nginx-ubuntu-18)

[https://websiteforstudents.com/configure-vtiger-crm-on-ubuntu-16-04-lts-with-nginx-mariadb-and-php-7-1-support](https://websiteforstudents.com/configure-vtiger-crm-on-ubuntu-16-04-lts-with-nginx-mariadb-and-php-7-1-support)

These days Docker is recommended to develop and kubernates can be used for production. 
Refer : [https://github.com/javanile/vtiger/tree/master](https://github.com/javanile/vtiger/tree/master)