### 🔥도입이유 및 문제 상황
내 챌린지 인증 페이지에서 웹페이상 표기된 날짜와 DB 시간에서의 갭이 발생하였습니다. <br/>
DB에서 UTC +00시 기준으로 저장되어 , 한국 기준 시간인 UTC_09와 차이가 났던 문제였고 <br/>
사용자 위치헤 따라 맞춰진 시간을 보여주는것이 필요하다 판단되어 toLocaleStriong 도입하였습니다. 

### ✨ 해결방법
 1안 . DB 저장되는 데이터자체를 한국 기준으로 변경 <br/>
2안 . DB에서 받아오는 UTC 기준의 시간을 사용자 위치 기준으로 변경 <br/>
<br/>

두가지 방안 중 모든 유저의 사용성을 위하여 사용자 로컬위치 기준으로 보여주기 위하여 <br/>
DB에서 데이터 받아오는 시점에서 toLocaleString 사용하여 날짜 계산을 진행하였습니다. 
<br/>

```javascript
  const date = new Date(post?.startAt);
  const koStartAt = date.toLocaleString();
  const todayDate = new Date();
  const today = moment(todayDate, "YYYY-MM-DD").format("YYYY-MM-DD");
  const setDay = moment(koStartAt, "YYYY-MM-DD").format("YYYY-MM-DD");
```

### ✔적용 된 이미지 

![image](https://user-images.githubusercontent.com/97431034/162202168-f1335b9f-5f85-4094-9786-7d3e23d7f7eb.png)
