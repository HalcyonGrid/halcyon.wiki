After compiling the source there are a few configuration changes that need to be completed before Halcyon will run.

You should have the following components already installed and running:
* A MySQL database instance
* A WHIP asset server instance (https://github.com/InWorldz/whip-server/releases)

To initialize your database, navigate to the bin/ directory of halcyon in a command prompt and run:

hc-database.exe --init --type core -h database_host -u database_username -p password
