### 🔥문제 상황
예상 종료일이 date의 초기값으로 노출이 되었습니다. (ex : 1900.00.00 )

### ✨ 해결방법
useState 이용하여 초기값을 null로 설정하였으며, null일 때 default값 주어 해결하였습니다. 

step1. 선택한 날짜 초기값 null 지정 (null 지정 안할 시 오류남)
```  javascript
  const [date, setDate] = useState(null);
```

step2. 삼항 연산자로 null 값일 경우에 default 값 노출 
```  javascript
 <StartDate>{date ? transformDay : "2022년 00월 00일"}</StartDate>
````

![image](https://user-images.githubusercontent.com/97431034/162237741-d93fca8b-9e7d-4a3b-a739-c0a24e68f813.png)

### 🔥문제 상황
