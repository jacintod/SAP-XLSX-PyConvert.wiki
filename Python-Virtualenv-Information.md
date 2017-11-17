### Overview
The requirement to use virtualenv is due to the different versions deployed in the SAP Application Server landscape.

This page will detail how the virtualenv was created. The requirement is to install the virtualenv and install all of the required packages from local source. There is no internet connection, hence the traditional _**pip install**_  will not work.

```SHELL
## Create the virtual environment 
virtualenv xlsx_conv

## Install the required packages 
#example: source /py_scripts/xlsx_conv/bin/activate 
source $(virtualenv location)/bin/activate
pip install -r /py_scripts/requirements.txt

```
