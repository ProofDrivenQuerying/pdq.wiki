## Introduction

This guide explains how to set-up your device in order to have a fully-functional development environment for PDQ.


## Requirements
Building PDQ and passing all tests requires the following products correctly installed and configured on your device:
 - [Java 11 or newer](https://www.java.com)
 - [Apache Maven](https://maven.apache.org)
 - [PostgreSQL](https://www.postgresql.org) needed for full functionality of unit and integration tests

We refer the users to the guides of the manufacturers for the specific instructions.


## Installation

### Download the source code
Using the functionalities provided by GitHub, clone or download the sources of the project from [the master branch](https://github.com/michaelbenedikt/pdq).

For example, from the command line,
```
$ git clone https://github.com/michaelbenedikt/pdq
```
More information at https://help.github.com.

We will refer to the location of this `pdq` directory as `$PDQ_HOME` in the remainder of this guide.

At this point you can test that your Java and Maven are working correctly: from `$PDQ_HOME` run

```
$ mvn compile
```
This will compile all components of PDQ and, if you have Java and Maven installed correctly, you will see information finishing with `BUILD SUCCESSFUL` printed to the console. Not all of the unit tests will pass yet, so we will move on to configuring the databases. 

### Set-up the tools

You can use your favourite IDE and your preferred Git client.

[Here](https://github.com/michaelbenedikt/pdq/wiki/Roles-of-Maven,-Eclipse-and-Git-in-PDQ) we report some basic information about Maven, Eclipse and Git.

[Here](https://github.com/michaelbenedikt/pdq/wiki/Integrating-Maven,-Eclipse-and-Git(hub)) we report a specific step-by-step guide on how to setup Eclipse.

And [here](https://github.com/michaelbenedikt/pdq/wiki/Resolving-conficts-after-git-merge-with-Eclipse) we report some troubleshooting information for Eclipse.

[[we should check all these page to be sure they are still useful]]

### Set-up the Database(s)

Two databases are relevant to PDQ.

The first one is the `pdq` database that can be used to store the results of PDQ's reasoning process.
PDQ can store these results either in in-memory or using the external DBMS postgres. When reasoning with
large amounts of data you will probably want to use the external DBMS. If you use PDQ only for planning it probably suffices to use the in-memory DBMS.
Note that whether or not the in-memory database is used or not is controlled by a parameter, `useInternalDatabaseManager` which defaults to true (i.e. use the in-memory by default).
See
https://github.com/michaelbenedikt/pdq/wiki/Parameter-files .


The external DBMS can be created following these instructions in a shell (Win32 console, Terminal (macOS), Linux console, ...):
 1. Set (the specific command depends on the OS used) the variable `PGDATA` to the path where to store the data (for instance `pdq`)
 1. Run `initdb -U postgres -A trust` to initialize the DB
 1. Run `pg_ctl -l logfile start` to start the a PostgreSQL server (if it is not already running)
 1. Run `createdb -U postgres pdq`

This was the easy one 😉 


The second one is the `tpch` database, which is only a test database used in some of the PDQ regression tests.
  
It can be created following these instructions (after the ones of the `pdq` database) in a shell (Win32 console, Terminal (macOS), Linux console, ...):
 1. Run `createuser -U postgres --pwprompt --superuser admin` to create a new user (or "role") named `admin` with "superuser" privileges (and type `admin` as password)
 1. Extract the files provided by Gabor [[we should upload them somewhere, for instance in a "dependencies" release]]
 1. Change all the paths in `tpch-build-db.sql` specifying the full path of the `tpch` folder extracted in the previous point
 1. Run `psql -U admin -W tpch` to connect to the `tpch` DB
 1. Run `\i tpch/sql/tpch-build-db.sql` (with `tphc` being the path of the `tpch` folder extracted before), to populate the DB
 1. Run `\d+` to check if the previous point worked as expected.  
This should print a list of relations with 14 rows, 8 of _Type_ `table` and 6 of _Type_ `sequence`, all with `admin` as _Owner_. It should be similar to the following one:

| Schema |          Name          |   Type   | Owner |    Size    | Description |
|--------|------------------------|----------|-------|------------|-------------|
| public | customer               | table    | admin | 29 MB      |             |
| public | customer_c_custkey_seq | sequence | admin | 8192 bytes |             |
| public | lineitem               | table    | admin | 950 MB     |             |
| public | nation                 | table    | admin | 8192 bytes |             |
| public | nation_n_nationkey_seq | sequence | admin | 8192 bytes |             |
| public | orders                 | table    | admin | 216 MB     |             |
| public | orders_o_orderkey_seq  | sequence | admin | 8192 bytes |             |
| public | part                   | table    | admin | 32 MB      |             |
| public | part_p_partkey_seq     | sequence | admin | 8192 bytes |             |
| public | partsupp               | table    | admin | 143 MB     |             |
| public | region                 | table    | admin | 8192 bytes |             |
| public | region_r_regionkey_seq | sequence | admin | 8192 bytes |             |
| public | supplier               | table    | admin | 1848 kB    |             |
| public | supplier_s_suppkey_seq | sequence | admin | 8192 bytes |             |

 7. Run `ALTER ROLE admin WITH NOSUPERUSER;` to remove "superuser" privileges of the `admin` role
 1. Run `\du` to confirm
 1. Run `\q` to logout


### Usage

To install the project, run

```
mvn install
```

If there are problems because some tests fail, run

```
mvn install -DskipTests
```

To execute the Test Suite, run

```
mvn test
```

Or, to run the tests of individual sub-projects, run

```
mvn test -f [sub-project-name]
```

where `[sub-project-name]` is one of {`common`, `reasoning`, `cost`, `planner`, `runtime`, `datasources`}

#### Manual installation (without Maven)
External dependencies are managed by Maven automatically.

If you wish to build the projects outside Maven, make sure the following are on the CLASSPATH:

| sub-project | Internal dependencies | External dependencies |
|:--|--|--|
| `common` | | `junit-4.11`, `log4j2-1.2`, `guava-16`, `commons-lang3-3.3.1`, `commons-collections4-4.0`, `jgrapht-0.8.3`, `commons-io-2.4` |
| `cost` | `common` | |
| `datasources` | `common` | _MySQL_, _PostgreSQL_, `org.apache.jcs`, `javax.ws.rs`, `com.fasterxml.jackson.core`, `com.fasterxml.jackson.jaxrs`, `com.fasterxml.jackson.dataformat`, `org.glassfish.jersey.core`, `org.glassfish.jersey.core`|
| `planner` | `common` | `derby-10.10`, `mysql-connector-5.1.30` |
| `runtime` | `common` | `jcommander-1.35` |
| `reasoning` | `common` | `derby-10.10.1.1`, `mysql-connector-5.1.30` |
| `regression` | `runtime`, `planner` | `jcommander-1.35` |


## Rules

 1. `master` is the official, most stable version. No one works directly on it.
 1. Do not put multiple problems in one issue. If a topic begins to diverge, form a new issue.


## Reference

 - **Java** https://www.java.com
 - **Apache Maven** https://maven.apache.org
 - **PostgreSQL** https://www.postgresql.org
 - **Master branch of PDQ** https://github.com/michaelbenedikt/pdq
 - **GitHub Help** https://help.github.com
 - **Roles of Maven, Eclipse and Git in PDQ** https://github.com/michaelbenedikt/pdq/wiki/Roles-of-Maven,-Eclipse-and-Git-in-PDQ
 - **Integrating Maven, Eclipse and Git(hub)** https://github.com/michaelbenedikt/pdq/wiki/Integrating-Maven,-Eclipse-and-Git(hub)
 - **Resolving conflicts after git merge with Eclipse** https://github.com/michaelbenedikt/pdq/wiki/Resolving-conficts-after-git-merge-with-Eclipse 
