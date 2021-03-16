The vision is for a **robust and reliable product**. The only way to give people confidence that it is to **prove it**. After all noone is going to let it loose on their database without something that gives them that assurance. Confidence can come from time and reputation, but it is ultimately built from a product that works.

To that end I want to put **testing at the forefront** of the product. I want to ensure that everything that needs to be tested can be, in an automated way. I want Every build to be rock solid, without any manual intervention. Every test should be easily readable to allow anyone to see what is covered. As new scenarios, features and requirements come along I want to ensure that it is equally easy to update and extend them.

So how am I going to test the product? What steps am I going to take?

First off, vcdb needs a database server to work. This is either to read the current database schema or to produce a script to upgrade it. Let's not forget the script needs to run to prove that it is valid SQL too.

There are a number of ways of creating a local database. Mark it up as a dependency for development. Use something like LocalDb. But, I think, the easiest to get everyone up and running is to use SQL in a docker container.

Great now there is the backbone of what the tests will need - a SQL server on tap.

Next thing to is to think about how to use it. Simply put, there will be a number of concrete scenarios that will need to be tested, from the simple to the complex. There will need to be some way of running vcdb for the scenario and also proving that the end-state meets the expectations.

So there needs to be an input and the expected 'output'.

Input should be easy, it's either going to be a database that is defined to a known state or the json input to vcdb.

For the output it is going to be either a SQL file or a JSON file.

So what is being discussed is some way of executing vcdb given some input then verifying its output matches some expectations. For one scenario, and the next, and so on. Sounds a bit like a parameterised test. Simple.

This seems to fit well with a collection of files and or folders. The input can be modelled as a file. This would either be a JSON file or create-database script. Yep that could work.
The output could be modelled as a file that represents the expected JSON or SQL file. At the same time the SQL file (if that is what has been produced) can be executed on a blank database to prove it is valid. Sorted that seems to round it out.

So to be completely clear, this is what I'm suggesting. A folder structure such as:

- TestScenarios
  - Scenario1 _test vcdb creates the correct JSON from a given database_
    - Database.sql
    - ExpectedOutput.json
    - README.md
    - scenario.json
  - Scenario2 _test vcdb creates the correct SQL output from a given database and JSON input_
    - Input.json
    - Database.sql
    - ExpectedOutput.sql
    - README.md
    - scenario.json


So what is going on here, what are all the files...

### Database.sql
A SQL script that creates a database to a known state. The script should drop the database if it already exists so it is always at a known state.

### ExpectedOutput.json / ExpectedOutput.sql
The expected output from the execution of vcdb. A comparison of the actual output will be run against this file.

Generally speaking whitespace is unimportant. It won't affect how a JSON file is processed nor what the SQL script will achieve. The case of the content is, however, important. JSON properties can refer to different things depending on their case. Equally SQL server can use case sensitive collation meaning that table names are case sensitive. 

The expected output should be compared like-for-like. Any differences are considered to be failures. This makes things super simple, however it is quite inflexible. There may be occasions where some of the content is unknown - such as part of a system-named object name.

So there needs to be the option to relax the comparison. This should be an opt-in feature to make sure that the default comparison behaviour remains, well the default. So what will this more flexible comparison approach look like. Simply put, the most flexible will be to support regex within the expected content.

The regex needs to be included in the expected output, but in a way that defines it as regex rather than regular content. So a marker can be included to identify part of the content as representing a regular expression. A delimiter between regular content and a regular expression. This delimiter needs to be something that isn't normally present in a SQL script. It should also be something that is easy to notice but also straightforward to use. 

Using a forward slash (/) should fit the bill. It is infrequently used in a SQL statement. It is also commonly used with regular expressions. It seems to be the right choice for the delimiter.

So the content of ExpectedOutput.sql could look like this

```
ALTER TABLE [/[a-zA-Z]+/]
```

The regular expression statement is `[a-zA-Z]+`.

### README.md
Hopefully this file is obvious, an optional file that describes the scenario. Hopefully the name of the folder will be clear enough. However there may be scenarios that require further explanation. This file can be used to describe the scenario and any specific supporting information.

### Scenario.json
In an ideal world convention would be sufficient. Everything would work in the same way for every scenario. But there will be cases where the behaviour of vcdb needs to be controlled. Maybe it is whether vcdb needs to emit to a file or the output stream. Maybe there are other settings such as white space, encoding, comments or other things that come along that need to be verified.

This file can provide the commandline and other hints or details on how to execute the scenario. As the scenarios develop and requirements emerge this file can be extended.

### Input.json
In the scenarios where a SQL script should be produced, vcdb will need to know what the user wants the database to look like. This will be provided by the JSON input via Input.json. vcdb will compare this to the database, created by Database.sql, and produce a SQL script to make the necessary changes.

## Conventions
For the testing framework I want things to be simple and easy to integrate new scenarios into. One of the easiest ways to achieve this is to use a convention based approach. The files above form part of that convention, but the following will also be adopted:

### A database per scenario
A new database will be (dropped if it exists, then) created to house the scenario. This means that each scenario can be self contained and rerunnable.
The convention will be a database with the same name as the folder in which the files are contained.

E.g.
TestScenarios\Scenario1\Database.sql (etc)
Will cause the framework to create a database called Scenario1 before running the script and executing the scenario.

### Product and Version targeting
Each of the above files (except Scenario.json) can include the name of the database product. In addition it can include the minimum version number. This allows for the file/s to be used specifically for the given product when executing it. This allows for a variation of SQL and/or JSON based on the database product.

Such as:
- `Database.SqlServer.sql`
- `Input.MySql^8.json`

The framework will use the files in the following preference order, first one wins:

1. `XXX.Product^MinVersion`, e.g. `Input.MySql^8.json`
2. `XXX.Product`, e.g. `Database.SqlServer.sql`
3. `XXX`, e.g. `Input.json`

All of the above a further constrained based on the name of the product for the current test execution and where permitted by the [EnvironmentVariable](Vcdb-environment-variables).