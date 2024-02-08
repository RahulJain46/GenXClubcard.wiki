
<img width="871" alt="image" src="https://github.com/RahulJain46/GenXClubcard/assets/16988941/be159581-0742-435c-8d23-bedb6aeb68ab">

**Rest VS GraphQL** 
With the Rest end point , we will get all the data from the end point .
Multiple round trip to get data .
Eg : 
1. id
2. courses
3. rating
4. topics

I need to have four endpoints from rest to get this information and 
With this unneccesary data will also come . (over fatching)
But
With the GraphQL , we get only what we need .
One query and will get required fields

Resolver 👍 
Passing data between resolvers
a **context** is a mutable Object that is provided to all resolvers. It’s created and destroyed between every request. It is a great place to store common Auth data, common models/fetchers for APIs and databases, etc. At PayPal, we’re a big Node.js shop w/ infrastructure built on Express, so we store Express’ req in there.

### Fragments
GraphQL includes reusable units called fragments. Fragments let you construct sets of fields, and then include them in queries where you need to.

Example - 
 let us look at two heroes side by side, along with their friends. You can imagine that such a query could quickly get complicated, because we would need to repeat the fields at least once - one for each side of the comparison.
### express-grapgql

graphqlhttp , it will funnel the schema into resolver (connects the schema and resolver together )
### Union type

In GraphQL, a union type is a type that we can use to return one of several different types.

query schedule {
    agenda {
        ...on Workout {
            name
            reps
        }
        ...on StudyGroup {
            name
            subject
            students
        }
    }
}
union AgendaItem = StudyGroup | Workout

type StudyGroup {
    name: String!
    subject: String
    students: [User!]!
}

type Workout {
    name: String!
    reps: Int!
}

type Query {
    agenda: [AgendaItem!]!
}

### Interface 
Interfaces are abstract types that can be implemented by object types. An interface defines all of the fields that must be included in any object that implements it. Interfaces are a great way to organize code within your schema. This ensures that certain types always include specific fields that are queryable no matter what type is returned.

query schedule {
  agenda {
    name
    start
    end
    ...on Workout {
      reps
    }
  }
}

scalar DataTime

interface AgendaItem {
    name: String!
    start: DateTime!
    end: DateTime!
}

type StudyGroup implements AgendaItem {
    name: String!
    start: DateTime!
    end: DateTime!
    participants: [User!]!
    topic: String!
}

type Workout implements AgendaItem {
    name: String!
    start: DateTime!
    end: DateTime!
    reps: Int!
}

type Query {
    agenda: [AgendaItem!]!
}


### Subsriptions
we define the available subscriptions as fields on a custom object type. It will be up to us to make sure the subscriptions implement the PubSub design pattern along with some sort of real-time transport when we build the GraphQL service

type Subscription {
    newPhoto: Photo!
    newUser: User!
}
A subscription is a great solution when it’s important to handle data in real time.



