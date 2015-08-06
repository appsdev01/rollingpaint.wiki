# Auth

### 사용자 등록
###### POST /register
###### Request Params
```json
{
  "username": "",
  "password": "",
  "displayname": ""
}
```

### 로그인
###### POST /login
##### Request Params
```json
{
  "username": "",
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
  "capacity": "",
  "owner": ""
}
```
##### Response Body
```json
{ 
  "id": 2, 
  "title": "New Playroom!", 
  "status": "opened",
  "owner": "edfab9de-17c2-49ef-99cb-abfc159a1224", 
  "created": "2013-0411T00:32:29.673Z" 
} 
```

### 방 조회
##### GET /rooms/{roomid}
##### Request Params
```json
N/A
```
##### Response Body
```json
{ 
  "id": 2, 
  "title": "Updated Room Name", 
  "status": "playing",
  "owner": "edfab9de-17c2-49ef-99cb-abfc159a1224", 
  "created": "2013-0411T00:32:29.673Z" 
} 
```

### 방 참가
###### POST /rooms/{roomid}/{userid}
##### Request Params
```json
N/A
```

### 방 나가기
###### DELETE /rooms/{roomid}/{userid}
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
