
### 💠 Aim

The main aim of these tests is to verify the correctness of our software.

### ⚙ Setup

- [GitHub Actions](https://github.com/ProofDrivenQuerying/pdq/blob/master/.github/workflows/regression-tests.yml)
- [GitHub Runners](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions#runners)
- [Our regression machinery](https://github.com/ProofDrivenQuerying/pdq/tree/master/regression)

### 🗃 Data

#### Planner

[18 examples available in our repository]( https://github.com/ProofDrivenQuerying/pdq/tree/master/regression/test/planner/dag/MandatoryPass).  
All the detailed information about them are available in our repository (in particular in the `INFO.txt` files available in the folders of each example).  
Here are some key point:

- They have different schemas, although some of them share the same schema
- Only some of them contain data, so most of them cannot be run (they are designed only for planning)
- The parameters used for each of them are available in the properties files of their respective folders
- The expected plans are available in their respective folder but the have an average of `24±14` operators

### 📊 Results

These tests are automatically run nightly, and their results can be found [here](https://github.com/ProofDrivenQuerying/pdq/actions/workflows/regression-tests.yml).

Here is a summary of the relevant part of one of the most recent logs at the time of writing (#421):

<details>
  <summary>Show the log</summary>

```log
Run export JARFILE=$(ls target/*-jar-with-dependencies.jar)
Creating log file: /home/runner/work/pdq/pdq/regression/TestResults/regression/2022-07-14T03:47:20.239.txt
Starting case '/home/runner/work/pdq/pdq/regression/test/planner/dag/MandatoryPass/SIMPLE_CONSTANT_rel_5x3_1_bindings+0.5_freeacc_dep_3x3_query_GUARDED_3' using java: 14.0.2

Running DAG GENERIC
WARNING: sun.reflect.Reflection.getCallerClass is not supported. This will impact performance.
Using ApproximateCostAcceptanceCheck: PASS
	expected: 5.0 - [Access{V23,mt_23[]}]
	observed: 5.0 - [Access{V23,mt_23[]}]
  Duration: 0.14s.

Running DAG OPTIMISED
Using ApproximateCostAcceptanceCheck: PASS
	expected: 5.0 - [Access{V23,mt_23[]}]
	observed: 5.0 - [Access{V23,mt_23[]}]
  Duration: 0.02s.
Starting case '/home/runner/work/pdq/pdq/regression/test/planner/dag/MandatoryPass/SIMPLE_CONSTANT_rel_5x3_1_bindings+1.0_freeacc_dep_3x3_query_GUARDED_3' using java: 14.0.2

Running DAG GENERIC
Using ApproximateCostAcceptanceCheck: PASS
	expected: 5.0 - [Access{V39,mt_39[]}]
	observed: 5.0 - [Access{V39,mt_39[]}]
  Duration: 0.01s.

Running DAG OPTIMISED
Using ApproximateCostAcceptanceCheck: PASS
	expected: 5.0 - [Access{V39,mt_39[]}]
	observed: 5.0 - [Access{V39,mt_39[]}]
  Duration: 0.02s.
Starting case '/home/runner/work/pdq/pdq/regression/test/planner/dag/MandatoryPass/benchmark_case_002' using java: 14.0.2

Running DAG GENERIC
Using ApproximateCostAcceptanceCheck: PASS
	expected: 61394.5336050903 - [Access{part,m2[]}, Access{supplier,m20[]}, Access{partsupp,m6[#0=ps_partkey,#1=ps_suppkey]}]
	observed: 61394.5336050903 - [Access{part,m2[]}, Access{supplier,m20[]}, Access{partsupp,m6[#0=ps_partkey,#1=ps_suppkey]}]
  Duration: 2.21s.

Running DAG OPTIMISED
Using ApproximateCostAcceptanceCheck: PASS

Running DAG GENERIC
Using ApproximateCostAcceptanceCheck: PASS
	expected: 2.0 - [Access{Udirectory,m3[]}, Access{Profinfo,m2[#0=employeeid]}]
	observed: 2.0 - [Access{Udirectory,m3[]}, Access{Profinfo,m2[#0=employeeid]}]
  Duration: 0s.

Running DAG OPTIMISED
Using ApproximateCostAcceptanceCheck: PASS
	expected: 2.0 - [Access{Udirectory,m3[]}, Access{Profinfo,m2[#0=employeeid]}]
	observed: 2.0 - [Access{Udirectory,m3[]}, Access{Profinfo,m2[#0=employeeid]}]
  Duration: 0s.
Starting case '/home/runner/work/pdq/pdq/regression/test/planner/dag/MandatoryPass/profinfo/example_01b' using java: 14.0.2

Running DAG GENERIC
Using ApproximateCostAcceptanceCheck: PASS
	expected: 2.0 - [Access{Udirectory1,m3[]}, Access{Profinfo,m2[#0=employeeid]}]
	observed: 2.0 - [Access{Udirectory1,m3[]}, Access{Profinfo,m2[#0=employeeid]}]
  Duration: 0s.

Running DAG OPTIMISED
Using ApproximateCostAcceptanceCheck: PASS
	expected: 2.0 - [Access{Udirectory1,m3[]}, Access{Profinfo,m2[#0=employeeid]}]
	observed: 2.0 - [Access{Udirectory1,m3[]}, Access{Profinfo,m2[#0=employeeid]}]
  Duration: 0.01s.
Starting case '/home/runner/work/pdq/pdq/regression/test/planner/dag/MandatoryPass/profinfo/example_02' using java: 14.0.2

Running DAG GENERIC
Using ApproximateCostAcceptanceCheck: PASS
	expected: 4.0 - [Access{Ids,m4[]}, Access{Names,m6[]}, Access{Direct1,m3[#0=uname,#2=uid]}, Access{Direct2,m5[#0=uname,#1=addr]}]
	observed: 4.0 - [Access{Names,m6[]}, Access{Ids,m4[]}, Access{Direct1,m3[#0=uname,#2=uid]}, Access{Direct2,m5[#0=uname,#1=addr]}]
  Duration: 0.03s.

Running DAG OPTIMISED
Using ApproximateCostAcceptanceCheck: PASS
	expected: 4.0 - [Access{Ids,m4[]}, Access{Names,m6[]}, Access{Direct1,m3[#0=uname,#2=uid]}, Access{Direct2,m5[#0=uname,#1=addr]}]
	observed: 4.0 - [Access{Names,m6[]}, Access{Ids,m4[]}, Access{Direct1,m3[#0=uname,#2=uid]}, Access{Direct2,m5[#0=uname,#1=addr]}]
  Duration: 0.02s.
Starting case '/home/runner/work/pdq/pdq/regression/test/planner/dag/MandatoryPass/profinfo/example_03' using java: 14.0.2

Running DAG GENERIC
Using ApproximateCostAcceptanceCheck: PASS
	expected: 2.0 - [Access{Udirectory,m3[]}, Access{Profinfo,m2[#0=employeeid]}]
	observed: 2.0 - [Access{Udirectory,m3[]}, Access{Profinfo,m2[#0=employeeid]}]
  Duration: 0s.

Running DAG OPTIMISED
Using ApproximateCostAcceptanceCheck: PASS
	expected: 2.0 - [Access{Udirectory,m3[]}, Access{Profinfo,m2[#0=employeeid]}]
	observed: 2.0 - [Access{Udirectory,m3[]}, Access{Profinfo,m2[#0=employeeid]}]
  Duration: 0.01s.
Starting case '/home/runner/work/pdq/pdq/regression/test/planner/dag/MandatoryPass/profinfo/example_03b' using java: 14.0.2

Running DAG GENERIC
Using ApproximateCostAcceptanceCheck: PASS
	expected: 2.0 - [Access{Udirectory,m3[#1=lastname]}, Access{Profinfo,m2[#0=employeeid,#1=lastname]}]
	observed: 2.0 - [Access{Udirectory,m3[#1=smith]}, Access{Profinfo,m2[#0=employeeid,#1=smith]}]
  Duration: 0s.

Running DAG OPTIMISED
Using ApproximateCostAcceptanceCheck: PASS
	expected: 2.0 - [Access{Udirectory,m3[#1=lastname]}, Access{Profinfo,m2[#0=employeeid,#1=lastname]}]
	observed: 2.0 - [Access{Udirectory,m3[#1=smith]}, Access{Profinfo,m2[#0=employeeid,#1=smith]}]
  Duration: 0.01s.
```

</details>

As can be seen, they all run in a few seconds.
