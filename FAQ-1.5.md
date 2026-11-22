> **This page is for BFStop 1.5.x** (the current stable release). For BFStop 2.x, see [[FAQ 2.x]].

### What can I do in case I have locked myself out?

In case that for some reason you have locked yourself out of your own installation, the way to unblock yourself depends on whether you have .htaccess blocking enabled or not.
If you don't know about .htaccess blocking, you probably have it disabled (it's disabled by default).

If you are using database blocking (the default), you have two alternatives to get back into your Joomla! installation:
* If you have access to the database behind Joomla! (e.g. via phpMyAdmin), then you have several options:
  To specifically remove the block on your IP address:
  * Either go to the table `#__bfstop_bannedip` (where `#__` must be replaced by your database prefix);
    there, delete the entry with your IP address.
  * Or go to the table `#__bfstop_allowlist` and add an entry for your IP there (an entry in the allow list
    overrides any active block)

  To disable BFStop altogether:
  * Navigate to the table `#__extensions` (where `#__` again needs to be adapted to your database prefix).
    Locate the entry with name='plg_system_bfstop' and set 'enabled' for this entry to 0.

* Alternatively, if you have FTP access to the server running Joomla!, you can
  also move the file "bfstop.php" in the folder "plugins/system/bfstop/" to another
  location, e.g. rename it to "plugins/system/bfstop/bfstop.php.bak". Note that this disables the whole
  plugin, though! You can then go to the backend, go to the list of blocked IP addresses
  (Components -> Brute Force Stop Administration), and unblock yours.
  Then it's safe to move the bfstop.php file back to its old location.

If you have .htaccess blocking enabled:
* You need FTP access to the server running Joomla! or another form of accessing the files on your Joomla! installation folder (e.g. ssh).
* Go to the root Joomla! folder (or the folder configured in ".htaccess path"), identify the .htaccess file
* If you have only FTP access, download the file; otherwise (e.g. via ssh) you can directly edit the file
* Open the file in an editor, find your IP address between the `# BEGIN BFStop Blocks` and the `# END BFStop Blocks` lines (prefixed with "deny from "), and remove the line.
* If you have FTP access, you will have to re-upload the file
* **Note:** .htaccess blocking works *in addition* to blocking via database. So you also have to go through one of the options mentioned above to get rid of the database block entry.


### What can I do if something doesn't work as expected?

It is always worth taking a look at your web server and PHP log files first; if there's nothing there, enable logging on plugin side (see [How do I turn on logging?](#how-do-i-turn-on-logging)); repeat the process which leads to the unexpected behavior, and see if something meaningful turns up in the log file; possibly you can then already resolve the problem yourself.
If you find that something is wrong which you don't think you can do anything about, and which is an error in BFStop, then create an issue here: https://github.com/codeling/bfstop/issues.


### How do I turn on logging?

* Go to the BFStop configuration (Extensions -> Plugins -> "System - Brute Force Stop")
* Under "Advanced", set "Logging" to "Detailed information"

The log file is named "plg_system_bfstop.log.php", and resides in the configured Joomla! log directory. Note that the file only exists if there already were some log entries.


### How do I find out what has changed in a new version?

