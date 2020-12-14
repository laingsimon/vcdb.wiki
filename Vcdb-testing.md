One of the goals of vcdb is to ensure it is robust and proven to do what it says it will. After all noone is going to let it loose on their database without something that gives them confidence. Confidence can come from time and reputation, but is ultimately built from a product that works.

To that end I want to put testing at the forefront of the product. I want to ensure that everything that needs to be tested can be automated. Every test should be easily readable to allow anyone to see what is tested. As new scenarios, features and requirements come along I want to ensure that it is equally easy to update them.

So how am I going to test the product? What steps am I going to take?

First off, vcdb needs a database to work. This is either to read the current schema or to execute the produced script against. Don't forget we need to prove that what is produced is valid SQL.

There are a number of ways of creating a local database. Mark it up as a dependency for development. Use something like LocalDb. But, I think, the easiest to get everyone up and running is to use SQL in a docker container.
