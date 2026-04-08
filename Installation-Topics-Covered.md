# Oracle Inventory: It is a central directory that keeps track of all Oracle software installed on a server.
  • Contents: 
1) Metadata about installed Oracle products.
2) Information used by Oracle Universal Installer (OUI) and patching tools (like OPatch).
3) Logs of installation and patch history.
4) Oracle home location, base location.
- Location: /u01/app/oraInventory

# Oracle Base: Root directory under which all Oracle software installations and diagnostic files are organized.
  • Contents: 
 1) Subdirectories for different Oracle Homes.
 2) Automatic Diagnostic Repository (ADR) data (alert logs, trace files, incident reports).
 3) Installation configuration files for multiple Oracle products.
- Location: /u01/app/oracle.