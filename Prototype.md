# prototype

## Array.prototype
[JavaScript Array Reference](https://www.w3schools.com/jsref/jsref_obj_array.asp)
* Array.join() : 배열의 모든 요소를 연결해 하나의 문자열로 만듬.
  ```html
  <script>
  var a = ['바람', '비', '불'];
  var myVar1 = a.join();      // myVar1에 '바람,비,불'을 대입
  var myVar2 = a.join(', ');  // myVar2에 '바람, 비, 불'을 대입
  var myVar3 = a.join(' + '); // myVar3에 '바람 + 비 + 불'을 대입
  var myVar4 = a.join('');    // myVar4에 '바람비불'을 대입
  console.log(myVar1);
  </script>
  ```
* Array.reverse() : 배열의 요소 순서를 반대로 바꿈.
  ```html
  <script>
  
  </script>
  ```
* Array.sort() : 배열 요소를 정렬함.
  ```html
  <script>
  
  </script>
  ```
* Array.concat() : 둘 이상의 배열을 조인하고 조인 된 배열의 복사본을 반환함.
  ```html
  <script>
  
  </script>
  ```
* Array.slice() : 배열의 일부를 선택하고 새 배열을 반환함.
  ```html
  <script>
  
  </script>
  ```
* Array.splice() : 배열에서 요소를 추가/제거함.
  ```html
  <script>
  
  </script>
  ```
* Array.push() : 새로운 요소를 배열의 끝에 추가하고 새로운 길이를 반환함.
  ```html
  <script>
  
  </script>
  ```
* Array.pop() : 배열의 마지막 요소를 제거하고 그 요소를 반환함.
  ```html
  <script>
  
  </script>
  ```
* Array.shift() : 배열의 첫 번째 요소를 제거하고 그 요소를 반환함.
  ```html
  <script>
  
  </script>
  ```
* Array.unshift() : 새로운 요소를 배열의 처음에 추가하고 새로운 길이를 반환함.
  ```html
  <script>
  
  </script>
  ```
* Array.toString() : 배열을 캐릭터 라인으로 변환 해, 결과를 돌려줌.
  ```html
  <script>
  
  </script>
  ```
* Array.indexOf() : 배열의 요소를 검색해 그 위치를 돌려줌.
  ```html
  <script>
  
  </script>
  ```

## String.prototype
[JavaScript String Reference](https://www.w3schools.com/jsref/jsref_obj_string.asp)
* String.replace() : 문자열에 지정된 값 또는 정규 표현식을 검색하고 지정된 값이 대체되는 새 문자열을 반환함.
  ```html
  <script>
  
  </script>
  ```
* String.slice() : 문자열의 일부를 추출하여 새 문자열을 반환함.
  ```html
  <script>
  
  </script>
  ```
* String.split() : 문자열을 부분 문자열의 배열로 나눔.
  ```html
  <script>
  
  </script>
  ```
* String.search() : 문자열에 지정된 값 또는 정규 표현식을 검색하고 일치 항목의 위치를 반환함.
  ```html
  <script>
  
  </script>
  ```
* String.match() : 문자열에서 정규식과 일치하는 항목을 검색하고 일치 항목을 반환함.
  ```html
  <script>
  
  </script>
  ```
* String.trim() : 문자열의 양쪽 끝에서 공백을 제거함.
  ```html
  <script>
  
  </script>
  ```
* String.indexOf() : 호출한 문자열에서 지정된 값의 처음 발견 된 위치의 위치를 반환함. 해당되는 값이 없으면 -1이 출력됨.
  ```html
  <script>
  // str 함수
  var str = "Hello world, welcome to the universe.";
  var n = str.indexOf("welcome");
  
  console.log(n); // 13 앞에서 13번째에 위치함(0부터 시작/공백 포함)
  </script>
  ```

## Object.prototype
* Object.hasOwnProperty() : 호출한 객체에 인자로 넘긴 문자열 이름의 프로퍼티나 메서드가 있는지 체크함.
  ```html
  <script>
  // Person() 생성자 함수
  function Person(name, age, hobby) {
    this.name = name;
    this.age = age;
    this.hobby = hobby;
  }
  
  // foo 객체 생성
  var foo = new Person('foo', 30, 'tennis');
  
  // 프로토타입 체이닝
  console.log(foo.hasOwnProperty('name')); // true
  console.log(foo.hasOwnProperty('hobby')); // true
  console.log(foo.hasOwnProperty('gender')); // false
  
  // Person.prototype 객체 출력
  console.dir(Person.prototype);
  </script>
  ```