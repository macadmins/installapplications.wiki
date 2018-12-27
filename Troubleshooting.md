While not comprehensive, this page is a repository of common issues that you might run into while testing and deploying InstallApplications.

### Nothing different happens when I boot my test systems! ###
Check the following, starting from the top and working down.
1. MDM - have you properly assigned the built package to be installed to the test system? The process to do this varies from MDM to MDM, contact your MDM vendor for help if needed. An easy way to check if the package is even being installed by your MDM is to look for the presence of the /Library/Application Support/installapplications folder, as well as /Library/LaunchDaemons/com.erikng.installapplications.plist.
2. Launch Daemon - check that your launch daemon plist syntax is right! A quick `plutil -lint /Library/LaunchDaemons/com.erikng.installapplications.plist` will tell you if the syntax is off and launchd is bailing on loading because of this. You should also check /Library/LaunchAgents/com.erikng.installapplications.plist if you have modified it in any way.
3. Connectivity - ensure that the location of bootstrap.json is reachable.
4. bootstrap.json syntax - IAs will bail out if your json syntax is bad. Check it with a linter such as https://jsonlint.com.

If the package is being installed, the LaunchDaemon and Agent are loading, and bootstrap.json is accessible, move on to troubleshooting the instructions you are giving to IAs. You can do this most easily by looking at `/var/log/installapplications.log`, which should give you a pretty good idea of what is going wrong. You can also ask in #installapplications on the MacAdmins slack, and the community may be able to give you some pointers.