Welcome to the Bluecat-Proteus-import-export wiki!

# Bluecat network Proteus for quick import, export, changes, listing
create a bulk import export script for the Proteus IPAM (IP address manager) of Bluecat Network.
written in Powershell 
## what you will need before to start the script
* Proteus IP management of BlueCat network
* the import-export script
* create an API user on GUI IPAM Proteus
* the Proteus must allow the IP of the device accessing the server through API
* create the csv file with the commands. (default is "myimportexportfilename.ps" => "myimportexportfilename.csv" ) 
* check that the 'user's field' in the csv field are the same as in the IPAM-Proteus.

Again: the self-defined user's fields in the csv file should be the same as in the Proteus ! Example if you insert in the csv file the field "VLAN" as a device's property in the Proteus device' object should have the new field 'VLAN' (Ask your Administrator).

## Info
log file: by default the log file will have the same name as the script file. You can change the option with command file.
output file: by default the log file will have the same name as the script file. You can change the option with command file. 

## Usage
If you omit some option a prompt will ask you
``<file>.ps [-level] [-ip <ip>] [-help] [-commands <input file name>] [-output <output file name>] [-user <APIusername>] [-password <password>]``

## CSV format
* '#' at the begining means comment. This line will be ignored. So you can fix the order of the fields in the actions. This allow you the create the csv from any Tabulator programs like Excel, open office, ....
* Most of the time the names of the fields in the TITEL are the same as defined in the Proteus.
* The field 'action' (see Format) allows to do some different actions. 
## Format
* the format is comma separated
* when you have a list of IP it is separated with ";" in order to differenciate it from ','
* you need at least:
** a line with CONFIG-NAME,...
** a line with TITLE....
** an line with actions,....
* CONFIG-NAME will set your default configuration you are working for the commands which need it
``action,parameter1,prameter2,parameter3,parameter4,parameterX,...``
* Option 'action': always first. If 'action' contains '_FORCE' that means deleted if it exists
* 'TITLE' the line is treated as title and give the order of the actions' fields. So it format the action lines 
possible actions
> CONFIG-NAME,ADD_IP,ADD_IP_FORCE,MODIFY_IP,DEL_IP,ADD_SUBNET,ADD_SUBNET_FORCE
,MODIFY_SUBNET,ADD_DEVICE,ADD_DEVICE_FORCE,DEL_DEVICE,MODIFY_DEVICE,ADD_TAG,MODIFY_TAG
,SEARCH_SUBNET,LIST_DEVICES,LIST_IPS,COMMENT_OUTPUT

# action in developement
DEL_SUBNET,LIST_DEVICE_WITHOUT_IP,LISTTAGS

# Examples
Before to use I added some new fields and device'types like 
* in IP4Network : 'description,vlan'
* in IP4Address : 'description,virtual'
* in Tags : 'description,usedby,last-seen,alternative-name'
* in device'types: 'printer,PC'
Look at the csv example of IPAM-import_export.csv
