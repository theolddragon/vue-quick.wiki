# let과 const

- var 키워드의 문제점
    + 호이스팅 : 실행 컨텍스트가 만들어진 후에 var 키워드가 부여된 변수를 미리 생성하는 것
    + 중복 선언해도 오류가 발생하지 않음
    + 블록 단위의 스코르플 지원하지 않음
    
- let 키워드
    + var 키워드의 문제를 해결하기 위해서 지원함

- const 키워드
    + 상수 기능을 제공
    + let과 동일하게 중복 선언을 허용하지 않음


# 기본 파라미터와 가변 파라미터

- 기본 파라미터(Default Parameter)
    + 함수 파라미터의 기본값을 지정할 수 있음

- 가변 파라미터(Rest Operator)
    + 여러 개의 파라미터 값을 배열로 받을 수 있도록 함


# 구조분해 할당(destructuring assignment)

- 배열, 객체들의 값들을 추출하여 여러 변수에 할당할 수 있는 기능을 제공


# 화살표 함수(Arrow function)

- 기존 함수 표현식에 간결함을 제공함
- 함수를 정의하는 영역의 this를 그대로 전달받을 수 있음


# 새로운 객체 리터럴

- 객체의 속성을 작성할 때 변수명과 동일하다면 생략할 수 있음
- 메서드 표기 시에 function 키워드를 사용하지 않고 {} 바로 {} 구현부를 사용 가능


# 템플릿 리터럴(Template Literal)

