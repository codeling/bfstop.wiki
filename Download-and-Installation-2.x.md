> **This page is for BFStop 2.x.** 2.0.0 is not released yet; test releases (`2.0.0-beta…`, `-rc…`) appear on the [release page](https://github.com/codeling/bfstop/releases) as pre-releases. For BFStop 1.5.x, see [[Download and Installation 1.5]].

## Requirements

* Joomla! **5.4 or 6**
* PHP **8.2** or newer
* MySQL, MariaDB or PostgreSQL

The installer refuses older Joomla! and PHP versions. Sites on Joomla! 4 or 5.0–5.3 stay with BFStop 1.5.x: Joomla!'s update manager keeps offering them the latest 1.5.x release, and offers 2.x only once the site runs Joomla! 5.4 or later.

## Download

Download the **package** `pkg_bfstop-<version>.zip` from [the release page](https://github.com/codeling/bfstop/releases) or from the [Joomla! Extensions Directory](https://extensions.joomla.org/extensions/extension/access-a-security/site-security/brute-force-stop/).

The package contains all parts of BFStop, which only work together and always have the same version:
* the library *Brute Force Stop Library* (lib_bfstop), which the others use,
* the system plugin *System - Brute Force Stop* (plg_system_bfstop), which watches the logins and refuses blocked addresses,
* the task plugin *Task - Brute Force Stop* (plg_task_bfstop), which runs the daily maintenance in Joomla!'s Task Scheduler,
* the component *Brute Force Stop* (com_bfstop), with the settings, the lists and the unblock page.

Don't install them separately.

Each release on GitHub also has a `SHA256SUMS-<version>` file and a build provenance attestation. To check that a zip was built from the release's tag by the project's release workflow: `gh attestation verify pkg_bfstop-<version>.zip --repo codeling/bfstop`.

## Installation

* In the Joomla! administrator, go to *System → Install → Extensions*.
* Upload the package zip.
* The installation enables both plugins and creates the maintenance task. BFStop protects the site right away with its default settings.
* Review the settings in *Components → Brute Force Stop → Settings*, see [[Configuration 2.x]].

Updating from 1.x works the same way (or through Joomla!'s update manager); the update moves your settings. Read [[Upgrading to 2.0]] first.

Later updates are offered by Joomla!'s update manager.

## Uninstallation

Uninstall the package *Brute Force Stop* in *System → Manage → Extensions*. This removes all parts, BFStop's database tables, its log files and its block section in the .htaccess file.

If there are any errors during download or installation, please report them in the [issue tracker](https://github.com/codeling/bfstop/issues).
