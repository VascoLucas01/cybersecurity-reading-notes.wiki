# **Introduction**

# **Today I Learned**

## **Database 101**

A database (DB) is an organized collection of structured information stored electronically in a computer system.

A database system has three elements:

* Database management system (DBMS)
* Data
* Associated applications: Web application

Databases have two types:

* Relational
* Non-relational

Structured Query Language (SQL) is a non-procedural, domain-specific programming language used by nearly all relational databases to query, manipulate, define data, and provide access control.

* Tables
* Primary keys
* Queries

Is SQL a programming language?

What it CAN do

* Communicate with databases

What it CANNOT do

* Build a web page or create an application

SQL is "domain-specific" language

* Python is a "general-purpose" programming language

SQL is still predominant language used when querying large databases.

Scale of SQL ranges from small SQL Express deployments to massive Oracle PL/SQL DBs that fuel enterprise systems like ERPs or eCommerce sites.

A SQL injection attack requires very little to be effective:

* Web browser
* Basic SQL knowledge
* Internet connection

## **Basic SQL Commands**

**SELECT** statements operate in read-only mode to fetch information from the specified table.

**INSERT** statement allow us to add new records to a table.

**UNION** returns results of two or more SELECT statements.

* Each SELECT statement within UNION must have the same number of columns
* The columns must also have similar data types
* The columns in each SELECT statemetn must also be in the same order

**UPDATE** will revise existing data.

These are normal SQL commands used every day by DBAs all the way down to your junior dev/analyst.

## **Injection**

Structured Query Language (SQL) Injection is a code injection technique used to modify or retrieve data from SQL databases by inserting specialized SQL statements into a typable field on the front end of a web application.

How can organizations protect themselves against SQL injection attacks?

* Web application firewall (WAFs) configured to detect SQLi
* Improving database access controls
* On the web dev side, input sanitization is the process of checking data input by users before processing it on the backend



