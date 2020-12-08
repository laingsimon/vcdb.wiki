Relational databases form the backbone for a massive proportion of applications. From simple ones to highly complex ones. Still, more often than not, a relational database is used or required.

As with agile development, changes and requirements for the database design emerge during a project, or change request. With a waterfall project, you can devise your design up-front, but if you're using an agile approach for initial development or maintenance, then you have to be able to react to change. Either way you need some way to maintain your database schema, and any data changes between versions.

So what do you do? what options are open to you? What are the advantages and pitfalls of each? In this post I'll explore what I've experienced with tools, where they have worked well and equally where there was room for improvement.

## What needs to be maintained
### The DB schema...
You need to be able to create, drop and alter tables in the database. Anything related to the table needs  to be maintained also, such as indexes, constraints and of course the columns themselves.

### Any DB logic...
You need to be able to create, alter and drop any stored procedures, functions, triggers and anything else that may exist as 'logic' in the database.

### The data itself...
You need to be able to maintain the data in your database. Maybe you need to migrate the data from one format to another (before, during or after any schema changes). You may also need to setup new data, or change data for your business needs, maybe you've added a check constraint and you need to be able to correct/verify the data meets those constraints.

### Access to data...
As you update the items above, you may need to control who can access them, and to what degree. You'll need to ensure any grant/deny rights are in force. 

### A record of what has happened...
You need to ensure that you know when any changes have been applied to the database. Should there be any issues, you need to know what and when they've been applied.

### The ability to undo...
Should something go wrong, you'll need the ability to go back to the previous state. You may, but cannot guarantee, that your application will run with the changes if it needs to be rolled back. Maybe there was a critical application error that requires you backtrack. What do you do with the database?

## Challenges
There are a lot of things to do, but equally you need to overcome a number of challenges. 

You may have multiple teams working on the same product, database or both. Maybe they talk openly and freely with each other, but equally they could be in different geographic locations, time zones or even businesses. So you need a way to clearly see and maintain what the database looks like. To support your team's and ensure they don't block each other...

You need to find some way to ensure your database, and applications that use/interact with it, maintain a level of compatibility. You wouldn't want a database change that requires an application change going out independently (or vice versa). So you need a way to ensure the applications and database changes can be deployed at the same time...

You can rely on automation to a degree, but you can't guarantee that it will cover every possible scenario. Problems will occur, even though everything will be done to ensure this is correct, you can't rely on it entirely. So you need a way to see the changes ideally BEFORE they're applied...

You may come across times where something has gone wrong. Maybe the problems are non technical in nature, but they could be too. Either way, you need some way to go back to where you were before...

## Approaches
Generally speaking there is only one approach to managing a database. Pretty much all tools centre around the execution of a migration script. This SQL script would contain all of the statements required to take it from one version to the next. The rollback approach is to execute an inverse version of this script to take you back to where you were before.

This works well because it allows for the process to be inspected and confirmed 'good' before it is executed for deployment or rollback (incase it is needed). How you get the script differs based on the specific tool and/or approach you use to generate them. This is where the challenges really take hold.

A script only works if you know without a shadow of a doubt that the database looks exactly like you expected it to when you created the script. If you have multiple teams, features being deployed (or rolled back) this confidence evaporates almost instantaneously... But you can't create a script on the fly (at deployment time) and review it simultaneously, can you... or can you?

Let's park that question for a bit and come back it.

## Tools
There are lots of tools on the market, so to speak. Here are a list of some of them and a quick synopsis of where I think they're great and what pitfalls they have. They all are biased a bit towards the Microsoft stack, that's what I've worked on the most, but doesn't mean there aren't better tools out there. I have no affiliation with any of them, it's simply what I've used or heard of.

### dbup
Great for scripting and journalising database changes. Scripts are written into .net as code and executed by your deployment tool by executing a command line application. The framework will then only execute the scripts that haven't been recorded in its journal.

