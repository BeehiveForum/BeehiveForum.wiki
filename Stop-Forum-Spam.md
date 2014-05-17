You will need to get into your Beehive database for this modification. Replace yourdatabasename with whatever you named your database. You can find a cut and paste copy here. [Beehive Stop Forum Spam](http://www.cybatrons.org/_dl5/bh/sfsbeehive)

Find the table FORUM_SETTINGS. You will need to create a new row. Fill in the appropriate areas with this information. FID should be 0 SNAME should be sfs_enabled VALUE should be Y.

or you can run a SQL query

INSERT INTO `yourdatabasename`.`FORUM_SETTINGS` (`FID`, `SNAME`, `SVALUE`) VALUES ('0', 'sfs_enabled', 'Y');

or can create a file on your computer, save it name.sql and import it. This should be in the file.

INSERT INTO `yourdatabasename`.`FORUM_SETTINGS` (`FID`, `SNAME`, `SVALUE`) VALUES ('0', 'sfs_enabled', 'Y');