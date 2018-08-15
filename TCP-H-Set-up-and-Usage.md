Setup instructions for TPC-H in PostgreSQL on OSX:

- Install [Homebrew](https://brew.sh/) and update with $ brew update.
Make sure PostgreSQL is installed: 


$ brew install postgres

- Start PostgreSQL as a background service: $ brew services start postgresql

- Create the PGDATA environment variable in .bash_profile for the path to the PosgreSQL data directory: 

export PGDATA="/usr/local/var/postgres/"

Creates a new PostgreSQL database cluster: $ initdb

- Create a new user (or “role”) named admin with superuser privileges and create a database named tpch with that user as owner:

$ createuser --pwprompt --superuser admin

$ createdb --owner=admin tpch

Note that only superusers can copy data to a db table. Later we’ll remove the superuser status from the admin user.

- Get the [DBGEN](https://github.com/electrum/tpch-dbgen) script to generate db data for the TPC-H benchmark. We’ll need to compile DBGEN from source so first clone the repo: 

$ git clone https://github.com/electrum/tpch-dbgen.git

$ cd tpch-dbgen

$ make

This makes the files dbgen and qgen. 

- Run dbgen (with scale factor 1 for ~1GB of data):

$ ./dbgen -v -s 1

This produces 8 .tbl data files.

- Process the generated flat files to remove the trailing separator character on each line (and change the extension to .csv):

$ for i in `ls *.tbl`; do sed 's/|$//' $i > ${i/tbl/csv}; echo $i; done;

- Download [this SQL script](http://myfpgablog.blogspot.co.uk/2016/08/tpc-h-queries-on-postgresql.html) which builds the TPC-H database. Modify the paths so they point to the directory containing the .csv files.

- Login to the tpch database as (super)user admin:

$ psql -U admin -W tpch

and call the (modified) SQL script:

tpch=# \i ./tpch-build-db.sql

- Check that this all worked:
tpch=# \d+

This should print a list of relations, 8 of Type table and 6 of Type sequence, all with Owner admin.

- Alter the admin role to remove superuser privileges:

tpch=# ALTER ROLE admin WITH NOSUPERUSER;

Confirm this with:

tpch=# \du


Usage instructions:

Log in:
$ psql tpch
Log out:
tpch=# \q
if stopped (e.g. after a system restart), start PostgreSQL with:
$ brew services start postgresql