** **This is a BETA version and it's not recommended to use it on production servers before rigorous tests!** **

This module allow you to resell Scaleway servers, without manually work!

## Current features:
* Works for servers located on Paris or Amsterdam; city is chosen when order;
* Create the desired server automatically via Scaleway APIs;
* No external dependencies;
* Remove SSH Key from servers created and a password is set instead (tested on Debian and Ubuntu);

## Future work:
* Possibility to customize servers;
* Images manipulatiion (backup, clone interlinking, s.a);
* A cron job to automatically update available images;