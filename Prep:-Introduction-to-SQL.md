# **Introduction**

For this **Introduction to SQL** I decided to use SQLBolt, which is an interactive learning platform designed to teach SQL to both technical and non-technical users. 

Before starting the lessons that this platform offers, it is important to make a brief introduction about SQL.

SQL, or Structured Query Language, is a language that allows users to query, manipulate, and transform data from a relational database. SQL databases are widely used for their simplicity, scalability, and safe storage, making them ideal for millions of websites and mobile applications.

It's worth noting that there are several popular SQL databases available, including SQLite, MySQL, Postgres, Oracle, and Microsoft SQL Server. Although all of them support the common SQL language standard, each implementation can differ in the additional features and storage types it supports.

Before learning SQL syntax, it's important to understand what a relational database is. A relational database is a collection of related tables, similar to an Excel spreadsheet, with a fixed number of named columns (the attributes or properties of the table) and any number of rows of data.

At my university, I already developed a project where I implemented an information system that allows customers to contact potential maintenance service providers through a relational database. The system includes an application that offers different user profiles (customer and professional) and allows them to take advantage of the system's functionalities in a controlled manner through an account.

After this introduction let's move into the Lesson 1.

# **Lesson 1 - SELECT queries 101**

This lesson explains the basics of writing SQL SELECT statements or queries to retrieve data from a SQL database. It describes a query as a statement that specifies the data to be retrieved, the location of the data in the database, and any transformations to be applied before returning the data. It also introduces the concept of a table in SQL, which is considered a type of entity, with each row in the table being an instance of that entity. The columns in the table represent the common properties shared by all instances of the entity.

Additionally, it then illustrates the use of SELECT statements with some examples. 

It was introduced the use of the "*" shorthand, which is particularly useful for inspecting a table by returning all the data at once. An example as provided of this type of query as well.

# **Lesson 2 - Queries with constraints (Pt. 1)**

The lesson explains how to filter specific results from a SQL database table by using a WHERE clause in the SELECT statement. The WHERE clause applies to each row of data by checking specific column values to determine whether it should be included in the results or not. The lesson also provides examples of useful operators that can be used for numerical data, such as the standard numerical operators (=, !=, <, <=, >, >=) and the BETWEEN, NOT BETWEEN, IN, and NOT IN operators.

![imagem](https://user-images.githubusercontent.com/110473841/231274462-66f871ec-54f9-4fcc-8cdf-ec4913628710.png)

By using clauses to constrain the set of rows returned, the results become more manageable to understand, and the query runs faster due to the reduction in unnecessary data being returned. Additionally, while SQL doesn't require keywords to be capitalized, doing so is a convention that helps distinguish SQL keywords from column and table names, making queries easier to read.

# **Lesson 3 - Queries with constraints (Pt. 2)**

This lesson covers the different operators that can be used in WHERE clauses with text data in SQL. These operators include case-sensitive and case-insensitive string comparisons, string inequality comparisons, and wildcard pattern matching. 

The lesson also notes that strings must be quoted in SQL queries. While database implementations can efficiently use these operators, full-text search is better handled by dedicated libraries such as Apache Lucene or Sphinx.

![imagem](https://user-images.githubusercontent.com/110473841/231277248-a05d66b3-ed5e-4233-a2b4-c96e506ee8d8.png)

# **Lesson 4 - Filtering and sorting Query results**

In SQL, the DISTINCT keyword can be used to discard duplicate rows with the same column value. 

The ORDER BY clause can be used to sort the results of a query by a given column in ascending or descending order, and the LIMIT and OFFSET clauses can be used to specify a subset of the results to return. 

These clauses can improve query performance by processing and returning only the requested content. 

