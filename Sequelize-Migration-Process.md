## 참고문서
- [sequelize: Migrations](https://sequelize.org/v5/manual/migrations.html)

## 예제
Gallery Schema를 새로 만들고 Migration을 하고 싶다

## Steps
1. migration 작업 생성
    - `$ yarn migrate:generate Gallery`
    - 이것과 같다. `$ sequelize-cli migration:generate --name Gallery`
1. `migrations/{timestamp}-Gallery.js` 스크립트 작성
    - up & down script 작성
1. `src/models/Gallery.ts` 생성
    - Sequelize에서 사용할 스키마 정의
    - src/models/Gallery.ts 파일을 만들어서 스키마 정의하기
    - src/models.index.ts 안 export 대상에 `Gallery`를 import 하기
1. `schemas/gallery.graphql` 생성
    - graphql에서 사용될 스키마 정의
1. graphql codegen
    - `$ yarn generate`
    - 이것과 같다. `$ graphql-codegen --config codegen.yml`
1. `resolvers/gallery.ts` 생성
    - Query, Mutation 등의 리졸버 스크립트 작성
    - `resolvers/index.ts` 안 export 대상에 `Gallery`를 import 하기
1. 서버 켜기
    - `$ yarn local` or `$ yarn start`