Git, Maven, Eclipse are serving completely orthogonal purposes in PDQ, and none of them are actually necessary/essential to PDQ. Integrating them should make our life easier, i.e. one can use all the functionalities provided by both Maven and Git, seemlessly within Eclipse and in command-line. 

## Eclipse 
Eclipse is an IDE, in other words an advanced text editor. In addition to syntax colouring, it integrates various development tools, such as Git, Maven, but also refactoring and a plethora of plugins.
Note that *nothing* in PDQ depends on Eclipse. You can perfectly code in your favourite text editor.

## Git
Git is for tracking changes in the sources, with a different philosophy than _SVN_ which we used so far.
I am not going to detail, but again there is *nothing* in PDQ depending on Git: one can download the file once (e.g. as a ZIP file from GitHub) and built without ever installing or using Git.

## Maven
Maven is an assembly tool, which we originally started to use mainly for dependency management but, provided you are not afraid of managing dependencies yourself, you can perfectly build and run the projects without Maven.
In fact, that is what Eclipse does constantly when you develop. As you type code and save your class, compilation occurs with Maven taking a part of it.

As mentioned about we use it in PDQ to manage all dependencies (required JAR libraries). 
This means that there is *no library* stored in git nor in individual PDQ sub-projects for that matter.
If you see one, post an issue about it: it should not be there.

### How does Maven work (in PDQ):

1. Each sub-project has a `pom.xml` file at its root, we contain various information about that sub-project, some ids, version number, dependencies (internal and external), and build instructions (what to build, how and where). If you are familiar with Ant, think of it as the `build.xml`.
1. In addition, there is a `pom.xml` file at the root of the tree hierarchy, under `pdq/`, which instructs that all these sub-projects form a single entity: PDQ. When you run `mvn install` on the top `pom.xml`, it will simply run `mvn install` on all `pom.xml` of the sub-projects, in the correct order.
1. When you run `mvn install` on a sub-project, it does the following:

    1. It looks at the dependencies listed in the pom. These are simply listed as IDs, e.g. the Guava library shows as:
 	```
 	<groupId>com.google.guava</groupId>
 	<artifactId>guava</artifactId>
 	<version>16.0.1</version>
 	```
	Maven checks in its local repository (a directory under `~/.m2/`) if the corresponding JAR is present.
	If not, it will download it from a remote server, and store it locally there.
 	On subsequent builds, it will never download guava again, unless for instance, you decide to use a newer version.

    2. Once all the dependencies are available locally, the sources are compiled, the unit tests are run, and a JAR is put under the project's `target/` directory with the version specified in the pom. When you went to have a newer version of PDQ, you update the pom, and JARs will be built under a new name, in the `target/`.
    2. There are other things Maven does, but I think this is enough for lesson 1 😉

## PDQ server and Logicblox dependency [[is this still relevant?]]
How deal with the pdq-server compilation, and the logicblox dependencies:
* Logicblox is making a proprietary software, and does not publish their JARs for anyone to use
* Logicblox does not use Maven, so there is no remote repository from where to download the LB libraries (see the guava example above)

As a result, for the pdq-server, which depends on logicblox libraries, to build, one has to put those file there:
```
	mv logicblox/ ~/.m2/repository/
```