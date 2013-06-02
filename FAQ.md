### What can I do in case I have locked myself out?
In case you have locked yourself out of your own installation, you have two alternatives to
get back into your Joomla installation:
* If you have access to the database behind Joomla (e.g. via phpmyadmin), then you can go to
  the table `#__bfstop_bannedip` (where #_ must be replaced by your database prefix); delete the
  entry with your IP address. If available, this is the preferred method. If not enough time has
  passed since your last attempt to login, and you're expecting to fail again with the login,
  also remove the entries for your IP from `#__bfstop_failedlogin`.
* Alternatively, if you at the moment just have FTP access to the server running Joomla!, you can
  also move the file "bfstop.php" in the folder "plugins/system/bfstop/bfstop.php" to another
  location, e.g. to "plugins/system/bfstop/bfstop.php.bak". Note that this will disable the whole
  plugin, though!
  Since there currently is no way yet to unblock an IP address (other than deleting the IP
  address manually from the database, as described in the previous point, see also [Known
  issues](Known issues)), you will have to then remove and reinstall the plugin to get it working again.

### What can I do if something doesn't work as expected?
Ideally, take a look at your log file first (see "How do I turn on logging?", below), to see if maybe some problem shows up there which you might be able to resolve yourself.
If you find that something is wrong which you don't think you can do anything about it and which is an error in bfstop, then create an issue here: https://github.com/codeling/bfstop/issues

### How do I turn on logging?
* Go to the bfstop configuration (Extensions -> Plugins -> "System - Brute Force Stop")
* Under "Advanced settings", set "Logging" to "enabled".

### How do I find out what has changed in a new version?
Check the Changelog: https://github.com/codeling/bfstop/blob/master/CHANGELOG