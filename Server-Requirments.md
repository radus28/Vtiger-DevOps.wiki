# Vtiger Server specification

Here is the beginers specification of running vtiger7.4.1 production level for a medium enterprise with moderate traffic and data.
 Note, optimizing performance and fault tolerant cannot be assured by this specifications as it should be an evolving procedure.

## System Requirements

* Server platform - EC2 / DigitalOcean / Linode / Azure. We recommend Ubuntu 22.00  ( windows server can be used but all should be optimized by separatly)
* Webserver - Apache2 / nginx
* PHP 7.4
* MySQL 8

### PHP extensions

bcmath

bz2

Core 

ctype

curl

date

dom

exif

fileinfo

filter

gd

hash

iconv

imap

intl

json

libxml

mbstring

mysqli

mysqlnd

openssl

pcntl

pcre

PDO

pdo_mysql

Phar

posix

readline

Reflection

session

shmop

SimpleXML

soap

sockets

sodium

SPL

standard

sysvmsg

sysvsem

sysvshm

tokenizer

wddx

xml

xmlreader

xmlwriter

xsl

Zend OPcache

zip

zlib

## MySQL / MariaDb
Disable Strict Standards in my.cnf/my.ini. 
Remove below values from 'sql_mode'

* `STRICT_TRANS_TABLES`
* `ONLY_FULL_GROUP_BY`

## Hardware requirements

1. RAM - 6GB or more
2. Disk - SSD (M2 preferred)
3. Server hardware - Use different servers to run MySQL and Web server to get optimized. Example in AWS. 

       1.[EC2](https://aws.amazon.com/ec2/) - Web server. 

       2.[RDS](https://aws.amazon.com/rds/) or [Aurora](https://aws.amazon.com/rds/aurora/) - For MySQL database