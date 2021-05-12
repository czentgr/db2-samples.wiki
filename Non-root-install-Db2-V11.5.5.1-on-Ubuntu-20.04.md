This page provides a reference of few of the commands needed to install Db2 V11.5.5.1 on a fresh install of Ubuntu 20.04.
I found a couple of pages discussing installing Db2 on Ubuntu but none had the current commands to install the necessary 32 bit libraries. In V11.5.5.1 Db2 requires two 32 bit version of libraries libstdc++6 and libpam. I found various blogs but none had both requirements documented mainly because they were for older Ubuntu version.

This page won't go into host sizing questions for the Db2 instance. Discussions on the topic can be found on the IBM documentation or various other blog posts. This wiki page is a collection of commands that are needed to install dependencies and install Db2 on Ubuntu 20.04.

The 32 bit libraries by the 32 bit client which is used for 32 bit applications. The server component itself is 64 bit.

The base is a clean Ubuntu 20.04 installation.

1. Enable 32 bit repository and refresh the package cache
```
$ sudo dpkg --add-architecture i386
$ sudo apt-get update
```

2. Install 32 bit libstdc++6.
```
$ sudo apt-get install lib32stdc++6
```

3. Install 32 bit libpam.
```
$ sudo apt-get install libpam0g:i386
```

4. Install Korn shell. Note: the profile can be set in bash and any db2 command works fine from bash. ksh is not required to run the commands.
```
$ sudo apt-get install ksh
```

5. Run db2prereqcheck command for V11.5.5.1 from the directory created after untar-ing the installation image. If no version is specified db2prereqcheck will go through many old versions and check. This is not needed.
```
$ ./db2prereqcheck -v 11.5.5.1
```

Everything should pass.


6. Non-root install. For testing and playing with Db2 I prefer the non-root install. The installation and instance directory are one and the same. If you don't plan on any productive use this is recommended in my view as it's simple to use.
```
$ ./db2_install -p SERVER
```
Follow the instructions. This installs the instance into $HOME/sqllib.

7. To deinstall Db2 go to the unpacked files where the db2_deinstall program is along with the db2_install program.
```
$./db2_deinstall -a -b $HOME/sqllib
```
