# **Introduction**

In the world of cybersecurity, certain vulnerabilities can have far-reaching consequences, and SQL Injection attacks are a prime example of this disproportionate impact. It is crucial for us to take a moment to recognize the seriousness of these attacks, much like we would heed the cautionary words of a new IT staff member dismissing potential risks. As sysadmins responsible for the smooth functioning of numerous internal applications, it's vital to acknowledge that several legacy applications, developed years ago when security practices weren't as rigorous, may be susceptible to SQL injection attacks. Even seemingly innocuous attempts could lead to disastrous outcomes, causing crashes and disruptions to essential systems that the organization heavily relies upon. 

This Class 39: Read SQLi with Burp Suite, WebGoat will cover several points:

* Why SQL Injection Matters
* SQL and Sysadmins
* What is SQL?
* Follow Along
* What’s a Database Table?
* What are the basic SQL Commands?
* How to create and update data with SQL?
* How to read data with SQL?
* How to delete data with SQL?

All of the topics above were based on an article that can be viewed [here](https://www.varonis.com/blog/sql-injection-identification-and-prevention-part-1).

# **Why SQL Injection Matters**

SQL (Standardized Query Language) remains the predominant method for managing data in databases, whether it's a small website with a SQLite file or a large ecommerce platform with multiple database servers. As SQL queries flow through web applications on almost every page load, attackers armed with a web browser, basic SQL knowledge, and an internet connection can exploit vulnerabilities in these applications. This exploitation can lead to unauthorized access to user data, discovery or reset of credentials, and potentially deeper network breaches. Before delving into the scarier SQL injection attacks, it's essential to review basic SQL knowledge to understand vulnerabilities and how attackers can leverage them to compromise web applications and databases.

# **SQL and Sysadmins**

It is important to have practical knowledge and experience when dealing with specific tasks as a sysadmin. There are some examples of setting up Windows Domain Servers and Exchange servers to illustrate that lack of relevant experience could lead to rejection in job applications. However, there's a concerning trend where sysadmins are often assigned to manage SQL Servers without having a solid understanding of crafting queries and manipulating data using raw SQL commands. To effectively address SQL Injection attacks and identify vulnerabilities in applications, it is crucial to have a firm grasp of SQL Basics. This knowledge ensures better security practices and better prepares sysadmins for their responsibilities.

# **What is SQL?**

Underestimating the power and complexity of SQL can lead to security issues when using web applications with a SQL database. SQL should be regarded as a full programming language, capable of performing various complex tasks. To stress the seriousness of SQL Injection attacks, it is suggested to mentally substitute "command" for "query." This reframing highlights the potential danger, illustrating that attackers could execute arbitrary commands on the server rather than simply running reports on data. Understanding the true capabilities of SQL is vital to avoid security vulnerabilities and ensure better protection for web applications and databases.

# **Follow Along**

SQL has remained relatively consistent since its inception in the early 1970s, with the fundamental language basics remaining unchanged. Although some specialized commands may vary among different database vendors and open-source options, the core principles apply across almost all systems. 

While SQLite is just about the smallest database you’ll find in everyday use (anything smaller and people just start mapping files to memory), the SQL language itself is extremely similar across systems.

# **What’s a Database Table?**

Sometimes, people compare database tables to lists that you would create if tasked with running a cheese shop at a farmers market without using computers. In a database, these lists are called tables, which serve as the fundamental building block for organizing data. Each table is essentially a list of information, and the columns within the table represent the attributes or characteristics of the items in that list. The analogy likens database tables to sheets in a spreadsheet, where each sheet is a list, and the columns in the sheet define the attributes of the listed items.

# **What are the basic SQL Commands?**

To manage data in a database, SQL commands are essential. These commands follow the CRUD principles, allowing users to Create, Read, Update, and Delete information within the tables. Many web applications and frameworks are based on these principles, creating forms to interact with the data stored in the database. Understanding these commands is crucial, as SQL Injection attacks exploit the concept of altering expected behavior to bypass security measures.

When writing SQL statements, a common convention is to capitalize the SQL command words and lowercase the words that may vary between statements, such as table names and options. This syntax convention helps ensure consistency and readability in SQL code.

# **How to create and update data with SQL?**

Data is loaded into a table with the SQL Insert command. Generically it’s structured like:

![imagem](https://github.com/VascoLucas01/cybersecurity-reading-notes/assets/110473841/27b0f2a9-d4eb-41ac-8933-bb3dade69ac7)

The SQL Update works very similarly:

![imagem](https://github.com/VascoLucas01/cybersecurity-reading-notes/assets/110473841/77a57e5b-b224-4765-81b7-a9bfddda1563)

# **How to read data with SQL?**

Data from tables is pulled out with the SELECT command.

![imagem](https://github.com/VascoLucas01/cybersecurity-reading-notes/assets/110473841/863f4921-eb70-4422-a64e-8704b2ddcdb8)


# **How to delete data with SQL?**

![imagem](https://github.com/VascoLucas01/cybersecurity-reading-notes/assets/110473841/88523813-6b51-4d5f-8374-2b4381dab508)


















# **Questions**

## **1. What is SQL injection?**

SQL injection is a type of cyber attack where malicious actors exploit vulnerabilities in a web application's input fields to manipulate the underlying SQL queries. By inserting specially crafted SQL code, the attackers can bypass security measures and gain unauthorized access to a database or even control the web application. This type of attack is prevalent and can have severe consequences, including data breaches, unauthorized data retrieval, and potential damage to the system.

## **2. Can you give an example of how a hacker could use SQL injection to gain unauthorized access?**

Original SQL query: SELECT * FROM users WHERE username='input_username' AND password='input_password';

The hacker could input the following in the username field: ' OR 1=1; --

Resulting SQL query: SELECT * FROM users WHERE username='' OR 1=1; -- ' AND password='input_password';

In this case, the injected code ' OR 1=1; -- modifies the query to return all users from the "users" table because 1=1 is always true. The double dash -- is used to comment out the rest of the original query, effectively bypassing the password check. As a result, the hacker gains unauthorized access and logs in without a valid password.

## **3. What are some ways to prevent SQL injection attacks on a web server?**

To protect against SQL injection attacks, web developers and administrators should implement the following security measures:

* **Use Parameterized Queries (Prepared Statements):** Instead of concatenating user input directly into SQL queries, use parameterized queries, which separate data from the SQL code, preventing malicious inputs from altering the query's structure.

* **Input Validation and Sanitization:** Validate and sanitize all user inputs to ensure they match expected formats and don't contain malicious code or characters.

* **Least Privilege Principle:** Ensure that the database user accounts used by the web application have minimal privileges required for their specific tasks, reducing the impact of a successful SQL injection attack.

* **Web Application Firewall (WAF):** Deploy a WAF to monitor and filter incoming web traffic, identifying and blocking potential SQL injection attempts.

* **Regular Updates and Patching:** Keep the web application, database, and related software up to date with the latest security patches to minimize vulnerabilities.

* **Error Handling and Logging:** Implement proper error handling to avoid exposing sensitive information in error messages and log all potential attack attempts for analysis and response.

* **Avoid Dynamic SQL:** Reduce the usage of dynamic SQL in favor of stored procedures, which can limit the risk of SQL injection by separating data from code.
