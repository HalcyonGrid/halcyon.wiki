After compiling the source there are a few configuration changes that need to be completed before Halcyon will run.

You should have the following components already installed and running:
* A MySQL database instance
* A [WHIP asset server](https://github.com/InWorldz/whip-server/releases) instance

To initialize your database, navigate to the bin/ directory of halcyon in a command prompt and run one of the following commands, depending on your platform:

In Windows:
```dos
hc-database.exe --init --type core -h database_host -u database_username -p password
```

NOTE: If you downloaded a release zipfile under windows and compiled it, you will have to unblock all executable files in the /bin directory before halcyon will run properly. This can be done by using powershell as noted here: https://marcofranssen.nl/unblock-downloaded-files-with-powershell/

Linux or OSX:
```bash
mono hc-database.exe --init --type core -h database_host -u database_username -p password
```

After these commands run successfully, you should make a copy of Halcyon.sample.ini in the bin/ folder, rename the copy to Halcyon.ini, and update it to reflect your MySQL and WHIP server locations. 