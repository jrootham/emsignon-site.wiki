* Lost password
> [This linkc](https://www.tecmint.com/reset-root-password-in-mysql-8/) Almost has it correct.  The only problem is that mysqld does not run from the command line.  I performed an evil hack, I edited the mysql.service file to start mysql with not authentication checks.  After eventually actually following the instructions the root password got changed.
