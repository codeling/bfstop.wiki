Go to "Extensions"->"Plugins" and choose "System - Brute Force Stop" in the appearing list.
You might have to scroll down in the list or go to one of the next pages to reach that entry.
Most of the options can be left at their default value. The only thing that you *must* do
to enable the plugin is to set it's status to published.

It is however also a good idea to configure a recipient for notifications from the plugin,
e.g. for when an IP address is blocked because of too many login attempts from that IP
Address; do so under the "Basic" options on the right. You can either choose a
Joomla! User (e.g. the Administrator), then his configured email address will be taken to
send notifications to, or you can directly specify the email address you want
notifications to be sent (choose which one you want to be considered with the dropdown list).

There are a few other settings if you need them:
* You can e.g. determine how many notifications per day you want to receive, separately for failed login attempts and for blocked IP addresses.
* You can configure a delay after each failed login attempt before the answer is sent out, so that brute force attackers are slowed down (though they might just open multiple connections to circumvent that)
* You can configure to inform the user about the number of attempts he has remaining until his account is blocked

All the settings have descriptions attached to them, which will appear when you hover over the label to the left of the input.

Don't forget to save the options!