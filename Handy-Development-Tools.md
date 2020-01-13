# Handy Development Tools

Here's some handy tools to help your development goals

## Mock APIs:

Sometimes it is helpful to have mock APIs set up so you can test your UI without setting up your own API. 

* [JSON placeholder](https://jsonplaceholder.typicode.com/) comes with a number of mock "databases" to interact with:
   - [posts](https://jsonplaceholder.typicode.com/posts)
   - [comments](https://jsonplaceholder.typicode.com/comments)
   - [albums](https://jsonplaceholder.typicode.com/albums)
   - [photos](https://jsonplaceholder.typicode.com/photos)
   - [todos](https://jsonplaceholder.typicode.com/todos)
   - [users](https://jsonplaceholder.typicode.com/users)
* [My JSON Server](https://my-json-server.typicode.com/) allows you to create a JSON file on github and use that as your API results. 

## Small, local databases

Sometimes it isn't necessary to setup a database server when making small, quick prototypes or 

* NoSQL style: These have similar API to mongodb which make it easier to switch out later
  * [NeDB](https://github.com/louischatriot/nedb/)
  * [LowDB](https://github.com/typicode/lowdb)

* SQL style:
  * [SQLite](https://www.npmjs.com/package/sqlite3)

