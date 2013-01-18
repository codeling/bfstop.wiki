These issues are known and are being worked on at the moment:
### Planned to be fixed with next release (0.9.8):
* The plugin is not Joomla! 3.0 compatible
* The plugin doesn't show the blocked IP addresses in the backend
* The plugin does not provide any way to unblock IP addresses once they're on the list of
  blocked addresses. The only way to unblock them is to go via the database, or to rename the plugin file and then uninstall and reinstall the plugin (see the [Frequently asked questions](https://github.com/codeling/bfstop/wiki/FAQ) "What to do in case you locked yourself out" for more details).
* The plugin does not provide a way to unblock IP addresses after a certain time has passed

### Planned to be fixed with future releases:
* The plugin does not check if notifications (i.e. Mail settings) are properly configured in Joomla
* If notifications are not configured properly, the login form will show a message like "The following from address failed: xxx@yourhost" along with the "Username and password do not match or you do not have an account yet." message.