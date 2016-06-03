This article explains how to setup PDQ to work with Logicblox (LB).

Interactions between the system take place through the Protobuffers (PB) middleware.
To communicate, both systems need to formulate messages using some PB-template, send them through the middleware, wait for a response and un wrap the reply using the appropriate PB-template.

The communication part, from the (un)marshalling between message and objects, to the compression of messages themselves, is handled by the vendor (PB libraries). These are publicly available and declared in the POMs as 

    <dependency>
        <groupId>com.google.protobuf</groupId>
        <artifactId>protobuf-java</artifactId>
        <version>2.5.0</version>
    </dependency>

Templates are defined by the client (LB) in dedicated files. When compiling these templates, stubs are produced in C++, Java, etc., which can then be used by any developer to form, send and receive messages.

The LB built mechanism typically produces 5 files that need to be defined as dependencies, if one want to interact with LB:
 - `lb-common.jar`
 - `lb-common-protocol.jar`
 - `lb-compiler.jar`
 - `lb-compiler-protocol.jar`
 - `lb-connectblox.jar`

Since the JAR files are proprietary and not available in the open, as other MAVEN libraries used in PDQ, one must manually make MAVEN of those JARs.

Under `$HOME/.m2/repository/logicblox/`, you must have five folders with the same names as above (excluding the .jar extension). Under each of them, a version folder (e.g. 4.1.8), and inside each version folder, a JAR of the form: 	`lb-common-4.1.8.jar`.

If everything is in other, the dependency can be declared in the appropriate POM (e.g. `pdq-server/pom.xml`) as follows:

        <dependency>
            <groupId>logicblox</groupId>
            <artifactId>lb-common</artifactId>
            <version>4.1.8</version>
        </dependency>
        <dependency>
            <groupId>logicblox</groupId>
            <artifactId>lb-common-protocol</artifactId>
            <version>4.1.8</version>
        </dependency>
        <dependency>
            <groupId>logicblox</groupId>
            <artifactId>lb-compiler</artifactId>
            <version>4.1.8</version>
        </dependency>
        <dependency>
            <groupId>logicblox</groupId>
            <artifactId>lb-compiler-protocol</artifactId>
            <version>4.1.8</version>
        </dependency>
        <dependency>
            <groupId>logicblox</groupId>
            <artifactId>lb-connectblox</artifactId>
            <version>4.1.8</version>
        </dependency>

If the templates change, new JARs will be available from LB, and one must ensure these are added to one's local maven repository for MAVEN to find them.

To do so, create a new version folder for each of them alongside 4.1.8, say "4.2.0" or whatever version LB is at now. Then put each of the jar into the proper folder after including the version number in the JAR.

Example:

    mkdir -P $HOME/.m2/repository/logicblox/lb-common/4.2.0/
    mv /path/to/lb/jar/builds/lb-common.jar $HOME/.m2/repository/logicblox/lb-common/4.2.0/lb-common-4.2.0.jar

The final step is to adjust the pom.xml in PDQ’s server library, but setting the version for each of these LB dependencies to the new version number.

        <dependency>
            <groupId>logicblox</groupId>
            <artifactId>lb-common</artifactId>
            <version>4.2.0</version>
        </dependency>
        <dependency>
            <groupId>logicblox</groupId>
            <artifactId>lb-common-protocol</artifactId>
            <version>4.2.0</version>
        </dependency>
        <dependency>
            <groupId>logicblox</groupId>
            <artifactId>lb-compiler</artifactId>
            <version>4.2.0</version>
        </dependency>
        <dependency>
            <groupId>logicblox</groupId>
            <artifactId>lb-compiler-protocol</artifactId>
            <version>4.2.0</version>
        </dependency>
        <dependency>
            <groupId>logicblox</groupId>
            <artifactId>lb-connectblox</artifactId>
            <version>4.2.0</version>
        </dependency>
