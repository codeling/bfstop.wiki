These issues are known and are being worked on at the moment:
* Unknown IPv6 support status. Plugin was only tested under IPv4 so far, could fail miserably under IPv6.
* Unknown support status for databases other than MySQL. Plugin was only tested with a MySQL database, could fail miserably with other systems (concerns Joomla 3.0 only as far as I know, J <2.5 only supports MySQL as far as I know, J3.0 supports Postgres and MS SQL - will do tests for one of the next versions...).
* The plugin doesn't show the blocked IP addresses in the backend
* The plugin does only provide limited ways of unblocking an IP addresses once they're on the list of
  blocked addresses. If configured, the block will be lifted after a certain period; otherwise, the only way to unblock them is to go via the database, or to rename the plugin file and then uninstall and reinstall the plugin (see the [Frequently asked questions](https://github.com/codeling/bfstop/wiki/FAQ) "What to do in case you locked yourself out" for more details).
* The plugin does not check if notifications (i.e. Mail settings) are properly configured in Joomla
* If notifications are not configured properly, the login form will show a message like "The following from address failed: xxx@yourhost" along with the "Username and password do not match or you do not have an account yet." message.