** **This is a BETA version and it's not recommended to use it on production servers before rigorous tests!** **

More specifically, this module allow you to resell Scaleway servers, without manually work!

## Current features:
* Works for servers located on Paris, as it was only location when first written module;
* Create the desired server automatically via Scaleway APIs;
* No external dependencies;
* Remove SSH Key from servers created and a password is set (tested on Debian only);

## Future work:
* Possibility to customize servers;
* Images manipulating (backup, clone interlinking, s.a);
* Creating of a cron job to automatically update available images;