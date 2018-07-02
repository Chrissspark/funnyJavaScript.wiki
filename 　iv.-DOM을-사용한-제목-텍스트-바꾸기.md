```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <title>DOM and jQuery</title>
</head>
<body>
  <h1 id="main-heading">안녕하세요!</h1>
  <script>
    var headingElement = document.getElementById("main-heading"); // 변수에 doc.get("")를 저장
    console.log(headingElement.innerHTML);
    var newHeadingText = prompt("새로운 제목을 입력해주세요"); // 프롬프트로 변경할 제목을 정함.
    headingElement.innerHTML = newHeadingText;  //headingElement를 newHeadingText로 변경함.
  </script>
</body>
</html>
```  
