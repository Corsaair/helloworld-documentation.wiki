Building Daemon Programs
========================

[Daemon](https://en.wikipedia.org/wiki/Daemon_(computing)) (wikipedia)

> In multitasking computer operating systems, a **daemon** (/ˈdiːmən/ or /ˈdeɪmən/)  
> is a computer program that runs as a background process, rather than being  
> under the direct control of an interactive user.  
> Traditionally, the process names of a daemon end with the letter _d_,  
> for clarification that the process is, in fact, a daemon, and for  
> differentiation between a daemon and a normal computer program.  
> For example, _syslogd_ is the daemon that implements the system logging facility,  
> and _sshd_ is a daemon that services incoming SSH connections.


Under Linux
-----------

Different things

  - using `&`
  - using `nohup` and `&`
  - using System V Init
  - using Upstart
  - using systemd





see
  - [Daemon](https://wiki.debian.org/Daemon) (Debian wiki)
  - [How to Daemonize in Linux](http://www.itp.uzh.ch/~dpotter/howto/daemonize)
  - [nohup manual](http://manpages.ubuntu.com/manpages/wily/man1/nohup.1.html)
  - [nohup](https://en.wikipedia.org/wiki/Nohup) (wikipedia)
  - [start-stop-daemon manual](http://manpages.ubuntu.com/manpages/wily/man8/start-stop-daemon.8.html)
  - [update-rc.d manual](http://manpages.ubuntu.com/manpages/trusty/man8/update-rc.d.8.html)
  - [Starting Linux services with init scripts](http://www.softprayog.in/tutorials/starting-linux-services-with-init-scripts)
  - [Ubuntu Bootup Howto](https://help.ubuntu.com/community/UbuntuBootupHowto)
  - [Upstart Intro, Cookbook and Best Practises](http://upstart.ubuntu.com/cookbook/)
  - [How To Configure a Linux Service to Start Automatically After a Crash or Reboot – Part 1: Practical Examples](https://www.digitalocean.com/community/tutorials/how-to-configure-a-linux-service-to-start-automatically-after-a-crash-or-reboot-part-1-practical-examples)
  - []()

Under Mac OS X
--------------

Mainly about using and configuring LaunchD.

see
  - []()
  - []()
  - []()
  - []()
  - []()
  - []()
  - []()
  - []()
  - []()
  - []()

Under Windows
-------------

Daemons are in general called services under Windows, even if the principle is the same, the internals are much different.

Different things

  - using sc.exe / srvany.exe
  - using nssm




see
  - []()
  - []()
  - []()
  - []()
  - []()
  - []()
  - []()
  - []()
  - []()
  - []()


Misc
----

see
  - [Flexget Automatic Daemon Startup](http://flexget.com/wiki/Daemon/Startup)
  - [What is the difference between start-stop-daemon and running with &?](http://unix.stackexchange.com/questions/97929/what-is-the-difference-between-start-stop-daemon-and-running-with)
  - [Writing Your Own Init Scripts](http://big-elephants.com/2013-01/writing-your-own-init-scripts/) (Gentoo)
  - [Getting a Python script to run in the background (as a service) on boot](http://blog.scphillips.com/posts/2013/07/getting-a-python-script-to-run-in-the-background-as-a-service-on-boot/)
  - [How to make a Java daemon with start-stop-daemon](https://leonid.shevtsov.me/en/how-to-make-a-java-daemon-with-start-stop-daemon)
  - [Run Node.js as a Service on Ubuntu](http://kvz.io/blog/2009/12/15/run-nodejs-as-a-service-on-ubuntu-karmic/)
  - [daemon](http://libslack.org/daemon/) (libslack.org)
  - [Using Daemon to create Linux services in 5 minutes](http://blog.terminal.com/using-daemon-to-daemonize-your-programs/)
  - []()