Welcome to the `gitrdone4` CS 207 project wiki! The aim is to gather project requirements here and cross them out once we're done with implementing them. Enjoy! :-)

# Project Requirements

## MILESTONE 3


### Part 9 ([Socket Part 7 Extension](https://iacs-cs207.github.io/cs207-2016/projects/project8.html)):
- [ ]replace the unbalanced binary tree database by a red black one. @done
- [ ]replace file IO from part 7 with storage manger
- [ ] replace your command line client program with one that keeps the same interface but communicates with the server over a socket. Must support 2 You must now support two possible queries:
	- [ ](1) compute the closest from a time-series which is in the database (the argument here is the id)
	- [ ](2) compute the distance from a time-series provided and thus shipped over the wire to the server.
- [ ]You will need to develop a protocol to communicate between client and server, and set up the sockets.

Extracredit Part 9 (must do at least 1):
	- [ ]Option 1: let each thread in the server have access to a co-processor pool
	- [ ]EMEC: take your code to insert a time series and to create a vantage point and encapsulate these into functions which can be run in threads as well.
	- [ ]Option 2: Extend the interface in the client program to embed a lispy (stupidlang can be used as a base for this) query language which allows for similarity queries on our database.
	- [ ]EMEC: Extend your query language to allow filtering queries on postgres metadata (test metadata will be provided in project10.html) We wont combine these as such queries will be slow in the the binary search tree database. But its worth it for you to think of how you might combine them in one database.

### Part 10 ([Rest API](https://iacs-cs207.github.io/cs207-2016/projects/project10.html):

First, setup a relational database with fake metadata:
	- [ ](1) keeping the ids of the 1000 timeseries from previous project missives, add random metadata for a floating point field blarg which takes continuous values on [0,1] drawn from a Uniform distribution.
	- [ ](2) randomly drawn from letters A-F to create a field level associated with each id. This is kinda like throwing a dice: there are discrete enumerated values A/B/C/D/E/F that can result
	- [ ](3) throw this information along with the mean (mean) and standard deviation(std) of the time series into a relational database. Thus the main table in this database has 5 columns: the id being the primary keys, and 4 others: mean, std, blarg, and level. You can get things working locally and test with sqlite, but for production you want to use postgres on your EC2 instance.
	- [ ](4) support an additional query supported by your custom database server which returns a time-series for an id. Expose this to your command line program: you will need to support an additional operation in your protocol. You should use your custom storage-manager that you wrote in part 8 of the project to fetch time series for this purpose from disk. At this stage make sure that when you store time series into the database, you use the storage manager interface as well. (upto now there has been no notion of storing the time series in the "database", you have probably just come up with your own scheme to store them on disk in some folder).

Second write a REST API that queries this relational database. Endpoints we must support:
	- [ ]/timeseries GET should send back a json with metadata from all the time series
	- [ ]/timeseries POST adds a new timeseries into the database given a json which has a key for an id and a key for the timeseries, and returns the timeseries
	- [ ]/timeseries/id should send back metadata and the timeseries itself in a JSON payload
	- [ ]/timeseries?mean_in=1.5-1.53 type queries should now be supported and send back only metadata. For continuous variables you only need to support range queries with string mean_in=1.5-1.53 whereas for discrete variables(level here) you need to support equals and in level_in=A,B,C or level=A. For simpilicity we wont support equals or less-than/greater-than type queries on continuous variables. Finally we'll support only one query at a time (so no combined SELECTs on the database). This will enable you to develop either in DBAPI2 or SQLAlchemy (your choice, although I think that using Flask-SQLAlchemy is a bit easier).
	- [ ]/simquery GET should take a id=the_id querystring and use that as an id into the database to find the timeseries that are similar, sending back the ids of (say) the top 5.
	- [ ]/simquery POST should take a timeseries as an input in a JSON, carry out the query, and return the appropriate ids as well. This is an unusual use of POST.

### Part 11 ([Web UI](https://iacs-cs207.github.io/cs207-2016/projects/project11.html)):
- [ ]Write a single-page UI which takes any of the following  to our REST endpoint:
	- [ ]a time-series id
	- [ ]uploaded time series file
	- [ ]my creating a new flask endpoint which takes HTML POST file uploads on the server and calls the appropriate python code directly, bypassing the REST API).
- [ ]Then with submitted/called TS in hand:
	- [ ]draw the target curve (using a javascript library like flot, see http://www.flotcharts.org)
	- [ ]compute the 5 most similar time series, and return and display them using AJAX($.ajax) with their metadata (you can use a IN query on the ids of the time series)

### Part 12 ([Put it all together](https://iacs-cs207.github.io/cs207-2016/project.html)):
- [ ]Ensure that the following 3 parts all talk to rest API/webapp:
	- [ ](1) The Storage manager
	- [ ](2) The postgres database with metadata
	- [ ](3) The socket server fronted red-black tree based Vantage Point database
- [ ]Ensure that the following parts are usable independent of the rest of the system and should be "python setup.py install" installable.:
	- [ ](1) Core time-series library
	- [ ](2) Storage manager
	- [ ](3) Redblacktree DB
- [ ]Write AWS bash script that  installs project on clean AWS host, including all the python, postgres, nginx, etc provisioning after you have chosen an ubuntu image.
- [ ]Ensure that we have Documentation for every subsystem in the project, either generated using PyScaffold or with readme.md. Link to the docs from the README.md in each folder.
- [ ]The top level README.md should contain an overview, links to other docs, and an installation guide which will help us install and test your system.
- [ ]For non-module code, include instructions on how to test your code. Where possible, provide links to Travis-CI test runs and Coveralls coverage.