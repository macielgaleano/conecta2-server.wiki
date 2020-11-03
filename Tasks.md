# Server details

The architecture of application is a CLIENT-SERVER, the diagram of the same is: 

DB(mongoDB) -> ORM (Mongoose) -> Express.js Server | Client (React)

The changes that need our server are: 

* Remove views and all related to EJS
* Remove passport, our routes and configuration.
* Use JWT of Node.js, create new document called 'LoginLog' saving:
   1. DateRealesed
   1. Key
   1. User
*  Deploy on VERCEL
*  Clean:
   1. Queries to Mongoose
   1. Fakes users for tests
   1. Clean code
   1. Control errors (express-validator)



