setTimeout을 사용해 지연된 함수 호출을 설정하고 난 후에, 다시 호출하지 않아야 할 때 clearTimeout 함수를 사용해 취소 시킬 수 있다.  
```javascript
var doHomeworkAlarm = function () {
  alert("숙제시간");
};  
  
var timeoutId = setTimeout(doHomeworkAlarm, 60000);
clearTimeout(timeoutId);
```  
알람을 60초 후에 한번 호출하고 그 다음엔 호출하지 않는다.