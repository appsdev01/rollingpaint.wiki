# 인증

| Name         | Method    | URI           | Parameters                                          |
| :----------: |-----------|---------------|-----------------------------------------------------|
| 사용자 등록   | POST      | /register     | ```{username:"", password:"", displayname:""}```    |
| 로그인        | POST      | /login        | ```{username:"", password:""}```                    |
| 로그아웃      | POST      | /logout       |                                                     |

# Room

| Name         | Method    | URI           | Parameters                                          |
| :----------: |-----------|---------------|-----------------------------------------------------|
| 방 목록      | GET      | /rooms         |                                                      |
| 방 생성      | POST      | /rooms        | ```{title:"", capacity:""}```                        |
| 방 참가      | POST      | /rooms/{roomid}/{userid} |                                           |
| 방 퇴장      | DELETE    | /rooms/{roomid}/{userid} |                                           |
