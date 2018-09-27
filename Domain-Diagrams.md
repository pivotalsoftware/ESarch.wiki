# Domain Diagrams

Welcome to the official wiki documentation for the Axon Trader reference example. Axon Trader is an end-to-end reference architecture maintained in partnership with AxonIQ and Pivotal Software, and is intended to be a practical example that demonstrates the best practices for implementing cloud-native event-driven architectures using Spring Boot, Spring Cloud, and Axon. 

The comprehensive example contained inside this repository includes everything you'll need in a cloud-native production environment that utilizes Cloud Foundry. This reference example is built to demonstrate the very best capabilities of Pivotal Cloud Foundry's Application Service. While this reference application can be deployed to any distribution of Cloud Foundry, there are certain backing services that are only available via Pivotal's distribution, such as _Spring Cloud Services_.

The goals of this overview page:

1. Teach you the Axon Trader domain
2. Visualize and diagram the CQRS workflows
3. Diagram and explain the architecture and trade offs

## Domain Aggregates

The domain of the Axon Trader application is realistically complex, as demonstrated in the graph diagram below.

![](https://imgur.com/9BNgJTC)

### Transaction

`Transaction` is an aggregate that maintains the state of an `Order`. Using a `Transaction`, the systems knows whether an `Order` is _accepted_, _cancelled_, _executed_ or _partially executed_. The `Transaction` has a reference to the `OrderBook` aggregate that the _Buy_ or _Sell_ `Transaction` was created for. The `Transaction` also has a reference to the `Portfolio` that started the `Transaction`.

﻿![Transaction Aggregate](https://imgur.com/fx8yvOi.png)

### Portfolio

`Portfolio` is an aggregate that contains money and stock `Items`. Using a `Portfolio`, a `User` can start a _Buy_ `Transaction` or a _Sell_ `Transaction`. The `Portfolio` also has the responsibility to reserve money for buy `Orders` and reserve stock `Items` for sell `Orders`. The `Portfolio` has a reference to the `User`.

![Portfolio Aggregate](https://imgur.com/bfTrQTR.png)

### OrderBook

`OrderBook` is an aggregate that controls the matchmaking between Buy and Sell orders. An `OrderBook` entity tracks the list of buy orders and sell orders executed as Transactions by a User. When new orders arrive, the `OrderBook` stores them and checks if there is a match between the new order and one or multiple other orders. An `OrderBook` is related to a `Company` and represents one type of stock item.

![OrderBook](https://imgur.com/tS2vwif.png)


