This guide explains the format of the input files of **PDQ**.

## File structures

PDQ's executables are run with two types of files: 
  - [parameter files](#parameter-files), which comes as _Java properties_ (`key=value`) files, for controlling the program's behaviour.
  - [input files](#input-files), which typically come in _XML_ . There are different input files for describing **schemas**, **queries**, **plans**, and **data source metadata** .

## Parameter files
Each project comes with its own `pdq-<project>.properties` files, read when the program starts up, and which contains project-specific information. 
The default location of the file is the execution directory, but an alternate location can be passed through command line to *override* the default (see [here](https://github.com/michaelbenedikt/pdq/wiki/Download-and-Start-PDQ#running-via-command-line) for more details).

Only one parameter file is read per execution, so it should contain parameters for the project being executed and all other projects that the project depends on. For instance, running the planner project independently, the properties file may include parameters specific to `common`, `cost` and `reasoning`, which `planner` depends on.

Individual parameters may also be overridden from command line directly using the option `-D`. For example,
```
java -jar PDQ_v.X.X.X_full.jar <MODULE> -c /path/to/parameter/file -Dtimeout=10000
```
will force the timeout to be 10 seconds, whichever value was specified in the given parameter file.

### Parameters values

Parameters are specific for each sub-project, in the following we provide the details for each of them.

#### Common

|           Parameter          | Description                                                                       | Default value |
|:----------------------------:|-----------------------------------------------------------------------------------|:-------------:|
| `seed`                       | Randomizer seed shared by all randomizer across the PDQ libraries                 | `0`             |
| `timeout`                    | Time limit (in ms)                                                                | `∞`             |
|                              |                                                                                   |               |
| `databaseDriver`             | Canonical name of the driver class for the internal database used by the reasoner |               |
| `connectionUrl`              | Connection URL for the internal database used by the reasoner                     |               |
| `databaseName`               | Name of the internal database used by the reasoner                                |               |
| `databaseUser`               | Username for the internal database used by the reasoner                           |               |
| `databasePassword`           | Password for the internal database used by the reasoner                           |               |
| `numberOfThreads`            | The number of threads and connections to access the database                      | `10`            |
| `useInternalDatabaseManager` | True in case the internal database manager should be used                         | `true`          |
| `factsAreUnique`             | The database should have a constraint for making every fact unique                | `false`         |


#### Cost

|          Parameter          | Description                                                                                                                                                                                                               | Default value |
|:---------------------------:|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------:|
| `blackBoxConnectionUrl`     | Connection URL for the database used by the BLACKBOX_DB cost estimator<br /> (required if the `cost_type=BLACKBOX_DB`)                                                                                                    |               |
| `blackBoxDatabaseName`      | Name of the database used by the BLACKBOX_DB cost estimator<br /> (required if the `cost_type=BLACKBOX_DB`)                                                                                                               |               |
| `blackBoxDatabaseDriver`    | Driver for the database used by the BLACKBOX_DB cost estimator<br /> (required if the `cost_type=BLACKBOX_DB`)                                                                                                            |               |
| `blackBoxDatabaseUser`      | Username for the database used by the BLACKBOX_DB cost estimator<br /> (required if the `cost_type=BLACKBOX_DB`)                                                                                                          |               |
| `blackBoxDatabasePassword`  | Password for the database used by the BLACKBOX_DB cost estimator<br /> (required if the `cost_type=BLACKBOX_DB`)                                                                                                          |               |
| `costType`                  | Type of cost estimation to use. This has an influence on the requirements of other planner parameters<br /> (if such requirements are violated, a `PlannerException` will be thrown upon initialization of the `Planner`) | `TEXTBOOK`      |
| `cardinalityEstimationType` | Type of cardinality estimation to use                                                                                                                                                                                     | `NAIVE`         |
| `catalog`                   | File which stores the database metadata                                                                                                                                                                                   |               |

The `costType` can be one of:

|          Parameter          | Description |
|:---------------------------:|-------------|
| `FIXED_COST_PER_ACCESS` | Estimates the cost as the sum of the cost of all accesses in a plan, where access cost are provided externally |
| `COUNT_NUMBER_OF_ACCESSED_RELATIONS` | Estimates the cost as the sum of all accesses in a plan |
| `TEXTBOOK` | Estimates the cost through some externally defined cost function.<br/>Currently, this defaults to the white box cost functions relying on textbox cost estimation techniques |
| `BLACKBOX_DB` | Estimates the cost by translating the query to SQL and asking its cost to a database |
| `INVERSE_LENGTH` | Experimental: estimates the cost as the number of atoms in a plan |
| `NUMBER_OF_OUTPUT_TUPLES_PER_ACCESS` | Estimates the cost as the sum of the estimated result size per invocation associated to each access method used in a plan |

The `cardinalityEstimationType` can be one of:

|          Parameter          | Description |
|:---------------------------:|-------------|
| `NAIVE` | Naive cardinality estimation, based on external defined constant join/selectivity reduction factors |


#### Datasources

[[I believe we should put the DB options, but they are in the `common` package]]

#### Planner 

|      Parameter        | Description      | Default value |
|:---------------------:|------------------|:-------------:|
| `maxIterations` | The maximum number of iterations to perform in planning.<br />(this may have different semantic depending of which planning algorithm is used) | `Integer.MAX_VALUE` |
| `plannerType` | Type of planning algorithm to use |  |
| `queryMatchInterval` | Number of exploration interval to wait for between query match checks.<br /> (use in linear planning algorithms only) |  |
| `postPruningType` | Type of post-pruning. This is only used in optimizer linear planning |  |
| `chaseInterval` | Number of intervals between which to run the chase |  |
| `maxDepth` | Maximum depth of the exploration.<br />(this may have different semantic depending of which planning algorithm is used) |  |
| `exceptionOnLimit` | If true, a `LimitReachedException` is thrown during planning if a limit (e.g. time or max no. interactions) is reached.<br />Otherwise, the event is logged and the planning completes gracefully |  |
| `validatorType` | Type of validator to use. Only required in conjunction with DAG planning algorithms | `DEFAULT` |
| `filterType` | Type of filter to use. Only required in conjunction with DAG planning algorithms |  |
| `dominanceType` | Type of dominance checks to use. Only required in conjunction with DAG planning algorithms | `STRICT_OPEN` |
| `successDominanceType` | Type of success dominance checks to use. Only required in conjunction with DAG planning algorithms | `OPEN` |
| `followUpHandling` | Specifies how follow-up joins should be handled.<br />(only applies to DAG planning algorithms) | `MINIMAL` |
| `iterativeExecutorType` | Type of iterative executor to use (only applies to DAG planning algorithms) | `MULTITHREADED` |
| `dagThreads` | Number of threads to use in the first phase of a parallel DAG planning algorithm | `50` |
| `depthThreshold` | Threshold for the DEPTH_THROTTLING validator | `2` |
| `useInternalDatabase` | If true, we will use an Internal database manager instead of the external one. | `true` |
| `dagThreadTimeout` | DAG thread timeout value. should be smaller then the main reasoning timeout | `120000` |

The `plannerType` can be one of:

|          Parameter          | Description |
|:---------------------------:|-------------|
| `LINEAR_GENERIC` | Generic (exhaustive) linear planning algorithm |
| `LINEAR_OPTIMIZED` | Optimized linear planning algorithm |
| `LINEAR_KCHASE` | Linear planning algorithm relying on KTERMINATION_CHASE reasoning type |
| `DAG_GENERIC` | Generic (exhaustive) DAG planning algorithm |
| `DAG_OPTIMIZED` | DAG DP planning algorithm, relying on parallelism |

The `postPruningType` can be one of:

|          Parameter          | Description |
|:---------------------------:|-------------|
| `REMOVE_ACCESSES` | Removes redundant accesses |

The `validatorType` can be one of:

|          Parameter          | Description |
|:---------------------------:|-------------|
| `DEFAULT_VALIDATOR` | requires the left and right configurations to be non-trivial:<br />an ordered pair of configurations (left, right) is non-trivial if the output facts of the right configuration are not included in the output facts of left configuration and vice versa. |
| `APPLYRULE_VALIDATOR` | Requires the input pair of configurations to be non trivial and at least one of the input configurations to be an ApplyRule. |
| `DEPTH_VALIDATOR` | Requires the input pair of configurations to be non trivial and their combined depth to be <= the depth threshold. |
| `RIGHT_DEPTH_VALIDATOR` | Requires the input pair of configurations to be non trivial and the right's depth to be <= the depth threshold |
| `LINEAR_VALIDATOR` | Requires the input pair of configurations to be non trivial and their composition to be a closed left-deep configuration |

The `filterType` can be one of:

|          Parameter          | Description |
|:---------------------------:|-------------|
| `FACT_DOMINATED_FILTER` | Removes the fact dominated configurations after each exploration step |
| `NUMERICALLY_DOMINATED_FILTER` | Removes the numerically fact dominated configurations after each exploration step |

The `dominanceType` can be one of:

|          Parameter          | Description |
|:---------------------------:|-------------|
| `CLOSED` | Closed dominance. Given two closed configurations, one dominate the other if its facts are contained in the facts of the other, up to homomorphism |
| `OPEN` | Open dominance. Given two possible open configurations, one dominate the other if  |

The `successDominanceType` can be one of:

|          Parameter          | Description |
|:---------------------------:|-------------|
| `CLOSED` | Closed dominance on successful configurations |
| `OPEN` | Open dominance on successful configurations |

The `followUpHandling` can be one of:

|          Parameter          | Description |
|:---------------------------:|-------------|
| `MINIMAL` | Minimal follow-up join.<br />Upon initializing of a DAG plan search every follow-up join gives rise to an independant ApplyRule |
| `MAXIMAL` | Maximal follow-up join.<br />Upon initializing of a DAG plan search all follow-up joins gives rise to a single/common ApplyRule |

The `iterativeExecutorType` can be one of:

|          Parameter          | Description |
|:---------------------------:|-------------|
| `MULTITHREADED` | Multi-threaded executor for runningDAG planning rounds in parallel |


#### Reasoning 

|      Parameter        | Description      | Default value |
|:---------------------:|------------------|:-------------:|
| `databaseDriver` | Canonical name of the driver class for the internal database used by the reasoner |  |
| `connectionUrl` | Connection URL for the internal database used by the reasoner |  |
| `databaseName` | Name of the internal database used by the reasoner |  |
| `databaseUser` | Username for the internal database used by the reasoner |  |
| `databasePassword` | Password for the internal database used by the reasoner |  |
| `reasoningType` | Type of reasoning to use | `RESTRICTED_CHASE`  |
| `terminationK` | Number of rounds of rule firings to perform, in a single application of the chase<br />(only applies to `KTERMINATION_CHASE` reasoning type) | `Integer.MAX_VALUE` |

The `reasoningType` can be one of:

|          Parameter          | Description |
|:---------------------------:|-------------|
| `RESTRICTED_CHASE` | Restricted chase algorithm. Fires only dependencies that are not already satisfied. |
| `KTERMINATION_CHASE` | Restricted chase, where the number of rule firing rounds is bounded by a constant `K` |
| `PARALLEL_EGD_CHASE` | Runs the parallel EGD chase algorithm |

#### Regression 

|      Parameter        | Description      | Default value |
|:---------------------:|------------------|:-------------:|
| `expectedCardinality` | The expected cardinality of a plan execution result.<br />This can be used for instance when there is way to execute the input query to obtain the ground truth. | `-1` |
| `skipRuntime` | If true, skip the runtime test.<br />This can be used for case for actually testing runtime can be costly (e.g. web services). | `false` |

#### Runtime 

|      Parameter        | Description      | Default value |
|:---------------------:|------------------|:-------------:|
| `tuplesLimit` | The maximum number of output tuples | |
| `accessDirectory` | Relative or absolute location of the access directory | |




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

The remaining attributes defined the typically information required for establishing a JDBC connection. Note that the driver **must** be on the _classpath_.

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

An `access-method` may have one of three types: `FREE`, `BOOLEAN` and `LIMITED`, denoting respectively whether none, all or a subset of the relation's attributes must be bound to perform an access. In the latter case, the position are required inputs must also be specified.
If the list is empty, the relation will deemed inaccessible. 
Other notable peculiarities of `access-method` configuration include:
  - it is possible to create *multiple access methods* under different names
  - an optional `cost` attribute can provided, its semantics depends on which *cost model* is used
  - in case the `source` attribute is specified, *only the name* of an `access-method` needs to be specified, referring to the access method defined in external sources.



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
**[Michael: I don't understand what it means when a variable in the body has no name]**



### Query
The syntax for defining queries follows that of dependencies, except the head will just consist of a name and a sequence of variables:
**[Michael: what is the unnamed variable element in the second atom below?]**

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