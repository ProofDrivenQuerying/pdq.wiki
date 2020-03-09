**PDQ** is composed by 8 sub-projects:

| &nbsp;&nbsp;&nbsp;&nbsp;[`common`](#-common)&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`cost`](#-cost)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | [`datasources`](#-datasources) | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`gui`](#-gui)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;[`planner`](#-planner)&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;[`reasoning`](#-reasoning)&nbsp;&nbsp; | &nbsp;&nbsp;[`regression`](#-regression)&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;[`runtime`](#-runtime)&nbsp;&nbsp;&nbsp; |
| :---------: | :---------: | :---------: | :---------: | :---------: | :---------: | :---------: | :---------: |
| [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/archive.svg" width="100"/>](#common) | [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/dashboard.svg" width="100"/>](#cost) | [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/database.svg" width="100"/>](#datasources) | [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/device-desktop.svg" width="100"/>](#gui) | [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/list-ordered.svg" width="100"/>](#planner) | [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/light-bulb.svg" width="100"/>](#reasoning) | [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/pulse.svg" width="100"/>](#regression) | [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/zap.svg" width="100"/>](#runtime) |

### Overview

 - the [`common`](#-common) sub-project and the [`datasources`](#-datasources) can only be used as _libraries_
 - the [`planner`](#-planner) sub-project takes as input a **schema** and a **query** and produces as output a **plan**
 - the [`runtime`](#-runtime) sub-project takes as input a **schema** , a **plan** and **executable access method descriptors** and it runs the plan, producing as output the **answers** to the **query**
 - the [`reasoning`](#-reasoning) sub-project has two modalities:
    + takes as input a **schema** and some **facts** and produces as output the **chase** of the input program and data
    + takes as input a **schema** and a **query** and produces as output **the certain answers of the query**
 - the [`regression`](#-regression) takes as input a **folder** and a **command** (_planner_, _runtime_ or _end-to-end_), executes the specific **command** and produces as output the specific output of the **command**
 - the [`gui`](#-gui) sub-project runs the **PDQ** _Graphical User Interface_

## ![Common](https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/archive.svg) Common

The `common` sub-project features the packages and classes used across the whole application.
It features high-level interfaces and basic code for handling FOL formulas, relation algebra, etc.

## ![Cost](https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/dashboard.svg) Cost

The `cost` sub-project features the packages and classes for plan cost estimation

## ![Datasources](https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/database.svg) Datasources

The `datasources` sub-project features the web services and dbms connector libraries.

## ![GUI](https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/device-desktop.svg) GUI 

The `gui` sub-project contains the **PDQ** _Graphical User Interface_

## ![Planner](https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/list-ordered.svg) Planner 

The `planner` sub-project features classes and algorithm for planning purposes.
Among other, the project currently hosts two families of planning algorithms, named linear and DAG planners respectively.
This projects also contains reasoning and cost estimation-related code, although these may be moved to a separate project later on.

## ![Reasoning](https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/light-bulb.svg) Reasoning 

The `reasoning` sub-project features classes and algorithms for reasoning purposes.
Currently, the only implemented reasoning algorithm is the Chase.

## ![Regression](https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/pulse.svg) Regression 

The `regression` sub-project features the packages and classes for regression testing in the code.

## ![Runtime](https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/zap.svg) Runtime 

The `runtime` sub-project features packages and classes with runtime execution of queries and plans. This project also contains schema and relation wrappers, to access underlying data sources such as RDBMSs and webservices.
