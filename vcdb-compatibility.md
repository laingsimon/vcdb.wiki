One of my goals with vcdb is to make it as compatible as possible, to support any form of database and where possible any version.

That said I have to start somewhere, but be reassured that the structure of the code should hold true to the above statement.

I'm more familiar with SQL server than I am with any other database technology, simply because I've used it for longer. This is where I started. It means that some of the terminology may be skewed towards this framework. If or when I find that things are known by other terms elsewhere, I'll do my best to generalise them to remove any impression of a preference. I don't want vcdb to be a tool for SQL server alone.

Nevertheless there will be features of SQL server, mySQL, Oracle or any other database that are available in some versions but not others. How this is going to be handled is an interesting point.

Take SQL server, the `CREATE OR ALTER` syntax is available from SQL server 2014. Before that you had to use `CREATE` and `ALTER` statements for the appropriate condition.

vcdb should use the syntax which is appropriate for the server version. Anything other than that would cause terse and inefficient SQL scripts. But both syntaxes are appropriate for SQL server.

A bit of an aside for now, but vcdb was built using SQL server 2017 as the base version. It should be compatible with 2014 or later. But at some point I want to ensure that it is updated to support SQL server versions before 2014. So how should this be managed?

There are two options, so far as I can think of:

1. vcdb can interrogate the server for its version and construct SQL that is compliant with that version _OR_
2. vcdb can treat SQL server 2017 as a different database type to SQL server 2008 (for example)

I don't like the former option, and I'll explain why in a moment. That said the latter worries me as it means for code (and potentially bug) duplication and maintenance overhead.

To me option 1 above is a form of magic, it's less predictable. Run vcdb in two different places or deployment environments and you could get two different SQL scripts. This could mean it works in some cases but not others.

Imagine you have different database versions, possibly only to a patch level, between your development and production environments. It's not unheard of. Vcdb could create a script that works on the development environment, but isn't compatible with the production environment. This is something I want to steer well clear of.

So let's say for now, version and or feature sniffing is off the table. Now if someone wants to produce a version sniffer and use that to drive vcdb then that is their choice, but I'm going to keep it out of the vcdb scope for now. Time will tell if I need to change tack.

So what can be done now that version sniffing is off the table?

Simply, the user needs to supply the version that the created script should be compatible with. But how can this be done without creating copies/forks/variants of the same script builders?

SQL server is the product, it seems to make sense that the script builders can be given a hint as to which version the script should be compatible with. How the script builder achieves it is up to the script builder. But how could this look?

Right now vcdb accepts a database server type in the command line. It is required just as is the connection string. So a call to execute vcdb to build scripts would currently look like this:

```
vcdb --connectionString "xxx" --server SqlServer --input database.json 
```

So can something familiar to users be used here to specify the minimum compatible version for the built scripts? There are two clear options from my point of view:

- The nuget format - `sqlserver.2014`, however doesn't really fit with the normal semver 3 part version format.
- The npm format - `sqlserver^2014`, SQL server compatible with version 2014

I don't want people to have to remember the exact version of the database version they want compatibility with. The fact that SQL server _2014.x.y_ is when `CREATE OR ALTER` is supported is overly verbose. I want to to be simple and easy for people to specify 2014, or 2008R2 if appropriate.

What I'm talking about here is a _product_ version, which is a different concept to _package_ versions. Product versions are released less frequently and normally favour readability, such as "SQL server 2008 R2" over a consistent versioning format.

As such using the above formats as a basis makes some sense, but it is going to need to be a starting point rather than something that can be used as-is.

I like the npm format which explicitly states that the `^` indicator means the product (package in their terms) is **compatible with** with the given version.

I think this is widely enough understood to make sense, and don't want to invent something afresh. So I'm proposing the following format:

```
vcdb --connectionString "xxx" --server "SqlServer^2014" --input database.json
```
vcdb will take on the responsibility of parsing the string and use it to instruct the script building process. The `SqlServer` part will indicate which assembly should be used. In this case an assembly with the name `vcdb.SqlServer.dll` will be looked for.

To allow the process to work, this assembly the dependencies need to be registered with vcdb. The `IServiceInstaller` interface can be implemented to do so. This interface will be given provided version number, in the above example it would be provided the string "2014". I want this to be a string so that the user can specify the version in whichever format the product may use. For all we know there could be a database product that gives each version a name of [a different popular sweet](https://www.google.com/amp/s/en.droidwiki.org/wiki/List_of_Android_version_names%3faction=amp)!

The assembly then can use the given version number to:
- select the appropriate dependencies to register
- compare or check compatibility with the provided version
- anything else relevant to the version input

To make things simpler, vcdb will also register a type that can be used as a dependency to get the requested version number. This type, called `DatabaseVersion`, can be a constructor argument to allow any class to know the requested server compatibility level.