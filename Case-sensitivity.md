With vcdb, I want to ensure it is as easy to use as possible. This means documentation, useful error messages and also an appropriate amount of leniency around the input from the user.

Being strict about the input only puts up barriers to use and/or the hackles of the user who has mistyped something. Strict casing is one of the most common mistakes that people can make, creating delays/friction/errors. I want to ensure this isn't the case - excuse the pun!

So in short I want vcdb to be case insensitive wherever it can. I'll explore this further below as there will be  aspects where it is possible, more tricky and maybe even inappropriate.

## The command line (cli)
Vcdb will need to accept many options on the command line. All of these option names should be case insensitive. It should be as valid to use `--connectionString xxx` as `--CONNECTIONSTRING xxx`. This seems simple, I expect it is a setting for most libraries that support parsing of the command line arguments.

A short side note, along the lines of usability, the library should support the user if they have mistyped the inputs, rather than ignoring it or responding with a fixed error message.

The command line can take in two types of information to each argument. This is either data (which has to be considered case sensitive, such as database names and connection strings). It can also accept vcdb arguments, which control the operation of vcdb. These should be case insensitive.

For example, the run mode of vcdb, provided on the command line via the `--mode` argument should allow it's inputs to be of any case. This should be straight forward, but needs to be checked. Once again the command line parsing library should be able to help with this.

## The JSON file
The JSON input follows the same basic rules as above. In some cases the input is data such as the columns for a table, or its name etc. In other cases it might be the schema defined by vcdb, e.g. the list of Tables in a database or Indexes within a table.

The latter should be considered case insensitive, like the command line arguments that are vcdb specific. Otherwise the inputs should be considered case sensitive. This is to ensure that column names, object names and so on are compared/used in a case sensitive manner. This is the case of the master/model databases in SQL server are set to use a case sensitive collation. It is considered out of scope, currently at least, to read the server collation to determine this level of sensitivity.

For example, if the server is installed using the Latin_General_CS_AS (vs Latin_General_CI_AS) collation then any database, user/login, table and so on will be created in a case sensitive manner. Executing a create table statement with a slightly different case would result in two tables with the same name, except for their case.

## Output SQL
When it comes to the SQL script output production, vcdb should do so with upper case keywords. Personally I prefer lower case keywords, like `create table`. This is less common than the upper case representations, such as `CREATE TABLE`. To make it easier for users to read, etc. vcdb will use this method without any ability to modify it.

It makes things simpler when it comes to providing that vcdb works as expected. The output for a given set of inputs can be compared in a case sensitive manner without having to allow for variable case keywords, let's just keep it simple. If there is a need in future, vcdb can be updated as required.
