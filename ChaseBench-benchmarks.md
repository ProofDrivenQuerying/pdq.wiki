### 💠 Aim

The main aim of these benchmarks is to analyze the performance of the new version of PDQ (v2.0).  We see in particular
that it performs better (i.e., passes more tests) than the previous one on [ChaseBench](https://github.com/dbunibas/chasebench).

### ⚙ Setup

A preliminary run of the ChaseBench benchmarks involved:

- Linux machine
  - 32 cores
  - 252 GB of RAM
  - Fedora 5.10.8-200.fc33.x86_64
- PostgreSQL 14.3
- [Our ChaseBench machinery](https://github.com/ProofDrivenQuerying/pdq/tree/master/regression/main/src/uk/ac/ox/cs/pdq/regression/junit/chasebench)
- A time limit of 300 minutes
- A memory limit of 30 GB

> Please note that the configuration above is different from the one used in ChaseBench, since the machine used there is no longer available.
So the specific values cannot be compared directly.

### 📊 Results

Legend:

- All values are expressed in seconds and are shown in the format: `EXTERNAL - INTERNAL`.
- If a value is missing (due to a failure, a timeout, or a memout), the symbol `~` is shown.
- _Chase time_: reasoning until termination time.
- _Total time_: chase time + query answering time.

|     **Deep** |     _100_      |     _200_     |    _300_    |
| -----------: | :------------: | :-----------: | :---------: |
| _Chase time_ | `9 - 46`  | `~ - 643` | `~ - ~` |
| _Total time_ | `16 - 48` |  `~ - ~`  | `~ - ~` |

|  **Doctors** |     _10k_      |     _100k_      |     _500k_     |      _1m_       |
| -----------: | :------------: | :-------------: | :------------: | :-------------: |
| _Chase time_ |  `1 - 1`   | `11 - 180` | `61 - ~` | `121 - ~` |
| _Total time_ | `28 - 13` |   `~ - ~`   |  `~ - ~`   |   `~ - ~`   |

| **DoctorsFD** |    _10k_    |     _100k_     |      _500k_      |       _1m_        |
| ------------: | :---------: | :------------: | :--------------: | :---------------: |
|  _Chase time_ | `1 - 1` |  `6 - 5`   |  `27 - 92`  | `52 - 341`  |
|  _Total time_ | `3 - 2` | `14 - 15` | `55 - 138` | `106 - 460` |

|   **iBench** |   _Ontology256_   |     _STB128_     |
| -----------: | :---------------: | :--------------: |
| _Chase time_ | `235 - 431` | `101 - 55` |
| _Total time_ | `399 - ~`  | `190 - ~`  |

|     **LUBM** |      _1_       |       _10_        |       _100_        |    _1k_     |
| -----------: | :------------: | :---------------: | :----------------: | :---------: |
| _Chase time_ |  `9 - 9`  | `105 - 717` | `756 - ~`  | `~ - ~` |
| _Total time_ | `16 - 15` |  `156 - ~`  | `1269 - ~` | `~ - ~` |

> Please note that these values are rounded off. They do suffice to determine when PDQ 2.0 can complete the tests or not.

As can be seen, at least one technique is able to complete the chase in a reasonable amount of time (less than 13 minutes), except for _"Deep 300"_ and _"LUBM 1k"_, and it is able to complete all the queries as well for most of them.  
It is worth noting that the previous version of PDQ, as reported in [the official ChaseBench results](https://dbunibas.github.io/chasebench/times.pdf), was only able to complete one single benchmark (_"Deep 100"_) within a time limit of 180 minutes.
