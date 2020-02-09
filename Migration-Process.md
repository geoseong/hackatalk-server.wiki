예제로 곧바로..

1. yarn migrate:generate Gallery
  - 이것과 같다. `$ sequelize-cli migration:generate --name Gallery`
2. migrations/{timestamp}-Gallery.js
  - up & down script 작성
3. src/models/Gallery.js 생성
4. schemas/gallery.graphql 생성
5. resolvers/gallery.ts 생성
6. 