If you can't wait to get started using the plugin:
* [[Download and Installation]]
* [[Configuration]]

### What is it / What does it do?

The Brute Force Stop (bfstop) plugin monitors each failed login attempt, and logs it to the database.
If the number of failed login attempts exceeds an amount given in the configuration, the plugin will prevent any further access to Joomla! from this IP address - meaning the assumed attacker can not try to login anymore; he will be blocked from accessing your whole Joomla! installation, he only sees a
(configurable) message that he has exceeded the number of allowed login attempts, and is
therefore banned. The ban can be configured to be either permanent or to last a specified time.
In addition, the plugin can notify about the remaining login attempts (before blocking the IP addresses). BFStop 1.x could also add a delay after each failed login; 2.0 no longer does, see [[Why No Delay Options in 2.0]].
It can also send out notifications for each or a limited number of failed login attempts per day.

### More Details

* [Frequently asked questions (FAQ)](FAQ)
* [[Feature Descriptions]]
* [[Why No Delay Options in 2.0]] (questions about the removed delays)
* [[Design Decision No Response Delays]]
* [[Contributors]]
* [[Known Issues]]
* [[Planned Features]]
* [[Roadmap]]