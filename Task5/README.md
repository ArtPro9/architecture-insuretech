## GraphQL представление

### Types
```
type Client {
    id: ID!
    name: String
    age: Int
    documents: [Document]
    relatives: [Relative]
}

type Document {
    id: ID!
    type: String
    number: String
    issueDate: String
    expiryDate: String
}


type Relative {
    id: ID!
    relationType: String
    name: String
    age: Int
}
```

### Queries
```
type Query {
    client(id: ID!): Client
    documents(clientId: ID!): [Document]
    relatives(clientId: ID!): [Relative]
}
```

### Примеры запросов

Получить информацию о клиенте, его документах и родственниках
```
query {
  client(id: "123") {
    id
    name
    age
    documents {
      id
      type
      number
    }
    relatives {
      id
      name
      relationType
    }
  }
}
```

Получить информацию только о документах
```
query {
  documents(clientId: "123") {
    id
    type
    number
  }
}
```

Получить информацию только о родственниках
```
query {
  relatives(clientId: "123") {
    id
    name
    relationType
  }
}
```
