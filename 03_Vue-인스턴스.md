
# el, data, computed 옵션

- data 옵션
    + 주어진 모든 속성들은 Vue 인스턴스 내부에서 직접 이용되지 않음<br/>
      Vue 인스턴스와 Data 옵션에 주어진 객체 사이에 Proxy를 두어 처리함<br/>
      Vue 인스턴스가 관찰하는 데이터 객체를 의미하므로 변경 사항은 즉시 감지됨
    + data 옵션을 통해 접근하고 싶을 때 `vm.$data.name`과 같이 접근 가능<br/>
      내장 옵션들은 모두 `$`식별자를 앞에 붙이고 있는데 이름 충돌을 피하기 위한 것

- el 옵션
    + Vue 인스턴스에 연결할 HTML DOM 요소를 지정<br/>
      <b>여러 개의 요소에 지정할 수 없음</b>, 여러 개의 요소 중에 첫 번째 요소에만 연결됨
    + 실행 도중 동적으로 Vue 인스턴스와 HTML 요소를 연결할 수 있음<br/>
      `vm.$mount("#test")`와 같이 `$mount()`를 이용해 동적으로 연결 가능<br/>
      가능한 Vue 인스턴스를 생성할 때 미리 지정할 것을 권장함<br/>
      Vue 인스턴스가 HTML 요소와 연결되면 도중에 연결된 요소를 변경할 수 없음

- computed 옵션
    + 하나의 데이터를 기반으로 다른 데이터를 변경할 필요가 있을 때 흔히 사용
    + 지정한 값은 함수이지만, Vue 인스턴스는 Proxy 처리하여 마치 속성처럼 취급함<br/>
      <b>계산형 속성(Computed Property)</b>
    + Vue 인스턴스의 모든 옵션 정보를 다루는 `$options` 속성을 이용하면 실제 함수를 확인할 수 있음
    + set 메서드를 지정하면 쓰기 작업도 가능함     
      
      

# 메서드

- Vue 인스턴스에서 사용할 메서드를 등록하는 옵션
    + Vue 인스턴스를 이용해 직접 호출할 수 있음
    + 디렉티브 표현식, Mustache 표현식에서도 사용 가능

- computed 속성과의 차이점
    + computed 속성은 종속된 값에 의해 결과값이 캐싱됨
    + methods 속성은 매번 실행함

- 주의사항
    + ECMAScript 6가 제공하는 화살표 함수(Arrow Function)는 사용해서는 안됨<br/>
      화살표 함수 내부에서는 this가 Vue 인스턴스를 가리키지 않고, 전역 객체(Global Object : 브라우저 환경이라면 Windows 객체)를 가리킴<br/>
      이는 일반적으로 메서드 내부에서 데이터 속성들을 이용하기 때문에 this가 바뀌게 되면 Vue 인스턴스 내부 데이터에 접근할 수 없게 됨



# 관찰 속성(Watched Property)

- 주로 긴 처리 시간이 필요한 비동기 처리에 적합<br/>
  ex. 외부 서버와의 통신 기능
    + jQuery의 AJAX 기능 라이브러리
    + promise 기반의 HTTP Client 기능을 수행하느 axios, [fetch](http://hacks.mozilla.or.kr/2015/05/this-api-is-so-fetching)
    + Vue.js 생태계를 통해 제공되는 vue-resource

- watch 옵션에 등록되는 것은 속성의 이름과 해당 속성이 변경되었을 때 호출할 함수<br/>
  함수는 인자를 전달받는데, 이것은 변경된 속성의 값

- 값이 바뀔 때마타 매번 함수가 호출됨

## [underscore](http://underscorejs.org) 
    
- 여러 가지 유틸리티 기능을 제공하는 라이브러리

- _.debounce() : 일정 시간이 지나도록 연속적인 호출이 일어나지 않으면, 함수를 실행함

  

# Vue 인스턴스 라이프 사이클

<table>
    <thead>
        <tr><th><b>라이프 사이클 훅</b></th><th><b>설명</b></th></tr>
    </thead>
    <tbody>
        <tr><td>beforCreate</td><td>Vue 인스턴스가 생성되고 데이터에 대한 관찰 기능 및 이벤트 감시자 설정 전에 호출됨</td></tr>
        <tr><td>created</td><td>Vue 인스턴스가 생성된 후에 데이터에 대한 관찰 기능, 계산형 속성, 메서드, 감시자 설정이 완료된 후에 호출됨</td></tr>
        <tr><td>beforeMount</td><td>마운트가 시작되기 전에 호출됨</td></tr>
        <tr><td>mounted</td><td>el에 Vue 인스턴스의 데이터가 마운트된 후에 호출됨</td></tr>
        <tr><td>beforeUpdate</td><td>가상 DOM이 렌더링, 패치되기 전에 데이터가 변경될 때 호출됨. 이 훅에서 추가적인 상태 변경을 수행할 수 있음. 하지만 추가로 다시 렌더링하지는 않음</td></tr>
        <tr><td>updated</td><td>데이터의 변경으로 가상 DOM이 다시 렌더링되고 패치된 후에 호출됨. 이 훅이 호출되었을 때는 이미 컴포넌트의 DOM이 업데이트된 상태. 그래서 DOM에 종속성이 있는 연산을 이 단계에서 수행할 수 있음</td></tr>
        <tr><td>beforeDestroy</td><td>Vue 인스턴스가 제거되기 전에 호출됨</td></tr>
        <tr><td>destroyed</td><td>Vue 인스턴스가 제거된 후에 호출됨. 이 훅이 호출될 때는 Vue 인스턴스의 모든 디렉티브의 바인딩이 해제되고, 이벤트 연결도 모두 제거됨</td></tr>
    </tbody>
</table>

[컴포넌트 라이프 사이클 Flow Chart](https://drive.google.com/open?id=1oLzj_y5-UWCczHAbjV2r_GBQWj1lRpsK)