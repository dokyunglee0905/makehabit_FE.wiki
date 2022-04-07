## 토큰 관련 문제
로그인 시 LocalStorage에 토큰을 넣어서, 화면 전환이 되면서 토큰값을 가져오게 설계하였으나 토큰 값이 정상적으로 들어가나 토큰 값을 제대로 가져오지 못하는 문제가 발생하였다.
화면이 전환될때 새로고침을 해주면 문제가 해결되었으나, 다른 방법으로 해결할 수 없을까?에 대한 고민에서 부터 시작되었다.

### 기존에 사용된 코드
```javascript
const instance = axios.create({
  baseURL: "https://makehabitapi.shop/",
  headers: {
    Authorization: `Bearer ${localStorage.getItem("token")}`,
    "content-type": "application/json;charset=UTF-8",
    accept: "application/json, text/plain,*/*",
  },
});
```

### 1차 수정 코드
- 1차적으로 응답 받았을때(response할때) 헤더에 토큰값이 없다는 오류(401 오류)나면 헤더 토큰 값을 다시 불러와서 넣어주는 방식으로 해결하였다.
```javascript
instance.interceptors.response.use(
  (response) => {
    return response;
  },
  (error) => {
    const {
      config,
      response: { status },
    } = error;

    const originalRequest = config;

    if (status === 401) {
      console.log("401error", config);
      const refreshToken = `Bearer ${localStorage.getItem("token")}`;

      originalRequest.headers = { Authorization: refreshToken };
      return axios(originalRequest);
    }
    return Promise.reject(error);
  }
);
```

### 1차 코드 문제점
- 이렇게 되니 문제점이 api에서 토큰값만 필요한 곳에서는 문제가 없었는데, 토큰값과 데이터를 전송해주는 api에서는 데이터가 전송이 되지 않아서 오류가 나는 문제가 발생하였다.
- 이렇게 되니 헤더값이 없어서 오류나는 문제가 없어져서 근본적인 문제가 사라져서 문제가 해결됨
### 2차 수정 코드
- 그래서 찾은 방식이 요청할때(request할때) 헤더에 토큰값을 넣어주는 방법이다.
```javascript
instance.interceptors.request.use(
  function (config) {
    config.headers["Authorization"] = `Bearer ${localStorage.getItem("token")}`;
    return config;
  },
  function (error) {
    console.log(error);
    return Promise.reject(error);
  }
);
```
