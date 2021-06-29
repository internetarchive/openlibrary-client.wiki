## Pre requisites

- Python 3.7 + (can be verified by `python--version`)
- If you want to parse MARC, follow [these steps as well](https://github.com/internetarchive/openlibrary-client#installation)

## Setup

- Clone the repository and `cd` into the cloned folder

```bash
git clone git@github.com:internetarchive/openlibrary-client.git
cd openlibrary-client
```

- Create a virtual environment to avoid polluting the global python install. There are many ways to create a virtual environment using python (virtual env, poetry and pipenv are the popular options). We will be using virtual env since its usually installed by default.

```bash
python -m venv openlibrary-client-venv
```

this will create a folder called `openlibrary-client-venv`. This folder includes a fully independent python environment (including the python binary which would be at `openlibrary-client-venv/bin/python`)

- Now we need to activate this virtual environment. Run this command from the root of the cloned project

```bash
source ./openlibrary-client-venv/bin/activate # on linux/mac OS
```

if on windows, run

```powershell
openlibrary-client-venv\bin\Activate.ps1
```

- Verify the virtual environment is active by checking the output of `which python`. It should point to `openlibrary-client-venv`
- Now that the virtual environment is activated, install the package requirements

```bash
pip install -r requirements.txt
pip install -r requirements-dev.txt
```

- Install the open library client in the virtual environment

```bash
python setup.py install
```

this will install the open library client to `openlibrary-client-venv/bin/ol`.

## Running

- The cli is installed, configure credentials by following steps from [here](https://github.com/internetarchive/openlibrary-client#configuration)
- To check the python package, start a python interpreter and import the package and start testing

```python
>>> from olclient.openlibrary import OpenLibrary # This imports the package from the virtual environment
>>> ol = OpenLibrary()
>>> work = ol.Work.get(u'OL82586W')
>>> work.title
'Harry Potter and the Deathly Hallows'
```

- On code change, run `python setup.py install` to reinstall the package and test.

## Tests

- tests can be run using `pytest` (pytest is installed during the installation of `requirements-dev.txt`)