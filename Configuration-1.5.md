> **This page is for BFStop 1.5.x** (the current stable release, for Joomla! 4 and 5.0–5.3). For BFStop 2.x, see [[Configuration 2.x]]. BFStop 2.x is configured in the component, not in the plugin.

Go to "Extensions"->"Plugins" and choose "System - Brute Force Stop" in the list.
You might have to scroll down in the list or go to one of the next pages to reach that entry.
Most of the options can be left at their default values. The only thing that you *must* do
to enable the plugin is to set its status to published.

See also the [[Feature Descriptions 1.5]] page, which describes BFStop's configuration options grouped by feature.

It's also a good idea to configure a recipient for notifications from the plugin,
e.g. for when an IP address is blocked because of too many login attempts from that IP
address. Do so under the "Notification" options:
* Under "Select a User" you can choose a Joomla! user (e.g. the Super User). Notifications are sent to the email address configured for that user.
* Under "Email Address(es)", you can directly specify the email address(es) you want notifications to be sent to. Separate several addresses with a semicolon (;).
* With "User group notification" and "User group", every member of a user group is notified.

Options in the "Basic" section:
* "Block threshold" determines how many failed login attempts the plugin permits before it blocks any further access to the whole Joomla! site. Default: 10
* "Use .htaccess" additionally writes blocked addresses into the .htaccess file (see [[Feature Descriptions 1.5]]). Default: disabled
* "Block duration" determines how long an IP address will be blocked. Default: 1 day

There are also "Advanced" settings if you need them. They have descriptions attached, which appear when you hover over the label to the left of the input (Joomla! 3), or below the input after pressing "Toggle Inline Help" (Joomla! 4 and later). Here's a list of the options with explanations:
* With the "Active for" setting, the plugin can be activated for only frontend, only backend, or both login pages. Default: Frontend and Backend.
* "Enable blocking" determines whether there will actually be any blocking done (disable it if you e.g. just want to get notified of failed logins, or only delay any failed logins). Default: Enabled
* "Permanent after": after this many blocks of one IP address, a permanent block is created. Default: 3
* "Check interval": the time span within which failed attempts from the same IP address count towards blocking. Default: 1 week
* With "Remaining attempts" you can configure whether you want to inform the user about the number of attempts remaining until their IP address is blocked (there will be a hint shown on the login page). Default: disabled
* "Password reset reminder" shows a hint to use the password reset instead of risking a block. Default: when 1 attempt is left
* Under "Blocked message" you can specify the text that will be shown instead of the Joomla! page if an address is blocked. Default: <empty> (a standard message is shown)
* If the "User Block Message" setting is enabled (on the "Notification" tab), then whenever an IP address is blocked, and the failed login was tried for an existing user, an email is sent to the email address of that user, giving them the chance to unblock the IP address again. Default: disabled
* With "Blocked msgs per day" and "Failed msgs per day" (on the "Notification" tab) you can determine how many notifications per day you want to receive, separately for blocked IP addresses and for failed login attempts. It is **not** recommended to choose unlimited for the "Failed msgs per day", especially if you have chosen to disable blocking. In case of a brute force attack, you might receive hundreds or even thousands of emails!
* With the "Logging" setting, you can choose whether you want to enable logging for the whole BFStop package; the options determine the level of detail of the log messages. Values further down in the list cause more entries in the log file; if you have many failed login attempts, the log file could get huge! A good compromise between logging helpful information and not getting too many log entries is "Warning" or "Error". Default: Error
* "Prune old attempts": failed login attempts older than this number of weeks are deleted. Default: 0 (never)

On the "Delay" tab:
* You can configure a "Delay" after each failed login attempt before the answer is sent out, so that brute force attackers are slowed down (though they might just open multiple connections to circumvent that, so it's questionable whether there is any benefit in doing so). Default: 0 (no delay). See also *Adaptive Delay* on [[Feature Descriptions 1.5]]. BFStop 2.0 removes these settings, see [[Why No Delay Options in 2.0]].

Don't forget to save the options!
