> **This page is for BFStop 2.x** (2.0.0 is not released yet). For BFStop 1.5.x, see [[Known issues 1.5]].

* **"Login Only" doesn't stop logins of other extensions.** It recognises the login forms of Joomla!'s frontend and backend and logins with credentials through the API. Social logins, single sign-on, passkeys and login modules that post to their own controller are not refused for a blocked address. Use "Full Site" if your site offers such logins.

* **Only failed logins Joomla! reports are counted.** BFStop counts what Joomla! reports through its `onUserLoginFailure` event. Extensions that check passwords without reporting failures this way are not protected.

* **.htaccess blocking needs Apache 2.4.** On nginx it is refused (use the *nginx Deny File*); LiteSpeed may or may not honour BFStop's `<If>` sections, depending on its edition and version. Use *Check .htaccess* in the toolbar of the settings to find out.

* **The nginx deny file needs a reload of nginx.** BFStop writes the file, but nginx only reads it when it is reloaded, which you have to arrange (a systemd path unit, a cron job).

* **Waiting for a previous login and other locks need a writable temporary directory.** Without one, logins of one address aren't handled one after the other.

* **The reverse DNS signal needs `/etc/resolv.conf`**, so it is skipped on Windows servers.

* **Users who share an IPv6 network are blocked together.** IPv6 clients are tracked per /56 by default (*IPv6 Tracking Granularity*); where a provider gives several customers addresses within one /56, they share their failed logins and blocks.

* **Entries added to the tables by other means** (for example directly in the database) must be in canonical form (lower case, compressed IPv6, networks by their network address), or the lookups don't find them.

* **Usernames stored by 1.x stay readable.** Since 2.0, usernames that don't belong to an account are stored as a hash by default; entries stored before the update are not converted. Delete them in the backend if you want them gone.

Please report issues in the [issue tracker](https://github.com/codeling/bfstop/issues), and security issues to security@bfstop.de (see [SECURITY.md](https://github.com/codeling/bfstop/blob/main/SECURITY.md)).
