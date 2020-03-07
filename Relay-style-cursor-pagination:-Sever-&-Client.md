# Relay style cursor Pagination: Relay Cursor Connections Specification

## Tutorial Videos

1) [Learn GraphQL: Pagination with Apollo client #10](https://www.youtube.com/watch?v=LhSEnRLRtN0&t=77s)

## GraphQL API Exporer
### GitHub GraphQL API
[GitHub GraphQL API Explorer](https://developer.github.com/v4/explorer/)
- `search` query가 pagination이 구현 된 쿼리
- Pagination Query: `get repositories`
  <details>
    <summary>query</summary>

    ```graphql
    query { 
      search(query: "geoseong", type: REPOSITORY, first: 10) {
        codeCount
        issueCount
        userCount
        wikiCount
        edges {
          cursor
          node {
            __typename
            ... on Repository {
              name
              description
            }
          }
        }
        nodes {
          __typename
          ... on Repository {
            name
            description
          }
        }
        pageInfo {
          endCursor
          hasNextPage
          
        }
      }
    }
    ```
  </details>

  <details>
    <summary>result</summary>

    ```graphql
    {
      "data": {
        "search": {
          "codeCount": 0,
          "issueCount": 0,
          "userCount": 0,
          "wikiCount": 0,
          "edges": [
            {
              "cursor": "Y3Vyc29yOjE=",
              "node": {
                "__typename": "Repository",
                "name": "geoseong",
                "description": null
              }
            },
            {
              "cursor": "Y3Vyc29yOjI=",
              "node": {
                "__typename": "Repository",
                "name": "geoseong.github.io",
                "description": "geoseong's own blog"
              }
            },
            {
              "cursor": "Y3Vyc29yOjM=",
              "node": {
                "__typename": "Repository",
                "name": "jquerymobile_geoseong_template",
                "description": "my custom jquerymobile template"
              }
            }
          ],
          "nodes": [
            {
              "__typename": "Repository",
              "name": "geoseong",
              "description": null
            },
            {
              "__typename": "Repository",
              "name": "geoseong.github.io",
              "description": "geoseong's own blog"
            },
            {
              "__typename": "Repository",
              "name": "jquerymobile_geoseong_template",
              "description": "my custom jquerymobile template"
            }
          ],
          "pageInfo": {
            "endCursor": "Y3Vyc29yOjM=",
            "hasNextPage": false
          }
        }
      }
    }
    ```
  </details>

- Pagination Query: `get empty datas`
  <details>
    <summary>query</summary>

    ```graphql
    query { 
      search(query: "--", type: USER, first: 10) {
        codeCount
        issueCount
        userCount
        wikiCount
        edges {
          cursor
          node {
            ... on User {
              name
              bioHTML
            }
          }
        }
        pageInfo {
          endCursor
          hasNextPage
          startCursor
          hasPreviousPage
        }
      }
    }
    ```
  
  </details>
  <details>
    <summary>result</summary>

    ```graphql
    {
      "data": {
        "search": {
          "codeCount": 0,
          "issueCount": 0,
          "userCount": 0,
          "wikiCount": 0,
          "edges": [],
          "pageInfo": {
            "endCursor": null,
            "hasNextPage": false,
            "startCursor": null,
            "hasPreviousPage": false
          }
        }
      }
    }
    ```

  </details>

  

## Implementations

### Server

1) [Relay: GraphQL Cursor Connections Specification](https://facebook.github.io/relay/graphql/connections.htm)

    ```graphql
    {
      user {
        id
        name
        friends(first: 10, after: "opaqueCursor") {
          edges {
            cursor
            node {
              id
              name
            }
          }
          pageInfo {
            hasNextPage
          }
        }
      }
    }
    ```

- [hackatalk-server: PR#62 - comment by @hyochan](https://github.com/dooboolab/hackatalk-server/pull/62#issuecomment-593312516)
- Blog
  - [GraphQL relay connection sql로 구현하기](https://hanpama.dev/posts/graphql-relay-connection-sql)
  - [Relay Connection에 totalCount는 포함되어야 할까?](https://hanpama.dev/posts/graphql-relay-connection-total-count)
- [GitHub Developer API v4: PageInfo](https://developer.github.com/v4/object/pageinfo/)
- [graphql.org의 pagination](https://graphql.org/learn/pagination/) 페이지에서도 Relay Style을 제시하고 있다.


### Query

> Apollo style에서 구상한 것과 똑같이 구현

- `user`(**message**가 될 수도 있고..), `pageSize`, `after` argument를 받은 것을 이용
- `pageSize`의 type은 Int이고, 기본값은 20으로 한다
- `after`의 type은 cursor로 한다
- SQL Query
  - after가 없고, pageSize가 없으면 limit 20
  - after가 있고, pageSize가 없으면 limit 20 AND createdAt > **{after}**
  - user가 있고, after가 있고, pageSize가 있으면 limit **{pageSize}** AND createdAt > **{after}** AND [userProp] = **{user}**
- MySQL Pagination
  - [ ] 인덱스인 `id` 컬럼만 선택하는 limit 및 where 구문이 들어간 서브쿼리와 JOIN하는 것
  - [x] **WHERE절로 범위를 좁히고 ORDER BY로 정렬시킨 뒤, LIMIT를 써서 필요한 size만큼 쿼리하는 것**
  - 참고한 자료
    - [ ] [KOR: MySQL LIMIT + Offset 쿼리 성능 문제](https://elky84.github.io/2018/10/05/mysql/)
    - [ ] [KOR: Pagination을 위한 최적화 SQL (LIMIT vs JOIN)](https://blog.lulab.net/database/optimize-pagination-sql-by-join-instead-of-limit/)
    - [x] [ENG: Faster Pagination in Mysql – Why Order By With Limit and Offset is Slow?](https://www.eversql.com/faster-pagination-in-mysql-why-order-by-with-limit-and-offset-is-slow/)

      ```sql
      SELECT    *
      FROM
          events
      WHERE
          (date,id) > ('2010-07-12T10:29:47-07:00',111866)
              AND event = 'editstart'
      ORDER BY date, id
      LIMIT 10
      ```

### Client

1) [Apollo Client(React): Relay-style cursor pagination](https://www.apollographql.com/docs/react/data/pagination/#relay-style-cursor-pagination)

    ```js
    const COMMENTS_QUERY = gql`
      query Comments($cursor: String) {
        Comments(first: 10, after: $cursor) {
          edges {
            node {
              author
              text
            }
          }
          pageInfo {
            endCursor
            hasNextPage
          }
        }
      }
    `;

    function CommentsWithData() {
      const { data: { Comments: comments }, loading, fetchMore } = useQuery(
        COMMENTS_QUERY
      );

      return (
        <Comments
          entries={comments || []}
          onLoadMore={() =>
            fetchMore({
              variables: {
                cursor: comments.pageInfo.endCursor
              },
              updateQuery: (previousResult, { fetchMoreResult }) => {
                const newEdges = fetchMoreResult.comments.edges;
                const pageInfo = fetchMoreResult.comments.pageInfo;

                return newEdges.length
                  ? {
                      // Put the new comments at the end of the list and update `pageInfo`
                      // so we have the new `endCursor` and `hasNextPage` values
                      comments: {
                        __typename: previousResult.comments.__typename,
                        edges: [...previousResult.comments.edges, ...newEdges],
                        pageInfo
                      }
                    }
                  : previousResult;
              }
            })
          }
        />
      );
    }
    ```
