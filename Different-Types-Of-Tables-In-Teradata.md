**Teradata supports different types of tables.**

-> **Permanent Table:** This is the default table and it contains data inserted by the user and stores the data permanently.

->**Volatile Table:** The data inserted into a volatile table is retained only during theuser session. The table and data is dropped at the end of the session. These tables are mainly used to hold the intermediate data during data transformation.

-> **Global Temporary Table:** The definition of Global Temporary table are persistentbut the data in the table is deleted at the end of user session.

-> **Derived Table:** Derived table holds the intermediate results in a query. Their lifetime is within the query in which they are created, used and dropped.

**Set Versus Multiset**
Teradata classifies the tables as SET or MULTISET tables based on how the duplicate records are handled. A table defined as SET table doesn’t store the duplicate records, whereas the MULTISET table can store duplicate records.

**Create Table**

CREATE TABLE command is used to create tables in Teradata.Following is the generic syntax of CREATE TABLE statement.
CREATE <SET/MULTISET> TABLE <Tablename>
< Table Options>
<Column Definitions>
<Index Definitions>;

->Table Options – Specifies the physical attributes of the table such as Journal and Fallback.
->Column Definition – Specifies the list of columns, data types and their attributes.
->Index Definition – Additional indexing options such as Primary Index, Secondary Index and Partitioned Primary Index.

**Example:**


The following example creates a table called employee with FALLBACK option. The table contains 5 columns with EmployeeNo as the Unique Primary Index.


CREATE SET TABLE EMPLOYEE,FALLBACK
(
 EmployeeNo INTEGER,
 FirstName VARCHAR(30) ,
 LastName VARCHAR(30) ,
 DOB DATE FORMAT 'YYYY-MM-DD',
 JoinedDate DATE FORMAT 'YYYY-MM-DD',
 DepartmentNo BYTEINT
)
UNIQUE PRIMARY INDEX ( EmployeeNo );

Once the table is created, you can use SHOW TABLE command to view the Definition of
the table.
SHOW TABLE Employee;
*** Text of DDL statement returned.
*** Total elapsed time was 1 second.
------------------------------------------------------------------------
CREATE SET TABLE EMPLOYEE ,FALLBACK ,
 NO BEFORE JOURNAL,
 NO AFTER JOURNAL,
 CHECKSUM = DEFAULT,
 DEFAULT MERGEBLOCKRATIO
 (
 EmployeeNo INTEGER,
 FirstName VARCHAR(30) CHARACTER SET LATIN NOT CASESPECIFIC,
 LastName VARCHAR(30) CHARACTER SET LATIN NOT CASESPECIFIC,
 DOB DATE FORMAT 'YYYY-MM-DD',
 JoinedDate DATE FORMAT 'YYYY-MM-DD',
 DepartmentNo BYTEINT)
UNIQUE PRIMARY INDEX ( EmployeeNo );

Example

The following example creates a table called employee with FALLBACK option. The table contains 5 columns with EmployeeNo as the Unique Primary Index.

CREATE SET TABLE EMPLOYEE,FALLBACK
(
 EmployeeNo INTEGER,
 FirstName VARCHAR(30) ,
 LastName VARCHAR(30) ,
 DOB DATE FORMAT 'YYYY-MM-DD',
 JoinedDate DATE FORMAT 'YYYY-MM-DD',
 DepartmentNo BYTEINT
)
UNIQUE PRIMARY INDEX ( EmployeeNo );
Once the table is created, you can use SHOW TABLE command to view the Definition of
the table.

SHOW TABLE Employee;
*** Text of DDL statement returned.
*** Total elapsed time was 1 second.
------------------------------------------------------------------------
CREATE SET TABLE EMPLOYEE ,FALLBACK ,
 NO BEFORE JOURNAL,
 NO AFTER JOURNAL,
 CHECKSUM = DEFAULT,
 DEFAULT MERGEBLOCKRATIO
 (
 EmployeeNo INTEGER,
 FirstName VARCHAR(30) CHARACTER SET LATIN NOT CASESPECIFIC,
 LastName VARCHAR(30) CHARACTER SET LATIN NOT CASESPECIFIC,
 DOB DATE FORMAT 'YYYY-MM-DD',
 JoinedDate DATE FORMAT 'YYYY-MM-DD',
 DepartmentNo BYTEINT)
UNIQUE PRIMARY INDEX ( EmployeeNo );

Drop Table
DROP TABLE command is used to drop a table. When the DROP TABLE is issued, data inthe table is deleted and the table is dropped.

Following is the generic syntax for DROP TABLE.
DROP TABLE <tablename>;

Example
The following example drops the table ‘employee’.

DROP TABLE employee;
If you run the SHOW TABLE command after this, you will get an error message stating
that the table doesn’t exist.

SHOW TABLE employee;
*** Failure 3807 Object 'employee' does not exist.
 Statement# 1, Info =0
*** Total elapsed time was 1 second.

For More Info:[Click here](https://mindmajix.com/teradata-training)
