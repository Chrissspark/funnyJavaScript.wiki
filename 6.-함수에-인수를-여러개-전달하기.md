함수에는 인수를 두 개 이상 전달할 수도 있다.
```javascript
function (agument1,agument2){
  console.log("첫 번째 인수의 값":agument1);
  console.log("두 번째 인수의 값":agument2);
}

```  
  
  
고양이를 그릴때에도 두개의 인수를 사용 할 수 있다.
##### 함수작성
```javascript
function drawCat (반복횟수,그릴내용) {
  for(var i= 0; i< 반복횟수; i++;){
   console.log(i+ ". "+ 그릴내용);
}
```  
##### 결과1
```javascript
drawCat(5, "=^.^=");
0. =^.^=
1. =^.^=
2. =^.^=
3. =^.^=
4. =^.^=
```  
  
##### 결과2  
```javascript
drawCat(4, "^_^");
0. ^_^
1. ^_^
2. ^_^
3. ^_^
```  
  
##### 결과3
```javascript
drawCat(2, "(>_<)");
0. (>_<)
1. (>_<)
```

