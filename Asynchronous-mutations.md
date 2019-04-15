# Asynchronous mutations

## Purpose

As a platform, Magento is going to evolve to support higher concurrency of operations.
The best we can do to achieve this is the introduction of asynchronous commands for state modifying operations.
As a result, the storefront application will be capable to process flow without waiting for a response.
Such defer will allow server side to aggregate multiple requests and process them in the most efficient way we can achieve with the current application.
The decision to use asynchronous operations requires changes in mutation interfaces design.

## Schema for asynchronous mutation

Let's consider an example of an asynchronous workflow by using with shopping cart mutations.

### Setting a command 
Actually, because we do not want to process command immediately mutations can not return results.
Instead of the result, such mutation will return a code which will identify a command in execution queue.

```graphql schema
type Mutation {
    reserveCart(identifier: String!): Operation!
}
interface OperationInterface {
    identifier: String!
}
type OperationAccepted implements OperationInterface {
     identifier: String!
}
```

#### Request
```graphql
mutation {
    reserveCart($shoppingCartMask: String!) {
        identifier
        __typename__
    }
}
```

#### Response
```
{
  "data": {
    "operation": {
      "identifier": "21e0e65f29bcaf513d2685815916ab7e5ac9d473"
      "__typename__": "OperationAccepted"
    }
  }
}
```

### Tracking execution

Operation status can be checked by using the corresponding query.
Query `queue` receives list of operation identifiers and retrieves statuses for requested operations.
Command that has been invoked and did not complete yet will be marked as *in progress*.

```graphql schema
type Queue {
    statuses: [OperationInterface!]
}

type Query {
    queue(operationIdentifiers: [String!]!) : Queue
}
```
```graphql schema
type OperationCompleted implements OperationInterface {
     identifier: String!
     reusult: {
        ...
     }
}

type OperationInProgress implements OperationInterface {
     identifier: String!
     reusult: {
        ...
     }
}
```

#### Request
```graphql
query {
    queue($operataionIdentifier: [String!]) {
        statuses {
            identifier
            __typename__
        }
    }
}
```
#### Response
```
{
  "queue": {
    "statuses": [
        {
          "identifier": "21e0e65f29bcaf513d2685815916ab7e5ac9d473"
          "__typename__": "OperationAccepted"
        }, {
          "identifier": "95f7cf4623b9a53171e77caffd05b0e54cdc11b3"
          "__typename__": "OperationInProgress"
        }, {
          "identifier": "e211fb19a5ce81969aa5ec3ab216d2401c8766ed"
          "__typename__": "OperationCompleted"
        }
    ]
  }
}
```

### Handling failures

In case of failure operation status will be changed in a way to provide client information about the cause of the issue.


### Retrieving results



```graphql 
query {
    queue($operataionIdentifier: [String!]) {
        statuses {
            identifier
            __typename__
        }
        results {
            cart: [Cart]
            customer: Customer
        }
    }
}
```

```graphql 
query {
    queue($operationIdentifiers: [String!]) {
        onProccesed {
            
        }
        statuses: [
            {
                "identifier": "e211fb19a5ce81969aa5ec3ab216d2401c8766ed"
                "__typename__": "OperationCompleted"
                ... on 
            }
        ] 
    }
}
```