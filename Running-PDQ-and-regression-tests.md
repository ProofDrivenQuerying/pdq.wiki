# Running PDQ
 Same as running a regression test. In a new folder create schema and query xml files, add case.properties and run this folder as a regression test.

# Regression tests
To run regression tests you need to execute the PDQ.java in the regression project as an application. The command line parameters should be:

 >  PDQ -m [mode] -i [folder]

Folder: either a folder with a schema.xml and query.xml file in it, or a root directory containing many of such sub folders.

Available modes:
 - planner: creates the expected plan xml file. If it is already exists compares the result with it.
 - runtime: executes the expected plan xml file.
 - full: first two in sequence.

