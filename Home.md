Brute Force Stop (BFStop) protects the login of a Joomla! site against brute-force attacks.

### What is it / What does it do?

BFStop records every failed login and blocks the IP address it came from once there were too many: a blocked address sees only a (configurable) message instead of the site, or, if you prefer, can still browse the site but not log in. Blocks last a configurable time; addresses blocked again and again are blocked permanently. BFStop can notify you about failed logins and blocks, show users how many attempts they have left, and send users who locked themselves out a link to unblock their address.

BFStop 2.x adds, among other things: a risk score that gives suspicious attempts fewer tries and known users more, detection of attacks spread over many addresses against one account, protection of the Web Services API, IPv6 networks, proper support for sites behind proxies, blocking in nginx, and PostgreSQL. See [[Upgrading to 2.0]].

### Documentation by version

The documentation is kept separately for each major version. BFStop 2.0.0 is not released yet; the 2.x pages describe the current development state.

| | **BFStop 2.x** (upcoming) | **BFStop 1.5.x** (current stable) |
|---|---|---|
| Requirements | Joomla! 5.4 or 6, PHP 8.2+ | Joomla! 4 or 5.0–5.3 |
| Get it | [[Download and Installation 2.x]] | [[Download and Installation 1.5]] |
| Getting started | [[Configuration 2.x]] | [[Configuration 1.5]] |
| All features and settings | [[Feature Descriptions 2.x]] | [[Feature Descriptions 1.5]] |
| Questions | [[FAQ 2.x]] | [[FAQ 1.5]] |
| Known issues | [[Known issues 2.x]] | [[Known issues 1.5]] |
| Updating | [[Upgrading to 2.0]] | |

Not sure which version you have? Look for "Brute Force Stop" in *System → Manage → Extensions*.

### About BFStop 2.0

* [[Upgrading to 2.0]]: what changes, and what to check after the update
* [[Why No Delay Options in 2.0]]: questions about the removed delays
* [[Design Decision No Response Delays]]: the reasoning behind that

### General

* [[Specific Versions]]: older versions and development snapshots
* [[Contributors]]
* [[Planned Features]] and [[Roadmap]]
* [[Developer Notes]], [[Test Cases]] and [[Language Changes]]

Bugs and feature requests: [issue tracker](https://github.com/codeling/bfstop/issues). Security issues: security@bfstop.de, see [SECURITY.md](https://github.com/codeling/bfstop/blob/main/SECURITY.md).
