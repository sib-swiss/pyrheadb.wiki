# Python access and analysis of RheaDB

## Table of Contents

- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [Contributing](#contributing)
- [License](#license)

## Introduction

Welcome to the pyrheadb project wiki! This project provides Python analysis tools for the biochemical reaction database [Rhea](https://www.rhea-db.org/). The tools facilitate data retrieval, processing, and analysis for biochemical researchers and practitioners. For more information, visit the [pyrheadb repository](https://github.com/sib-swiss/pyrheadb).


## Getting Started

### Installation

To install python, go to [python.org](https://www.python.org/downloads/).

To install pip, follow instructions at [pip page](https://pip.pypa.io/en/stable/installation/).

Before using pyrheadb, set the location where the downloaded RheaDB folder will be stored (account for approx 1Gb).
The location has to be set in your .bashrc as an environment variable. 
Open your bashrc
```bash
vim ~/.bashrc
```

Add
```bash
alias pyrheadb='/path/to/your/pyrheadb.py'
export RHEADB_LOC=/your/desired/rheadb/location/
```
to your ~/.bashrc. 

Do not forget to source!
```
source ~/.bashrc
```
Alternatively, export RHEADB_LOC=/your/desired/rheadb/location/ in each new terminal window.

Another alternative **after the installation is completed** is to set the location when the RheaDB class is instantiated:
```python
# Do not run it at this point in installation!
rdb = RheaDB(rhea_versions_folder_location="/your/desired/rheadb/location/")
```

For the following installation, please, use pip and virtual environment created with **virtualenv**. In our tests, conda installations were unstable.
```bash
pip install virtualenv
```

Go to the folder where your environment for pyrheadb will be stored.
```bash
cd /your/path/to/env/folder
```

Create virtual environment.
```bash
virtualenv pyrheadbenv
```

Activate virtual environment.
```bash
source ./pyrheadbenv/bin/activate
```

Clone pyrheadb from git to access Jupyter notebooks.
```bash
git clone https://github.com/sib-swiss/pyrheadb.git
```

To install pyrheadb, use pip:
```bash
pip install pyrheadb
```

To use jupyter lab,add kernel.
```bash
python -m ipykernel install --user --name=pyrheadbenv
```

Start jupyter lab
```bash
jupyter lab
```

### Usage

Once installed, you can use the provided Python modules to interact with biochemical reaction databases. Here's a basic example that will download the Rhea data and prepare it for the next stages of the analysis.
```python
from pyrheadb.RheaDB import RheaDB
rdb = RheaDB()
```
Note that you can select a location for rheadata folder such that you can share the downloaded version of Rhea between your projects.
```python
rdb = RheaDB(rhea_version=133, rhea_versions_folder_location="/your/desired/rheadb/location/")
```
When you instantiate the class without a defined Rhea version the latest version of RheaDB will be used.

Usage cases are demonstrated in [Jupyter notebooks of the project](https://github.com/sib-swiss/pyrheadb/tree/main/examples).
You can download the Jupyter notebooks from the git page and run them using the _pyrheadbenv_ environment.

## Applications
pyrheadb can be used for a variety of applications related to the analysis and integration of the biochemical reactions of Rhea database.
Examples of the applications are presented in the [Jupyter notebooks](https://github.com/sib-swiss/pyrheadb/tree/main/examples) and can be summarized as follows:
1. Formatting the Rhea data
2. Linking the Rhea data based on the common identifiers between tables
3. Creating a network graph that can be analyzed and navigated using common network analysis tools ([networkx](https://networkx.org/))
```python
"""
This example shows how to get all inchikeys of the compounds, disconnected from the main metabolism cluster of Rhea reaction network
"""
from pyrheadb.RheaDB import RheaDB
from pyrheadb.ReactionNetwork import ReactionNetwork
rdb = RheaDB()
rxnnet = ReactionNetwork(rdb, type='inchikey')
comps = rxnnet.get_disconnected_compounds()
```
4. Creating reaction SMARTS from rhea reactions based on Atom Mapping ([rxnmapper](https://github.com/rxn4chemistry/rxnmapper))
```python
"""
This example shows how to generate SMARTS.json and SMARTS.tsv in rhea RHEADB_LOC
"""
from pyrheadb.RheaDB import RheaDB
from pyrheadb.ReactionSmartsConverter import ReactionSmartsConverter
rdb = RheaDB()
converter = ReactionSmartsConverter(rdb)
converter.convert_all_rhea_smiles_to_smarts()
```
5. Applying Rhea reaction SMARTS to compounds and generating reactions
```python
"""
This example shows how to predict reaction for an input substrate based on the Rhea SMARTS templates
"""
from pyrheadb.RheaDB import RheaDB
from pyrheadb.ReactionPrediction import ReactionPrediction
rdb = RheaDB()
predictor = ReactionPrediction(rhea_db)

input_string = "CCC=O,C(C)CC(=O)[O-]"
substrates = input_string.split(',')
df_predicted = predictor.predict_reactions(substrates)
df_predicted.to_csv(f'predicted_reactions_{input_string}.tsv', sep='\t', index=False)
```
## CLI

For creating reaction SMARTS
```python
pyrheadb --smarts
```
For predicting reactions from substrates based on SMARTS
```terminal
pyrheadb --predict --substrates CCC=O
```

For detecting disconnected compounds
```terminal
pyrheadb --dxd_compounds --network_type inchikey
```
## Contributing

We welcome contributions to the pyrheadb project! Whether it's reporting bugs, suggesting new features, or submitting pull requests, your contributions help improve the project for everyone.

## Bug Reports

If you encounter any bugs or issues, please open a new issue on the GitHub repository, providing as much detail as possible about the problem and how to reproduce it.

## Feature Requests

Have an idea for a new feature or enhancement? Feel free to submit a feature request on the GitHub repository, explaining your suggestion and its potential benefits. Start the issue title with [Feature Request].

## Pull Requests

Interested in contributing code to pyrheadb? Great! Please follow these steps:

1. Fork the pyrheadb repository.
2. Create a new branch for your feature or bug fix.
3. Make your changes and ensure all tests pass.
4. Submit a pull request, describing your changes and their purpose.

## License

pyrheadb is licensed under the MIT License. See the [LICENSE](https://github.com/sib-swiss/rheadb/blob/main/LICENSE) file for details.



