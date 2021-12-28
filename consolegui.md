![PDQ logo](https://www.cs.ox.ac.uk/projects/pdq/images/pdq-logo.svg)
# Console Gui how to run


## How to start Console Gui **PDQ**?

**Console Gui** Has three ways to start 
1. Console by running pdq-main
2. compiles pdq-gui into jar and run as a exactable 
3. running by IDE ideal way as it comes with build in debugging to make development easier. 

when you run the gui it will create a hidden folder called .pdq which store all it's generated data, when you view the folder it will be divided into it's subfolders such as the schemas, queries, catagory and plans each can be view and altered as you may. when you would like to make permanent changes to this folder you will have to zip the new .pdq into a zip file called defaults.zip and store it in /pdq/gui/main/src/resources/settings/. 

before the application starts is does a check to see if a .pdq folder is present if not it will unzip the defaults.zip and create a new .pdq folder.


