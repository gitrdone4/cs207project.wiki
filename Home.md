
### Part 9 ([Socket Part 7 Extension](https://iacs-cs207.github.io/cs207-2016/projects/project8.html)):

* - [x]replace the unbalanced binary tree database by a red black one.
* - [ ] replace file IO from part 7 with storage manger
* - [ ]  replace your command line client program with one that keeps the same interface but communicates with the server over a socket. Must support 2 You must now support two possible queries:
* 	- [ ] (1) compute the closest from a time-series which is in the database (the argument here is the id)
* 	- [ ] (2) compute the distance from a time-series provided and thus shipped over the wire to the server.
* - [ ] You will need to develop a protocol to communicate between client and server, and set up the sockets.

Extracredit Part 9 (must do at least 1):
	- [ ] Option 1: let each thread in the server have access to a co-processor pool
	- [ ] EMEC: take your code to insert a time series and to create a vantage point and encapsulate these into functions which can be run in threads as well.
	- [ ] Option 2: Extend the interface in the client program to embed a lispy (stupidlang can be used as a base for this) query language which allows for similarity queries on our database.
	- [ ] EMEC: Extend your query language to allow filtering queries on postgres metadata (test metadata will be provided in project10.html) We wont combine these as such queries will be slow in the the binary search tree database. But its worth it for you to think of how you might combine them in one database.


***