There are two primary ways to use PDQ: from the GUI (currently restricted in functionality to ????) and from the command line using a configuration file. This section details the latter.

## File structures
PDQ's executables are run with two types of files: 
  - [parameter files](#parameter-files), which comes as JAVA properties (key=value) files, for controlling the programs behaviour.
  - [input files](#input-files), which typically come in XML and include schemas, query (and optionally plans, data sources metadata)

## Parameter files
Each project comes with its own `pdq-<project>.properties` files, read when the program starts up, and which contains project-specific information. 
The default location of the file is the execution directory, but an alternate location can be pass through command line to *override* the default:

    java /path/to/jar [-c|--config] /path/to/parameter/file

Only one parameter file is read per execution, so it should contain parameters for the project being executed and all other projects that the project depends on. For instance, running the planner project independently, the properties file may include parameters specific to `common`, `cost` and `reasoning`, which `planner` depends on.

To list all parameters available to a given project, use the following command line:

    java /path/to/jar [-h|--help]


Individual parameters may also be overridden from command line directly, from command line. For example,

    java /path/to/jar -c /path/to/parameter/file -Dtimeout=10000

will force the time to be 10 seconds, whichever value was specified in the given parameter file.


## Input files
Actual input to PDQ typically comes in XML files. A `schema` file is *always* required, while a `query` or `plan` file may also be required depending on whether the `planner` or the `runtime` is used, respectively.

### Schema
Schema files have the following structure (brackets denote optional elements/attributes):

    <schema>
        [<sources>...</sources>]
        <relations>...</relations>
        <dependencies>...</dependencies>
    </schema>

Each top-level block is self-explanatory, however note that `<sources>`, which defines where to find the data associated with each relation, is **optional**. Not providing any data sources has the effect of defining the relation purely in-memory, e.g. for data-oblivious planning purpose or to load data dynamically from the program itself.

#### Relations
Each relation is defined as follows:

	<relation name="R" [source="src1"]>
	[	<attribute name="a" type="java.lang.Integer" />
		<attribute name="b" type="java.lang.String" />  ]
	[	<access-method name="mt1" [type="FREE" [cost="10"]] />
		<access-method name="mt2" [type="LIMITED" inputs="1"]  />
		<access-method name="mt3" [type="BOOLEAN"]  />  ]
	</relation>

Typically, the relation has a name, a list of attributes and a list of access methods.

The optional `source` attribute is used to link the relation to an existing one provided in an external data source file (e.g. an RDBMS table or web service). 

The `attribute` list assigns named and typed attributes to the relation. It is *mutually exclusive* with the `source` attribute, i.e. if the relation is obtained from an external source, the `attribute` are already specified there. Currently, type must be specified as canonical java type names.
The `access-method` list details which access methods will be available to the relation.

An `access-method` may have one of three types: FREE, BOOLEAN and LIMITED, denoting respectively whether none, all or a subset of the relation's attributes must be bound to perform an access. In the latter case, the position are required inputs must also be specified.
If the list is empty, the relation will deemed inaccessible. 
Other notable peculiarities of `access-method` configuration include:
  - it is possible to create *multiple access methods* under different names
  - an optional `cost` attribute can provided, its semantics depends on which *cost model* is used
  - in case the `source` attribute is specified, *only the name* of an `access-method` needs to be specified, referring to the access method defined in external sources.

#### Data sources
The `sources` block introducing the `schema` may contain an unbound list of external data sources.
Two types are data sources are currently supported: **RDBMS** (over JDBC) and XML/JSON **web services**.

##### RDBMS
The first kind is defined as follows:

	<source name="src1"
		discoverer="uk.ac.ox.cs.pdq.sql.MySQLSchemaDiscoverer"
		driver="com.mysql.jdbc.Driver"
		url="jdbc:mysql://localhost/" database="tpch_0001" username="root"
		password="root" />

Where the `name` is chosen freely and is meant to refers to the data source in the relation definitions. 

The `discoverer` attributes points to the PDQ's class that will be used to analyse the data source and extract relevant information from it (relations, attributes, indices, constraints, views, etc.) Currently, there are two such discovered implements: `MySQLSchemaDiscoverer` and `PostgresqlSchemaDiscoverer`.

The remaining attributes defined the typically information required for establishing a JDBC connection. Note that the driver **must** be on the classpath.

##### Web services
For web-service-based relations, the configuration is as follows:

	<source name="geonames" file="test/linear/demo/geonames-services.xml"
		discoverer="uk.ac.ox.cs.pdq.services.ServiceReader" />

where `file` is the relative path to some external web services definition.

Web services definition files have their own syntax. A definition, importantly, provides a list of *services*, which are essentially `relations` with their attributes and access-methods defined as above.

When a `schema` refers to a relation defined in a `services` file, it *imports* it by `name`, inheriting the relation's attributes and access method. The attributes list cannot be overridden, thus it does not need to be respecified in the `schema` file. However, the `schema` file can be used to only *expose a subset* of the available access method, possible overriding cost information on the way.

For example, the following relations imports the `city` relation from the `geonames` web services:

	<relation name="cities" source="geonames">
		<!-- As defined in the service description file
		<attribute name="id"  type="java.lang.Integer" />
		<attribute name="name" type="java.lang.String"/>
		<attribute name="country" type="java.lang.Integer"/>
		-->
		<access-method name="getById"/>
		<access-method name="getByCountry"   cost="1000000" />
		<!-- As defined in the service description file
		<access-method type="LIMITED" name="getByName" inputs="2"   cost="1.0" />
		<access-method type="LIMITED" name="getByNameCountry" inputs="2,3"   cost="1.0" />
		 -->
	</relation>
 
The attributes of the relation are actually defined in the external source definition, thus redundant and only left here, commented out for the sake of the explanation.

The service comes with four access methods, however in this example, we only imported two of them by name, leaving the remaining comment out. This mean that PDQ will only "see" those two access methods when running.

Additionally, we added an arbitrarily high cost to the second method, overriding which even cost information was provided by the external source.

##### Schema composition
The ability to specify multiple sources in a single schema file give the ability to *compose* schema with relation from various origins as well as virtual relation. For instance, the following schema definition puts together a relation from a local database, a remote web service and a virtual relation not bound to any source.

	<schema>
		<sources>
			<source name="tpch"
				discoverer="uk.ac.ox.cs.pdq.sql.MySQLSchemaDiscoverer"
				driver="com.mysql.jdbc.Driver"
				url="jdbc:mysql://localhost/" database="tpch_0001" username="root"
				password="root" />
			<source name="geonames" file="test/linear/demo/geonames-services.xml"
				discoverer="uk.ac.ox.cs.pdq.services.ServiceReader" />
		</sources>
		<relations>
			<relation name="customer" source="tpch"/>
			<relation name="city" source="genonames"/>
			<relation name="R" >
				<attribute name="a" type="java.lang.Integer" />
				<attribute name="b" type="java.lang.String" /> 
			</relation>
		</relations>
	</schema>



#### Dependencies
Dependencies (currently purely conjunctive TGDs) are defined as follows:

	<dependency>
		<body>
			<atom name="R">
				<variable name="x" />
				<variable name="y" />
			</atom>
			<atom name="S">
				<variable />
				<constant type="java.lang.Integer" value="1"/>
				<variable name="y" />
			</atom>
		</body>
		<head>
			<atom name="S">
				<variable name="y" />
				<constant type="java.lang.Integer" value="2"/>
				<variable [name="z"]/>
			</atom>
		</head>
	</dependency>

Note that `name` is optional for variables appearing only in the head or the body.



### Query
The syntax for defining queries follows that of dependencies, expect the head, baring a name and no inner formula:

	<query>
		<body>
			<atom name="R">
				<variable name="x" />
				<variable name="y" />
			</atom>
			<atom name="S">
				<variable name="x" />
				<constant type="java.lang.Integer" value="1"/>
				<variable />
			</atom>
		</body>
		<head name="S">
			<variable name="y" />
		</head>
	</query>

### Plan