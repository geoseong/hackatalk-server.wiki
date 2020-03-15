# Forward
- **Document**
  - [Document: Forward Pagination Arguments](https://facebook.github.io/relay/graphql/connections.htm#sec-Forward-pagination-arguments)

- `Argument`
  - first
  - after

- `Edge`
  - Order
    - edge closest to cursor(after) must come **first** in edge[]
    - with SQL
      ```sql
      SELECT email, name, createdAt
      FROM users
      WHERE createdAt < '2020-03-01 09:06:20.0'
      ORDER BY createdAt DESC
      LIMIT 3
      ```


- `PageInfo`
  - **endCursor**
  - startCursor
  - **hasNextPage**
  - hasPreviousPage

# Backward
- **Document**
  - [Document: Backward pagination arguments](https://facebook.github.io/relay/graphql/connections.htm#sec-Backward-pagination-arguments)

- `Argument`
  - last
  - before

- `Edge`
  - Order
    - edge closest to cursor(before) must come **last** in edge[]
    - with SQL
      - step 1
        ```sql
        SELECT email, name, createdAt
        FROM users
        WHERE createdAt > '2020-03-01 09:06:20.0'
        ORDER BY createdAt ASC
        LIMIT 3
        ```
      - step 2
        ```sql
        SELECT T.email, T.name, T.createdAt
        FROM 
          (
            SELECT email, name, createdAt
            FROM users
            WHERE createdAt > '2020-03-01 09:06:20.0'
            ORDER BY createdAt ASC
            LIMIT 3
          ) T
        ORDER BY T.createdAt DESC;
        ```
      - 😱  

- `PageInfo`
  - endCursor
  - **startCursor**
  - hasNextPage
  - **hasPreviousPage**

## Page Order
### Ordinary
![edge_order](https://user-images.githubusercontent.com/19166187/76693904-9565ad00-66af-11ea-9768-84440575a0dd.png)

- ~(Trash Thought) Forward~

![edge_order_forward](https://user-images.githubusercontent.com/19166187/76693906-972f7080-66af-11ea-9629-65a85ce096f8.png)

- ~(Trash Thought) Backward~

![edge_order_backward](https://user-images.githubusercontent.com/19166187/76693908-98609d80-66af-11ea-893d-0796f7d3401f.png)