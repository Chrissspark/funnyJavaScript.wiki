```javascript
  var clickHandler = function (){ 
    console.logg("Click! "+ event.pageX+ " "+ event.pageY);
  };
  $("h1").click(clickHandler);
```  
클릭된 h1 의 좌표를 찍어서 콘솔에 뿌려준다.  
좌표는 픽셀로 표시한다.  