Primary keys can be created in SQL server without needing to provide a name. Sounds sensible, and workable, I mean there is no need to provide a name for the database to work the way someone needs it to. SQL server will assign a system-generated name in these cases. These names follow a format, but t aren't deterministic, which presents an issue for vcdb.

These auto generated names are always in this format:

```
PK__<table>__<column name>__3214EC07<8 bytes of data>
```

Deconstructing this yields the following components separated by two underscores:
- PK a well known prefix for primary keys
- the table name
- the first column name
- an apparently unique suffix

The suffix always starts with `3214EC07` but the final 8 bytes of hexadecimal data vary. 

It is also worth noting that these system generated names only apply to primary keys with one column. To specify more than one column the `ADD CONSTRAINT` script requires a user provided name.

So the name cannot be totally predicted or verified as a user or system provided name, from the name alone. There could be scenarios where a user provided name looks like a system generated name. What would vcdb need to do in this case? I want to make sure all these eventualities are all identified and explicitly handled, no loose ends or unknown behaviour - **vcdb needs to be rock solid**.

Luckily for vcdb, SQL server also provides meta data about constraints. One data point is called `is_system_named`, this allows for an unambiguous understanding of whether the constraint was named by SQL server (the system) or the user.

Because the name is non-deterministic, I've had to make the test framework more flexible. It now supports regex comparisons rather than the simple fixed strings. This change means that the test scenarios can include a `[A-F0-9]{8}` regex match to allow for a slightly more flexible test.

For example:

```
ALTER TABLE [Person]
ADD CONSTRAINT PK__Person__Id__3214EC07/[A-F0-9]{8}/
PRIMARY KEY ([Id])
```

The regex is encapsulated in `/` delimiters to clearly define it as a regex block. I've used a forward slash as it is rarely used in SQL scripts. I'll make this configurable, just in case. To start off with, however, it will be fixed this way.
 
Ok so now vcdb can understand without any doubt whether a primary key was named by the user or the system. Great. However there are a few issues that can come about, because of the way vcdb wants to maintain a consistent and stateful manner.

1. If vcdb creates a primary key for (say) multiple columns, but the user hasn't specified a name, what would vcdb use for the name?
2. If vcdb sees one of these vcdb-generated names it needs to treat it as system-generated even though the `is_system_named` would be false

To make things as consistent as possible, with the way SQL server would do things. This method should also be consistent. So there needs to be:

1. a way of generating a deterministic name for a primary key when the user hasn't named the key
2. A way of knowing whether a name for a primary key was produced using this deterministic method

It makes sense to use the same format, as SQL server would, then any users would see familiar named primary keys. They won't match perfectly as I still don't know what those last 8 bytes represent 😭.

A good means to generate a primary key name is to use the contents of the key (the columns) and form a deterministic result from them which can then produce these final 8 bytes of data. A MD5 hash of the column names would provide this consistency. The name can be generated again later and then compared against the SQL server name; if they match then it was vcdb generated rather than user named.

So in short the final 8 bytes would be the first 8 bytes of the hash that is produced from the column names.

I could use a different hashing algorithm such as sha256, maybe I'll make it configurable, but for now a MD5 hash should cover what needs to be achieved.