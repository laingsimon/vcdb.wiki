There are LOTS of aspects to cover with this project. I'll list them all here, the list may grow over time. Additionally, as the project matures some aspects may be more complicated to produce and as such may appear in later versions.

### Database
- [ ] file groups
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
- [ ] storage (file group, etc)
- [x] indexes & description
  - [ ] storage (file group, etc)
- [ ] computed columns
- [x] column collation
- [ ] statistics?
- [ ] synonyms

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

# Out of scope
- **database name** because this has wider implications, for example stability with existing systems, etc.
- **database files** because these have wider implications and are less stateful (i.e. they may be different per environment, even servers/nodes within the same environment)
- **server logins**, these will be left to users/DBAs to administer independently. I don't want to be responsible for securing passwords in the JSON file. Not to mention the trouble that could occur should a crucial (admin) login be dropped.