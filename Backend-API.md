# Auth

### 사용자 등록
##### Verb
POST
##### URI
/register
##### Params
```json
{
  "username": "",
  "password": "",
  "displayname": ""
}
```

### 로그인
##### Verb
POST
##### URI
/login
##### Params
```json
{
  "username": "",
  "password": ""
}
```

### 로그아웃
##### Verb
POST
##### URI
/logout
##### Params
```json
N/A
```

# Room

### 방 목록
##### Verb
GET
##### URI
/rooms
##### Params
```json
N/A
```

### 방 생성
##### Verb
POST
##### URI
/rooms
##### Params
```json
{
  "title": "",
  "capacity": "",
  "owner": ""
}
```

### 방 참가
##### Verb
POST
##### URI
/rooms/{roomid}/{userid}
##### Params
```json
N/A
```

### 방 나가기
##### Verb
DELETE
##### URI
/rooms/{roomid}/{userid}
##### Params
```json
N/A
```
