# Server details

The architecture of application is a CLIENT-SERVER, the diagram of the same is: 

DB(mongoDB) -> ORM (Mongoose) -> Express.js Server | Client (React)

The changes that need our server are: 

1- Remove views and all related to EJS
2- Remove passport, our routes and configuration.
3- Use JWT of Node.js, create new document called 'LoginLog' saving:
   -DateRealesed
   -Key
   _User
4- Deploy on VERCEL
5- Clean:
   -Queries to Mongoose
   -Fakes users for tests
   -Clean code
   -Control errors (express-validator)



