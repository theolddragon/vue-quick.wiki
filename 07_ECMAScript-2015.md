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


# 반복기(iterator), 생성기(generator)

## 반복기(iterator)

```
let factorial = {
  [Symbol.iterator]() {
    let count = 1;
    let cur = 1;
    return {
      next() {
        [count, cur] = [count + 1, cur * count];
        return { done: false, value: cur };
      }
    }
  }
};
for (let n of factorial) {
  if (n > 10000000) {
    break;
  }
  console.log(n);
} // 1, 2, 6, 24, 120, 720, 5040, 40320, ...
```
- Symbol.iterator : 반복되는 규칙을 내부적으로 처리하는 것을 만드는 부분
    + Symbol 자체가 자바스크립트 내부에서 일어나는 일에 접근할 수 있는 값
    + iterator 속성은 반복을 담당
- return 안에 next가 있는데, 이 부분을 만들어주어야 제대로 된 반복기
- done은 반복 완료 여부를 알려주고, value는 현재값을 나타냄
- for - of 문이 가능한 것들은 모두 Symbol.iterator 속성을 가지고 있음(문자열, 배열, 객체 등)

- 아래는 반복기가 없을 때, 접 하나씩 next 메소드를 호출하면서 다음 수를 불러옴
```
var factorial2 = function() {
  var count = 1;
  var cur = 1;
  return {
    next: function() {
      cur *= count++;
      return { done: false, value: cur };
    }
  };
};
var fact = factorial2();
fact.next().value; // 1
fact.next().value; // 2
fact.next().value; // 6
```

## 생성기(generator)

- 반복기(iterator)의 단점으로 인해 나옴
   + 직접 반복을 호출하고 다음으로 넘어가는 것을 관리할 수 없음
   + 한 번 생성하면 그저 무한히 반복됨

```
function* factGenerator() {
  let cur = 1;
  let count = 1;
  while (true) {
    [count, cur] = [count + 1, cur * count]
    yield cur;
  }
}
let factGen = factGenerator();
factGen.next().value; // 1
factGen.next().value; // 2
factGen.next().value; // 6
```
    + 자동으로 {done, value}를 리턴함
    + function* 은 이 함수가 반복기라는 것을 알려줌
    + yield는 value 값을 정해줌
```
function* customGenerator() {
  yield 1;
  yield 'zero';
  yield ['nero', 'hero'];
}
let cusGen = customGenerator();
cusGen.next(); // { value: 1, done: false }
cusGen.next(); // { value: 'zero', done: false }
cusGen.next(); // { value: ['nero', 'hero'], done: false }
cusGen.next(); // { value: undefined, done: true }
```

- yield* 가능 
    + 값을 자동으로 쪼개 반복함
    + Symbol.iterator가 있는 값들만 쪼갤 수 있음
    + 문자열이나 배열, 다른 반복기 값을 넣을 수 있음
```
function* stringCutter(string) {
  yield* string;
}
const cutter = stringCutter('Zero');
cutter.next().value; // 'Z'
cutter.next().value; // 'e'
```

- next를 통해 생성기에 값을 전달해 줄 수도 있음
    + 전달해준 값은 yield가 받음
    + yield가 받은 값과 next로 나오는 값은 별개
    + 첫 번째 값 전달은 무시됨
```
function* deliverGenerator() {
  console.log('generator called');
  let val = yield;
  console.log('1st', val);
  val = yield 2;
  console.log('2nd',val);
  val = yield;
  console.log('3rd', val);
}
let delGen = deliverGenerator();
delGen.next(1); // 'generator called'
delGen.next(2); // '1st 2', next의 value는 2 
delGen.next(3); // '2nd 3'
delGen.next(4); // '3rd 4', next의 done은 true
```

- return과 throw를 호출할 수 있음
    + `cutter.return();`하는 순간 생성기는 멈추고, done은 true가 됨
    + `cutter.throw();`는 return처럼 생성기는 종료하고, 추가로 에러를 만들어냄, try catch 구문에서 catch로 보낼 수 있음

- 비동기 코드를 동기로 눈속임할 수 있음
```
function async(gen) {
  let iterator = gen();
  let result;
  (function iterate(val) {
    result = iterator.next(val); // yield에 값을 전달
    if (!result.done) { // iterator의 끝까지 반복
      if (result.value.then) { // result의 value가 promise 객체이면
        result.value.then(iterate); // promise의 then을 실행
      } else { // promise 객체가 아니면
        setTimeout(() => { // 비동기로
          iterate(result.value); // 다음 value를 yield로 보내서 처리
        }, 0);
      }
    }
  })();
}
```

```
async(function* findUser() {
  try {
    let user = yield Users.findOne({}).exec();
    user.name = 'zero';
    user = yield user.save();
    user = yield Users.findOne({ gender: 'm' }).exec();
    ...
  } catch(err) {
    console.error(err);
  }
});
```

# Symbol

- 자바스크립트에는 자료형
    + String, Boolean, Number, Undefined, Null, Object(Array와 Function), Symbol

- 주로 객체의 설정을 바꾸는 역할을 함
    + Symbol.hasInstance : instanceof 연산자의 행동을 바꿀 수 있음
    + Symbol.toStringTag : 객체에서 toString을 호출했을 때 [object Object]라고 뜨는데, Object부분을 바꿀 수 있게 해줌
    + Symbol.toPrimitive : 객체를 형변환 했을 때 어떤 값을 취할 지 정할 수 있음

- Symbol은 <b>불변값</b>
    + 한 번 설정하면 그 값을 바꿀 수 없음
```
Symbol('creator') === Symbol('creator'); // false (두 개는 다른 값입니다)
```
    + 생성할 때 마다 새로운 값이 생성됨
    + 전역 Symbol: Symbol의 for 메소드를 사용하여 단 하나의 Symbol을 생성 가능
        = Symbol.keyFor : 전역 Symbol에 대한 키를 조회하는 메소드
