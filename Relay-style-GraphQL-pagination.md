- [Reference Document](https://facebook.github.io/relay/graphql/connections.htm)
  - 1 -> 1.1, 2 -> 2.1 -> 2.1.1 순으로 nested number가 있으니 참고 잘 해서 보도록

- Practice
```graphql
{
  user {
    id
    name
    friends(first: 10, after: "opaqueCursor") { # <- Connection Type?
      edges { # <- Connection Types -> one of fields. has Types

      }
      pageInfo { # <- Connection Types -> one of fields

      }
    }
  }
}
```