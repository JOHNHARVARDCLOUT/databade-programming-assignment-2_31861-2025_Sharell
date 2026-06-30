# Oracle PDB Assignment 2

**Student Name:** Sharell\
**Student ID:** 31861\
**Course:** Database Administration\
**Assignment:** Oracle PDB Assignment 2

------------------------------------------------------------------------

# Assignment Overview

This assignment demonstrates practical skills in Oracle Multitenant
Database Administration. The tasks involved creating and managing
Pluggable Databases (PDBs), creating database users, verifying
successful logins, creating and deleting a temporary PDB, accessing
Oracle Enterprise Manager (OEM), and documenting the entire process
using GitHub.

# Oracle Environment

-   **Oracle Version:** Oracle Database Express Edition (XE)
-   **Operating System:** Windows 10
-   **Tools Used:** Oracle Database XE, Oracle SQL Developer, Oracle
    Enterprise Manager (OEM), GitHub

# Task Documentation

## Task 1: Create a Pluggable Database (PDB)

-   Connected as SYSDBA.
-   Created the PDB **SH_PDB_31861_2025**.
-   Opened and verified the PDB.
-   Created the local user `sharell_plsqlauca_31861_2025`.
-   Granted CONNECT, RESOURCE, and CREATE SESSION privileges.
-   Connected using the new user.
-   Created the STUDENTS table.
-   Verified the table.

## Task 2: Create and Delete a Temporary PDB

-   Connected to CDB\$ROOT.
-   Created **SH_TO_DELETE_PDB_31861_2025**.
-   Verified the PDB.
-   Opened the PDB.
-   Closed and deleted it including datafiles.
-   Verified it was removed.

## Task 3: Oracle Enterprise Manager (OEM)

-   Accessed OEM.
-   Logged in as SYSDBA.
-   Verified the Oracle environment.
-   Viewed the created PDB.
-   Verified the database instance.

# Challenges and Solutions

-   ORA-65040: Switched to CDB\$ROOT.
-   ORA-65096: Created a local user instead of a common user.
-   ORA-00922: Corrected SQL syntax.
-   FILE_NAME_CONVERT errors: Corrected file paths.
-   Connection issues: Used the correct PDB service.

# Lessons Learned

-   Creating and managing PDBs.
-   Creating users and granting privileges.
-   Managing Oracle containers.
-   Using Oracle Enterprise Manager.
-   Documenting work using GitHub.

# Repository Structure

``` text
oracle_pdb_assignment2_31861_sharell/
├── README.md
└── screenshots/
    ├── pdb_creation.png
    ├── user_creation.png
    ├── user_login.png
    ├── temporary_pdb_creation.png
    ├── temporary_pdb_deletion.png
    └── oem_dashboard.png
```

# Integrity Statement

> I confirm that this assignment represents my own practical work,
> screenshots, and documentation. All external resources consulted have
> been properly acknowledged.
