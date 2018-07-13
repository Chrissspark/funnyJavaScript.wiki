함수를 바로 실행하지 않고, 특정한 시간이 지난 뒤에 실행하도록 함수의 실행을 지연하는 것을 카리켜 **타임아웃을 설정한다** 라고 한다.  
```javascript
setTimeout(함수, 타임아웃)
//함수: 타임아웃 밀리초가 지난 후에 호출할 함수  
//타임아웃: 함수를 호출하기 전에 기다리는 밀리초 단위 시간
```  

```javascript
var timeUp = function (){
  alert("시간끌기");
};  
  
setTimeout(timeUp, 3000);
```  
3초 후에 timeUp 이라는 함수를 실행하라는 함수 실행 지연 (setTimeout함수)