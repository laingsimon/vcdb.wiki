Column default (constraints)... a simple thing, but turns out you **don't** have to give them a name... But they exist as an object in the database, so comparing an un-named item in the JSON with a (auto named) object in the database would throw up some differences. One has a name and one doesn't. This is only a challenge when a constraint has been created without a user provided name.

So what can be done to reconcile the differences? Only when we know definitively how automatically default constraints are automatically named can it work out what should happen as part of an upgrade. A constraint should be given the same name if it was added during the creation of a table/column or at a other time. The only way to do this is to be able to replicate how SQL server would name the constraint.

Equally, as vcdb should be managed in a stateful manner, constraints should be renamed to their unnamed format should the name be removed from the JSON.

Firstly, let's take a look at the automatic constraint naming, here's an example.

```
DF__Person__Deleted__35BCFE0A
```

This is the default naming for SQL server 2017. It forms the following parts:
- _DF_ prefix, indicating the object is a default constraint
- table name, in this case _Person_
- column name. In this case _Deleted_
- a hexadecimal value, currently a mystery, in this case, _35BCFE0A_

So it could be said, that if the name of the default constraint matches this format it is _likely_ to be a system generated name. But vcdb should be more robust than using a *format* to check the _likelihood_ of a automatically named constraint. It needs to be rock-solid. 

A format (regex) check could yield false positives, such as `DF__Release456__DefaultPeopleToActive__JIRA1234`. vcdb needs to be able to definitively tell whether this name was created automatically because a user hadn't provided a name, or not. Now, I know we can refine the regex so it only accepts hexadecimal characters in the suffix. If the Jira project was something like CAB then it would 'pass' when it shouldn't.

So the hexadecimal suffix needs to be understood. Scouring the internet doesn't provide much detail about what it represents, or how is produced. It just so happens that _converting_ the hexadecimal value to a number yields the same value as the id of the constraint. I've been able to confirm this consistently across a number of databases. 

Therefore the format for an unnamed default constraint is:

```
DF__<table name>__<column name>__<constraint id in hexadecimal>
```

Knowing this format means that vcdb can now reliably identify whether a default constraint has been given a name by the user or by the server itself. As vcdb needs to ensure that a database is managed in a stateful manner, this is important.

The database should work in the same way if the default constraint is added by vcdb during the creation of a table or afterwards. However adding a constraint later requires a name to be provided. I want to ensure that the name would be the same in either situation.

This means when vcdb compares the database to the JSON file next time it can see that there is (or isn't) a name for the default constraint and whether that matches the JSON file. If the name of the default constraint has changed in the JSON file, it should be renamed in the database too.

The only hiccup is the constraint will need to be created and then renamed as a separate operation. This is because the object id is only known after the constraint has been created. Whilst this isn't ideal it does mean that the database will be consistent.

This seems like a facet that could cause some confusion, certainly more SQL statements than a user might expect. As such this facet will be on by default (excuse the pun). There will, however be the means to disable it. In doing so, and default constraint with no name in the JSON file would not compare its name against that of the database, In essence ignoring the databases name if the JSON file doesn't have one. As such any table or column renames wouldn't result in a default constraint rename.

I still feel that - at this time - keeping the name of the constraint, as hidden as it might be, in check is the right thing to do. However if time tells a different story then maybe the setting will need to change to being an opt in rather than opt out.