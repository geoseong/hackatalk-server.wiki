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
![edge_order](https://user-images.githubusercontent.com/19166187/76146471-52677080-60d6-11ea-9434-d48772ffc319.png)

- ~(Trash Thought) Forward~

![edge_order_forward](https://user-images.githubusercontent.com/19166187/76147445-990d9880-60df-11ea-9c23-d7c45043224c.png)

- ~(Trash Thought) Backward~

![edge_order_backward](https://user-images.githubusercontent.com/19166187/76147444-96ab3e80-60df-11ea-95df-84b5ab10dafd.png)