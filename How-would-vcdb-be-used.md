Let's think about the use cases for the tool and see how that can drive out how vcdb can be invoked and configured.

1. deployment with a deployment system, e.g. octopus deploy
2. creating a database from scratch in docker
3. maintaining a local database (e.g. windows)
4. producing the 'schema' from an existing database manually

The first use case above is an interesting one. As a reminder, the background states that the tool itself can cover lots of scenarios but cannot be fully trusted in any case. The data stored in a database is too sacrosanct to allow vcdb (as robust as it may be) to take full control.

So octopus deploy, or other tool, needs to be able to pause and get confirmation from the user before continuing. The user can confirm that whatever vcdb thinks needs to happen is correct. 

Of course if you want to put all your faith in vcdb, maybe in your test/Dev environments you should be able to. Either way this can be achieved by **vcdb producing a SQL script** and the deployment tool executing it automatically or when the user approves it.

Moving on to creating a database from scratch in docker is no different to the Dev/test deployment case above. It would be automated to create the script, which would normally result in 'create everything' then the script can be executed.

The only additional thing to add here, is that it would help if vcdb has **cross platform support**. This way it can run in Windows or Unix containers.

The next one is largely the same as in docker. The only difference is it needs to be user friendly. Sufficient information needs to be emitted to **inform the user on what is going on** and what might need to be corrected in any event of an issue.

I suspect the majority case will be for the vcdb schema from a file. However there may be the desire to **pipe the vcdb schema in** to the command rather than it having to come from a file.

Finally the use case of creating a vcdb schema from an input database. This is a manual/elective action, so automation isn't important. But we do need to be aware that users may want to use the output in different ways.

We can presume that most users will want the output to be **written to a file**, but there maybe users who want to **pipe the output to another command**. This could even be `osql` to create a mirror of a database somewhere else.

So in summary vcdb needs to:
- be platform independent
- provide sufficient/rich details to the user
- allow for input to be read from a file or the STDIN stream
- allow for output (the SQL script) to be written to a file or the STDOUT stream

What options are available for cross platform support. The options are java and dotnet core.

I'm going to develop vcdb in dotnet core. Dotnet core is supported across many platforms and supports all of the requirements above. Also simoly I'm more familiar with dotnet core and c# than I am with java. No disrespect to java, I know it can be done, [I've done this before in other projects](https://finos.github.io/datahelix)

Another note is about the input and output formats.

The 'script' output format is simpler, it will be SQL text and will be encoded in UTF-8 format for maximum compatibility.

The input format, or the output when it is in analysis mode, makes sense to be in JSON format. It is easily parsed in every language and even in powershell. I don't want to have to specify the vcdb schema in a custom format with the additional serialisation and deserialisation (implementation) overhead. The only other option is XML. This would work, but doesn't give anything we need that JSON doesn't. As with the input, and to allow commands to be piped together it will be expected that the input is encoded in UTF-8.