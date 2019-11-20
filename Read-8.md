Read 08: SQL
Introduction to SQL
SQL, or Structured Query Language, is a language designed to allow both technical and non-technical users query, manipulate, and transform data from a relational database.

To retrieve data from a SQL database, we need to write SELECT statements, which are often colloquially refered to as queries. A query in itself is just a statement which declares what data we are looking for, where to find it in the database, and optionally, how to transform it before it is returned.

In order to filter certain results from being returned, we need to use a WHERE clause in the query. The clause is applied to each row of data by checking specific column values to determine whether it should be included in the results or not.

To help with this, SQL provides a way to sort your results by a given column in ascending or descending order using the ORDER BY clause. When an ORDER BY clause is specified, each row is sorted alpha-numerically based on the specified column's value.

In SQL, the database schema is what describes the structure of each table, and the datatypes that each column of the table can contain.

When inserting data into a database, we need to use an INSERT statement, which declares which table to write into, the columns of data that we are filling, and one or more rows of data to insert.

In addition to adding new data, a common task is to update existing data, which can be done using an UPDATE statement.

When you have new entities and relationships to store in your database, you can create a new database table using the CREATE TABLE statement.

SQL provides a way for you to update your corresponding tables and database schemas by using the ALTER TABLE statement to add, remove, or modify columns and table constraints.

In some rare cases, you may want to remove an entire table including all of its data and metadata, and to do so, you can use the DROP TABLE statement, which differs from the DELETE statement in that it also removes the table schema from the database entirely