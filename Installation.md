The  app used here is LIKE a fork of VTIGER CRM. As the original source was called as "CRM" though it is called here too as 'CRM'. But mostly it is used as multi purpose app framework to build different business models.


 * Setup a Developer workstation. Also do below steps
 
   * Ubuntu 20.04 LTS
   * [Installing LAMP](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-20-04)
       * (Use PHP 7.3 or 7.4)
       * (MySQL 5.7.x) - set sql_mode='' in my.cnf
   * [Installing Docker](https://docs.docker.com/engine/install/ubuntu/) - Also install `docker-compose` too
   * Skype for Ubuntu
   * Microsoft Team for Ubuntu
   * FileZilla
   * Netbeans for PHP
   * Chrome (Default development browser should be Firefox developer version)
   * [Installing Adminer](https://www.cyberciti.biz/faq/how-to-install-adminer-on-ubuntu-20-04-lts/#Installing_Adminer)

 * Install these [PHP Libraries](https://github.com/radus28/vt.training/wiki/Server-Requirments#php-extensions) 
 * Download Build from https://drive.google.com/open?id=1kDL5zSVQbku8PlQ5T5E_y9CQyRFARpDR
 * Extract it  into you web server root (Example /var/www/html )
 * In terminal, navigate to folder "/var/www/html/v72terminal" 
 * Run `sudo sh refresh72.sh` (This will install the CRM base version)
    (Depends on user permission you may avoid "sudo")
 * below questions will be asked

   * "What is your web server root directory?" Eg /var/www/html (No trailing slash)
   * "What is your installation Folder?"  The folder you like to install this app. Eg 'v72app' or 'vt.train' or anything you like
   * "What is your MySQL server user? "  - give 'root' user
   * "What is your MySQL server password?"  

 * Once you will give all above information the installation process will start. If you will not notice any errors, then success
 * Run CRM in browser like "https://(your domain)/(your installation folder). Example http://localhost/vt.train

  (user : admin,  password : CT1234ct! )

**If database username is not 'root', then there will be a database error, so you have to change it in config.inc.php after installation**
  