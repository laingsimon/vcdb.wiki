Let's remember that whatever I do I need to ensure I built something that:

- is **robust and proven to work**
- **easy** to read and use
- able to **integrate well with common source control tools** (I don't want to have to implement version control too)
- **able to be extended** to cater for other scenarios and requirements (and database implementations)
- "*well documented**
- requires **no additional data or products** to function

I equally can't keep calling it 'the solution'; we've got to come up with a name.

I want something that is easily understood, spoken and equally not too long. I imagine that there might be a command line tool here... So I don't want (for me or others) to have to type war and peace to execute the tool.

For now I'm going to call this little project **vcdb**, it might change due to public opinion (or my own) over time but for now it will do.

Hopefully it is clear, but just incase anyone cares, I think this best conveys the intent of the project from this list of names I considered...

- **RDBvcs** - Mentions rdbms which is where I'm pitching this solution, so a strong contender. That said it doesn't really roll off the tounge!
- **DBvcs** - an existing java project, last modified 3+ years ago
- **DBvc** - a German coaching organisation, a bit misleading!
- **Dvc** - Disney vacation club, erm... Not quite!
- **DBsvc** - a Sybase utility for managing a database, close but I don't want this solution to be tagged with Sybase, no offence intended. SVC is a common abbreviation used in a service, which this isn't
- **Sqlvc** - hmmm, a bit Microsoft SQL server or language specific, what about oracle. The solution should work with any relational DB
- **Sqlvcs** - same as above. But also has some references to Cisco.
- **Vcsql** - hmmm, still a bit mssql/SQL language affiliated, might not give the right impression, but a good contender
- **vDB** - links to a DreamWorks product about sparse volumetric data. A bit off topic really!
- **vcDB** - comes up in search to the Veris community database. Similar but I think sufficiently different. That said if someone is offended or has issue with me using this name, please just get in touch.

In short one of the key objectives is to provide a means to version control the schema of a database so vcdb, or 'version control database' pretty succinctly conveys this.