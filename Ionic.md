# Ionic 버전 업데이트
#####bower.json 파일 내 # 뒤에 버전을 변경
```json
{
  "name": "HelloIonic",
  "private": "true",
  "devDependencies": {
    "ionic": "driftyco/ionic-bower#1.1.1"
  }
}
```

##### Windows CMD
```cmd
D:\rollingpaint> npm install ionic -g
D:\rollingpaint> set PROXY=http://XX.XX.XX.XX:XXXX
D:\rollingpaint> ionic lib update
```