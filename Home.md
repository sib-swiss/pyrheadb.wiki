# Python access and analysis of RheaDB

## Table of Contents

- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [Contributing](#contributing)
- [License](#license)

## Introduction

Welcome to the rheadb project wiki! This project provides Python analysis tools for biochemical reaction database [Rhea](https://www.rhea-db.org/). The tools facilitate data retrieval, processing, and analysis for biochemical researchers and practitioners. For more information, visit the [rheadb repository](https://github.com/sib-swiss/rheadb).


## Getting Started

### Installation

To install rheadb, you can use pip:

```bash
$ pip3 install -i https://test.pypi.org/simple/ rheadb
```

### Usage

Once installed, you can use the provided Python modules to interact with biochemical reactions databases. Here's a basic example that will download the Rhea data and prepare it for the next stages of the analysis.
```python
from rheadb.RheaDB import RheaDB
rdb = RheaDB()
rdb.set_rhea_data_location('rheadata/')
rdb.set_rhea_version()
rdb.loadRhea()
```
Other usage cases are demonstrated in [Jupyter notebooks of the project](https://github.com/sib-swiss/rheadb/tree/main/examples).

### Contributing

We welcome contributions to the rheadb project! Whether it's reporting bugs, suggesting new features, or submitting pull requests, your contributions help improve the project for everyone.

### Bug Reports

If you encounter any bugs or issues, please open a new issue on the GitHub repository, providing as much detail as possible about the problem and how to reproduce it.

### Feature Requests

Have an idea for a new feature or enhancement? Feel free to submit a feature request on the GitHub repository, explaining your suggestion and its potential benefits. Start the issue title with [Feature Request].

### Pull Requests

Interested in contributing code to rheadb? Great! Please follow these steps:

1. Fork the rheadb repository.
2. Create a new branch for your feature or bug fix.
3. Make your changes and ensure all tests pass.
4. Submit a pull request, describing your changes and their purpose.

### License

rheadb is licensed under the MIT License. See the [LICENSE](https://github.com/sib-swiss/rheadb/blob/main/LICENSE) file for details.



