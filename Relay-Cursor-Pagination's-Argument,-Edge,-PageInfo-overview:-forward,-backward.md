# Forward
- **Document**
  - [Document: Forward Pagination Arguments](https://facebook.github.io/relay/graphql/connections.htm#sec-Forward-pagination-arguments)

- `Argument`
  - first
  - after

- `Edge`
  - Order
    - **closest** to cursor(after) must come **first** in edge[]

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
    - **closest** to cursor(before) must come **last** in edge[]

- `PageInfo`
  - endCursor
  - **startCursor**
  - hasNextPage
  - **hasPreviousPage**