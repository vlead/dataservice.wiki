The script called: `normalize_sanitize_migrate_old_to_new_data.py` can be run to migrate data from the older database to the new database.

**Pre-requisite**: you have cloned this repository.

Below are the steps to be followed for the migration procedure:

1. Take a dump of the old database. (dump of the data that is available from labs-info.virtual-labs.ac.in/phpmyadmin) 
2. Restore the dump in a mysql database.
3. Edit the above mentioned script to put the database name where you restored the dump.
4. Create a new database from mysql.
5. Run the `src/dbsetup.py` script.
6. Make sure the same database name is correctly placed in `src/config.py`
7. Finally run the script: `python normalize_sanitize_migrate_old_to_new_data.py`
  7.1 **Recommended**: Run the script: `time python normalize_sanitize_migrate_old_to_new_data.py` using time. So that you can see how much time it takes for the script to run. (On a thinkpad of 4GB RAM, and 4-core i5 processors @2.5GHz takes around ~22secs.)
8. Wait and watch the data migrate!
9. Verify, if everything went correctly.