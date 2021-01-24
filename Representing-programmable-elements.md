At the point of me writing this page, vcdb doesn't currently support stored procedures, views and so on, but it needs to. Their content doesn't naturally work too well with JSON string content however.

So what can be done?

vcdb is all about working with a database. Database administrators (DBAs) are a group of people who are considered as a key audience. It makes sense to devise a solution that is comfortable for this group and others. This means any solution should work with the tools they may use on a day to day basis, be that SQL server management studio, Toad, AQT or simply Notepad!

So what I think I'm describing here is the ability to store some elements of the database in non JSON format. Probably in a separate file. These separate files can be loaded, editred and so on in the user's tool of choice. 

The file could represent the contents of a stored procedure, view or other programmable element. Seems straightforward, but sensible at the same time. This means the element can be authored, tested and so on, then linked to the JSON file - somehow, at a later time. However there are details to round out. What structure will this file take? How will parameters and so on be described?

It makes sense then, that programmable components are stored with their regular `CREATE OR ALTER [XXX]` format. This could exist in a file with any name, and be referenced from the JSON.

So a stored procedure file would look like:
```sql
CREATE OR ALTER PROCEDURE [dbo].[MyProcedure]
@id int
AS
BEGIN
--content
END
```

There needs be some way, then of referencing the file from the JSON file. So how can this be achieved, to help, this is what I'd like to be able to express...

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

Simply put, string matching is the only option with the above, however if there is a property for the string content and a separate property for a file that contains the content then this would solve the challenge in an unambiguous manner.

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
- - there must be only one entity, i.e. only one `CREATE OR ALTER` statement
- the name of entity (_XXX_ above) must match the name in the JSON
