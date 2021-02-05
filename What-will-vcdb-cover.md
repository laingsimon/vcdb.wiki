There are LOTS of aspects to cover with this project. I'll list them all here, the list may grow over time. Additionally, as the project matures some aspects may be more complicated to produce and as such may appear in later versions.

### Database
- [x] default collation
- [ ] triggers
- [x] users
  - [x] the enabled state of a login

### Schemas
- [x] name & description
  - [x] permissions

### Tables
- [x] name & description
  - [x] permissions
- [x] columns
- [x] default constraints
- [x] check constraints
- [x] primary keys
- [ ] foreign keys
- [x] indexes & description
- [ ] computed columns
- [x] column collation

### Programmability
- [ ] views
  - [ ] permissions
- [ ] functions
  - [ ] permissions
- [ ] triggers
  - [ ] permissions
- [ ] user types
  - [ ] permissions
- [x] procedures
  - [x] permissions

### Database engines
- [ ] SQL server 2014+
- [ ] My SQL
- [ ] Oracle, possibly deferred to second phase

## Second phase of development
Basically, once the above is complete then vcdb should be at version 1. Other features including those below can then follow.

### Storage
These features will be developed after the first version of the product, at least that is my current plan.

- [ ] file groups
- [ ] index/table file group
- [ ] statistics
- [ ] synonyms

### Other database server features
- [ ] SingleStore (MemSql) [pipelines](https://docs.singlestore.com/v7.3/key-concepts-and-features/pipelines/pipelines-overview/)

# Out of scope, for now at least
- **database name** because this has wider implications, for example stability with existing systems, etc.
- **database files** because these have wider implications and are less stateful (i.e. they may be different per environment, even servers/nodes within the same environment)
- **server logins**, these will be left to users/DBAs to administer independently. I don't want to be responsible for securing passwords in the JSON file. Not to mention the trouble that could occur should a crucial (admin) login be dropped.