## Auth

#### 사용자 등록
###### POST /register
##### Params
```json
{
  "username": "",
  "password": "",
  "displayname": ""
}
```

#### 로그인
###### POST /login
##### Params
```json
{
  "username": "",
  "password": ""
}
```

#### 로그아웃
###### POST /logout
##### Params
```json
N/A
```

# Room

#### 방 목록
###### GET /rooms
##### Params
```json
N/A
```

#### 방 생성
##### POST /rooms
#### Params
```json
{
  "title": "",
  "capacity": "",
  "owner": ""
}
```

#### 방 참가
###### POST /rooms/{roomid}/{userid}
##### Params
```json
N/A
```

#### 방 나가기
###### DELETE /rooms/{roomid}/{userid}
##### Params
```json
N/A
```
