**PDQ** is composed by 8 sub-projects:

| &nbsp;&nbsp;&nbsp;&nbsp;[`common`](#common)&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`cost`](#cost)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | [`datasources`](#datasources) | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`gui`](#gui)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;[`planner`](#planner)&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;[`reasoning`](#reasoning)&nbsp;&nbsp; | &nbsp;&nbsp;[`regression`](#regression)&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;[`runtime`](#runtime)&nbsp;&nbsp;&nbsp; |
| :---------: | :---------: | :---------: | :---------: | :---------: | :---------: | :---------: | :---------: |
| [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/archive.svg" width="100"/>](#common) | [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/dashboard.svg" width="100"/>](#cost) | [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/database.svg" width="100"/>](#datasources) | [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/device-desktop.svg" width="100"/>](#gui) | [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/list-ordered.svg" width="100"/>](#planner) | [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/light-bulb.svg" width="100"/>](#reasoning) | [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/pulse.svg" width="100"/>](#regression) | [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/zap.svg" width="100"/>](#runtime) |

### Overview

 - the `common` and the `datasources` can only be used as _libraries_
 - the `planner` takes as input a **schema** and a **query** and produces as output a **plan**
 - the `runtime` takes as input a **schema** , a **plan** and **executable access method descriptors** and it runs the plan, producing as output the **answers** to the **query**
 - the `reasoning` has two modalities:
    + takes as input a **schema** and some **facts** and produces as output the **chase** of the input program and data
    + takes as input a **schema** and a **query** and produces as output **if the query can be answered or not**
 - the `regression` takes as input a **folder** and a **command** (_planner_, _runtime_ or _end-to-end_), executes the specific **command** and produces as output the specific output of the **command**
 - the `gui` runs the **PDQ** _Graphical User Interface_

## ![Common](https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/archive.svg) Common

[...]

## ![Cost](https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/dashboard.svg) Cost

[...]

## ![Datasources](https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/database.svg) Datasources

[...]

## ![GUI](https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/device-desktop.svg) GUI 

[...]

## ![Planner](https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/list-ordered.svg) Planner 

[...]

## ![Reasoning](https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/light-bulb.svg) Reasoning 

[...]

## ![Regression](https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/pulse.svg) Regression 

[...]

## ![Runtime](https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/zap.svg) Runtime 

[...]

