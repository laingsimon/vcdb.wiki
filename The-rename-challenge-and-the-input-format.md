How do I get `vcdb` to understand when things **change** name rather than things being created and others removed.

I need a way to inform vcdb, in a stateful manner, that a column or other entity has **changed name**. It might be some other attribute, but this is what I'm going to focus on first.

To solve this, let's set out our stall for how the solution can be driven. Basically what is a workable input to the solution could be? It is in the vision that the ** user is put first**, so let's make sure the input is super **easy to read and understand**. 

Let's focus on the simplest of things then it can help us focus on how to solve the rename challenge. Let's use a SQL table and it's columns to depict the rename issue and come to a solution. For now, let's keep it simple and  ignore indexes, constraints and other more 'complex' object types.

A table could be expressed as such:

```
{
  name: "Customers",
  columns: [
    { name: "Id", dataType: "int identity" },
    { name: "Name", dataType: "nvarchar(1024)" }
  ]
}
```

This looks like it could work. It's stateful - it expresses what the table should look like.

So now, if the name of the `Name` column needs to change to say `FullName`. Simple, change the input to:

```
{
  name: "Customers",
  columns: [
    { name: "Id", dataType: "int identity" },
    { name: "FullName", dataType: "nvarchar(1024)" }
  ]
}
```

Once again, it's clear and easy to see the structure of the table. In addition it is still stateful, there is nothing saying that the column should change name. That in itself is good but is also the crux of the problem.

vcdb could derive the following actions to change the database so it matches this schema:
1. Rename the column, but it doesn't know definitely that it should do this
2. Drop the `Name` column and create a new column called `FullName`. It would be drastic, but would result in the database matching the schema

There can't be any chance of data being deleted or 'orphaned' into another column, so we have to come up with a solution.

One option could be to use ids to uniquely identify items. This is the simplest, but requires the solution to record this information in SQL somewhere. Extended attributes would facilitate this, but what if they're not present. The system would become unreliable or would need to block it's operation. Neither of these are appealing options, and they go against the vision.

Another option is to describe all of the previous names (that are _relevant_) in the name of a column, or other item, as such the input could look like...

```
{
  name: "Customers",
  columns: [
    { name: "Id", dataType: "int identity" },
    { 
      name: "FullName", 
      dataType: "nvarchar(1024)", 
      previousNames: [ "Name" ] 
    }
  ]
}
```

The system has data which definitely instructs the solution on what to do. vcdb can unambiguously identify that a column at some point has changed name. It was called `Name` and should now be called `FullName`. If it changes again then we can show a transition path for the name....

```
{
  name: "Customers",
  columns: [
    { name: "Id", dataType: "int identity" },
    { 
      name: "GivenName", 
      dataType: "nvarchar(1024)", 
      previousNames: [ "FullName", "Name" ] 
    }
  ]
}
```

This seems like it should work. vcdb can use the `previousNames` to either transition columns to the desired name, from whatever they're currently called. The following changes could be derived:

1. If the table doesn't exist create it
2. If the `Name` column exists, rename it to `GivenName`
3. If the `FullName` column exists, rename it to `GivenName`
4. If the `GivenName` column exists, do nothing

Of course if every single deployed version of the database has the renamed column, then you could remove all of the `previousNames`. This is what I meant by the _relevant changes_, there is no need to record it, so it is no longer relevant - it has no benefit to the system only documentation if at all.

One scenario that hasn't been considered is the idea of swapping column names. Maybe you want to rename `Name` to `FullName` and `FirstName` to `Name`. How could this look in the input? Let's use the following input to describe what the database looks like first...

```
{
  name: "Customers",
  columns: [
    { name: "Id", dataType: "int identity" },
    { name: "Name", dataType: "nvarchar(1024)" },
    { name: "FirstName", dataType: "nvarchar(255)" }
  ]
}
```

Now let's say the columns need to be swapped over so it ends up looking like...

```
{
  name: "Customers",
  columns: [
    { name: "Id", dataType: "int identity" },
    { name: "FullName", dataType: "nvarchar(1024)" },
    { name: "Name", dataType: "nvarchar(255)" }
  ]
}
```

So the input could be created as...

```
{
  name: "Customers",
  columns: [
    { name: "Id", dataType: "int identity" },
    { 
      name: "FullName", 
      dataType: "nvarchar(1024)", 
      previousNames: [ "Name" ] 
    },
    { 
      name: "Name", 
      dataType: "nvarchar(255)", 
      previousNames: [ "FirstName" ] 
    }
  ]
}
```

This looks like it could work, however if it was deployed again, what would happen to the `Name` column? 

The solution needs to ignore the `previousName` property of the `FullName` column (`Name`) because a `Name` column is described.

In short the change should effect the following transitions:
1. Rename `Name` to `FullName`
2. Rename `FirstName` to `Name`

Let's take it to the next extreme, what if there is a need to pair-wise swap columns. I.e. Name1 > Name2 and at the same time Name2 > Name1...

The database could start off like this:
```
{
  name: "Customers",
  columns: [
    { name: "Name1", dataType: "nvarchar(1024)" },
    { name: "Name2", dataType: "nvarchar(255)" }
  ]
}
```

This input represents the change required...
```
{
  name: "Customers",
  columns: [
    { 
      name: "Name2", 
      dataType: "nvarchar(1024)", 
      previousNames: [ "Name1" ] 
    },
    { 
      name: "Name1", 
      dataType: "nvarchar(255)", 
      previousNames: [ "Name2" ] 
    }
  ]
}
```
In theory this could work, but is a little risky, what would happen if the input is applied to the database again? 

First off the database would look correctly like:
```
{
  name: "Customers",
  columns: [
    { name: "Name2", dataType: "nvarchar(1024)" },
    { name: "Name1", dataType: "nvarchar(255)" }
  ]
}
```

But deploying the changes again would result in the columns names reverting back, it would result in perpetual flip-flopping of the columns (so long as the `previousNames` property exists).

For now I think we can rule out this scenario and put checks in place to prevent it from happening. A script would need to be used to invoke the change in a more manual/traditional manner.

It's not a huge leap to take this approach for columns and adopt it for all manner of other object types. It could be used for indexes, tables, views, schemas and so on.