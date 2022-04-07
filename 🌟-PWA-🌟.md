# ❓ PWA 세팅 방법 ❓
## 1. PWA builder 페이지에서 배포한 url 주소를 입력한다.
→ AWS를 통해 배포한 사이트를 https로 변환까지 마친 상태라 배포한 주소를 그대로 넣어주었다.  

## 2. 결과가 나온다!!!
- Manifest   
CRA를 하는 과정에서 manifest.json이 기본적으로 생성기 때문에 manifest는 120점으로 나왔다.  
로고가 나오고 icon과 favicon 등만 업데이트 해주었다.

- Service Worker   
1) PWA builder 상단 탭에 있는 Service Worker Options에 들어가서 Offline page 우측에 있는 Add to Base Package를 클릭한다.  
2) Overview 페이지로 다시 넘어와서 하단에 있는 Next 버튼을 누르고, Generate를 누르면 압축파일을 다운로드 할 수 있다.  
3) 해당 파일 중 pwabuilder-sw.js 파일을 public 폴더에 넣어준다.  

## 4. index.html 수정
- pwabuilder 깃허브 : https://github.com/pwa-builder/pwabuilder-web/blob/V2/src/assets/next-steps.md   

여기에서 4, 5번에 있는 코드를 index.html head 있는 부분에 복붙해준다.  
5번은 head 끝에 넣어줘야 한다.  
 
## 5. 추가 반영필요
### 5-1. offline.html 파일을 만들어야 한다.  
public 폴더 안에 offline.html 파일을 만들어주고 오프라인일 경우 띄워줄 페이지를 만들어준다.   

### 5-2. service worker인 pwabuilder-sw.js 파일을 수정한다.
1) importScripts 부분을 날린다.  
2) if 문으로 되어있는 부분을 날린다. (workbox와 연관되어 있는데 우리는 workbox를 따로 쓰지 않았으므로 날려준다.)  
3) var self = this; 코드를 추가해준다.   
4) workbox를 날렸기 때문에 service worker를 등록해주는 코드가 필요하다.  
특정 사이트에서 가져오지 않고, 새로 창을 열어서 터미널에 입력하여 새로운 프로젝트를 만든다.
자동생성된 service-worker.js랑 serviceworkerRegistration.js 파일을 그대로 프로젝트에 옮겨준다.

### 5-3. index.js 수정
```javascript
import * as serviceWorkerRegistration from "./serviceWorkerRegistration";
...

serviceWorkerRegistration.register();
```

### 5-5. prefer_related_applications : true 추가


# 📚 PWA 참고자료
- PWA 개념과 따라 만들기(드림코딩) : https://www.youtube.com/watch?v=FEBkne7Nyu4  
- PWA builder : https://www.pwabuilder.com/  
- PWA builder github : https://github.com/pwa-builder/pwabuilder-web/blob/V2/src/assets/next-steps.md  
- Service Worker 참고 : https://kwanghyuk.tistory.com/200  
- Service Worker 오류 참고 : https://github.com/scottdomes/pwa-experiment/issues/1  
- Service Worker 오류 참고 : https://stackoverflow.com/questions/44292520/unexpected-use-of-self-no-restricted-globals-react  
- prefer_related_applications : https://developers.google.com/web/fundamentals/app-install-banners/native​  

 