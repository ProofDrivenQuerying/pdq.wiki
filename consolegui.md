![PDQ logo](https://www.cs.ox.ac.uk/projects/pdq/images/pdq-logo.svg)
# Console Gui how to run


## How to run the console (non-Web) Gui **PDQ**?

**Console Gui** Has three ways to start 
1. from the command line pdq-main
2. compile pdq-gui into a jar and run as a executable 
3. run via your favorite IDE

When you run the gui it will create a hidden folder called .pdq which stores all it's generated data. When you view the folder it will be divided into it's subfolders such as the schemas, queries, catalog, and plans. Each can be inspected and altered as like. If you would like to make permanent changes to this folder you will have to zip the new .pdq into a zip file called defaults.zip and store it in /pdq/gui/main/src/resources/settings/. 

Before the application starts is does a check to see if a .pdq folder is present if not it will unzip the defaults.zip and create a new .pdq folder.


