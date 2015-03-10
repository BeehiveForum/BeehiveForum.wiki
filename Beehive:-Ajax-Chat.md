Install your Beehive forum system.
Download a copy of Ajax Chat for Beehive.

[Beehive Ajax Chat](https://github.com/BeehiveForum/AJAX-Chat)

### If you unzip the file on your computer:
Go into lib and look for config.php.example. It will show you how to create the config.php file for your chat system. The information for hostname, username, database name, password should be the same as your Beehive config.php file.

***

     // Database connection values:
     $config['dbConnection'] = array();
     // Database hostname:
     $config['dbConnection']['host'] = 'localhost';
     // Database username:
     $config['dbConnection']['user'] = 'database_user';
     // Database password:
     $config['dbConnection']['pass'] = 'database_password';
     // Database name:
     $config['dbConnection']['name'] = 'database_name';
     // Database type:
     $config['dbConnection']['type'] = null;
     // Database link:
     $config['dbConnection']['link'] = null;

***

FTP the contents of your chat folder into your Beehive forum system root folder: public_html/Beehive.

Now you want to go into your forum system's database. Hopefully, you have something like phpMyAdmin for this part. 

First you want to import a copy of the chst.sql from your computer into your Beehive database. This will create your chat tables in your database.

Next, you want to find the table labeled FORUM_SETTINGS in your Beehive database. Choose Insert and do the following; FID should be 0 SNAME should be ajax_chat_enabled VALUE should be Y and click Go. Your database should now be ready for your chat.

You can also run a SQL query to set up the row in your Beehive database. Change yourdatabasename to whatever you named your database.

INSERT INTO `yourdatabasename`.`FORUM_SETTINGS` (`FID`, `SNAME`, `SVALUE`) VALUES ('0', 'ajax_chat_enabled', 'Y');

### If you unzip the chat folder on your server or hosting account.

First upload the zip file to a temp folder you create and unzip it.
Go into the chat folder, find the lib folder, and look for config.php.example. It will show you how to create the config.php file for your chat system. The information for hostname, username, database name, password should be the same as your Beehive config.php file.

Move the chat folder into your Beehive forum system root folder: public_html/Beehive.

Now you want to go into your forum system's database. Hopefully, you have something like phpMyAdmin for this part. 

If you saved a copy of the chat.sql on your computer just import it into you Beehive database. If not, you can open the chat.sql on your server or hosting account and copy the contents of it, then go into the database and click the SQL. Paste what you copied into the query window and click Go. The chat tables will be created.

Next, you want to find the table labeled FORUM_SETTINGS in your Beehive database. Choose Insert and do the following; FID should be 0 SNAME should be ajax_chat_enabled VALUE should be Y and click Go. Your database should now be ready for your chat.

You can also run a SQL query to set up the row in your Beehive database. Change yourdatabasename to whatever you named your database.

INSERT INTO `yourdatabasename`.`FORUM_SETTINGS` (`FID`, `SNAME`, `SVALUE`) VALUES ('0', 'ajax_chat_enabled', 'Y');