### Entity Framework 'code first'
This is a practice in entity Framework where you can specify your database models in code and get entity Framework to create them or change them on the fly. This isn't a script based approach, you cannot see, verify or correct what entity framework is going to do. As such, and for other reasons - such as it won't control permissions or other database logic components - it isn't advised for production deployments. It's great for developing code quickly and leaving the database scripts until a later time, but that's largely it.

### Entity Framework migrations
To all intents and purposes, this is the same as dbup. You write your scripts into a command line application and run it at deployment time. The difference is that it expects each 'version' to be encapsulated into a single class. That is elegant in itself as it allows for quick inspection of what else is to be included in that change. Of course what you call a 'verson' can mean different things to different people. In the past, I've taken this to mean a correct change to the database that meets the requirements of the feature I'm developing, not necessarily the entire contents of a deployment.

### manual scripting
By this I mean the creation of standalone SQL scripts that can be run and re-run to make the appropriate change. This is the most basic, but at the same time most flexible approach. However it requires careful consideration should there be many changes to a single 'thing' over time. You may also need to maintain some form of manual journal to ensure you don't (even if you can) run changes that are 'old'.

### DB management applications, such as Idera ER studio
This is where you own your database schema and all other database entities in a single 'authoring' application. You make changes to your logical or physical model here. Then you create a script or series or scripts to enable the deployment of any changes. This works extremely well where you have a waterfall project. It also works well when you have one or two people who can take ownership of this layer. That challenges with it, however, are the expectation that the changes you make are all deployed exactly as you expect. All changes have to be sequential and must be executed before you move on to the next. 

Yes, some tools do bridge this gap a bit, but largely they do this by analysing and comparing it's structure to that of the database itself. This works fine, but as I've said before - that script becomes more risky with time. You want to deploy it asap, which in larger projects with greater numbers of concurrent changes can prove to be extremely difficult.

## What else...

That point about reducing the time from scripting the changes but also allowing for an appropriate review... Can it be achieved?

Well lets pull on all the good things from above...
1. A state based approach works well, but only if you can include it in a script that maintains everything else - that's where entity framework code first falls short...
2. An application or reference of what you want the database to look like is a powerful tool
3. You need to journalise your changes, or at least find some way to a) only run changes that haven't run before and b) make sure changes run in the right order.

It's relatively risk free to use a state based approach to maintain your DB logic. So you could simply rewrite your stored procedures, views and so on as part of every deployment. Of course you need to do this in an intelligent manner to ensure depent code is recompiled in the right order and to ensure limited-to-no down time, but it can be achieved. The same goes for permissions, if anything this is much simpler.

When it comes to the structure of tables and maintenance of the data in them, this becomes more of a challenge. You *could* maintain a copy of what you want the table to look like. If you only ever add columns then the changes would be simplistic. But let's face it that represents only a small portion of changes we might expect. We need to cater for data type changes, column removals and name changes. If you didn't care about the data (which of course you do) you could simply drop the column. But let's pretend I never said that, we can't delete data, that's a no-no.

So what can you do. You need to find some way of identifying the following scenario:

1. A column has changed name
2. A column has been deleted and another created of the same type
3. A colum has changed type
4. A column has been deleted and another created of a different type

In some ways you could identify these scenarios if there was something unique about each column, something other than the data type and name. The object/column Id cannot be used as it could vary between servers, and is the responsibility of the server to manage not the migration tool.

No tool currently exists to satisfy the above requirements. I've developed state management of stored procedures, views and the like before to good effect, but I never took the leap into the field of managing tables.

Let's not forget the need to change data on an ad-hoc basis. We could argue that this is the responsibility of the migration tool, equally not also. There is not necessarily any structural change to the database required before or after. So it falls under the purview of a data maintenance activity. It's a loose and arguably incomplete statement. Either way it could be covered without too much concern, by way of a hybrid of the state and script based approaches.

I'd like to focus more on the ability to deliver database changes in a stateful manner and will be delving deeper [in the following posts](vcdb-1.md). I'll talk through the challenges as I uncover them, and the successes as they reveal themselves.
