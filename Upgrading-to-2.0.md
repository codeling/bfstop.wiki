BFStop 2.0 is a major update (2.0.0 is not released yet). Most of it happens automatically, but a few things work differently, and a few need your attention. This page lists them. The full list of changes is in the [CHANGELOG](https://github.com/codeling/bfstop/blob/main/CHANGELOG).

## Before you update

* **Joomla! 5.4 or 6 and PHP 8.2** are required. The installer refuses older versions. Sites on Joomla! 4 or 5.0–5.3 have to update Joomla! first, or stay with BFStop 1.5.x (which the update manager keeps offering them).
* Install the **package** (`pkg_bfstop-<version>.zip`), not the plugin or component alone. It now also contains a library and a task plugin, see [[Download and Installation 2.x]].
* As with any update: take a backup.

## What the update does for you

* **Moves the settings** from the plugin (Plugin Manager) to the component. From now on, configure BFStop under *Components → Brute Force Stop → Settings*. The plugin's settings page only points there.
* **Converts the blocking settings**: *Enable Blocking* and *Use .htaccess* become the new *Block Mode*: "Reporting Only" (blocking was disabled), "Full Site + .htaccess" (.htaccess was used) or "Full Site".
* **Adds the Web Services API** to *Active for*: logins through `api/index.php` are now counted, and blocked addresses refused there. A notice after the update says so. If an integration of yours logs in through the API from an address whose logins may fail, check this setting.
* **Removes the delay settings** (*Delay*, *Adaptive Delay* and its thresholds). If they delayed responses on your site, a notice after the update says so. See [[Why No Delay Options in 2.0]].
* **Rewrites the block section of the .htaccess file** in the new form (if it can't write the file, it says so).
* **Converts the addresses** in the block and allow list to the form the lookups need (lower case, compressed IPv6, networks by their network address; IPv4-mapped IPv6 addresses as IPv4).
* **Creates the maintenance task** in Joomla!'s Task Scheduler, see [Maintenance](Feature-Descriptions-2.x#maintenance-and-data-retention).
* **Seeds the new username statistics** from the failed logins stored at the time.
* Converts BFStop's tables to utf8mb4, like Joomla!'s own.

If the update can't migrate the settings, it says so; BFStop then works with its default settings. Check the settings and run the update again.

## What works differently

| What | 1.x | 2.x |
|---|---|---|
| Where to configure | Plugin Manager | *Components → Brute Force Stop → Settings*; permissions are a tab there (no *Options* button any more) |
| Response to failed logins | optionally delayed | answered at once ([[Why No Delay Options in 2.0]]) |
| Allowed failed logins | fixed *Block threshold* | *Block threshold* adjusted by the [risk score](Feature-Descriptions-2.x#adaptive-risk-scoring): more for addresses the user logged in from before, fewer for "admin", missing User-Agent, accounts under attack, … |
| "User Block Message" enabled | email for any address | the old "enabled" now means **only if the user has logged in from that address before**; the old behaviour is "enabled, for any IP address". Unblock links need **`$live_site`** in `configuration.php`; the link needs a confirmation and only works from the blocked address |
| Unblock links sent before the update | | stop working (tokens are now stored hashed; links were valid for 3 days anyway) |
| IPv6 clients | per address | per network, /56 by default ([IPv6](Feature-Descriptions-2.x#ipv6)) |
| Behind a proxy | client address from the first public entry of forwarding headers, on any request | only from configured proxies, from the entry the proxy added. **Configure the proxy settings if your site is behind a proxy, load balancer or CDN** |
| Usernames that don't belong to an account | stored as typed | stored as a hash by default (users often type their password into the username field). Old entries stay |
| Old failed logins | kept for ever by default | a setting you saved is kept; if you never saved it, failed logins are now deleted after 4 weeks |
| Daily maintenance | in the request of the first visitor after a day | a task of Joomla!'s Task Scheduler |
| .htaccess blocking | entries of expired blocks stay in the file; unblock links don't get through | entries are removed when blocks end or are lifted; unblock links work; Apache 2.4 required |
| "Reporting Only" (blocking disabled) | a configured delay still slowed attempts | only records and notifies |
| Some backend actions | `core.delete` / `core.create` / `core.edit` | also need `core.admin`: the log, the allow list, .htaccess entries, blocks of large networks ([Permissions](Feature-Descriptions-2.x#permissions-and-the-user-actions-log)) |
| Databases | MySQL/MariaDB | also PostgreSQL |

## After the update: checklist

1. Open *Components → Brute Force Stop → Settings* and review all tabs. New settings have sensible defaults.
2. **Behind a proxy, load balancer or CDN?** Configure the tab *Proxy / Load Balancer*; the tab shows which address BFStop makes of your request.
3. **Using "User Block Message"?** Set `$live_site` in `configuration.php` (the backend shows the line), and check the new value of the setting.
4. **Using .htaccess blocking?** Press *Check .htaccess* in the toolbar of the settings. On nginx, switch to "Full Site" and consider the *nginx Deny File*.
5. **Using the Web Services API?** Check *Active for*.
6. Check that *System → Manage → Scheduled Tasks* has the task *Brute Force Stop maintenance*.
7. Press *Test Notification* to check that notifications still arrive.

## Downgrading

The installer refuses to replace 2.x with an older version. To go back to 1.5.x, uninstall BFStop 2.x (this deletes its tables and settings) and install 1.5.x again.
