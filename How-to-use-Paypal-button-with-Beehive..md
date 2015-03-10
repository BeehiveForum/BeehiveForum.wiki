Paypal has this thing about putting their content into certain areas, such as frames, which Beehive uses. Here is how you get around that little issue.

***
Create a donate.php page and put it into your Beehive root folder.

Example: home/yoursite/public_html/Beehive_root_folder


***
Open the donate.php file for editing and put this in it.

     <?php

        header( 'your paypal payment address goes in here' ) ;

     ?>

Save the file.
***

If you want to use an image for your link, like your own donate button, put this where you want it to show in your forum or forums. You'll want to put the height, width, and alternative text in the appropriate places.

     <a href=\"http://www.yoursite.com/Beehive/donate.php\" target=\"_blank\"><img src=\"http:imageaddresss\" height\"\" width=\"\" alt=\"\">Image</a>

If you just want to use a text link.
     <a href=\"http://www.yoursite.com/Beehive/donate.php\" target=\"_blank\">Text goes here.</a>

***
You may need to adjust these to suit your own setup.