There are LOTS of aspects to cover with this project. I'll list them all here, the list may grow over time. Additionally, as the project matures some aspects may be more complicated to produce and as such may appear in later versions.

### Database
- [ ] ~~name~~ because this has wider implications, for example stability with existing systems, etc.
- [ ] ~~files~~ because these have wider implications and are less stateful (i.e. they may be different per environment, even servers/nodes within the same environment)
- [ ] file groups
- [x] default collation
- [ ] triggers
- [x] users but not logins, these will be left to users to administer independently
  - [x] the enabled state of a login
- [x] schemas & description

### Tables
- [x] name & description
  - [ ] permissions
- [x] columns
- [x] default constraints
- [x] check constraints
- [x] primary keys
- [ ] foreign keys
- [ ] storage (file group, etc)
- [x] indexes & description
  - storage (file group, etc)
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
