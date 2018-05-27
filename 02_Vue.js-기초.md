
# MVVM 모델

- 구성
    + Model : 데이터를 가지고 있는 객체(도메인 특화 데이터)
    + ViewModel : 상태와 연산
    + View : 유저 인터페이스
- Model을 변경하면 ViewModel 객체를 통해 HTML DOM이 즉시 변경됨

- {{}} 
    + 콧수염 표현식(Mustache Expression), 보간법(Interpolation, 문자열을 덧붙인다는 의미)
    + Vue.js는 모든 데이터 바인딩 내에서 JavaScript 표현식의 모든 기능을 지원
<br/>`{{ number + 1 }}`
<br/>`{{ ok ? 'YES' : 'NO' }}`
<br/>`{{ message.split('').reverse().join('') }}`
<br/>`<div v-bind:id="'list-' + id"></div>`<br/>
        = 각 바인딩에 하나의 단일 표현식 만 포함<br/>
        = 템플릿 표현식은 샌드박스 처리되며 Math와 Date 같은 전역으로 사용 가능
```
<!-- 아래는 구문입니다, 표현식이 아닙니다. -->
{{ var a = 1 }}

<!-- 조건문은 작동하지 않습니다. 삼항 연산자를 사용해야 합니다. -->
{{ if (ok) { return message } }}
```


  


# 기본 디렉티브

- `v-` 접두사가 있는 특수 속성
    + 속성 값은 단일 JavaScript 표현식(v-for는 예외) 
    + 역할은 표현식의 값이 변경될 때 사이드-이펙트를 반응적으로 DOM에 적용하는 것

- 일부 디렉티브는 콜론으로 표시되는 “전달인자”를 사용
<br/>`<a v-bind:href="url"> ... </a>`
<br/>`<a v-on:click="doSomething"> ... </a>`

- 수식어는 점으로 표시되는 특수 접미사로, 디렉티브를 특별한 방법으로 바인딩 해야 함을 나타냄
<br/>`<form v-on:submit.prevent="onSubmit"> ... </form>`

## v-text, v-html

- v-text 
    + innerText 속성 : 각각의 속성 값을 설정하거나 읽어낼 때 HTML 인코딩과 디코딩을 하는 속성으로 화면에 태그 문자열이 그대로 나타남
  
- v-html
    + innerHTML 속성 : HTML 인코딩, 디코딩을 수행하지 않음. 태그 문자열을 파싱하여 화면에 나타냄
    + XSS(Cross Site Scripting) 공격 등에 취약함

- 단방향 디렉티브 : HTML 요소에서 값을 변경하더라도 모델 객체의 값이 바뀌지 않음

## v-bind

- 요소(Element)의 콘텐츠 영역(시작 태그와 종료 태그 사이의 영역)을 설정하는 것이 아닌 요소 객체들의 속성들을 바인딩하기 위해 사용
- `v-bind:src`에서 `v-bind`를 생략하고 `:src`와 같이 작성할 수 있음

- 단방향 디렉티브

## v-model

- 양방향 데이터 바인딩
    + 여러 개의 아이템을 선택할 수 있는 객체인 경우 모델 객체의 배열 객체와 연결됨(checkbox, select multiple)
    + 단일 아이템만을 선택할 수 있는 경우는 모델 객체의 단일 값과 연결됨(radio, select)


## v-show, v-if, v-else, v-else-if

- v-if 
    + Vue 객체의 data 속성 값에 따라 렌더링 여부를 결정할 수 있는 기능
    + key(유일한 값)를 이용해서 재사용 가능한 엘리먼트 제어가 가능

- v-show
    + HTML 요소를 렌더링 한 수에 display 스타일 속성으로 화면에 보여줄지 여부를 결정함



# 반복 렌더링 디렉티브

## v-for

- javascript의 for문과 유사
<br/>`<tr v-for="contact in contacts">`
<br/>`<tr v-for="(contact, index) in contacts">`

- 객체인 경우 키를 이용해 값에 접근하는 해시맵(HashMap) 구조이기 때문에 Key, Value 값을 얻어낼 수 있는 구조를 사용
<br/>`<option v-for="(val, key)" in regions" v-bind:value="key">{{val}}</option>`
<br/>`<option v-for="(val, key, index)" in regions" v-bind:value="key">{{val}}</option>`

- v-for 디렉티브와 v-if 디렉티브를 함께 사용 가능
<br/>`<tr v-for="(contact, index) in contacts" v-if="contact.address.indexOf('서울') > -1">`
    + v-for 디렉티브가 먼저 수행되고 v-if 디렉티브가 적용됨

- 여러 요소의 그룹을 반복 렌더링하는 경우네는 <template> 태크를 사용
    + <template> - 요소들을 그룹으로 묶을 때 사용, 렌더링 내용에는 포함되지 않음

- key 특성(Attribute)
    + DOM 요소를 추적하여 DOM 요소의 위치를 직접 변경하고자 하는 경우에 사용
    + v-bind 디렉티브를 이용해 key 특성에 고유한 값을 부여함
<br/>`<tr :key="contact.no">`



# 기타 디렉티브

- v-pre : HTML 요소에 대한 컴파일을 수행하지 않음

- v-once : HTML 요소를 단 한번만 렌더링하도록 설정함. 데이터를 변경 시에 다시 렌더링을 수행하지 않음

- v-clock : 화면 초기에 컴파일되지 않은 템플릿은 나타나지 않도록 설정함



# 계산형 속성(Computed Property)

- Vue 객체를 만들 때 couputed라는 속성과 함께 함수를 등록해두면 마치 속성처럼 이용할 수 있음

- 메소드와의 차이점은 종속성에 따라 캐시된다는 것, 메소드 호출은 재 렌더링 할 때마다 항상 메소드를 호출