```
Symbol.for('creator') === Symbol.for('creator'); // true
```

- Symbol 속성은 반복문에 걸리지 않고, 정확한 키를 사용하지 않으면 조회가 안 되는 만큼, 객체에 대한 부가정보를 위해 사용 가능(Metadata 같은 역할)
```
const sb = Symbol('creator');
const obj = {
  [sb]: 'zerocho',
  a: 1,
  b: 2,
};

obj.creator; // undefined
obj[Symbol('creator')]; // undefined
obj[sb]; // 'zerocho' (정확히 같은 Symbol 객체를 사용해야만 조회가능합니다.)
Object.keys(obj); // [a, b] (심볼은 표시되지 않습니다)
```





# ES2016

## 제곱 연산자

- **
`5 ** 3; // 125`

```
var i = 5;
i **= 3; // 125
```


## 배열.includes(찾을 요소, 시작 순서)

- 배열에 해당 요소가 있는 지 확인
```
[1, 2, 3].includes(1); // true
[1, 2, 3].includes(1, 1); // false
```

- indexOf는 NaN을 못 찾지만, includes는 찾을 수 있음
```
[NaN].includes(NaN); // true
[NaN].indexOf(NaN) > -1; // false
```



# ES2017

## Object 

### Object.values(객체)

- Object.keys에 대응되는 메소드
- 객체의 enumerable한 속성값들만 배열로 만들어줌
```
let obj = {
  a: 'hello',
  b: 'zero',
};
Object.values(obj); // ['hello', 'zero']
```

### Object.entries(객체)

- Object.keys와 Object.values를 합쳐 놓은 메소드
- enumerable한 속성명과 속성값을 2차원 배열로 만들어줌
```
let obj = {
  a: 'hello',
  b: 'zero',
};
Object.entries(obj); // [['a', 'hello'], ['b', 'zero']]
```

### Object.getOwnPropertyDescriptors(객체)

- getOwnPropertyDescriptor(속성의 설명 값을 불러옴)과 유사한 메소드, 모든 속성 설명들을 보여줌
- OwnProperty이기 때문에 상속받지 않은 속성들의 설명만 보여줌
```
Object.getOwnPropertyDescriptors(obj);
/*
{
  a: {
    configurable: true,
    enumerable: true,
    value: 'hello',
    writable: true,
  },
  b: {
    configurable: true,
    enumerable: true,
    value: 'zero',
    writable: true,
  },
}
*/
```


## String

### 문자열.padStart(최종길이, 보충문자열)

- 문자열 앞 부분에 공백이나 글자를 넣을 수 있음
```
'zero'.padStart(10); // '      zero' (빈칸 6글자 + zero 4글자)
'zero'.padStart(10, 'babo'); // 'babobazero' (baboba 6글자 + zero 4글자)
'zero'.padStart(6, 'babo'); // 'bazero'
'zero'.padStart(3); // 'zero' (원래 길이보다 최종 길이가 작으면 원래 상태로)
```


### 문자열.padEnd(최종길이, 보충문자열)

- padStart와 같지만 문자열 뒷 부분에 공백이나 글자를 넣을 수 있음
```
'zero'.padEnd(10); // 'zero      '
'zero'.padEnd(10, 'babo'); // 'zerobaboba'
'zero'.padEnd(6, 'babo'); // 'zeroba'
'zero'.padEnd(3); // 'zero'
```


## Trailing commas in function

- 함수의 인자나 매개변수 마지막에 콤마를 붙여도 됨
    + 비슷한 사례로 객체 리터럴이 있음, 원래부터 마지막 콤마를 지원
    + ESLint같은 린트 도구에서는 마지막 콤마를 장려
```
function A(a, b, c,) {} // 선언 시
A('a', 'b', 'c',); // 호출 시
```


## async/await

- 콜백 지옥에서 벗어나기 위해 프로미스 패턴을 쓰는 것처럼, 프로미스 패턴의 단점을 극복하기 위해 사용
- 비동기 코드를 동기식으로 표현해서 간단하게 만듬
```
async function findUser() {
  try {
    let user = await Users.findOne({}).exec();
    user.name = 'zero';
    user = await user.save();
    user = await Users.findOne({ gender: 'm' }).exec();
    ...
  } catch (err) {
    console.error(err);
  }
}
```
- await : Promise를 받아 처리하는 키워드, Promise가 없으면 의미 없음
- await 키워드를 사용하기 위해서는 함수가 async 함수로 선언되어야 함
   + 화살표 함수로도 가능하고, 함수 표현식으로도 가능함

- async 코드에서 에러가 발생 시에 아무 일도 일어나지 않음
    + try catch문으로 감싸서 명시적으로 에러 처리를 해줌
  
- async 함수는 return 또는 throw 값이 담긴 Promise를 리턴함

- 추가 설명
    + Promise를 쓰지 않으려고 async 함수를 쓰지만 이 상황에서는 결국 Promise를 쓸 수 밖에 없음
    + 프로미스가 도입되었음에도 여전히 콜백을 사용하는 것처럼, async/await이 도입되었다고 해서 프로미스나 콜백을 사용하지 않아야 하는 것은 아님
    + 콜백은 문법이 간단하기 때문에 콜백 지옥으로 여겨지지 않는 한 여전히 유용함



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


## for await of

- Promise.all을 대체
- async 함수 안에 여러 await이 있을 때 앞의 await이 완료된 후에야 뒤의 await이 실행되기에 이를 동시에 실행하기 위해 사용

참조 사이트 : [https://www.zerocho.com/category/EcmaScript](https://www.zerocho.com/category/EcmaScript)