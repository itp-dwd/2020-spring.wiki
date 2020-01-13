# Handy Development Tools

Here's some handy tools to help your development goals

# Front-end 

## Application bundlers

No fuss, application bundlers are super helpful for modern web development. These days, lots of libraries are downloaded as small modules or packages and imported into your projects. These modules could be anything from mapping libraries like [leaflet.js] or [turf.js] or visualization libraries like [d3.js]. Usually, setting up the build and bundling environment is done with [Webpack](https://webpack.js.org/) or [Grunt](https://gruntjs.com/), but the learning curve for this kind of stuff isn't trivial. Luckily, there are wrappers around things like Webpack that make our lives easier and will allow you to use node modules and bundle them up for development and production. 

Some options:
* [Parcel.js](https://parceljs.org/getting_started.html)
* [Bankai](https://github.com/choojs/bankai)


# Databases & APIs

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

