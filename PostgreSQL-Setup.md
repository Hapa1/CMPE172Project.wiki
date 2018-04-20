In terminal, follow these steps:
1. Login to postgres (assuming default installation configuration) with:   `psql postgres`.
2. We want to configure the database and user role for use with the project:  Enter `\i /<<PATHTO>>/CMPE172Project/postgres_config.sql` where <<PATHTO>> is the path of your local git repo.
3. Quit postgres (`\q`) and login again with `psql djangoapp -U django` (the role and database just created).
4. Execute script to build the database structure and load the test data:  Enter `\i /<<PATHTO>>/CMPE172Project/test_dat/employees.sql`.
5. Done.

(Disclaimer:  this works on Mac/Linus.  If using windows... I _think_ everything stated should still work... the only difference would be the paths being used.)