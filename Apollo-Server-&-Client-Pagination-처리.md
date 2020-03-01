# Server
## Videos
1) [Pagination - Full Stack Apollo GraphQL With React and Node: Part 5](https://www.youtube.com/watch?v=wlkk3OBdC1U)

## Documents
1) [Paginated queries](https://www.apollographql.com/docs/tutorial/resolvers/#paginated-queries)
- Apollo Document에 Relay Style Pagination 구현방법은 없는 듯
- Apollo style이 Relay Style보다 더 간결해 보인다.
- Documents에 명시되어 있는 `src/utils.js`의 경로는 어디 있느냐?
  - [apollo fullstack-tutorial](https://github.com/apollographql/fullstack-tutorial) -> [start/server/src/utils.js](https://github.com/apollographql/fullstack-tutorial/blob/66431a74ab/start/server/src/utils.js)

## Query
- `user`, `pageSize`, `after` argument를 받은 것을 이용
- `pageSize`의 type은 Int이고, 기본값은 20으로 한다
- `after`의 type은 cursor로 한다
- SQL Query
  - after가 없고, pageSize가 없으면 limit 20
  - after가 있고, pageSize가 없으면 limit 20 AND createdAt > **{after}**
  - user가 있고, after가 있고, pageSize가 있으면 limit **{pageSize}** AND createdAt > **{after}** AND [userProp] = **{user}**
- MySQL Pagination
  - 인덱스인 `id` 컬럼만 선택하는 limit 및 where 구문이 들어간 서브쿼리와 JOIN하는 것
  - WHERE절로 범위를 좁히고 ORDER BY로 정렬시킨 뒤, LIMIT를 써서 필요한 size만큼 쿼리하는 것
  - 참고한 자료
    - [KOR: MySQL LIMIT + Offset 쿼리 성능 문제](https://elky84.github.io/2018/10/05/mysql/)
    - [KOR: Pagination을 위한 최적화 SQL (LIMIT vs JOIN)](https://blog.lulab.net/database/optimize-pagination-sql-by-join-instead-of-limit/)
    ```sql
      SELECT id, xValue, yValue, zValue, createdAt
      FROM (
          SELECT id
          FROM Position
          LIMIT 2000000, 1000
      ) q
      JOIN Position p
      ON p.id = q.id
    ```
    - [ENG: Faster Pagination in Mysql – Why Order By With Limit and Offset is Slow?](https://www.eversql.com/faster-pagination-in-mysql-why-order-by-with-limit-and-offset-is-slow/)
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

# Client
## Documents
1) [Cursor-based](https://www.apollographql.com/docs/react/data/pagination/#cursor-based)