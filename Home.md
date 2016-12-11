# About the Project

A simple implementation of the database management system for learning purposes.

The intent of the StudyDB is to demonstrate the implementation of the simplest possible, efficient implementation of the database management system. It is intended for learning purposes.

# StudyDB Architecture

The architecture of StudyDB follows the architecture of the database management system in presented in Hellerstein, Stonebraker and Hamilton paper titled ["Architecture of a Database System"](http://db.cs.berkeley.edu/papers/fntdb07-architecture.pdf).

[![The Architecture of the Database System.001.png](https://s28.postimg.org/szu960j4t/The_Architecture_of_the_Database_System_001.png)](https://postimg.org/image/q5r3skgyh/)

## Process Manager

### Admission Control

### Dispatch and Scheduling

## Client Communications Manager

### Local Client Protocols

### Remote Client Protocols

Client listener implemented using Python's SocketServer.TcpServer.

## Relational Query Processor

### Query Parsing and Authorization

### Query Rewrite

### Query Optimizer

### Plan Executor

### DDL and Utility Processing

## Transactional Storage Manager

### Access Methods

### Buffer Manager

### Lock Manager

### Log Manager

## Shared Components and Utilities

### Catalog Manager

### Memory Manager

### Administration, Monitoring, and Utilities

### Batch Utilities

# References

## General Database Architecture and Implementation

[Architecture of a Database System by Hellerstein et al.](http://db.cs.berkeley.edu/papers/fntdb07-architecture.pdf)

[Database Implementation](http://db.grussell.org/imp.html)

[How Databases Work by Coding Geek](http://coding-geek.com/how-databases-work/)

## Query Parsing

[Small Python Parser and Lexer - Part 1 - Lexer](http://jayconrod.com/posts/37/a-simple-interpreter-from-scratch-in-python-part-1), [Part 2 - Interpreter](http://jayconrod.com/posts/38/a-simple-interpreter-from-scratch-in-python-part-2),
[AST and Data Structures](http://jayconrod.com/posts/39/a-simple-interpreter-from-scratch-in-python-part-3), and [Evaluator](http://jayconrod.com/posts/40/a-simple-interpreter-from-scratch-in-python-part-4)

## Query Optimizer

[Query Optimization by Yannis E. Ioannidis](http://cs.stanford.edu/people/widom/cs346/ioannidis.pdf)

## Physical Data Storage

[Relational Database Tables and B-Trees in Python](http://knuth.luther.edu/~leekent/CS2Plus/chap10/chap10.html)

[From Quora: How does a relational DBMS internally store its data](https://www.quora.com/How-does-a-relational-DBMS-internally-store-its-data)

## Classroom Lectures

[CS 435 University of Montana](https://www.cs.montana.edu/defrance/courses/Spring_04/435/)