- 역따옴표(Backquote:` )로 묶어진 문자열에서 템플릿 대입문(${})을 이용해 동적으로 문자열을 끼워넣어 구성 가능
- 개행 문자를 포함하여 여러 줄로 작성할 수 있음


# 컬렉션

- Set 
    + 중복을 허용하지 않는 순서가 보장된 값들의 집합
    + 배열과 유사하게 사용되며, 상호 변환이 가능함
    + 요소의 값으로 삭제하는 기능을 제공함
    + indexOf 메소드로 값을 확인하는 것보다 has가 더 빠름, NaN은 배열에서 indexOf로 찾을 수 없음

- Map : 키-값 쌍의 집합체, 키는 고유한 값이어야 함

- WeakMap와 WeakSet
    + WeakMap은 오브젝트만을 키로 허용하고 임의의 값을 허용함
    + WeakSet은 오브젝트만을 요소로 허용함
    + 객체에 대한 참조가 더이상 존재하지 않을 경우 가비지 컬렉션의 대상이 됨
    + WeakMap은 키들의 열거형을 지원하지 않음


# 클래스

- 공식적으로 클래스를 지원함

## 정적 메서드(Static Method), 클래스 메소드(Class Method)
- static 이라는 modifier keyword로 선언된 메소드
- static으로 선언되었기 때문에 static 메소드라고 더 많이 자주 불림
    + 메소드가 해석되어 메모리에 준비상태로 되는 시점은 클래스가 로드될 때
    + 메모리 영역은 클래스 로드 메모리 영역
- static으로 선언된 모든 것들(메소드, 멤버변수)은 로드된 클래스처럼 해당 어플리케이션 내에선 언제든지 호출 될 수 있음
- 단점
    + 메소드 override가 불가능
    + 메소드 구현 코드 내에서 this, super를 사용할 수 없음
- 정적 메서드를 사용하는 경우
    + 같은 클래스에 있는 다른 메소드와 데이터 공유(멤버변수를 이용하여)를 하지 않는 경우
    + 생성자 대신에 사용
    + static 메소드가 static 메소드를 직접 호출해야 할 경우, 주로 테스트 메소드를 만들 때 쓰임

* 클래스 로드 : byte 코드로 되어있는 클래스파일( xxx.class)를 해당 OS가 해석 가능한 바이너리 코드로 번역되어 메모리로 올라가서 쓰일(used) 준비상태로 되는것.

## 인스턴스 메서드(Instance Method) 
- static 으로 선언되지 않은 메소드
    + 메소드가 해석되어 메모리에 준비상태로 되는 시점은 new 연산자에 의해서 객체화가 이루어 질 때
    + 메소드를 호출하려면 사전에, new 연산자를 이용하여 하나의 독립된 객체(인스탄스-instance)를 만들고 그 인스턴스를 사용하여 메소드를 호출
    + 객체지향프로그래밍에서 일반적으로 메소드를 쓰는 방법


# 모듈(Module)

- 독립성을 가진 재사용 가능한 코드 블럭
- import, export 구문을 이용해서 모듈을 가져오거나 내보낼 수 있음
- 모듈 내부에서 선언된 모든 변수, 함수, 객체, 클래스는 지역적인 것(local)으로 간주됨


# Promise

- 비동기 처리를 좀 더 깔끔하게 수행할 수 있음



# ES2018

## Object rest, spread

- 객체를 해체할 수 있음

- rest
    + 선택되지 않은 나머지 속성들을 모아주는 기능
    + rest를 할 때 값은 복사하고, 객체는 참조
```
const { a, ...rest } = { a: 1, b: 2, c: 3 };
console.log(rest); // { b: 2, c: 3}
const { d, g, ...rest2 } = { d: 4, e: { f: 6 }, g: 7, h: 8 }
console.log(rest2); // { e: { f: 6 }, h: 8 } ( { f: 6 }은 복사가 아니라 참조)
```

- spread
    + Object.assign과 비슷한 기능, 하나 이상의 소스 개체에서 대상 개체로 값을 복사
    + 값은 복사하고, 객체는 참조
    + 만약 같은 속성명이 있다면 뒤의 것이 앞의 것을 덮어씌움
```
const obj = { a: 1, b: 2, c: 3 };
const spread = {
  a: 3,
  d: 4,
  ...obj,
};
console.log(spread); // { a: 1, b: 2, c: 3, d: 4 } (a: 3이 덮어씌워짐)
const spread2 = {
  a: 2,
  c: 4,
  ...obj,
  a: 3,
  b: 5,
};
console.log(spread2)
```


## Promise finally

- Promise 성공, 실패 여부와 상관없이 무조건 실행되는 메서드
- finally에서 return하는 프로미스는 resolve 값은 바꿀 수 없고, reject 값만 바꿀 수 있음
```
Promise.resolve('hello')
  .then((msg) => Promise.resolve(msg))
  .finally(() => console.log('finally!'))
  .then((msg) => console.log(msg)); // 콘솔에 finally와 hello가 찍힘
```


## Async iteration

- async 문법을 생성기랑 for of 문에서 사용 가능
```
async function* gen() {
  yield 1;
  yield 2;
  yield 3;
}
const itr = gen();
itr.next().then((it) => {
  console.log(it.value); // 1
});
```

```
(async() => {
  const promises = ['1000', '2000', '3000'].map((timer) => (
    new Promise((res, rej) => {
      setTimeout(() => res(timer), timer);
    })
  ));
  for await (const result of promises) {
    console.log(result);
  }
})();
```


## 정규표현식 강화

- s 플래그가 추가되어 .(점)의 기능이 강화, \n도 매칭
```
/zero.cho/s.test('zero\ncho') // true
/zero.cho/.test('zero\ncho') // false
```

- lookbehind가 생김
    + 특정 문자열 뒤의 문자열을 찾는 기능(이전까지는 특정 문자열 앞의 문자열만 찾을 수 있었음)
    + 이를 위해 ?>=와 ?>! 심볼이 추가

- 캡쳐링 그룹에 이름을 정해줄 수 있음
    + 캡쳐링 그룹 : 정규 표현식에서 괄호로 묶어준 것들
```
const result = /(?<babo>바보)(?<name>제로초)/.exec('바보제로초');
result.groups.babo; // 바보
result.groups.name; // 제로초
result.groups[1]; // 바보
result.groups[2]; // 제로초
```
