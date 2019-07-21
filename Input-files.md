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
Description of inputs to PDQ  typically come in XML files, although in some cases an alternate
text format is supported.

 A `schema` file is *always* required for each PDQ subproject, while other files such as `query` or `plan` 
 may also be required depending on the particular component. For example,  `planner` expects a query and a schema, outputting a plan, while `runtime` expects a plan and a schema, outputting data.

### Schema
Schema files have the following structure;

    <schema>
        <relations>...</relations>
        <dependencies>...</dependencies>
    </schema>

<relations> contain a sequence of elements that are either <relation> or <view> content.

#### Relations 
The \<relations\> element contains a list of \<relation\> and \<view\> elements. 

A \<relation\> element contains a list of \<attribute\> elements, each listing an attribute name and type.
The ordering of the attributes associates each attribute with a **position**, with the first
attribute in the list associated with position 0.
A \<relation\> can also contain a list of **access method** elements, with each element having a name and
optionally a string telling the input positions.


Consider the following example schema;

> <schema>
    <relations>
          <relation name="R">
            <attribute name="a" type="java.lang.Integer"/>
            <attribute name="b" type="java.lang.Integer"/>
            <attribute name="c" type="java.lang.Integer"/>
            <access-method name="m1"/>
          </relation>
        <relation name="S">
            <attribute name="b" type="java.lang.Integer"/>
            <attribute name="c" type="java.lang.Integer"/>
            <access-method name="m2" inputs="0"/>
        </relation>
    </relations>
    <dependencies/>
</schema>

It declares two relations, R with attributes a, b, and c, and S with attributes b and c.
S has an access method m2 that takes as input position 0, which corresponds to attribute b.
Informally, we can do use m2 to do a lookup on attribute S with a value for attribute b.
Relation R has an access method m1 that requires no input -- thus invoking m1 will return the entire
content of relation R.
Note that these access method descriptions in the schema file are **abstract**, in that they do not tell
how the lookup is implemented. For planning purposes, the abstract description is all that is needed.
For runtime purposes, we will require an additional data source description file that describes the 'concrete implementation' of each access method.


A \<view\> element is structured identically with a \<relation\>. The only difference between a view element
and a relation is that a view element will have associated **view definition dependencies** in
the \<dependencies\> list.








#### Dependencies
Dependencies describe integrity constraints on the relations. 
PDQ currently supports **Equality-Generating Dependencies (EGDs)** and
**Tuple-generating Dependencies (TGDs)**.

