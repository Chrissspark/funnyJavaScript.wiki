id를 통해 고유한 이름으로 설정된 엘리먼트가 있으면 document.getElementById라는 DOM 메서드를 사용해 "main-heading" 엘리먼트를 가져올 수 있다. 이때, 각 id는 **유일**해야한다.

```javascript
var headingElement = document.getElementById("main-heading");
```  
document.getElementById("main-heading"); 를 실행하면 웹 브라우저는 id가 "main-heading" 인 엘리먼트를 찾는다.  그 후, 해당하는 id가 설정된 DOM객체가 반환되고 우리는 이 DOM 객체를 headingElement라는 변수에 저장함.  
선택한 엘리먼트는 자바스크립트를 사용해 조작할 수 있다. 예를들어, .innerTHML 프로퍼티를 사용하면 선택된 엘리먼트 내부에 있는 글자를 가져오거나 바꿀 수 있다.  
```javascript
headingElement.innerHTML;
```  
이 코드는 getElementById 를 통해 선택한 엘리먼트인 headingElement 내부에 있는 THML 콘텐츠를 반환한다.  


