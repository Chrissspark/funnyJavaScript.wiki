setInterval 함수는 setTimeout 과 비슷하지만 일정한 시간각격을 두고 주어진 함수를 반복해서 실행한다.  
```javascript
setInterval(함수, 시간간격)  
//함수: 시간각격 밀리초마다 호출할 함수  
//시간간격: 함수를 호출하고 다음에 호출할 때까지 기다리는 밀리초 시간
```  

1초에 1번씩 콘솔에 메세지를 출력하는 예제
```javascript
var counter = 1;  
  
var printMessage = function () {  
  console.log("기록을 시작한 지 "+ counter+ "초가 지났습니다.");  
  counter++;
};  
  
var intervalId = setInterval(printMessage, 1000);
//기록을 시작한 지 1초가 지났습니다.  
//기록을 시작한 지 2초가 지났습니다.  
//기록을 시작한 지 3초가 지났습니다.  
//기록을 시작한 지 4초가 지났습니다.  
//기록을 시작한 지 5초가 지났습니다.  
//이렇게 사용하려면 반복문을 사용해야 할듯
clearTimeout(intervalId);
```  
  
연습문제  
```javascript
var counter = 1;  
  
var printMessage = function () {  
  console.log("기록을 시작한 지 "+ counter+ "초가 지났습니다.");  
  counter++;
};  
  
var intervalId = setInterval(printMessage, 5000);
```


