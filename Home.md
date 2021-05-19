

## Task description

Suppose that is given relational table USAGES which contains facts of some services usages by different clients.   
Picture1.png illustrates this table which is stored in schema USAGE_MGMT. It is part of data warehouse so it is filled by external 
application data once a month.<br>
It’s necessary to implement Bill Calculation solution for preparation of Bills for clients, 
by reading of USAGES table and filling the tables in BILL_CALC schema as on Picture2.png, to have 
calculation results detailed in three levels hierarchy.<br><br>
Solution should be implemented by DB stored package(s). It has to allow launching of Bill 
Calculation process for particular month and year, for single or all client(s). 
Solution shall be applicable for mass calculation process, assuming USAGES table can contain 
billions of records for different clients and usage dates. Process shall not stop if PRICE 
column is empty for some usage record, but error should be logged and calculation process must 
continue for next client.<br><br>
Assuming USAGE_MGMT and BILL_CALC schemas are in different Oracle DB instances and sys/dba admin 
rights are granted for both, provide DDL scripts for necessary DB entities creation, including 
(but not limited to) DB link, Grants, Packages specifications and bodies, Table Indexes etc.

## Solutions

There are several different options that can be used for APIs to support creating bills by PLSQL.
To run solution you have to start in SQL Plus next scripts. It is important to answer following questions before
solution can be started and applied:
1. Are databases for USAGES and BILL_TOTAL, BILL_SUBTOTAL and BILL_ITEM different or not?
If they are in the same database, then locally suffixed PL/SQL procedures can be used. If not, 
than is suggested to use procedures with Remote keyword in its name and static or dynamic database link 
usage. This link is used during direct session from the first to the second database instance (instance that contains BILL_* tables).

**Please, until this wiki page would have been finished, use descriptions in comments of the _Solution3.sql_ and  _Solution3_procs_pkg.sql_ files.**

Solution files are:
1. Solution3.sql
1. Solution3_procs_bcu_api_pkg.sql
1. Solution3_types_for_rows.sql
1. Solution3_procs_pkg.sql.

Start the file _@Solution3.sql_ or _start Solution3.sql_ in SQL Plus. Follow noted descriptions and directions for user connection in the Solution3.sql file's comments during manual execution of the Solution3.sql.

## LICENCE: 
The licensing rules from the 'license.txt' or '..\license.txt' file apply to this file, solution and its parts.
<br><br>
MV


