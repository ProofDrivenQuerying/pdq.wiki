There are two primary ways to use PDQ: from the GUI (currently restricted to PODS-levels functionalities) and from configuration file. This section details the latter.

## File structures
PDQ's executables are run with two types of files: 
  - [parameter files](#parameter-files), which comes as JAVA properties (key=value) files, for controlling the programs behaviour.
  - [input files](#input-files), which typically come in XML and include schemas, query (and optionally plans, data sources metadata)

## Parameter files
Each project comes with its own `pdq-<project>.properties` files, read when the program starts up, and contains project-specific controls. 
The default location of the file is the execution directory, but an alternate location can be pass through command line to *override* the default:

    java /path/to/jar [-c|--config] /path/to/parameter/file

Only one parameter file is read per execution, so it should contain parameters for the project itself all other project it depends on. For instance, running the planner project independently, the properties file may include parameters specific to `common`, `cost` and `reasoning`, which `planner` depends on.

The individual parameters may also be overridden from command line directly, from command line. For example,

    java /path/to/jar -c /path/to/parameter/file -Dtimeout=10000

will force the time to be 10 second, whichever value was specified in the given parameter file.

To list all parameter available to a given project, one may use the following command line:

    java /path/to/jar [-h|--help]


## Input files

### Schema

#### Data sources

### Query

### Plan