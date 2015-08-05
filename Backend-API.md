## Auth

#### 사용자 등록
###### POST /register
##### Request Params
```json
{
  "username": "",
  "password": "",
  "displayname": ""
}
```

#### 로그인
###### POST /login
##### Request Params
```json
{
  "username": "",
  "password": ""
}
```

#### 로그아웃
###### POST /logout
##### Request Params
```json
N/A
```

# Room

#### 방 목록
###### GET /rooms
##### Request Params
```json
N/A
```
##### Response Body
```json
{ 
  "count": 2, 
  "results": [
    { 
      "id": 1, 
      "name": "First Room", 
      "description": "RoomDescription", 
      "lastActivity": "2013-04-11T00:32:29.673Z", 
      "isClosed": false, 
      "owner": "edfab9de-17c2-49ef-99cb-abfc159a1224", 
      "created": "2013-0411T00:32:29.673Z" 
    }

    { 
      "id": 2, 
      "name": "Updated Room Name", 
      "description": "Updated Description", 
      "lastActivity": "2013-04-11T00:32:29.673Z", 
      "isClosed": false, 
      "owner": "edfab9de-17c2-49ef-99cb-abfc159a1224", 
      "created": "2013-0411T00:32:29.673Z" 
    } 
  ] 
}
```

#### 방 생성
##### POST /rooms
##### Request Params
```json
{
  "title": "",
  "capacity": "",
  "owner": ""
}
```

#### 방 참가
###### POST /rooms/{roomid}/{userid}
##### Request Params
```json
N/A
```

#### 방 나가기
###### DELETE /rooms/{roomid}/{userid}
##### Request Params
```json
N/A
```
