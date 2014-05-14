If you want your forum's name to show in the navbar you will need to edit index.php and nav.php.

First you will need to make the navbar section taller for the new row you will need to show your forum's name.

For index.php change

        $navsize = max(max(min($_SESSION['FONT_SIZE'], 15), 5) * 2, 22);
    } else {
        $navsize = 22;
    }

change the 22 to how tall you want the two rows to be together. If you leave it as is is, when done, you'll end up with two rows 11px high. This is too small. Since you're adding a row, you should consider at least doubling this number.

_________________________________________________________________________________________________________

Now go to nav.php and change this

<code>cache_disable();

html_draw_top("class=navpage", "js/forumlinks.js");

</code>

to this

<code>
cache_disable();

$forum_name = forum_get_setting('forum_name', null, 'A Beehive Forum');

html_draw_top("class=navpage", "js/forumlinks.js");

echo "<div width=\"100%\" class=\"forum_title\">$forum_name</div>\n";

</code>

This will add a row above the navigation tabs for your forum's name. If you have more than a single forum on your system, it will show the name of each forum as the visitor enters it. An example of this can be found here -> http://hoforums.hanginoutforums.org/

This can also be used with the hide tabs customization.



