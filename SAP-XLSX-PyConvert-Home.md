
## Welcome to the SAP-XLSX-PyConvert wiki!

### Overview
This project contains the python script and respective libraries used in converting Microsoft Excel files to CSV files.It includes the ABAP code which is used to wrap the SM69 Operating System command in SAP, which is used to call the Python Script as a function module and can be used in other ABAP reports and processes. 

### Background 
There was a requirement to decommission a server that sent leads information via Microsoft Excel Files. 
The requirement was to have SAP Application Server(s) convert, read and process the information in the file and the perform the respective business process in SAP. 

### Environment
The environment was a hybrid environment with different Operating Systems and Applications (Non SAP). The SAP Application in this context was SAP Business Warehouse on SAP HANA hosted on a SUSE Enterprise Linux cluster. The server which was sending the leads information was on a Wintel environment. Each of the SAP Application Server environments (i.e Development, Testing, Production) were on different versions, hence the necessity of using Python _virtualenv _


 
