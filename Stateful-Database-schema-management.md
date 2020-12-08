So we've packed the car and are on our trip to create a tool that can manage a database via a stateful means. We're going to come across issues, challenges and hopefully lots of wins as well. 

Let's remember that whatever we do we need to ensure we built something that:

- is robust and proven to work
- easy to read and use
- able to integrate well with common source control tools (we don't want to have to implement version control too)
- able to be extended to cater for other scenarios and requirements
- well documented

We equally can't keep calling it the solution, we've got to come up with a name.

I want something that is easily understood, spoken and equally not too long. I imagine that there might be a command line tool here... So I don't want (for me or others) to have to type war and peace to execute the tool.

For now I'm going to call this little project **vcdb**, it might change due to public opinion (or my own) over time but for now it will do.

Hopefully it is clear, but just incase anyone cares, I think this best conveys the intent of the project from this list of names I considered...

- **RDBvcs** - Mentions rdbms which is where I'm pitching this solution, so a strong contender. That said it doesn't really roll off the tounge!
- **DBvcs** - an existing java project, last modified 3+ years ago
- **DBvc** - a German coaching organisation, a bit misleading!
- **Dvc** - Disney vacation club, erm... Not quite!
- **DBsvc** - a Sybase utility for managing a database, close but I don't want this solution to be tagged with Sybase, no offence intended
- **Sqlvc** - hmmm, a bit Microsoft SQL server or language specific, what about oracle. The solution should work with any relational DB
- **Sqlvcs** - same as above. But also has some references to Cisco and SVC is a common abbreviation used in a service, which this isn't
- **Vcsql** - hmmm, still a bit mssql/SQL language affiliated, might not give the right impression, but a good contender
- **vDB** - links to a DreamWorks product about sparse volumetric data. A bit off topic really!
- **vcDB** - comes up in search to the Veris community database. Similar but I think sufficiently different. That said if someone is offended or has issue with me using this name, please just get in touch.

In short one of the key objectives is to provide a means to version control the schema of a database so vcdb, or 'version control database' pretty succinctly conveys this.

[In my next post](vcdb-2.md) I'll go into describing on of the challenges and how it can be overcome with the consideration of the format of input to the solution (sorry vcdb 😉)
