This guide explains step-by-step how to download and run **PDQ**.

First of all, note that **PDQ** is composed by 8 sub-projects that can be used independently:

- `common`
- `cost`
- `datasources`
- `gui`
- `planner`
- `reasoning`
- `regression`
- `runtime`


## Downloading

**_Easy!_**

Go to [our Releases page on GitHub](https://github.com/michaelbenedikt/pdq/releases) and download the JAR file.

You can choose to download the full project (`PDQ_v.X.X.X_full.jar`) or just one (or more) of the sub-projects (`PDQ_v.X.X.X_common.jar`, `PDQ_v.X.X.X_cost.jar`, `PDQ_v.X.X.X_datasources.jar`, `PDQ_v.X.X.X_gui.jar`, `PDQ_v.X.X.X_planner.jar`, `PDQ_v.X.X.X_reasoning.jar`, `PDQ_v.X.X.X_regression.jar`, `PDQ_v.X.X.X_runtime.jar`).

And they can even be used as libraries!

> Note that we recommend to download the full project (`PDQ_v.X.X.X_full.jar`).  
> Note that the JARs of the sub-projects overlap (for instance `runtime` contains also `common` and `datasources` since it depends from them)


## Installing

**_Super-easy!_**

There is nothing to install, it is a Java application. You just need Java on your machine.

**PDQ** runs on any Operating System and any device where Java is available.

## Running

You can run **PDQ** in 2 different ways:

 - [via command-line](#running-via-command-line)
 - [via the GUI](#running-via-the-gui)

Note that in the following we refer to the JAR of the full project (`PDQ_v.X.X.X_full.jar`), although each command can be executed by the specific sub-project it refers to.

### Running via command-line

To run via command-line, open your favourite shell and run the following command:

```
java -jar PDQ_v.X.X.X_full.jar [<MODULE> <OPTIONS>]
```

> Note that if you do not specify any `<MODULE>`, the GUI will start

Where `<MODULE>` is one of:

- `planner`
  + To perform the planning
- `runtime`
  + To run the plan
- `regression`
  + To perform the planning and/or run the plan
- `reasoning`
  + To perform the chase
- `plan-converter`
  + Utility to convert the plan
- `schema-converter`
  + Utility to convert the schema
- `case-generator`
  + Utility to generate cases

And the `<OPTIONS>` are specific for each `<MODULE>`:

#### Planner

| Option | Required | Description |
|--------|:--------:|-------------|
| `-h`, `--help`   | False | Displays an help message. |
| `-s`, `--schema` | True  | Path to the input schema definition file. |
| `-q`, `--query`  | True  | Path to the input query definition file. |
| `-c`, `--config` | False | Directory where to look for configuration files (default is the current directory). |
| `-v`, `--verbose` | False | Activates verbose mode. |
| `-D` | False | Dynamic parameters. Override values defined in the configuration files. |

#### Runtime

| Option | Required | Description |
|--------|:--------:|-------------|
| `-h`, `--help`   | False | Displays an help message. |
| `-s`, `--schema` | True  | Path to the input schema definition file. |
| `-c`, `--config` | False | Directory where to look for configuration files (default is the current directory). |
| `-v`, `--verbose` | False | Activates verbose mode. |
| `-D` | False | Dynamic parameters. Override values defined in the configuration files. |

#### Reasoning

| Option | Required | Description |
|--------|:--------:|-------------|
| `-h`, `--help`   | False | Displays an help message. |
| `-s`, `--schema` | True  | Path to the input schema definition file. |
| `-q`, `--query`  | False | Path to the input query definition file.<br />**Either facts or a query is mandatory.** |
| `-f`, `--facts`  | False | Path to the folder containing [RelationName].csv files containing data for the given relation.<br />**Either facts or a query is mandatory.** |
| `-c`, `--config` | False | Directory where to look for configuration files (default is the current directory). |
| `-v`, `--verbose` | False | Activates verbose mode. |
| `-D` | False | Dynamic parameters. Override values defined in the configuration files. |

#### Regression

| Option | Required | Description |
|--------|:--------:|-------------|
| `-h`, `--help`   | False | Displays an help message. |
| `-i`, `--input`  | True  | Path to the regression test case directories. |
| `-m`, `--mode`   | True  | Run the planner, the runtime or an end-to-end test. |
| `-D` | False | Dynamic parameters. Override values defined in the configuration files. |

#### Plan converter

#### Schema converter

#### Case generator


### Running via the GUI

This is the initial screen of **PDQ**:

![PDQ GUI](https://www.cs.ox.ac.uk/projects/pdq/Screenshot_PDQ.png)

To make it appear, just double-click on the JAR file (if you have Java associated with JAR files, otherwise run it from command-line, [as explained above](#running-via-the-gui)).

Then follow [the video available in the **PDQ** webpage](https://www.cs.ox.ac.uk/projects/pdq#ui).

