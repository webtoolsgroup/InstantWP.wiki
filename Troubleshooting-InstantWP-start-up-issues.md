# Background

InstantWP is normally very stable and rock-solid. An InstantWP installation will run for months without any problems.
The software underneath InstantWP (QEMU, Alpine Linux) is very similar to the software used by various cloud web hosting providers. 

However, for various reasons you will sometimes get problems when InstantWP starts up. As InstantWP is completely portable, it relies on a set of background services to be available so that it will work. If these services are blocked or not started correctly, then you may need to troubleshoot your problem.

* [First Things to Do](https://github.com/corvideon/InstantWP/wiki/Troubleshooting-InstantWP-start-up-issues/#first)

# [First Things to Do](#first)
# [Specific InstantWP Issues](#issues)
# [Specific InstantWP Skills](#skills)

The most important first thing is:
* **DON'T PANIC**: You just spent weeks working on a theme and now InstantWP won't start and you think you have lost all your work. This is very rare. Normally you can get InstantWP back up and running again. 
* **Take backups before any troubleshooting**: As InstantWP is just a folder, take a copy of the InstantWP installation before troubleshooting, even if you think it is completely broken. It may save some tears later. Place it in a backup folder somewhere and leave it there.
* **Take backups as you go**: You should be backing up your code anyway as you make changes. There are [dozens of backup plugins available](https://wordpress.org/plugins/search/backup/). There is something for every budget, free or otherwise. You owe it to yourself to try a few and see what works for you. Most will work fine in InstantWP.
* **Check your firewall and anti-virus (AV) software**: InstantWP will launch various network services at startup and sometimes these will get blocked by over-zealous firewall and AV software. Try turning these off temporarily and see if InstantWP starts correctly again. If so, you may need to adjust the firewall / AV settings to allow InstantWP to work. Don't forget to turn the firewall and AV back on!

#[Specific Types of InstantWP Issues](#issues)

Here are some things you can try for specific issues.

## You downloaded InstantWP and it won't unzip

The downloaded file has possibly been corrupted during the download. This happens sometimes. Just download it again.

## The InstantWP progress bar hangs

# (Specific InstantWP Skills)(#skills)

The skills below will help fix problems.

## Stop InstantWP background services

* On Windows, start the Task Manager (right click on the Task Bar and choose Task Manager). Go to the Details tab and choose any processes starting with 'instantwp'. Select these tasks and click the End Task button.

* On macOS, start the Activity Monitor. Select any processes starting with 'instantwp' and click the Force Quit button on the menubar (the button with the X).

## Show the QEMU window on startup

QEMU is the software that runs the Linux Virtual Machine (VM) is InstantWP.
This is the server that actually runs WordPress. This skill is for when you need to see the Linux Virtual Machine booting to diagnose an issue.

* On macOS, change the ShowQEMUWindow setting in the config file to 'yes' and restart IWP.
* On Windows, open the Start-InstantWP.bat in a text editor (Notepad is fine). Edit the line 

`start /min  bin\HideQEMUWindow.exe &`

and add REM to the beginning to be 

`REM start /min  bin\HideQEMUWindow.exe &`

See the image below to see what this looks like:

![](https://github.com/corvideon/InstantWP/blob/master/web-components/faq/start-bat-troubleshoot.png)

This means Windows will ignore this line and the QEMU window will be shown.

## See if the Database and Web Server has started in the QEMU Window


Here are a few things you can try 
 Normally the InstantWP Control Panel will start up fine and then when you open a web browser you will gate an error and 
 127.0.0.1 refused to connect error