A TGD is a logical sentence of the form
∀x1 ... xm [ A1(...) ∧ ... Aj(...) ➞ ∃ y1 ... yn (B1(...) ∧ ... Bj(...)]
where each Ai and Bi is an **atom** (e.g. R(x1, x2, `joe') ).
An example of a TGD is a referential constraint, saying that every entry in one relation
matches a relation in another relation. For example if we have an Employee relation storing
ids of employees and a WorksIn relation storing which employees work in which department, then

∀ e n  [ Employee(e)  ➞ ∃ d WorksIn(e,d)] 

is a TGD stating that every employee works in some department.
The conjunction of atoms on the left side is called the **body** of the TGD, while the conjunction
of atoms on the right hand side are called the **head** of the TGD.

An EGD is a logical sentence of the form
∀x1 ... xm [ A1(...) ∧ ... Aj(...) ➞ xi=xj
where each Ai and Bi is an atom (e.g. R(x1, x2, `joe') ).
An example of an EGD is a key constraint. For example, if we have an integrity constraint
that every employee can only work in
one department, we could express it as an EGD:

∀e d [WorksIn(e, d) ∧ WorksIn(e, d') ➞ d=d']

TGDs and EGDs are captured in XML in a straightforward way: we just list the body
and the head, since the quantifiers and connectives can be inferred from these.
For example, the TGD ∀ e n  [ Employee(e)  ➞ ∃ d WorksIn(e,d)] would be captured as:

<dependency>
		<body>
			<atom name="Employee">
				<variable name="e" />
			</atom>
		</body>
		<head>
			<atom name="WorksIn">
				<variable name="e" />
				<variable name="d" />
			</atom>
		</head>
	</dependency>

As a convenience, we allow the name attribute to be omitted from a variable.
This means that the variable is distinct from all other variables in the dependency.
For example:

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
				<variable />
			</atom>
		</head>
	</dependency>

expresses the TGD:

∀x y [R(x, y) ∧ S(z,1, y) ➞ ∃ z S(y, 2, z)]


Every \<view\> element declared in the \<relations\> content of the schema should have two dependencies
corresponding to the view definition. For example, suppose the \<relations\> element contains:

> 
          <view name="ProjectR">
            <attribute name="a" type="java.lang.Integer"/>
            <attribute name="b" type="java.lang.Integer"/> 
          <view>
       
and suppose we intend for ProjectR to be a view representing the projection of relation R on attributes a and b.
Then we should have dependencies

         <dependency> 
		<body>
		<atom name="R">
				<variable name="a" />
				<variable name="b" />
                                <variable name="c" />
			</atom>
		</body>
		<head>
			<atom name="ProjectR">
				<variable name="a" />
 				<variable name="b" />
 			</atom>
		</head>
 	     </dependency>
         <dependency>
		<body>
 			<atom name="ProjectR">
				<variable name="a" />
				<variable name="b" />
 			</atom>
		</body>
 		<head>
			<atom name="R">
				<variable name="a" />
 				<variable name="b" />
                                <variable name="c" />
			</atom>
		</head>
 	    </dependency> 


### Queries

PDQ supports user queries that are Conjunctive Queries (CQs): logical expressions of the form

{ x1... xj | ∃ y1 ... yk A1(....) ∧ ..... ∧ Am(....) }

For example, the query asking for all employees who worked in the same department as employee with id number 22 would
be written as a CQ 

{ e  | ∃ d WorkedIn(22, d) ∧ WorkedIn(e,d) }

PDQ's XML syntax for defining queries follows that of dependencies, except the head will just consist of a name for
the query and a sequence of variables.
The example above would be written in XML as:

	<query>
		<body>
			<atom name="WorkedIn">
                                <constant type="java.lang.Integer" value="22"/>
				<variable name="d" />
			</atom>
			<atom name="WorkedIn">
				<variable name="e" />
				<variable name="d" />
			</atom>
		</body>
		<head name="Q">
			<variable name="e" />
		</head>
	</query>

### Plans

The PDQ planner module outputs a plan annotated with an expected cost. The PDQ runtime module will
take as input a plan and execute it, assuming that every abstract access method in the plan has a
corresponding implementation. The plans are written in a variation of relational algebra, built up 
from basic accesses that use one of the access methods via renamings, joins, and projections.
The relational algebra terms are encoded in XML in a straightforward way.
For example, here is a plan annotated with a cost of 10. The plan does an access to a relation Udirectory
using an access method that requires no input. The output of the access is a set of rows in Udirectory, which
are renamed to be c0 and c2. This output is used to make an access to relation Profinfo, using an access method that requires a value for position 0 of Profinfo.


```\<?xml version="1.0" encoding="UTF-8" standalone="yes"?\>
    <RelationalTermWithCost type="DependentJoinTerm">
      <RelationalTerm type="RenameTerm">
          <renamings name="c0" type="java.lang.String"/>
          <renamings name="c2" type="java.lang.String"/>
          <RelationalTerm type="AccessTerm">
            <accessMethod name="m3"/>
            <relation name="Udirectory">
                <attribute name="employeeid" type="java.lang.String"/>
                <attribute name="lastname" type="java.lang.String"/>
                <access-method name="m3"/>
            </relation>
        </RelationalTerm>
    </RelationalTerm>
    <RelationalTerm type="RenameTerm">
        <renamings name="c0" type="java.lang.String"/>
        <renamings name="c1" type="java.lang.String"/>
        <renamings name="c2" type="java.lang.String"/>
        <RelationalTerm type="AccessTerm">
            <accessMethod name="m2" inputs="0"/>
            <relation name="Profinfo"\>
                <attribute name="employeeid" type="java.lang.String"/>
                <attribute name="officenumber" type="java.lang.String"/>
                <attribute name="lastname" type="java.lang.String"/>
                <access-method name="m2" inputs="0"/>
            </relation>
        </RelationalTerm>
    </RelationalTerm>
    <cost value="10.0" type="DoubleCost"/>
</RelationalTermWithCost> 
```

### Datasource catalog

For cost module estimates the cost of a plan; estimators for the cost of a plan are utilised in the planning
module. Estimators can make use of an addition input file, a **catalog** file, that has information about
the estimated number of entry in a relation, or the number of values that will be returned by a particular access method.

### ## Concrete access information

Recall that schema files give information about relations and about access methods available on a relation.
But they do not contain any information about how to perform an access. PDQ has separate specification files
that describe this, with different specifications supported for database-based relations and for relations
accessed via web services.

### Data files

Alternative syntax for schema and query information