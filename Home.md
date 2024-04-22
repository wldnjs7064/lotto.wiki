### HTML 코드 컨벤션 가이드

1. **들여쓰기와 공백**
   - 들여쓰기에는 스페이스 두 칸을 사용합니다.
   - 태그 간에는 하나의 공백을 사용합니다.

```html
<!DOCTYPE html>
<html>
  <head>
    <title>프론트엔드 미니 프로젝트</title>
  </head>
  <body>
    <div class="container">
      <h1>Hello, world!</h1>
    </div>
  </body>
</html>
```

2. **태그 및 속성**
   - 태그와 속성은 모두 소문자로 작성합니다.
   - 속성값은 큰 따옴표(" ")로 감싸줍니다.

```html
<a href="https://www.example.com">링크</a>
<img src="image.jpg" alt="이미지">
<input type="text" placeholder="이름">
```

### CSS 코드 컨벤션 가이드

1. **들여쓰기와 공백**
   - 들여쓰기에는 스페이스 두 칸을 사용합니다.
   - 중괄호 안에는 한 칸의 공백을 추가합니다.

```css
.selector {
  property: value;
  another-property: value;
}
```

2. **하이픈(-)과 언더스코어(_)**
   - 클래스명 및 아이디는 하이픈을 사용하여 작성합니다.

```css
.my-class {
  property: value;
}

#my-id {
  property: value;
}
```

### JavaScript 코드 컨벤션 가이드

1. **들여쓰기와 공백**
   - 들여쓰기에는 스페이스 두 칸을 사용합니다.
   - 중괄호는 항상 새로운 줄에 시작하며, 내용은 한 칸 들여씁니다.

```javascript
function myFunction() {
  if (condition) {
    // 내용
  } else {
    // 내용
  }
}
```

2. **변수 선언**
   - 변수는 `let` 또는 `const`를 사용하여 선언합니다.
   - `var`는 사용하지 않습니다.

```javascript
let myVariable = 10;
const myConstant = 'Hello';
`````