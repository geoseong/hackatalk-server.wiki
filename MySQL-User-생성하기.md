## 참고
- [How To Create a New User and Grant Permissions in MySQL](https://www.digitalocean.com/community/tutorials/how-to-create-a-new-user-and-grant-permissions-in-mysql)

## Steps
### mysql 접속하기
- root 권한으로 접속
```
mysql -p
```
### 사용자 생성
```
CREATE USER 'hackatalk'@'localhost' IDENTIFIED BY '{password}';
```

### 사용자에 사용권한 부여
```
GRANT {TYPE_OF_PERMISSION} ON {DB_NAME}.* TO {USER_NAME}@'localhost';
```

#### 참고: TYPE_OF_PERMISSION
- `ALL PRIVILEGES`- as we saw previously, this would allow a MySQL user full access to a designated database (or if no database is selected, global access across the system)
- `CREATE`: allows them to create new tables or databases
- `DROP`: allows them to them to delete tables or databases
- `DELETE`: allows them to delete rows from tables
- `INSERT`: allows them to insert rows into tables
- `SELECT`: allows them to use the SELECT command to read through databases
- `UPDATE`: allow them to update table rows
- `GRANT OPTION`: allows them to grant or remove other users’ privileges

### 사용자에 권한 부여 후 적용하기
```
GRANT ALL PRIVILEGES ON hackatalk.* TO hackatalk@'localhost';
FLUSH PRIVILEGES;
```

### 생성한 유저의 권한 확인하기
```
SHOW GRANTS FOR hackatalk@localhost;
```

### 유저 삭제하기
```
DROP USER 'hackatalk'@'localhost';
```

### 나가기
```
quit
```

### 새로 생성한 사용자로 mysql 접속하기
```
mysql -u [username] -p
```