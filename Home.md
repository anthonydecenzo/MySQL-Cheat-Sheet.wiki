**Welcome to the MySQL-Cheat-Sheet wiki!**
This repository serves as a wiki for both common and uncommon MySQL statements, so developers can efficiently create SQL queries!

## MySQL data types
MySQL's data types can be split into three categories, which are:
1. Numeric - (INT, TINYINT, SMALLINT, MEDIUMINT, BEGINT, FLOAT(M,D), DOUBLE(M,D), DECIMAL(M,D))
2. Date and Time - (DATE, DATETIME, TIMESTAMP, TIME, YEAR(M))
3. String Types - (CHAR, VARCHAR, BLOG or TEXT, TINYBLOB or TINYTEXT, MEDIUMBLOB or MEDIUMTEXT, LONGBLOB or LONGTEXT, ENUM)

## Numeric
**Signed**
* INT - `(-2147483648 to 2147483647)`
* TINYINT - `(-128 to 127)`
* SMALLINT - `(-32768 to 32767)`
* MEDIUMINT - `(-8388608 to 8388607)`
* BIGINT - `(-9223372036854775808 to 9223372036854775807)`

**Unsigned**

* INT - `(0 to 4294967295)`
* TINYINT - `(0 to 255)`
* SMALLINT - `(0 to 65535)`
* BIGINT - `(0 to 18446744073709551615)`

## Date and Time

## Database statements
* Create database
`CREATE DATABASE database_name;`

* Delete database
`DROP DATABASE database_name;`

## Table statements
* Create table
`CREATE TABLE table_name(columnOne_name columnOne_datatype, columnTwo_name columnTwo_datatype);`

* Delete table
`DROP TABLE table_name;`

