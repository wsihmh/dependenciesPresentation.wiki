# NodeJS stack overview

## NodeJS Runtime

| Runtime Environment | Description                                                                | Version      | License | Where Used                                  | Used By                              |
|---------------------|----------------------------------------------------------------------------|--------------|---------|---------------------------------------------|--------------------------------------|
| NodeJS              | Event-driven programing for building web services without using threading. | 6, 8, 10 LTS | MIT     | Backend middle service development, Tooling | DMPS, UDS, IDS GRID API, Planner API |


## Notable Service Implementation NPM Dependencies:

| Dependency Name | Description                                                | Version | License    | Where Used                                                                | Used By                              |
|---------------------|------------------------------------------------------------|---------|------------|---------------------------------------------------------------------------|--------------------------------------|
| KOA                 | Web framework for building RESTful APIs                    | 2.7.0   | MIT        | REST APIs                                                                 | DMPS, UDS, IDS GRID API, Planner API |
| Apollo Server       | Framework for GraphQL APIs                                 | 2.3.2   | MIT        | GRAPHQL APIs                                                              | Planner API                          |
| Bunyan              | JSON logging library                                       | 1.8.x   | MIT        | Outputs logs as JSON in Bedrock compatible format                         | DMPS, UDS, IDS GRID API, Planner API |
| Prom-client         | Prometheus client - for /metrics endpoint                  | 11.x.x  | Apache 2.0 | Allows Bedrock telegraf agent to scrape metrics                           | DMPS, UDS, IDS GRID API, Planner API |
| Swatch JS           | BuiltForMe's framework for abstracting APIs as methods     | 3.1.6   | MIT        | Build by BuiltForMe (BFM) and used in the services they developed for HMH | DMPS, UDS, IDS GRID API, Planner API |
| Kafka-node          | Client for Apache Kafka 0.9 and later                      | 4.0.0   | MIT        | Services consuming or/and producing Kafka messages                        | UDS, DMPS                            |
| AVSC                | Library for AVRO specification                             | 5.0.7   | MIT        | Services consuming or/and producing Kafka messages                        | UDS, DMPS                            |
| Koa-helmet          | Collection of middlewares to secure web servers            | 4.0.0   | MIT        | REST APIs                                                                 | DMPS, UDS, IDS GRID API, Planner API |
| mysql2              | MySQL Client                                               | 1.6.4   | MIT        | Node services using MySQL                                                 | DMPS                                 |
| sequelize-cli       | ORM for Postgres, MySQL, SQLite and MS SQL                 | 4.42.0  | MIT        | Node services using MySQL                                                 | DMPS                                 |
| lru-cache           | A cache object that deletes the least-recently-used items. | 5.1.1   | ISC        | Whenever it makes sense to cache objects.                                 | IDS GRID API                         |
| validator           | Library to validate and sanitize input strings             | 10.11.0 | MIT        | Services receiving user input data.                                       | IDS GRID API                         |
| umzug               | Migration tool                                             | 2.2.0   | MIT        | Services requiring running and rolling back tasks, usually for dbs.       | IDS GRID API                         |
| yargs               | Argument parser for building command like tools            | 4.7.1   | MIT        | Services taking command line input parameters.                            | IDS GRID API                         |
| request             | Library for making http calls                              | 2.83.0  | Apache 2.0 | When making http requests is necessary                                    | UDS, DMPS, IDS GRID API              |
| node-fetch          | Library for making http calls in WHATWG standard           | 2.3.0   | MIT        | When making http requests is necessary                                    | Planner API                          |


## Notable Implementation Style NPM Dependencies:
| Dependency Name | Description                                          | Version | License    | Used By                              |
|-----------------|------------------------------------------------------|---------|------------|--------------------------------------|
| lodash          | Utility library for data processing and manipulation | 4.13.1  | MIT        | IDS GRID API                         |
| moment          | Library for manipulating and parsing dates           | 2.24.0  | MIT        | IDS GRID API                         |
| Ramda           | Library for functional programming style             | 0.26.1  | MIT        | Planner API                          |
| Swagger         | NodeJS library for Swagger                           | 0.7.5   | Apache 2.0 | UDS, DMPS, IDS GRID API              |
| eslint          | Code quality scanner                                 | 4.1.1   | MIT        | DMPS, UDS, IDS GRID API, Planner API |
| prettier        | Code formatter                                       | 1.16.4  | MIT        | Planner API                          |
| Babel-core      | JS Transpiler                                        | 7.2.2   | MIT        | DMPS, UDS, IDS GRID API, Planner API |


## NodeJS Testing Utilities:

| Dependency Name | Description                   | Version | License      | Used By                 |
|-----------------|-------------------------------|---------|--------------|-------------------------|
| Jest            | Testing framework             | 24.1.0  | MIT          | Planner API             |
| Supertest       | Abstraction for HTTP testing  | 3.0.0   | MIT          |                         |
| Ava             | Test runner                   | 1.2.1   | MIT          | IDS GRID API            |
| Mocha/Chai      | Testing and assertion library |         | MIT          | UDS, DMPS               |
| Sinon           | Test framework for mocking    | 7.2.3   | BSD-3-Clause | UDS, DMPS, IDS GRID API |
