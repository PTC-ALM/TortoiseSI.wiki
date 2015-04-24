* Edit web.xml file of the "jboss-web.deployer” in <Integrity Server install>\server\mks\deploy\jboss-web.deployer\conf
* Duplicate the entry for .exe files, but for msi.
* Add TortoiseSI MSI installer to <Integrity Server install>\data\installs
* Add entry for TortoiseSI to <Integrity Server install>\data\installs\InstallationList.properties file
* Stop Integrity server
* Delete content of mks/tmp and mks/work
* Restart Integrity Server
