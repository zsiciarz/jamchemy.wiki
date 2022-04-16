Roadmap aka wishlist of things to cover in the example

1. Initial GraphQL setup
 
 - [x] strawberry schema 
 - [x] async resolvers (sleep and return a "computed" value) 
 - [x] subscriptions (send value every n seconds)
 
2. ORM integration 

 - [x] SQLAlchemy setup (with SQLite)
 - [x] alembic
 - [x] User model 
 - [x] resolver to list all users
 - [x] mutation to add user
 - [x] 1:N relation to users
 - [ ] dataloaders
 - [ ] subscription when user is added
 - [x] filtering in resolvers (user search)
 - [ ] Relay? https://github.com/strawberry-graphql/strawberry/issues/1573
 
3. Authentication
 - [ ] token in HTTP headers
 - [ ] token in websockets
 
4. Authorization
 - [ ] OSO?
 
5. Observability
 - [ ] OpenTelemetry addon
 - [ ] logging (structlog?)

6. RPC
 - [ ] call nameko service
 - [ ] emit subscription upon receiving nameko event/RPC call