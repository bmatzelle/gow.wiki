# Gow - The lightweight alternative to Cygwin

**[Download Installer](https://github.com/bmatzelle/gow/releases)** |
[Home Page](http://github.com/bmatzelle/gow/wiki) |
[FAQ](http://wiki.github.com/bmatzelle/gow/faq)

## Introduction

Gow (Gnu On Windows) is the lightweight alternative to Cygwin.  It uses a convenient [NSIS installer](http://bit.ly/cop1wN) that installs over 100 extremely useful [[open source UNIX applications|executables_list]] compiled as native win32 binaries.  It is designed to be as small as possible, about 18 MB, as opposed to Cygwin which can run well over 100 MB depending upon options.  

Here are a couple quotes from happy Gow users:

> "Gow is one of the few things that makes Windows bearable/usable"

> "I use Gow constantly. It's awesome."

> "I just wanted to let you know that the GOW Suite is simply great - it is 
far lighter than the Cygwin tool, and is extremely useful. "

## Features and Benefits

- *Ultra light*: Small, light subset (about 18 MB) of very [[useful UNIX binaries|executables_list]] that do not have decent installers (until now!).  
- *Shell window from any directory*: Adds a Windows Explorer shell window ([screenshot](http://bit.ly/9Pk1us)) so that you can right-click on any directory and open a command (cmd.exe) window from that directory.  
- *Simple install/remove*: Easy to install and remove, all files contained in a single directory in a standard C:\Program Files path.  
- *Included in PATH*: All binaries are conveniently installed into the Windows PATH so they are accessible from a command-line window.  
- *Stable binaries*: All commands are stable and tested.  

## Win32 Utilities Overview

Below are just a few of the [[100+ applications|executables_list]] found in Gow.  

- *Shell scripting*: bash, zsh
- *Compression*: gzip, zip, bzip2, compress
- *SSH*: putty, psftp, pscp, pageant, plink
- *Download/upload*: cURL, wget
- *FTP*: NcFTP
- *Editing*: vim, nano
- *Text search/view*: grep, agrep, less, cat, tail, head
- *File system*: mv, cp, du, ls, pwd, rmdir, whereis
- *Development*: make, diff, diff3, sleep, cvs, dos2unix, unix2dos

## Other Links

- [Release Notes](http://wiki.github.com/bmatzelle/gow/change_log)
- [Contributing](https://github.com/bmatzelle/gow/wiki/contributing)
- [Executables list](http://wiki.github.com/bmatzelle/gow/wiki/executables_list)
- [Unix command reference](http://www.pixelbeat.org/cmdline.html)

## History

Gow was used by [Vuzit LLC](http://vuzit.com/) for years on production hardware as well as all development machines.  In order to share the great product with the world as well as improve the quality it was released as an open source on July 14, 2010.  This isn't the only open source project associated by Vuzit.  The company has released several open source products that work with the DocuPub platform: [VuzitJava](http://wiki.github.com/vuzit/vuzitjava/), [VuzitRuby](http://wiki.github.com/vuzit/vuzitruby/), [VuzitPHP](http://wiki.github.com/vuzit/vuzitphp/) and [Vuzit.Net](http://wiki.github.com/vuzit/vuzit.net/).  

## License

All source code is released under the open source [MIT license](http://www.opensource.org/licenses/mit-license.php) which allows you to use it in any proprietary product.  All binaries are licensed under various licenses, mainly GPL.  

## Feedback

Please submit feedback via the [Gow Issues forum](https://github.com/bmatzelle/gow/issues).  

## Other Similar Projects

- [GNU utilities for Win32](http://unxutils.sourceforge.net/): Quite literally the grand-daddy of Unix utilities projects.  It hasn't been updated since 2003.  Gow originally borrowed from these utilities but has updated many of them and added all of the installer goodness that you've come to expect.  
- [GnuWin](http://gnuwin32.sourceforge.net/): An excellent project with lots of utilities.  GnuWin might be for you if you just want one or two utilities rather than the Cygwin-"light" suite that Gow provides.  
- [MSYS](http://www.mingw.org/wiki/MSYS): From MinGW, well known as the basis for msysgit (in fact, if you have msysgit on your machine, then you already have these utilities).
- [MSYS2](http://www.msys2.org/): MSYS2 is software distribution and a building platform for Windows. It provides a Unix-like environment, a command-line interface and a software repository making it easier to install, use, build and port software on Windows.
- [UWIN](http://www2.research.att.com/~astopen/download/uwin/uwin.html): Software package created by David Korn at AT&T which allows programs written for the operating system Unix be built and run on Microsoft Windows
- [babun](http://babun.github.io/): a cygwin-based shell with oh-my-zsh, package manager and plugin architecture.