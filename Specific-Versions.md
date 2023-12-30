**Notice:** github recently changed its zipping policy; now zip files of a project include a folder at the root of the zip file, named `<projectname>-<version>`. Such zip files are not compatible with the Joomla installer. The versions linked to on this page are such files. So you will not be able to directly install any such version. Either extract them, and repackage only the content of the contained folder (without the folder itself), or use the extracted folder as source for the installation in Joomla.

As a general note, **use all of the versions mentioned on this page with extreme caution, and only if you have special reason not to use the [latest version](https://github.com/codeling/bfstop/wiki/Download%20and%20Installation)**!

## Latest development snapshot

If you feel like experimenting with the latest snapshot:
* [current plugin snapshot](https://github.com/codeling/bfstop/archive/master.zip)
* [current component snapshot](https://github.com/codeling/com_bfstop/archive/master.zip)

**Note:** The versions linked to above will usually contain work in progress; it's **absolutely not recommendable** to use these versions in a productive environment! Additionally, there might be inconsistent versions in between the "official releases", so that for example the upgrade mechanism might not fully work as expected when continuously upgrading with this latest snapshot.
Also note that you will have to manually install both the component and the plugin manually (the package repository (https://github.com/codeling/pkg_bfstop) is only upgraded with new "stable" versions)!

## Old versions

**Note:** It is recommended to always use the newest _stable release version_, which is available under [Download and Installation](https://github.com/codeling/bfstop/wiki/Download%20and%20Installation). This list is here for reference; some of the old versions are specifically **not recommended for use**, see the hints on each version. If a version doesn't have a hint, it **does not** mean that it doesn't contain any bugs!

Also, the packages available here are not directly installable in Joomla (see note on top).

* [Brute Force Stop 1.1.1 (pkg_bfstop-1.1.1.zip)](https://github.com/codeling/pkg_bfstop/archive/1.1.1.zip) 
* [Brute Force Stop 1.1.0 (pkg_bfstop-1.1.0.zip)](https://github.com/codeling/pkg_bfstop/archive/1.1.0.zip) **Warning:** The bfstop package in version 1.1.0 had an sql problem on a fresh install; only update worked! Use the new 1.1.1 version instead
* [Brute Force Stop 1.0.0 (pkg_bfstop-1.0.0.zip)](https://github.com/codeling/pkg_bfstop/archive/1.0.0.zip)
* [Brute Force Stop 1.0.0beta1 (pkg_bfstop-1.0.0beta1.zip)](https://github.com/codeling/pkg_bfstop/archive/1.0.0beta1.zip)
* [Brute Force Stop 0.9.11 (pkg_bfstop-0.9.11.zip)](https://github.com/codeling/pkg_bfstop/archive/0.9.11.zip) **Warning:** The bfstop plugin in version 0.9.11 does not work with Joomla! version 3.1.4. Do not use it there, you will get a Server Error (see this bug report: https://github.com/codeling/bfstop/issues/39). It works again on Joomla! 3.1.5.
* [Brute Force Stop 0.9.10.2 (pkg_bfstop-0.9.10.2.zip)](https://github.com/codeling/pkg_bfstop/archive/0.9.10.2.zip)
* [Brute Force Stop 0.9.10.1 (pkg_bfstop-0.9.10.1.zip)](https://github.com/codeling/pkg_bfstop/archive/0.9.10.1.zip) Don't use; contains bug which prevents the plugin from working if permanent block duration is configured (see https://github.com/codeling/bfstop/issues/12).
* [Brute Force Stop 0.9.10 (pkg_bfstop-0.9.10.zip)](https://github.com/codeling/pkg_bfstop/archive/0.9.10.zip) Don't use; contains bug with executing some SQL (see https://github.com/codeling/bfstop/issues/28), and is not compatible with Joomla! 3 (see https://github.com/codeling/bfstop/issues/20).

For versions prior to 0.9.10, no package, only the plugin was available:
* [Brute Force Stop 0.9.9 (bfstop-0.9.9.zip)](https://github.com/codeling/bfstop/archive/0.9.9.zip)
* [Brute Force Stop 0.9.8 (bfstop-0.9.8.zip)](https://github.com/codeling/bfstop/archive/0.9.8.zip)
* [Brute Force Stop 0.9.7 (bfstop-0.9.7.zip)](https://github.com/codeling/bfstop/archive/0.9.7.zip)

Even older versions (note that the plugin name changed with version 0.9.7, so you'd have to remove these older versions manually before installing 0.9.7!):
* [Brute Force Stop 0.9.6 (bfstop-0.9.6.zip)](https://github.com/codeling/bfstop/archive/0.9.6.zip)
* [Brute Force Stop 0.9.5 (bfstop-0.9.5.zip)](https://github.com/codeling/bfstop/archive/0.9.5.zip)

## Manually retrieving specific versions

As an alternative to clicking the links above, you can also retrieve old versions in the [Tags section of the package page](https://github.com/codeling/pkg_bfstop/tags). For whatever version you want to download, click the "zip" link there.

For the latest snapshot, an alternative to clicking the link above is going to the [main package page](https://github.com/codeling/pkg_bfstop), and there clicking the "Download ZIP" button.