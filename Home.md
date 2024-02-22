# Python access and analysis of RheaDB

## Table of Contents

- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [Contributing](#contributing)
- [License](#license)

## Introduction

Welcome to the pyrheadb project wiki! This project provides Python analysis tools for biochemical reaction database [Rhea](https://www.rhea-db.org/). The tools facilitate data retrieval, processing, and analysis for biochemical researchers and practitioners. For more information, visit the [pyrheadb repository](https://github.com/sib-swiss/pyrheadb).


## Getting Started

### Installation

To install pyrheadb, you can use pip:

```bash
$ pip3 install -i https://test.pypi.org/simple/ pyrheadb
```

### Usage

Once installed, you can use the provided Python modules to interact with biochemical reactions databases. Here's a basic example that will download the Rhea data and prepare it for the next stages of the analysis.
Note that you can select a location for rheadata folder such that you can share the downloaded version of Rhea between your projects.
```python
from pyrheadb.RheaDB import RheaDB
rdb = RheaDB()
rdb.set_rhea_data_location('rheadata/')
rdb.set_rhea_version()
rdb.loadRhea()
```
Other usage cases are demonstrated in [Jupyter notebooks of the project](https://github.com/sib-swiss/pyrheadb/tree/main/examples).

### Applications
pyrheadb can be used for a variety of applications related to the analysis and integration of the biochemical reactions of Rhea database.
Examples of the applications are presented in the [Jupyter notebooks](https://github.com/sib-swiss/pyrheadb/tree/main/examples) and can be summarized as follows:
1. Formatting the Rhea data
2. Linking the Rhea data based on the common identifiers between tables
3. Creating a network graph that can be analyzed and navigated using common network analysis tools ([networkx](https://networkx.org/))
4. Creating reaction SMARTS from rhea reactions based on Atom Mapping ([rxnmapper](https://github.com/rxn4chemistry/rxnmapper))
5. Applying Rhea reaction SMARTS to compounds and generating reactions

### Contributing

We welcome contributions to the pyrheadb project! Whether it's reporting bugs, suggesting new features, or submitting pull requests, your contributions help improve the project for everyone.

### Bug Reports

If you encounter any bugs or issues, please open a new issue on the GitHub repository, providing as much detail as possible about the problem and how to reproduce it.

### Feature Requests

Have an idea for a new feature or enhancement? Feel free to submit a feature request on the GitHub repository, explaining your suggestion and its potential benefits. Start the issue title with [Feature Request].

### Pull Requests

Interested in contributing code to pyrheadb? Great! Please follow these steps:

1. Fork the pyrheadb repository.
2. Create a new branch for your feature or bug fix.
3. Make your changes and ensure all tests pass.
4. Submit a pull request, describing your changes and their purpose.

### License

pyrheadb is licensed under the MIT License. See the [LICENSE](https://github.com/sib-swiss/rheadb/blob/main/LICENSE) file for details.



