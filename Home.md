# Classroom Setup
## Software
+ ColdFusion 9.02 (local server configuration, all features except .NET services)
+ Dreamweaver 6.5 (with lorem & more extension)
+ Sublime Text (w/ package control and cfml language plugin)
+ Google Chrome
+ FireFox (w/ developer toolbar & firebug)
+ winmerge
+ git
+ tortoise svn
+ mysql DB & Workbench
++ Include mySQL command line utilities
++ Install Employees Sample Database

##Installation Instructions
+Install all software (above)
+install sample database
++visit https://launchpad.net/test-db/+download
++download employees-db-full-1.0.6 tar file
++follow instructions to un-tar and install https://dev.mysql.com/doc/employee/en/employees-installation.html
+++note you may need to add mysql command line to your path variable: (mac) export PATH=$PATH:/usr/local/mysql/bin/
+++step 3 reads: mysql -t < employees.sql add -u root -p so you can specify the user and password for your root account