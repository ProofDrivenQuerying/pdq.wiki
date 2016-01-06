# Versioning 
Up until now, we have been using [Semantic Versioning](http://semver.org/), for versioning the code.

In addition to the 3-level version number, we append a flag at the end to denote which type of build is been done. The flag may be among:
 * SNAPSHOT: default flag used for daily builds, still under active development
 * ALPHA:    not stable, experimental, should not be used for production
 * BETA:     not stable, use for production at your own risk
 * none:     stable

All that information is stored in each individual POM (pom.xml) file at the root of a project.
POM files can be created by hand, command line or wizards in Eclipse (they are simple XML file describing a project).


Beside publishing stuff to the public, Maven uses group, artifact and versions, to organize dependencies locally.
Maven stores all versions of libraries it needs in a single local repository, for *all maven projects* on your machine.

When building with Maven, the JARs built have following name pattern:

	pdq-<subproject>-<version-number>-<flag>.jar
	pdq-<subproject>-<version-number>-<flag>-jar-with-dependencies.jar

Either JARs can be used to run the corresponding library, but the second one, contains all dependencies as part of the JAR. This allows one to run without having to manually adjust the CLASSPATH to pointed to each individual dependency.

Version numbers are typically upgraded after a merge of in to staging or master.
When such an upgrade occurs, the corresponding branch should be *tagged* with the proper version number.

# Maven ID management
In addition to version, Maven needs certain identifiers to *name* projects and sub-projects:
* Group Id: is an ID that allows gathering components under a single umbrella. You can think of is as a namespace. The one we use in PDQ is `uk.ac.ox.cs.pdq`
* Artifact Id: is an ID for individual component, typically projects and sub-projects. In our case, the top level pdq project has Artifact Id `pdq`, and each individual sub-project `pdq-<sub-project-name>`

These actually never need to be changed, but they  are important as they are used by Maven for (internal) dependency management. They will also be used as global identifier, if we want to have PDQ available on some public repository one day.


