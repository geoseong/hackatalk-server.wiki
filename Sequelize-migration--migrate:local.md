## local migrate 시도 시 에러
```sh
$ yarn migrate:local 

yarn run v1.21.1
$ cross-env NODE_ENV=local sequelize db:migrate

Sequelize CLI [Node: 10.15.3, CLI: 5.5.1, ORM: 5.21.3]


ERROR: Error reading "config/config.js". Error: Error: Cannot find module '../src/utils/auth'

error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
FAIL: 1
```

## 코드 수정하기
```js
- // const { initializeDotEnv } = require('../src/utils/auth');
+ const dotenv = require('dotenv');
+ const path = require('path');
+ (() => {
+   const env = process.env.NODE_ENV;
+   const envPath = env === 'production'
+     ? path.resolve(__dirname, '../dotenv/prod.env')
+     : env === 'development'
+       ? path.resolve(__dirname, '../dotenv/dev.env')
+       : env === 'test'
+         ? path.resolve(__dirname, '../dotenv/test.env')
+         : path.resolve(__dirname, '../dotenv/.env');
+   dotenv.config({ path: envPath });
+ })()
```