You can [check the changelog](https://github.com/codeling/bfstop/blob/main/CHANGELOG) and the description of the [milestone of the respective version](https://github.com/codeling/bfstop/milestones?state=closed). For a list of detailed changes (including the option to view the actual code changes), look at the [plugin commit log](https://github.com/codeling/bfstop/commits/main) or the [component commit log](https://github.com/codeling/com_bfstop/commits/main).


### How can I find out what is planned for future releases?

You can take a look at the planned [milestones for the upcoming versions](https://github.com/codeling/bfstop/milestones?state=open), as well as [the list of issues](https://github.com/codeling/bfstop/issues) (you might also want to check the [list of closed issues](https://github.com/codeling/bfstop/issues?q=is%3Aissue+is%3Aclosed) to see if something was already implemented in the git repository). The next major version is BFStop 2.0, see [[Upgrading to 2.0]].


### What can I do if I don't get any notifications / email sending fails?

BFStop uses the Joomla! mail configuration. So, first make sure you have configured it correctly. To do so, in your backend, go to "Global Configuration->Server", and verify that everything there is set up correctly, e.g. that your mail server details are entered. See the [Joomla! Documentation](https://docs.joomla.org/J3.x:Global_configuration#.E2.80.9CMail_Settings.E2.80.9D_Group) for details on that.
Second, make sure you have configured a recipient for the notifications (configured in the plugin configuration). Make sure that at least one of the following applies:

* You have entered a valid email address in the respective input field
* You have selected a user
* You have selected a user group with at least one member

When that is done, you can test the notification in the "Brute Force Stop Administration" component under "Settings". In the toolbar, there is a button to test the current notification settings. It reports any issues it encounters during sending in the messages box. If something goes wrong after the immediate sending, you might have to check your inbox for return messages. Also make sure to [check the logs](#how-do-i-turn-on-logging).


### Can I block/allow a subnet / IP range (can I block IP addresses by "wildcard")?

Yes, specifying ranges is possible, both in the allow list and in the blocked list. The tooltip on hovering over the address input caption shows some information on how to do that. You have to enter the subnet in [CIDR suffix notation](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing).
You enter an IP address, and after it, you enter a slash and the number of bits that need to match the given IP address.

Some Examples:
* If you enter "10.1.0.0/16" in the IP address field, it will block all IP addresses in the range 10.1.0.0 to 10.1.255.255 (this would be equivalent to a "wildcard" block of 10.1.*).
* If you enter "192.168.0.0/24", it will block IP addresses in the range 192.168.0.0 to 192.168.0.255 ("wildcard" equivalent would be "192.168.0.*").

When blocking such IP ranges, make sure you know what you are doing, so that you don't block yourself with a too generic range! Please consult for example the above linked article for more details.

**Note:** In BFStop 1.x, IPv6 ranges / CIDR suffixes are not supported; you will not be prevented from entering such entries, but they will simply be ignored. BFStop 2.0 supports them.


### Why don't I see the password from the attempted login?

Such a feature has been previously requested; and in a pre-release version this was also included.

However, the Joomla! security experts consider this a possible information disclosure problem,
as was reported for the Login Failed Log extension, see here: http://docs.joomla.org/Vulnerable_Extensions_List#Login_Failed_Log.

Therefore, there is a low probability that I will implement this. Under some special circumstances (when you want to do some statistics about used passwords in attacks, I guess?) this might be useful; but for the general use case it is not needed.


### Which Joomla! versions does BFStop support?

Basically, BFStop aims at supporting the range of currently actively maintained Joomla! versions; see [the release notes](https://github.com/codeling/bfstop/releases) as well as the [Changelog](https://github.com/codeling/bfstop/blob/main/CHANGELOG) for remarks on which BFStop versions were the first to be compatible with specific Joomla! versions. As a quick overview: BFStop development started with Joomla! versions 2.5/3.0. Version 1.4.2 was the first released version compatible with Joomla! 4; version 1.4.6 was the first to support Joomla! 5 (relying on the compatibility plugin, see [this issue](https://github.com/codeling/bfstop/issues/201)). BFStop 1.5.0 is the first fully Joomla! 5 compatible version (without the compatibility plugin).

BFStop 2.0 requires Joomla! 5.4 or 6 and PHP 8.2; sites on Joomla! 4 and 5.0–5.3 stay with BFStop 1.5.x, which Joomla!'s update manager keeps offering to them.


### How do I configure Community Builder to work together with BFStop?

See https://github.com/codeling/bfstop/issues/72


### How do I change the number of items shown in the lists in the administrator backend?

Since BFStop 1.5.0, each list has its own control for the number of shown items. By default, BFStop uses Joomla's global "Default List Limit" configuration (see Global Configuration - Site).


### How can I support BFStop?

BFStop is a fun project I do in my spare time; I currently do not accept monetary donations, and do not plan to do so any time soon. I would however be very happy about feedback in [BFStop's Joomla! Extensions Directory entry](https://extensions.joomla.org/extensions/extension/access-a-security/site-security/brute-force-stop/) or, preferred in case it is a bug or feature request, in the [issues section here on github](https://github.com/codeling/bfstop/issues).
