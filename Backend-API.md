# Auth

### 사용자 등록
###### POST /register
###### Request Params
```json
{
  "username": "",
  "password": "",
  "email": ""
}
```

### 로그인
###### POST /login
##### Request Params
```json
{
  "email": "",
  "password": ""
}
```

### 로그아웃
###### POST /logout
##### Request Params
```json
N/A
```

# Room

### 방 목록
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
      "title": "First Room", 
      "status": "opened", 
      "owner": "edfab9de-17c2-49ef-99cb-abfc159a1224", 
      "created": "2013-0411T00:32:29.673Z" 
    },
    { 
      "id": 2, 
      "title": "Updated Room Name", 
      "status": "playing",
      "owner": "edfab9de-17c2-49ef-99cb-abfc159a1224", 
      "created": "2013-0411T00:32:29.673Z" 
    } 
  ] 
}
```

### 방 생성
##### POST /rooms
##### Request Params
```json
{
  "title": "",
  "password": "",(option)
  "capacity": "",
  "ownerId": ""
}
```
##### Response Body
```json
{ 
  "_id": "xiZWmCs",
  "title": "방1111111",
  "password": "1234",
  "capacity": 5,
  "ownerId": "NZPao2J",
  "status": "01",
  "wordseed": "256",
  "gameround": 1,
  "__v": 0,
  "date": "2015-09-21T08:39:11.767Z",
  "sketchbooks": [],
  "users": [
    "NZPao2J"
  ]
} 
```

### 방 목록 조회
##### GET /rooms
##### Request Params
```json
{
  N/A
}
```
##### Response Body
```json
{ 
  "_id": "xiZWmCs",
  "title": "방1111111",
  "password": "1234",
  "capacity": 5,
  "ownerId": "NZPao2J",
  "status": "01",
  "wordseed": "256",
  "gameround": 1,
  "__v": 0,
  "date": "2015-09-21T08:39:11.767Z",
  "sketchbooks": [],
  "users": [
    "NZPao2J"
  ]
} 
...
{
  "_id": "rH6gbPN",
  "title": "오늘의 방 게임 한 판!",
  "password": "1234",
  "capacity": 6,
  "ownerId": "NZPao2J",
  "status": "01",
  "wordseed": "41",
  "gameround": 1,
  "__v": 0,
  "date": "2015-09-22T01:46:57.482Z",
  "sketchbooks": [],
  "users": [
    "NZPao2J"
  ]
}
```
### 방 조회
##### GET /rooms/{roomid}
##### Request Params
```json
{
  N/A
}
```
##### Response Body
```json
{
  "_id": "rH6gbPN",
  "title": "오늘의 방 게임 한 판!",
  "password": "1234",
  "capacity": 6,
  "ownerId": "NZPao2J",
  "status": "01",
  "wordseed": "41",
  "gameround": 1,
  "__v": 0,
  "date": "2015-09-22T01:46:57.482Z",
  "sketchbooks": [],
  "users": [
    "NZPao2J"
  ]
}
```

### 방 참가
###### POST /rooms/{roomid}/{userid}
##### Request Params
```json
N/A
```

### 방 나가기(미완성)
###### DELETE /rooms/{roomid}/{userid}
##### Request Params
```json
N/A
```

### 방 삭제(모두 나가는 경우)
###### DELETE /rooms/{roomid}
##### Request Params
```json
N/A
```

# Word

### 단어묶음 가져오기


# Game

### 게임 생성

### 게임 준비

### 게임 시작

### 게임 종료


# Sketchbook

### 스케치북 생성

### 스케치북 조회

### 스케치북 업데이트


# Rank

### 순위 조회
##### POST /ranks/{gameId}
##### Request Params
```json
N/A
```
