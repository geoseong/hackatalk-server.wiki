# Forward
- **Document**
  - [Document: Forward Pagination Arguments](https://facebook.github.io/relay/graphql/connections.htm#sec-Forward-pagination-arguments)

- `Argument`
  - first
  - after

- `Edge`
  - Order
    - edge closest to cursor(after) must come **first** in edge[]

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

- `PageInfo`
  - endCursor
  - **startCursor**
  - hasNextPage
  - **hasPreviousPage**

# Page Order
![edge_order](https://user-images.githubusercontent.com/19166187/76146471-52677080-60d6-11ea-9434-d48772ffc319.png)