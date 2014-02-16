Below is list of the changes made between each Gow release.  

h2. 0.8.0 (2014-02-15)

This release finally makes Gow easy to update and release.  Hopefully this means that I'll have the time to work on it more and that others will be able to contribute as well. The release notes are below.  

* Added ssh.bat alias for plink [ticket](https://github.com/bmatzelle/gow/issues/16)
* Fixed tar libiconv-2.dll issue [ticket](https://github.com/bmatzelle/gow/issues/108)
* Fixed version name issue [ticket](https://github.com/bmatzelle/gow/pull/22)
* Added Nano 2.3.1 [ticket](https://github.com/bmatzelle/gow/issues/79)
* Updated PuTTY to 0.63 [ticket](https://github.com/bmatzelle/gow/issues/101)
* Renamed 'sort.exe' to 'gsort.exe' so the Unix version is used [ticket](https://github.com/bmatzelle/gow/issues/86)
* Added cURL 7.35.0 [ticket](https://github.com/bmatzelle/gow/issues/39)
* Added Vim 7.3_46 [ticket](https://github.com/bmatzelle/gow/issues/39)

h2. 0.7.0 (2012-09-30)

* Fixed jwhois and tar issues with missing iconv 2.  
* Added bash

h2. 0.6.1 (2012-09-11)

Added the missing libiconv2.dll file issue [ticket](https://github.com/bmatzelle/gow/issues/58)

h2. 0.6.0 (2012-09-10)

This is the biggest release of Gow to date.  Nearly all binaries have been updated (some of which are 5+ years newer) so there are tons of new features and bug fixes for you.  For more information on the new versions please visit the [[list of executables|executables_list]].  All source code is included as well as a [separate download](https://github.com/downloads/bmatzelle/gow/gow-utilities-src-0.6.0.tar).

h2. 0.5.0 (2011-11-20)

* Updated wget version to 1.11.4 with SSL
* Updated cURL version to 7.23.1 with SSL
* Added find 4.1 as gfind so that it doesn't interfere with Windows find.exe
* Added sha1sum
* Added rsync 0.0.2

h2. 0.4.0 (2010-07-23)

* Added bash 2.03 thanks to [Steve Kemp](http://www.steve.org.uk/Software/bash/).
* Updated UnRar to 3.4.3.  
* Updated putty, pageant, psftp, pscp and plink to 0.60.
* Added "--list" option to the [[gow script|gow_command]] to list all executables.  Added "--version" and "--help" options too.  
* Upgraded NSIS installer files to 2.46 which includes Windows 7 support.
* Uninstaller now checks for prior installation and prompts to uninstall automatically.  

h2. 0.3.0 (2010-07-14)

* First public release.  