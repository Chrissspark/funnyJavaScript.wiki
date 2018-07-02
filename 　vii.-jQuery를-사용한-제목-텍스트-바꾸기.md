```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <script src="https://code.jquery.com/jquery-2.1.0.js"></script><!--jQuery라이브러리 불러옴-->
  <title>jQuery를 사용한 제목 텍스트 바꾸기</title>
</head>
<body>
<h1 id="sub-heading">안녕하세요!</h1>
<script>
  var newHeadingText2 = prompt("새로운 제목을 입력해주세요.");
  $("#sub-heading").text(newHeadingText2); 
  
</script>  
</body>
</html>  
```  
jQuery는 $(달러) 함수로, 선택자 문자열이라는 인수를 하나 전달함.  
$("#sub-heading nav>ul li") 처럼 id인 sub-heading의 객체 안에 있는 nav 엘리먼트 직계의 ul 안에 있는 li를 읽어올 수도 있다.   
  
jQuery의 $함수를 .noConflict(); 메서드를 통해 다른 기호로 변경할 수도 있다.  
```javascript    
$.noConflict();     // $식별자를 사용하지 않겠다.
  var J = jQuery;    // jQ framework를 변수 J로 지정하겠다.
    J(document).ready(function(){
        J('h1').addClass('high_light');
  });
```  
noConflict() 메서드는 공동프로젝트에서 주로 사용하며 (개인만의 식별자로 서로 엉키지 않도록 ex. php)    
위의 J 이외의 자신만의 식별자를 지정하여 이용할 수있다.  