Schema Design in Relational Databases
1. What is Schema Design and What a Database Schema Represents

Schema design is the process of planning and organizing how data is stored in a relational database.
A database schema acts like a blueprint that defines:

Tables

Columns (fields)

Data types

Relationships

Constraints

It helps describe what data will be stored and how different data pieces relate to each other.

2. Why Schema Design Is Required Before Writing Backend Code

Schema design should be done before backend development because:

Backend logic depends on table structure and relationships

Prevents frequent database changes later

Ensures APIs are built on a stable data model

Saves time, cost, and reduces bugs

A well-designed schema makes backend code clean, predictable, and efficient.

3. Impact of Poor Schema Design

Poor schema design can cause:

Data inconsistency (duplicate or conflicting data)

Maintenance issues (hard to update or modify tables)

Scalability problems (slow queries as data grows)

Example: Storing user address repeatedly in multiple tables can lead to mismatched data.

4. Validations in Schema Design and Why Databases Enforce Them

Validations ensure data accuracy and integrity. Databases enforce them to prevent invalid data.

Common validations:

NOT NULL → Column must have a value

UNIQUE → No duplicate values

DEFAULT → Sets a default value if none is provided

PRIMARY KEY → Uniquely identifies each record

These rules protect the database from incorrect or incomplete data.

5. Difference Between Database Schema and Database Table
Database Schema	Database Table
Logical structure of the database	Stores actual data
Contains tables, relationships, constraints	Contains rows and columns
Blueprint	Actual storage unit
6. Why a Table Should Represent Only One Entity

Each table should represent only one real-world entity to:

Avoid confusion

Reduce data duplication

Make updates easier

Example:

Users table → user details only

Orders table → order details only

This follows normalization principles.

7. Why Redundant or Derived Data Should Be Avoided

Redundant data:

Increases storage usage

Causes inconsistency during updates

Derived data (like total price) should be calculated when needed, not stored.

Example:

Store price and quantity

Calculate total = price × quantity dynamically

8. Importance of Choosing Correct Data Types

Correct data types:

Improve performance

Save storage space

Prevent invalid data

Examples:

INT for numeric IDs

VARCHAR for text

DATE for dates

BOOLEAN for true/false values

Wrong data types can lead to errors, slow queries, and data loss.