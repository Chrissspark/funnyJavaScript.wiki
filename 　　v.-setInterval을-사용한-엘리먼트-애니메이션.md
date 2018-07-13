setInterval은 웹 브라우저에서 엘리먼트를 애니메이션으로 보여줄 때도 사용할 수 있다.  
```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <script src="https://code.jquery.com/jquery-2.1.0.js"></script>
  <title>Document</title>
</head>
<body>
  <h1 id="hi">PUSH ME TO RIGHT</h1>      

    <script>
    var leftOffset = 0;
    var moveHeading = function() {
      $("#hi").offset({ left: leftOffset });
      leftOffset++;
      if(leftOffset > 400){
        leftOffset = 0;
      }
    };
    setInterval(moveHeading, 10);
    </script>
</body>
</html>
```