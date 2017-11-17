### Overview
The requirement to use virtualenv is due to the different versions deployed in the SAP Application Server landscape.

This page will detail how the virtualenv was created. The requirement is to install the virtualenv and install all of the required packages from local source. There is no internet connection, hence the traditional _**pip install**_  will not work.

Detailed Information:

[pip Detailed Information](https://pip.pypa.io/en/latest/reference/pip_install/#requirements-file-format)

[pip How To](https://stackoverflow.com/questions/7225900/how-to-pip-install-packages-according-to-requirements-txt-from-a-local-directory)

```SHELL
## Create the virtual environment 
virtualenv xlsx_conv

# Install the required packages 
# example: source /py_scripts/xlsx_conv/bin/activate 
source $(virtualenv location)/bin/activate
pip install -r /py_scripts/requirements.txt

```

The requirements file contains the following information

```SHELL
--no-index 
--find-links=/py_scripts/src/
lxml == 4.1.0
jdcal == 1.3
et_xmlfile == 1.0.1
openpyxl == 2.4.9
```

