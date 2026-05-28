REFLECTION


1. In REST APIs, over-fetching occurs when an endpoint returns more data than the client needs, thus consuming more bandwidth than it needs which can be critical in many applications, particularly in mobile applications. On the other hand, under-fetching happens when an endpoint returns too little, requiring additional requests. GraphQL is built for solving such limitations encountered with REST Api. With GraphQL clients explicitly write queries requesting only the specific fields they require. This is one of the main differences between REST and GraphQL.


2. When developing a REST API, it often exposes multiple dedicated endpoints where actions are determined by HTTP verbs in CRUD operations (Create for Post, Read for Get, Update for Put and Delete). REST API Endpoints represent nouns such as /users, /posts, etc.

On the other hand, GraphQL Apis typically expose a single endpoint (for instance /graphql). The client application making the request dictates exactly what type of data it needs to fulfill its requests using a query language. Thus, it eliminates the issue with over-fetching or under-fetching of data we often encounter in REST Apis. Also, GraphQL relies on a strongly-typed schema to define the exact data shape and the relationships among those data. This schema defined by the api developers will need to be followed by api consumers, front end developers. 
Additionally, for frontend developers this provides autocomplete and compile-time validation in the IDE, thus reducing runtime bugs and eliminating the need to guess data formats. 


3. With REST, caching is implemented with less effort because it relies on standard HTTP methods and URL paths. On the other hand, with GraphQL because the request payload changes based on the data requested, caching a GraphQL response at the network level is much more complex. However, GraphQL’s flexibility greatly outweighs its caching complexity. GraphQL efficiently outperforms the latency of making dozens of separate HTTP requests to REST endpoints, thus making it nowadays more popular among developers. 





