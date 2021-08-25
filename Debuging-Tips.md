## Global PHP Erros
Add following on the top of `config.inc.php`

`ini_set('display_errors', '1');`

`error_reporting(E_ALL & ~E_NOTICE & ~E_DEPRECATED & ~E_STRICT & ~E_WARNING);`

## Database debugging

For globally debug
Open `include/Database/PearDatabase.php`

change

`$dieOnError = true;`

In file level (View / Model), add below line

`$adb->setDieOnError(true);`

## SMTP/ Mail debugging
Open the file modules/Emails/mail.php and search for

`$mail_status = MailSend($mail);`

Insert the following line, before this MailSend function to get the complete SMTP Log within the response of Ajax request during the save of Mailserver configuration.

`$mail->SMTPDebug = 2;`






