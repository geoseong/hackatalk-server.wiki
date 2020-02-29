# Reference
- [Reference Document](https://facebook.github.io/relay/graphql/connections.htm)
  - 1 -> 1.1, 2 -> 2.1 -> 2.1.1 순으로 nested number가 있으니 참고 잘 해서 보도록

# Practice
- Query
  ```graphql
  {
    user {
      id
      name
      friendsConnection(first: 2 /* <- non-negative integer */, after: "Y3Vyc29yMQ==" /* <- cursor type */) { # <- Connection Type
        edges { # <- Connection Types's fields. type: LIST
          node {  # <- Edge Type's fields. type: OBJECT -> Scalar, Enum, Object, Interface, Union, or a Non‐Null
            name
          }
          cursor  # <- Edge Type's fields. type: NON_NULL -> "cursor type", String, Non-Null wrapper around a custom scalar that serializes as a String
        }
        pageInfo { # <- Connection Types's fields. type: NON_NULL
          endCursor
          hasNextPage
        }
      }
    }
  }
  ```
- Result
  ```graphql
  {
    "data": {
      "hero": {
        "name": "R2-D2",
        "friendsConnection": {
          "totalCount": 3,
          "edges": [
            {
              "node": {
                "name": "Han Solo"
              },
              "cursor": "Y3Vyc29yMg=="
            },
            {
              "node": {
                "name": "Leia Organa"
              },
              "cursor": "Y3Vyc29yMw=="
            }
          ],
          "pageInfo": {
            "endCursor": "Y3Vyc29yMw==",
            "hasNextPage": false
          }
        }
      }
    }
  }
  ```

# Definition
## Connection
- GraphQL 클라이언트가 GraphQL 서버를 통해 관련 메타 데이터를 지원하여 [페이징](https://graphql.org/learn/pagination/) 모범 사례 를 지속적으로 처리 할 수있는 옵션을 제공하는 스펙
- Pagination 모델 네이밍 끝에는 `Connection`이 붙어야 한다.

### Types & Desc
Connection
- Arguments
  - if. forward
    - `first`: non-negative integer
    - `after`: cursor type
  - if. backward
    - `last`: non-negative integer
    - `before`: cursor type
- Fields
  - `edges`: LIST
    - Fields
      - `node`: Object
      - `cursor`: NON_NULL ofType String
  - `pageInfo`: NON_NULL
    - Fields
      - if. argument `after`
        - `endCursor`: NON_NULL ofType String
        - `hasNextPage`: Boolean
      - if. argument `before`
        - `startCursor`: NON_NULL ofType String
        - `hasPreviousPage`: Boolean

# My Curiosity
## cursor?
Pagination에서 나오는 단어인데...
Conneciton Type에서 리턴되는 필드 중 `edges` 필드 안에 있다.
cursor-based pagination이 graphql에서 파워풀하다고 한다.
한마디로 unique한 id같다. uuid같은..
