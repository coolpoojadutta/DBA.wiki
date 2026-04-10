# Oracle Inventory: It is a central directory that keeps track of all Oracle software installed on a server. 
  • Contents: (ContentsXML, logs, oraInst.loc, orainstRoot.sh)
1) Metadata about installed Oracle products.
2) Information used by Oracle Universal Installer (OUI) and patching tools (like OPatch).
3) Logs of installation and patch history.
4) Oracle home location, base location.
5) Global directory that has all the information about the oracle products, versions are store.
- Location: /u01/app/oraInventory

# Oracle Base: Root directory under which all Oracle software installations and diagnostic files are organized.
  • Contents: 
 1) Subdirectories for different Oracle Homes.
 2) Automatic Diagnostic Repository (ADR) data (alert logs, trace files, incident reports).
 3) Installation configuration files for multiple Oracle products.
 4) Oracle software, configuration files. 
- Location: /u01/app/oracle.

# Oracle Home
1) Oracle software, contains tools like NETMGR, EXPDP, IMPDP etc.


# Orainstaroot.sh::   
Changing permissions of /u01/app/oraInventory. 
Adding read, write permissions for group. Removing read, write, execute permissions for world.
Changing groupname of /u01/app/oraInventory to oinstall.

# Root.sh ::
👍 set environment variable (oracle sid, oracle base, oracle home path (oracle software script tools) 
The following environment variables are set as:
    ORACLE_OWNER= oracle
    ORACLE_HOME=  /u01/app/oracle/product/19.0.0/dbhome_1

👍 create /etc/oratab file (enters Sid and home location) 
Entries will be added to the /etc/oratab file as needed by Database Configuration Assistant when a database is created




