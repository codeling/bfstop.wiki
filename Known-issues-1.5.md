> **This page is for BFStop 1.5.x** (the current stable release). For BFStop 2.x, see [[Known issues 2.x]].

* **Client address taken from forgeable headers**: 1.x takes the client address from the first public address in headers like `Client-Ip` or `X-Forwarded-For`, on any request, whether or not it came through a proxy. Any visitor can send these headers to avoid being blocked, or to get another address blocked. A user also reported that blocking doesn't work properly behind Cloudflare. BFStop 2.0 only reads these headers from proxies you configure (see [[Feature Descriptions 2.x]]).

* **Unknown support status for databases other than MySQL**. The plugin was only tested with MySQL and MariaDB. On PostgreSQL, 1.x installs without creating its tables and then never blocks anything. BFStop 2.0 supports PostgreSQL ([#206](https://github.com/codeling/bfstop/issues/206)).

* **Change of notification configuration settings** Between version 1.1.1 and 1.2.0 the notification configuration settings changed; if a single user was configured to be notified before, with an update to 1.2.0, the configuration will result in no notifications being sent out anymore; the notification has to be configured again (see also the hint on the [[download page|Download and Installation 1.5]]).

* **Limited IPv6 support**: Only single IPv6 addresses are supported; for IPv4, also CIDR suffix notation for subnets is supported, but not for IPv6 (see also [#142](https://github.com/codeling/bfstop/issues/142)). An IPv6 client can also switch to another address of its network after being blocked. BFStop 2.0 tracks IPv6 clients by network and supports IPv6 subnets.

* **Logins through the Web Services API are not protected**: 1.x doesn't look at Joomla!'s API (`api/index.php`), so passwords can be tried there without being counted. BFStop 2.0 protects it.

* **Security fixes in 2.0**: BFStop 2.0 fixes several security issues of 1.x, among them that an emailed unblock token could be used to bypass a block, that behind a proxy the client address could be forged, and that "User Block Message" could be used to flood a user's inbox. See the [CHANGELOG](https://github.com/codeling/bfstop/blob/main/CHANGELOG) of 2.0.0 and [[Upgrading to 2.0]].
