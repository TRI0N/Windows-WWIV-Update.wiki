# Welcome to the Windows WWIV 5 Update wiki!

The Update UI for Windows is pretty straight forward. Designed entirely on the Microsoft .NET 4.5.2 Framework requirements of WWIV. It was created to simplify the hassle of Backing Up your WWIV, Fetching the Latest or Desired Build, Extracting only the files needed and getting your BBS Back up in a short period of time

Below I will point out and identify the two(2) Main UI Forms that will get your system up to date or used to restore an earlier build in the event of something going wrong with a newer build.

## Getting To Know The "User Interface" (UI)

**1) Application Startup**<br />
One thing you might notice is that is takes a short period of time to start the application after giving it Administrative Privileges. This is due to the Application fetching the latest Versions Numbers for v5.0 and v5.1 from the WWIVBBS.org Jenkins Server. This could depend on your connection but should be relatively fast.

**2) Main User Interface**<br />
The Main UI is very simplified. You have the Latest v5.1 Development Build, The Current Official v5.0 Build and the "Other Build Number" for options.

![Figure 1](http://www.gregsitservices.com/wwiv/figure1.png)<br />Figure 1

* ![Denote A](http://www.gregsitservices.com/wwiv/a.png) Latest WWIV 5.1 Build | The Development Build
* ![Denote B](http://www.gregsitservices.com/wwiv/b.png) Latest WWIV 5.0 Build | The Official WWIV Release Build
* ![Denote C](http://www.gregsitservices.com/wwiv/c.png) Other Build Number | Used for personal preference of Build Number or Going Backwards*<br />
Note: * Going Backwards is NOT supported from Point Releases. Example: You CANNOT go back to v5.0 from v5.1! You will need to Restore from one of your Backups!

**3) Update User Interface**<br />
There is three(3) parts to the Update UI. Check for Running Applications, Perform Update and Launch WWIV.

**Check for Running Applications**<br />
![Figure 2](http://www.gregsitservices.com/wwiv/figure2.png)<br />Figure 2

* ![Denote A](http://www.gregsitservices.com/wwiv/a.png) WWIV Running Programs | All MUST Be Offline Before Update
* ![Denote B](http://www.gregsitservices.com/wwiv/b.png) Restart Button | Manually Close ALL Programs and Restart The Update

Figure 2 above illustrates the bbs.exe (WWIV) and WWIV5TelnetServer.exe are currently running while binkp.cmd (Network) is Offline. Update cannot be performed while any of these programs are Online.

![Figure 3](http://www.gregsitservices.com/wwiv/figure3.png)<br />Figure 3

* ![Denote A](http://www.gregsitservices.com/wwiv/a.png) WWIV Running Programs | All Programs Are Offline
* ![Denote B](http://www.gregsitservices.com/wwiv/b.png) WWIV Update Button | Updates Can Now Be Performed

Figure 3 above illustrates that everything is ready for Updates.

**Perform Updates**<br />
![Figure 4](http://www.gregsitservices.com/wwiv/figure4.png)<br />Figure 4

* ![Denote A](http://www.gregsitservices.com/wwiv/a.png) Updates Are Being Performed| All Is Good
Figure 4 above illustrates that Updates are being performed by giving you a Percentage and Progress Bar of the updates. The update performs the following tasks:

1. Backs Up your WWIV Directory to your Documents Folder into a Zip File.
2. Downloads the Build into your Downloads Folder.
3. Extracts the Files from the Build Download into your WWIV for Update.

**Launch WWIV**<br />
![Figure 5](http://www.gregsitservices.com/wwiv/figure5.png)<br />Figure 5

* ![Denote A](http://www.gregsitservices.com/wwiv/a.png) Update Complete
* ![Denote B](http://www.gregsitservices.com/wwiv/b.png) Launch WWIV Buttons or Exit

Figure 5 above illustrates that everything was updated and you can now either Launch WWIV, Launch WWIV with Network or Exit. You're now up to date!