As it is explaind [here] (https://github.com/michaelbenedikt/pdq/wiki/Maven-in-PDQ,-and-its-relation-to-Eclipse-and-Git) Eclipse, Maven and Github are not necessary for coding/building/running in the PDQ project.

But if integrating them will make your life easier, here is how. By integration we mean to have the following flexibilites:

1)Have the project as a maven project in eclipse, but to be able to rightclick-> commit, push, diff, update, etc on github.

2) Switch to "Git Repository Exploring" view in Eclipse (eGit plugin) and switch branches of your github project. Go back to my "Java" perspective and have the structure of the code/files changed to reflect the new working branch.

You can find a way to do something like this here:
http://stackoverflow.com/questions/4869815/importing-a-maven-project-into-eclipse-from-git

If you get an error installing the m2e-git connector, a possible way to correct it is here:
http://stackoverflow.com/questions/20439376/maven-m2e-egit-install-failure-under-kepler


To do number (2) above, after you switch to the JAVA view, you will have to refresh, clean, and build and your entire workspace.
