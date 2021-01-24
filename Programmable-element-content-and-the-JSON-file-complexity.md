As I've been developing vcdb and introducing new features, one thing has become increasingly apparent. The JSON file format works well but they can get quite big quite quickly.

I definitely do want users to be able to express their whole database in one JSON file. However I also want to ensure that it doesn't become a burden. Having a large database in a file with many hundreds of lines maybe what some people want, but that's not going to be universally accepted.

Thinking back to the vision for vcdb and the premise of the input format being easy for source control tools to work with, a single file becomes a greater challenge. It also works against easy and effective code reviews and merges.

So what can be done?

A quick digression first, at the point of me writing this page. Vcdb supports tables, schemas and so on, but no programmable elements. Vcdb doesn't currently support stored procedures, views and so on. But it needs to. Their content doesn't naturally work too well with JSON string content however.

So there needs to be a solution for this too.

So there needs be be a means of
- reducing the file size, optionally
- more readily storing the content of programmable elements.

Now, vcdb is all about working with a database. Database administrators, DBAs, are a group of people who are considered as a key audience. It makes sense to devise a solution that is comfortable for this group and others. This means any solution should work with the tools they may use on a day to day basis, be that SQL server management studio, Toad, AQT or simply Notepad!

So what I think I'm describing here is the ability to store some elements of the database in non JSON format. Probably in a separate file. These separate files can be loaded, editred and so on in the user's tool of choice. 

The file could represent the contents of a stored procedure, view or other programmable element. Seems straightforward, but sensible at the same time. This means the element can be authored, tested and so on, then linked to the JSON file - somehow, at a later time. However there are details to round out. What structure will this file take? How will parameters and so on be described?

Let's come back to that one. Remember I started talking about reducing the size of the JSON file...

If separate files are used to express the content of programmable elements, it's not a huge leap to say they could also be used to represent sub parts of the JSON document.

But how can vcdb be told to look for content in a different file, in a concise and easy to use manner. Remember it needs to be explicit rather than magical, this would potentially create unexpected, or worse, undesirable behaviour.

Let's try and draw out what this could look like:

To compare and contrast, here is a brief copy of the current format:
```javascript
{
  "Tables: {
    "dbo.Person": {
       "Columns": { ... },
       "Permissions": { ... }
    }
  }
}
```

What could be achieved is something like this:
```javascript
{
  "Tables: {
    "dbo.Person": "dbo.Person.json"
  }
}
```

Here, "dbo.Person.json" is the name of a file, it could be any name, but would be expected to contain a relevant sub-section of JSON, such as:
```javascript
{
   "Columns": { ... },
   "Permissions": { ... }
}
```
Simply put, wherever an object, or array is expected and a string is found, read the content of the file described in the string value.

This could be incredibly powerful, as it would allow the user to compose their database structure out of repeated sections at the same time. Imagine the permissions for a set of tables are all the same. These permissions could be written to a JSON file and referenced in each of the tables in the JSON, saving for the repetition, like this...
```javascript
{
  "Tables: {
      "dbo.Person": {
        "Columns": { ... },
        "Permissions": "standardPermissions.json"
      },
      "dbo.Car": {
        "Columns": { ... },
        "Permissions": "standardPermissions.json"
      }
   }
}
```

This does present one of two challenges, not huge ones but they do need to be taken into account.

1. This approach allows for recursion, which needs to be protected against, i.e. throw an error
2. What happens if the file cannot be found, in this case an error will be thrown, it would prevent databases being created with partial content
3. File names should support relative sub paths, if the user wants to put all their tables in a folder called 'tables' that's fine with me, the files should be relative to the main JSON file.
4. If the string contains JSON, it will not be parsed. It will look for a file with that name. Let's keep it simple for now
5. The output JSON will NOT create nested files, this will need to be a manual step for now. Coming up with a method of describing when files should be created, where and so on, is out of the scope of vcdb - for now anyhow.

So this model seems to provide a means to restructure the JSON file into a more modular form. Great, but let's revisit how the content of how programmable components going to be supported.

Let's think about the way that makes the most sense for the files to be formatted. Remember, they need to be usable by DBAs and the tools of their choice. It makes sense then, that programmable components are stored with their regular `CREATE OR ALTER [XXX]` format. This could exist in a file with any name, and would be referenced from the JSON.

So a stored procedure file would look like:
```sql
CREATE OR ALTER PROCEDURE [dbo].[MyProcedure]
@id int
AS
BEGIN
--content
END
```

There needs be some way, then of referencing the file from the JSON file. This could use the same method as sub- JSON sections, with a small modification.

If the json value is a string, but represents the content of a programmable element, then read the content of the file indicated in the string. 

For this to work, each programmable element type would need to identify the content (c#) property as allowing content to be read from a file if specified as a string. But wait, it should be possible to express the content directly in the JSON file too...

I don't want magic string matching or comparison to 'detect' a file name Vs the actual content. That is prone to problems, unexpected behaviour and bugs.

So how can this be achieved, to help, let's remind ourselves of what I want to be able to achieve...

```javascript
...
  "InlineStoredProcedure": {
     "Permissions": {},
     "Content": "CREATE OR ALTER PROCEDURE ...."
  },
  "ReferencedStoredProcedure": {
     "Permissions": {},
      "Content": "Filename.sql"
  }
...
```

Simply put, string matching is the only option with the above, however if there is a property for the string content and a separate property for a file that contains the same content then this would solve the challenge in an unambiguous manner.

The c# can be setup to use the sub-json process but fold the data into one c# property. So the JSON file could look like this:

```javascript
...
  "InlineStoredProcedure": {
       "Permissions": {},
       "Content": "CREATE OR ALTER PROCEDURE ...."
     },
     "ReferencedStoredProcedure": {
       "Permissions": {},
       "FileContent": "Filename.sql"
     }
...
```

But wait a moment. The JSON file and SQL file can describe different names for the same programmable element, for example...

**Database.json**
```javascript
{
  "StoredProcedures": {
    "MyStoredProcedure": { 
       "FileContent": "MyStoredProcedure.sql"
    }
  }
}
```

**MyStoredProcedure.sql**
```sql
CREATE OR ALTER PROCEDURE [SomeOtherStoredProcedureName]
  @id int
AS
BEGIN
 -- content
END
```

Here the file says the stored procedure is called `SomeOtherStoredProcedureName` however the JSON says it should be called `MyStoredProcedure`.

Ah, now there IS a problem, there can't be this inconsistency, it means that someone could - by accident or design - create or alter a different stored procedure. Moreover an incorrect stored procedure could be dropped if this element is later excluded from the JSON.

I think it still makes sense to use the normal SQL syntax to describe the entity. This means the content can make the most of the database language and capabilities. But it does mean vcdb needs to ensure that the name matches the expected name, amongst others...

For inline or file content the following need to been verified
- the file must start with `CREATE OR ALTER [XXX]`
- there must be only one entity, i.e. only one `CREATE OR ALTER` statement
- the name of entity (__XXX__ above) must match the name in the JSON

