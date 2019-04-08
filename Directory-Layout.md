The directory layout for the site is fairly straightforward:

WWW/ROOT Directory
     -CSS/
     -img/
     -JS/
     -PHP/
     -Templates/
     -Index.php
     -Profile.php

Rather than keeping a scripts folder to home the php and js files, I found it more appeasing to the eyeballs to keep them floating in the root directory as individual directories

The templates folder houses php files that contain CSS and html data. For example, the header.php file is called on every public page and is static. Session data will be placed in the header.php.

