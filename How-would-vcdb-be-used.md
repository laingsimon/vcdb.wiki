Let's think about the use cases for the tool and see how that can drive out how vcdb can be invoked and configured.

1. deployment with a deployment system, e.g. octopus deploy
2. creating a database from scratch in docker
3. maintaining a local database (e.g. windows)
4. producing the 'schema' from an existing database manually

The first use case above is an interesting one. As a reminder, the background states that the tool itself can cover lots of scenarios but cannot be fully trusted in any case. The data stored in a database is too sacrosanct to allow vcdb (as robust as it may be) to take full control.

So octopus deploy, or other tool, needs to be able to pause and get confirmation from the user before continuing. The user can confirm that whatever vcdb thinks needs to happen is correct. 

Of course if you want to put all your faith in vcdb, maybe in your test/Dev environments you should be able to. Either way this can be achieved by **vcdb producing a SQL script** and the deployment tool executing it automatically or when the user approves it.

Moving on to creating a database from scratch in docker is no different to the Dev/test deployment case above. It would be automated to create the script, which would normally result in 'create everything' then the script can be executed.

The only additional thing to add here, is that it would help if vcdb **has cross platform support**. This way it can run in Windows or Unix containers.

The next one is the same as in docker. The only difference is it needs to be user friendly. Sufficient information needs to be emitted to **inform the user on what is going on** and what might need to be corrected in any event of an issue.

Finally the use case of creating a vcdb schema from an input database. This is a manual/elective action, so automation isn't important. But we do need to be aware that users may want to use the output in different ways.

We can presume that most users will want the output to be **written to a file**, but there maybe users who want to **pipe the output to another command**. This could even be `osql` to create a mirror of a database somewhere else.