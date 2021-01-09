<div style="color: red; background-color: #ff8888">
Note, this article needs updating. There is a field in [sys.check_constraints](https://docs.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-check-constraints-transact-sql?view=sql-server-ver15) and [sys.default_constraints](https://docs.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-default-constraints-transact-sql?view=sql-server-ver15) that indicates whether a constraint was named by the user or the system.
</div>

---

Column default constraints are a database entity that vcdb needs to maintain. The constraints can have names. vcdb should maintain the object and its name alike. Whilst the name of a default constraint doesn't directly impact the schema or operation of a database they do form part of the make up of a database. Their name may appear in error messages if nothing else.

To complicate the matter further, these constraints can be given a name by the user in the script, but it's not mandatory. But what happens when a constraint is created without a user provided name?

Whatever a user can do via a script should be replicated in vcdb. So that means it should be possible to

1. Add a constraint when the table is created, with or without a name
2. Add a constraint to a column as it is added to a table, with or without a name
3. Add a constraint to a column afterwards

The first two don't pose any complications, however the last one does. You don't have to give a constraint a name when you add it during the addition of a column, so you shouldn't need to when it is added retroactively. But what should the constraint be called? It should be names in a way that doesn't demonstrate any difference about how/when it was created.

Firstly, let's take a look at the automatic constraint naming, here's an example.

```
DF__Person__Deleted__35BCFE0A
```

This is the default naming for SQL server 2017. It shows the following parts, each separated by two underscores:
- _DF_ prefix, indicating the object is a default constraint
- table name, in this case _Person_
- column name. In this case _Deleted_
- a hexadecimal value, currently a mystery, in this case, _35BCFE0A_

So it could be said, that if the name of the default constraint matches this format it is _likely_ to be a system generated name. But vcdb should be more robust than using a *regex format* to check the _likelihood_ of a automatically named constraint. **It needs to be rock-solid**. 

A format (regex) check could yield false positives, such as `DF__Release456__DefaultPeopleToActive__CAB1234`. This isn't acceptable. vcdb needs to be able to definitively tell whether this name was created automatically because a user hadn't provided a name, or not.

So the hexadecimal suffix needs to be properly understood. Scouring the internet doesn't provide much detail about what it represents, or how is produced. It just so happens that _converting_ the hexadecimal value to a number yields the same value as the id of the constraint. I've been able to confirm this consistently across a number of databases. 

Therefore the format for an unnamed default constraint is:

```
DF__<table name>__<column name>__<constraint id in hexadecimal>
```

Knowing this format means that vcdb can now reliably identify whether a default constraint has been given a name by the user or by the server itself. As vcdb needs to ensure that a database is managed in a stateful manner, this is important. However, it means the following elements needs to be checked each time:

1. The name of the table
2. The name of the column
3. The id of the constraint object, able it represented as a hexadecimal

As such the constraint should be renamed whenever a column or its table changes name.

Additionally, whilst SQL can 'know' the id of the constraint it is about to create, vcdb cannot. So any constraint will need to be created and then subsequently renamed once the id is know.

Nevertheless, this seems like a behaviour that could cause some confusion. It certainly would result in more SQL statements than a user might expect. As such this feature will be configurable, but in an opt-out manner.

In opting out and where there is a default constraint with no name in the JSON file. vcdb would ignore the name of the constraint in the database. Therefore any custom named constraints would be abandoned and left as-is.

I still feel that - at this time - keeping the name of the constraint, as hidden as it might be, in check is the right thing to do. However if time tells a different story then maybe the setting will need to change to being an opt in rather than opt out.