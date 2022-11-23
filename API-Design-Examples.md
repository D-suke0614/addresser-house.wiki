# 郵便番号登録API
## About
 - ユーザの郵便番号を登録する
## method
 - POST // GET, POST, DELETE, PUT

## Path
 - `https://addresser-house.co.jp/${serviceName}/${functionName}` <br />
  // 可能なら${serviceName}/${functionName}以外は固定にしたい

## Request
```
{
  // GETの場合は不要
  userId: 111222333,
  userName: 'Soft Brain',
  registPostalId: null,
  postalCode: 1234567,
}
```

## Response
```
{
  // 必要に応じたデータを返却する
  registPostalId: 123456789,
}
```