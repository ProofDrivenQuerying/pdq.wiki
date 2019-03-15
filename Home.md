![PDQ logo](https://www.cs.ox.ac.uk/projects/pdq/images/logo.png)
# Proof-Driven Query Planning

 - [What is **PDQ**?](#what-is-pdq)
 - [What is **PDQ** for?](#what-is-pdq-for)
 - [How does **PDQ** work?](#how-does-pdq-work)

## What is PDQ?

**PDQ (Proof-Driven Querying)** is a platform for generating _query plans_ over semantically-interconnected data sources with diverse access interfaces.

## What is PDQ for?

**PDQ** unifies a number of application scenarios involving such data sources.

For example, **PDQ** can provide a solution for querying data available through _Web-based APIs_. For a given query there may be many Web-based sources which can be used to answer it, with the sources overlapping in their vocabularies, and differing in their access restrictions (required arguments) and cost. **PDQ** can determine if the query can be answered using the data sources, and if so can generate the _optimal plan_.

**PDQ** can also be applied to more traditional database scenarios, such as optimization of constraints in relational databases in the presence of integrity constraints and query optimization using materialized views.
**PDQ** works by generating query plans from proofs that a query is answerable. The **PDQ** planner performs optimization via exploring a space of proofs, with each proof corresponding to a different plan.

Moreover, **PDQ** can also perform the chase algorithm on arbitrary dependencies.
This allows for several applications in different contexts related to database systems.

## How does PDQ work?

[[TO FILL]]

## Navigation

Please choose your topic from the following list or from the sidebar on the right.

| 💻 [User Guides](#user-guides) | 📃 [Development guidelines](#development-guidelines) | 👩‍💻 [Developer Guides](#developer-guides) |
| :---------: | :---------: | :---------: |

### [User Guides](https://github.com/michaelbenedikt/pdq/wiki/User-Guides)
  - [PDQ sub-projects](https://github.com/michaelbenedikt/pdq/wiki/PDQ-sub-projects)
  - [Download and Start PDQ](https://github.com/michaelbenedikt/pdq/wiki/Download-and-Start-PDQ)
  - [Command-line configuration files](https://github.com/michaelbenedikt/pdq/wiki/PDQ-setup)

### [Development guidelines](https://github.com/michaelbenedikt/pdq/wiki/Development-guidelines)
  - [Coding](https://github.com/michaelbenedikt/pdq/wiki/Coding-guidelines)
  - [Testing](https://github.com/michaelbenedikt/pdq/wiki/Testing-guidelines)
  - [Versioning](https://github.com/michaelbenedikt/pdq/wiki/Versioning-guidelines)
  - [Source control (Git)](https://github.com/michaelbenedikt/pdq/wiki/Git-Process)

### [Developer Guides](https://github.com/michaelbenedikt/pdq/wiki/Developer-Guides)
  - [Quick Start Guide](https://github.com/michaelbenedikt/pdq/wiki/Quick-Start-Guide-(for-developers))
  - [Intro to Maven, Eclipse, Github](https://github.com/michaelbenedikt/pdq/wiki/Roles-of-Maven,-Eclipse-and-Git-in-PDQ)
  - [Step-by-step Eclipse setup](https://github.com/michaelbenedikt/pdq/wiki/Integrating-Maven,-Eclipse-and-Git(hub))
  - [Running regression tests](https://github.com/michaelbenedikt/pdq/wiki/Running-PDQ-and-regression-tests)
  - [Utilities](https://github.com/michaelbenedikt/pdq/wiki/Utilities)
