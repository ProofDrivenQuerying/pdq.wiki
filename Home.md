![PDQ logo](https://www.cs.ox.ac.uk/projects/pdq/images/pdq-logo.svg)
# Proof-Driven Query Planning

 - [What is **PDQ**?](#what-is-pdq)
 - [What is **PDQ** for?](#what-is-pdq-for)
 - [How does **PDQ** work?](#how-does-pdq-work)

## What is **PDQ**?

**PDQ (Proof-Driven Querying)** is a platform for dealing with a number of problems involving reasoning and data
access. For example, it can be used for generating _query plans_ over semantically-interconnected data sources with diverse access interfaces.

## What is **PDQ** for?

**PDQ** unifies a number of application scenarios involving querying in the presence of semantic information,
where the semantic information can be integrity constraints on the data, or information about the relationship of stored data to accessible data.

One application of **PDQ** is to a class of **plan synthesis** problems.
For example, **PDQ** can provide a solution for querying data available through _Web-based APIs_. For a given query there may be many Web-based sources which can be used to answer it, with the sources overlapping in their vocabularies, and differing in their access restrictions (required arguments) and cost. **PDQ** can determine if the query can be answered using the data sources, and if so can generate the _optimal plan_.

**PDQ** can also be applied to more traditional database planning scenarios, such as optimization of constraints in relational databases in the presence of integrity constraints and query optimization using materialized views.
**PDQ** works by generating query plans from proofs that a query is answerable. The **PDQ** planner performs optimization via exploring a space of proofs, with each proof corresponding to a different plan.

The scenarios above require reasoning with queries and constraints. Included in  **PDQ** is a module for deriving logical consequences of a database under a set of integrity constraints, where the constraints take the form of logical formulas known as dependencies. This module can be used stand-alone, allowing **PDQ** to be utilized to solve other problems involving reasoning with dependencies, such as data exchange.

## How does **PDQ** work?

PDQ's planning module takes as input a schema `S` that consists of relation descriptions (attributes and data types) and integrity constraints that are dependencies.
Relations are endowed with _access methods_, each of which associates a relation with a set of required input attributes. Relations and access methods are assumed to carry cost information, such as selectivity and per-tuple access cost.
The second input is a Select-Project-Join query `Q`.
Other inputs to **PDQ** include parameters to our search strategies and heuristics.

The first step of the planning phase is to _augment_ the input schema `S` with new relations and with rules that tell how these new relations are related to the original ones.
For each relation `R` in the original schema `S`, we have a relation `InferredAccR` that informally denotes all tuples which can be inferred to be in `R` using access methods and constraints. We also have a relation `accessible(x)` which holds all values that can be retrieved via accesses.
In addition to the new relations, our augmented schema will have new integrity constraints, which we refer to as "accessibility axioms", that capture the informal semantics of relations of the form `InferredAccR`, and the relation `accessible`.

A proof is a sequence of facts produced by firing either integrity constraint rules or accessibility axioms.
The sequence of facts in the proof will be needed to determine whether a proof is successful and, if it is not yet successful, to determine what new rules could be applied to extend it.
**PDQ**'s _proof-to-plan_ algorithm is in charge of producing a plan from a proof.
This is achieved by looking at the sequence of accessibility axiom rule firings (and corresponding set of facts) that are contained in the proof.
The full set of possible proofs forms a tree.
_Proof search_ proceeds by exploring this tree, expanding one branch at a time. As a branch is expanded, the proof is checked to see if it is successful, a plan is generated from the proof and the cost of the plan is computed.
The exploration of a branch stops when a successful proof is found or when the cost of the associated plans is too high. For a tree node that corresponds to a not-yet-successful proof, the accessibility axioms that can still be fired represent _candidates_ for extending the tree.

For more details, here are some references that explain the details of several aspects of **PDQ**:

- _Generating Low-cost Plans From Proofs_ - Michael Benedikt, Balder ten Cate and Efthymia Tsamoura<br/>PODS 2014 
  + [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/file-pdf.svg"/> Paper](http://www.cs.ox.ac.uk/projects/pdq/share/access.pdf)
  + [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/note.svg"/> Slides]()
  + [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/file-pdf.svg"/> Draft of Long Version, to appear in ACM TODS](http://www.cs.ox.ac.uk/projects/pdq/share/tods.pdf)
    * [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/file-pdf.svg"/> its electronic appendix](http://www.cs.ox.ac.uk/projects/pdq/share/elecapp.pdf)
- _PDQ: Proof-driven Query Answering over Web-based Data_ - Michael Benedikt, Julien Leblay and Efthymia Tsamoura<br/>VLDB 2014 (demo)
  + [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/file-pdf.svg"/> Paper](http://www.cs.ox.ac.uk/projects/pdq/share/p1029-benedikt.pdf)
  + [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/note.svg"/> Slides]()
- _Querying with Access Patterns and Integrity Constraints_ -  Michael Benedikt, Julien Leblay and Efthymia Tsamoura<br/>VLDB 2015
  + [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/file-pdf.svg"/> Paper](http://www.cs.ox.ac.uk/projects/pdq/nshare/p549-benedikt.pdf)
  + [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/note.svg"/> Slides]()
  + see also our [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/beaker.svg"/> experiments sites](http://www.cs.ox.ac.uk/projects/pdq/old/experiments/indexn.html)
- _Interpolation with decidable fixpoint logics_ - Michael Benedikt, Balder ten Cate, and Michael Vanden Boom<br/>ICALP 2015 
  + [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/file-pdf.svg"/> Paper](https://www.cs.ox.ac.uk/people/michael.vandenboom/papers/LICS15-gnfpi-long.pdf)
  + [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/note.svg"/> Slides](https://www.cs.ox.ac.uk/people/michael.vandenboom/slides/LICS15-gnfpi-slides.pdf)
- _Generating Plans from Proofs: The Interpolation-based Approach to Query Reformulation_ -  Michael Benedikt, Julien Leblay, Efthymia Tsamoura, and Balder ten Cate<br/>Book Published By Morgan Claypool 
  + [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/file-pdf.svg"/> Paper](http://www.morganclaypool.com/doi/10.2200/S00703ED1V01Y201602DTM043)
  + [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/note.svg"/> Slides]()
- _Biological Web Services: Integration, Optimization, and Reasoning_ -  Michael Benedikt, Rodrigo Lopez-Serrano, and Efthymia Tsamoura<br/>IJCAI BAI 2016 
  + [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/file-pdf.svg"/> Paper](http://ceur-ws.org/Vol-1718/paper3.pdf)
  + [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/note.svg"/> Slides]()
- _Reformulating Queries: Theory and Practice_ - Michael Benedikt, Egor Kostylev, Fabio Mogavero, and Efthymia Tsamoura<br/>IJCAI 2017 
  + [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/file-pdf.svg"/> Paper](https://ora.ox.ac.uk/objects/uuid:caac70b1-220f-4c82-b29e-1ea8f960c7c2)
  + [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/note.svg"/> Slides]()
- _Characterizing Definability in Decidable Fixpoint Logics_ - Michael Benedikt and Pierre Bourhis and Michael Vanden Boom<br/>ICALP 2017 
  + [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/file-pdf.svg"/> Paper]()
  + [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/note.svg"/> Slides]()
- _When Can We Answer Queries Using Result-bounded Data Interfaces_ - Antoine Amarilli and Michael Benedikt<br/>PODS 2018
  + [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/file-pdf.svg"/> Paper](https://arxiv.org/pdf/1706.07936.pdf)
  + [<img src="https://cdnjs.cloudflare.com/ajax/libs/octicons/8.5.0/svg/note.svg"/> Slides]()

## How did PDQ come about?

The PDQ project has been run by Michael Benedikt.
The developers of the first version of PDQ were Julien Leblay and Efthymia Tsamoura.

The principle developers of the current revamped version of PDQ, PDQ 1.0, are Gabor Gyorkei and Efthymia Tsamoura.
This version contains:
  *  a cleaner plan language
  *  a completely differently internal data management architecture for reasoning, including a home-made main memory database so that PDQ can be used without any external DBMS
  *  a simplified and more robust planning architecture,
  *  support for more cost functions, including those based on histogram statistics
  *  a simplified specification language for web service wrappers
  *  support for the chasebench format for TGDs and queries
  *  a more robust runtime

The Web GUI and Rest interfaces for PDQ 1.0 were developed by Camilo Ortiz.

Tim Hobson helped in the development of the runtime of PDQ 1.0, while Mark Ridler contributed
to the web service wrapper infrastructure and console GUI.  George Konstantinidis worked on the revision of the data management architecture
and planner, while Stefano Germano worked on the testing, refactoring, and packaging of the software.

The management of the release of PDQ 1.0, which included setting up continuous integration infrastructure, testing, debugging, and re-factoring, 
was done by Fergus Cooper with assistance from Stefano Germano.


## Navigation

Please choose your topic from the following list or from below or from the sidebar on the right.

| 💻 [User Guides](#user-guides) | 📃 [Development guidelines](#development-guidelines) | 👩‍💻 [Developer Guides](#developer-guides) |
| :---------: | :---------: | :---------: |

### [User Guides](https://github.com/ProofDrivenQuerying/pdq/wiki/User-Guides)
  - [PDQ sub-projects](https://github.com/ProofDrivenQuerying/pdq/wiki/PDQ-sub-projects)
  - [Download and Start PDQ](https://github.com/ProofDrivenQuerying/pdq/wiki/Download-and-Start-PDQ)
  - [Input files](https://github.com/ProofDrivenQuerying/pdq/wiki/Input-files)
  - [Output files](https://github.com/ProofDrivenQuerying/pdq/wiki/Output-files)

### [Development guidelines](https://github.com/ProofDrivenQuerying/pdq/wiki/Development-guidelines)
  - [Coding](https://github.com/ProofDrivenQuerying/pdq/wiki/Coding-guidelines)
  - [Testing](https://github.com/ProofDrivenQuerying/pdq/wiki/Testing-guidelines)
  - [Source control (Git)](https://github.com/ProofDrivenQuerying/pdq/wiki/Git-Process)

### [Developer Guides](https://github.com/ProofDrivenQuerying/pdq/wiki/Developer-Guides)
  - [Quick Start Guide](https://github.com/ProofDrivenQuerying/pdq/wiki/Quick-Start-Guide-(for-developers))
  - [Intro to Maven, Eclipse, Github](https://github.com/ProofDrivenQuerying/pdq/wiki/Roles-of-Maven,-Eclipse-and-Git-in-PDQ)
  - [Running regression tests](https://github.com/ProofDrivenQuerying/pdq/wiki/Running-regression-tests)
