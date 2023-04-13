# **Introduction**
***

For this **Introduction to SQL** I decided to use [SQLBolt](https://sqlbolt.com/), which is an interactive learning platform designed to teach SQL to both technical and non-technical users. 

Before starting the lessons that this platform offers, it is important to make a brief introduction about SQL.

SQL, or Structured Query Language, is a language that allows users to query, manipulate, and transform data from a relational database. SQL databases are widely used for their simplicity, scalability, and safe storage, making them ideal for millions of websites and mobile applications.

It's worth noting that there are several popular SQL databases available, including SQLite, MySQL, Postgres, Oracle, and Microsoft SQL Server. Although all of them support the common SQL language standard, each implementation can differ in the additional features and storage types it supports.

Before learning SQL syntax, it's important to understand what a relational database is. A relational database is a collection of related tables, similar to an Excel spreadsheet, with a fixed number of named columns (the attributes or properties of the table) and any number of rows of data.

At my university, I already developed a project where I implemented an information system that allows customers to contact potential maintenance service providers through a relational database. The system includes an application that offers different user profiles (customer and professional) and allows them to take advantage of the system's functionalities in a controlled manner through an account.

After this introduction let's move into the Lesson 1.

# **[SQL Lesson 1](https://sqlbolt.com/lesson/select_queries_introduction) - SELECT queries 101**
***

This lesson explains the basics of writing SQL SELECT statements or queries to retrieve data from a SQL database. It describes a query as a statement that specifies the data to be retrieved, the location of the data in the database, and any transformations to be applied before returning the data. It also introduces the concept of a table in SQL, which is considered a type of entity, with each row in the table being an instance of that entity. The columns in the table represent the common properties shared by all instances of the entity.

Additionally, it then illustrates the use of SELECT statements with some examples. 

It was introduced the use of the "*" shorthand, which is particularly useful for inspecting a table by returning all the data at once. An example as provided of this type of query as well.

![imagem](https://user-images.githubusercontent.com/110473841/231309165-2f27d0b0-ccf9-4fb1-ba39-1dd03549de18.png)


# **[SQL Lesson 2](https://sqlbolt.com/lesson/select_queries_with_constraints) - Queries with constraints (Pt. 1)**
***

The lesson explains how to filter specific results from a SQL database table by using a WHERE clause in the SELECT statement. 

![imagem](https://user-images.githubusercontent.com/110473841/231309270-b02cf4a1-b809-46b4-ad16-383a8c4b7f8d.png)

The WHERE clause applies to each row of data by checking specific column values to determine whether it should be included in the results or not. The lesson also provides examples of useful operators that can be used for numerical data, such as the standard numerical operators (=, !=, <, <=, >, >=) and the BETWEEN, NOT BETWEEN, IN, and NOT IN operators.

![imagem](https://user-images.githubusercontent.com/110473841/231274462-66f871ec-54f9-4fcc-8cdf-ec4913628710.png)

By using clauses to constrain the set of rows returned, the results become more manageable to understand, and the query runs faster due to the reduction in unnecessary data being returned. Additionally, while SQL doesn't require keywords to be capitalized, doing so is a convention that helps distinguish SQL keywords from column and table names, making queries easier to read.

# **[SQL Lesson 3](https://sqlbolt.com/lesson/select_queries_with_constraints_pt_2) - Queries with constraints (Pt. 2)**
***

This lesson covers the different operators that can be used in WHERE clauses with text data in SQL. These operators include case-sensitive and case-insensitive string comparisons, string inequality comparisons, and wildcard pattern matching. 

![imagem](https://user-images.githubusercontent.com/110473841/231309322-584a54fa-c3dc-43dd-9178-79692ef863cc.png)

The lesson also notes that strings must be quoted in SQL queries. While database implementations can efficiently use these operators, full-text search is better handled by dedicated libraries such as Apache Lucene or Sphinx.

![imagem](https://user-images.githubusercontent.com/110473841/231277248-a05d66b3-ed5e-4233-a2b4-c96e506ee8d8.png)

# **[SQL Lesson 4](https://sqlbolt.com/lesson/filtering_sorting_query_results) - Filtering and sorting Query results**
***

In SQL, the DISTINCT keyword can be used to discard duplicate rows with the same column value. 

![imagem](https://user-images.githubusercontent.com/110473841/231309424-6f3955d2-3201-497c-8dd1-1ffe25b30109.png)

The ORDER BY clause can be used to sort the results of a query by a given column in ascending or descending order, and the LIMIT and OFFSET clauses can be used to specify a subset of the results to return. 

![imagem](https://user-images.githubusercontent.com/110473841/231309453-fc834226-f79f-4531-97e4-5423970abae6.png)


These clauses can improve query performance by processing and returning only the requested content. 

# **[SQL Review](https://sqlbolt.com/lesson/select_queries_review) - Simple SELECT Queries**
***

This **SQL Review** was design to practice a bit more SQL queries.

# **[SQL Lesson 6](https://sqlbolt.com/lesson/select_queries_with_joins) - Multi-table queries with JOINs**
***

The lesson discuss the concept of database normalization, which involves breaking down entity data into multiple tables to minimize duplicate data and allow for independent growth. Multi-table queries are needed to retrieve information about an entity that is stored across multiple tables. 

Tables that share information about a single entity should have a primary key that identifies that entity uniquely across the database. 

The lesson also introduces the INNER JOIN clause, which matches rows from two separate tables that have the same key to create a result row with combined columns from both tables. The other clauses we learned previously are then applied to the joined tables. The term "INNER JOIN" and "JOIN" can be used interchangeably, but the former is used to make queries easier to read when other types of joins are introduced.

![imagem](https://user-images.githubusercontent.com/110473841/231309520-75d1a2fb-58ff-4198-acff-d2468a400b7a.png)


# **[SQL Lesson 13](https://sqlbolt.com/lesson/inserting_rows) - Inserting rows**
***

In this lesson, it was talked about SQL schemas and how they describe the structure of each table in a database, including the data types that each column of the table can contain. The fixed structure of the schema allows the database to be efficient and consistent despite storing millions or even billions of rows.

When adding new data to a database, we need to use an INSERT statement, which declares which table to write into, the columns of data that we are filling, and one or more rows of data to insert. Each row of data we insert should contain values for every corresponding column in the table. We can insert multiple rows at a time by listing them sequentially. 

![imagem](https://user-images.githubusercontent.com/110473841/231309602-8307cd53-2c2e-4d2a-b013-e57be69b6e0c.png)

We can also insert rows with only the columns of data we have by specifying them explicitly, but the number of values must match the number of columns specified.

![imagem](https://user-images.githubusercontent.com/110473841/231309633-8ca3db74-6fca-4362-ab52-278a45d5cc84.png)


Furthermore, we can use mathematical and string expressions with the values that we are inserting, which can be useful to ensure that all data inserted is formatted in a certain way. Using INSERT statements in this way is forward compatible, which means that if we add a new column to the table with a default value, no hardcoded INSERT statements will have to change to accommodate that change.

# **[SQL Lesson 14](https://sqlbolt.com/lesson/updating_rows): Updating rows**
***

In this lesson, it was talked about updating rows in a SQL database. The UPDATE statement is used to modify existing data, and it requires us to specify the table, columns, and rows that we want to update. The values that we update have to match the data type of the columns in the table schema.

![imagem](https://user-images.githubusercontent.com/110473841/231309671-948d50e6-ee4e-472b-b889-d5a778255f42.png)


The UPDATE statement works by taking multiple column/value pairs and applying those changes to each and every row that satisfies the constraint in the WHERE clause. It's important to be careful when constructing UPDATE statements because mistakes can cause unintended changes to the database.

One helpful tip is to always write the constraint first and test it in a SELECT query to make sure we are updating the right rows, and only then writing the column/value pairs to update. This can prevent mistakes such as updating the wrong set of rows in a production database or accidentally leaving out the WHERE clause, which would cause the update to apply to all rows.

# **[SQL Lesson 15](https://sqlbolt.com/lesson/deleting_rows): Deleting rows**
***

In this lesson, you learn about deleting data from a database using the DELETE statement. The DELETE statement is used to delete one or more rows from a table based on a specified condition.

![imagem](https://user-images.githubusercontent.com/110473841/231309714-d3a6bbfe-840b-4a37-a3a2-b35194e428bc.png)

To delete data from a table, you need to specify the name of the table and the condition that specifies which rows to delete. If you omit the WHERE clause, then all rows in the table are deleted.

It's important to exercise caution when deleting data from a table since it's easy to accidentally delete data that you didn't intend to. To avoid this, you can use a SELECT statement with the same WHERE condition first to verify that you're selecting the correct rows before executing the DELETE statement.

It's also recommended to have a backup of your database before executing any DELETE statements to ensure that you can recover your data if something goes wrong.

# **[SQL Lesson 16](https://sqlbolt.com/lesson/creating_tables) - Creating tables**
***



In this lesson, the topic covered is creating tables in a database. To create a new table, you can use the CREATE TABLE statement, which defines the table schema that consists of a series of columns. 

![imagem](https://user-images.githubusercontent.com/110473841/231308403-ce1c8547-937b-4cbe-8df7-269a7f282059.png)

Each column has a name, a data type, an optional table constraint, and an optional default value. If there's already a table with the same name, you can use the IF NOT EXISTS clause to suppress the error and skip creating a table if it already exists.

Different databases support different data types, but the most common ones include numeric, string, date, boolean, and binary data types.

![imagem](https://user-images.githubusercontent.com/110473841/231308607-a5b4e3f6-c1b2-4c0d-91e5-fd41c2e71ba2.png)


Table constraints are additional constraints that you can add to each column to limit the values that can be inserted into that column. 

![imagem](https://user-images.githubusercontent.com/110473841/231308674-1f5970f0-fa62-493b-9d0f-ca7539889e1f.png)

# **[SQL Lesson 17](https://sqlbolt.com/lesson/altering_tables) - Altering tables**
***

The ALTER TABLE statement in SQL provides the ability to modify tables and database schemas to accommodate changes to data over time. One way to use ALTER TABLE is to add new columns to an existing table. The syntax for adding columns is similar to creating new rows in the CREATE TABLE statement. 

![imagem](https://user-images.githubusercontent.com/110473841/231310050-6d1a2e27-2d3c-45fd-973b-9f1165cbe48e.png)

It's important to specify the data type of the column along with any constraints or default values that should be applied to both existing and new rows. Some databases, like MySQL, also allow you to specify where to insert the new column using FIRST or AFTER clauses.

Another way to modify tables using ALTER TABLE is to remove columns. This is done by specifying the column to drop. However, it's important to note that not all databases support this feature. In some cases, creating a new table and migrating the data over may be necessary.

![imagem](https://user-images.githubusercontent.com/110473841/231310157-ccffc2d3-8ead-49df-bc10-ec6a6e69aa8f.png)

Finally, if you need to rename a table itself, you can do that using the RENAME TO clause of the ALTER TABLE statement. It's important to check the specific syntax and options for your particular database implementation, as different databases may have different methods of modifying tables.

![imagem](https://user-images.githubusercontent.com/110473841/231310195-771efc88-136e-4514-9796-b6d60b9def20.png)

# **[SQL Lesson 18]() - Dropping tables**
***

The lesson is about dropping tables in SQL. If you want to remove an entire table along with its data and metadata, you can use the DROP TABLE statement. This statement removes the table schema from the database entirely. 

![imagem](https://user-images.githubusercontent.com/110473841/231310708-6aadc56b-8635-4413-8a7f-dccfadecd442.png)

Here, "mytable" is the name of the table that you want to drop. The IF EXISTS clause is used to suppress the error that occurs when the specified table does not exist. If you have another table that is dependent on columns in the table you are removing (for example, with a FOREIGN KEY dependency), you will have to either update all dependent tables first to remove the dependent rows or remove those tables entirely.

It is important to note that dropping a table removes all of its data and schema, so you should be careful when using this statement. It is also recommended to consult the database documentation before proceeding, as different databases may have their own syntax and rules for dropping tables.

# **Conclusion**
***

In fact, not all of the lessons on **Introduction to SQL** provided by SQLBolt were taken, but these were considered the most important for those who are starting to learn SQL. 