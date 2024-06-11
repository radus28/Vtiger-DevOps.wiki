There are plenty of backup tools available if vtiger is hosted in managed hosting, such as Jet Backup and code guard.

For manual or automated backup, following should be the basic steps 

## Source code

``zip / gzip`` - vtigercrm root folder ( better excluding storage folder)

## Documents

``zip / gzip`` - /storage folder

## Database

``mysqldump -u<USER-NAME> -p [VTIGER-DB-NAME] > [PATH-TO-BACKUP-DIRECTORY]