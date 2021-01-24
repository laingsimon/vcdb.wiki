As I've been developing vcdb and introducing new features, one thing has become increasingly apparent. The JSON file format works well but they can get quite big quite quickly.

I definitely do want users to be able to express their whole database in one JSON file. However I also want to ensure that it doesn't become a burden. Having a large database in a file with many hundreds of lines maybe what some people want, but that's not going to be universally accepted.

Thinking back to [the vision for vcdb](https://github.com/laingsimon/vcdb/wiki/Vision-statement-and-name-consideration) and the premise of the input format being easy for source control tools to work with, a single file becomes a greater challenge. It also makes effective code reviews and merges harder, sometimes.

So what can be done?

One option is to allow sections of the file to be expressed in different files, where the main file references sub-sections.

But how can vcdb be told to look for content in a different file, in a concise and easy to use manner. Remember it needs to be explicit rather than magical as this would potentially create unexpected, or worse, undesirable behaviour.

Let's try and draw out what this could look like:

To compare and contrast, here is a brief copy of the current format:
```javascript
{
  "Tables": {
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
  "Tables": {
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
  "Tables": {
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