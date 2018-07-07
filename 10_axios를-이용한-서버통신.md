
* SOP(Same Origin Policy)
    + HTML 문서에서 다른 외부 서버와 통신하려고 할 때 요청부터 응답 전송까지는 정상적으로 수행되지만<br/>
      브라우저로 로딩되는 단계에서 오류가 발생함
    + 크로스 도메인(Cross Domain) 문제라고 불러옴
    + 오리진 정보(문자열)가 한 글자라도 다르면 크로스 오리진 상태임

* SOP 문제 해결 방법
    1. 컨슈머 서버(Consumer Server) 측에 프록시 요소 생성 - Vue.js는 컨슈머 서버를 통해 제공되는 프론트엔트 웹 개발 기술
    2. 서비스 제공자(Service Provider) 측에서 CORS(Cross Origin Resource Sharing) 기능을 제공
    3. 서비스 제공자(Service Provider) 측에서 JSONP(JSON Pardding) 기능을 제공

* HTTP 접근 제어(CORS)
    + 처음 전송되는 리소스의 도메인과 다른 도메인으로부터 리소스가 요청될 경우 해당 리소스는 <b>cross-origin HTTP 요청</b>에<br/>
      의해 요청됨
    + 보안 상의 이유로, 브라우저들은 스크립트 내에서 초기화되는 cross-origin HTTP 요청을 제한함

    + CORS는 웹 서버에게 보안 cross-domain 데이터 전송을 활성화하는 cross-domain 접근 제어권을 부여함
    + 주로 사용되는 곳
        - cross-site의 방식 내에서 XMLHttpRequest API 호출
        - (CSS 내 `@font-face`에서의 cross-domain 폰트 사용을 위한)웹 폰트
        - 허용된 웹 사이트에서만 로됭되어 사용할 수 있도록 관리 배포되는 웹 폰트
        - WebGL 텍스쳐
        - drawImage를 사용해 캔버스에 드로잉되는 이미지/비디도 프레임들
        - (CSSOM 접근을 위한) 스타일시트
        - (활성화된 예외 보고를 위한) 스크립트

* axios 이용 방법
    + 저수준 API
        - `axios(config)`
        - `axios(url, config)`
    + 각 메소드별 별칭
        - `axios.get(url[, config])`
        - `axios.delete(url[, config])`
        - `axios.post(url[, config])`
        - `axios.put(url[, config])`
        - `axios.head(url[, config])`
        - `axios.options(url[, config])`
    + config 옵션
        - baseURL: 이 옵션을 이용해 공통적인 URL의 앞부분을 미리 등록해두면 요청 시 나머지 부분만을 요청 URL로 전달하면 됨<br/>
                  가능하다면 axios.defaults.baseURL 값을 미리 바꾸는 편이 좋음
        - transformRequest: 요청 데이터를 서버로 전송하기 전에 데이터를 변환하기 위한 함수를 등록
        - transformResponse: 응답 데이터를 수신한 직후에 데이터를 변환하기 위한 함수를 등록
        - headers: 요청 시에 서버로 전달하고자 하는 HTTP 헤더 정보를 설정

* axios 응답 형식
    + 전달받은 속성
        - config: 요청 시에 사용된 config 옵션 정보
        - headers: 응답 헤더 정보
        - request: 서버와 통신 시에 사용된 XMLHttpRequest 객체 정보
        - status: HTTP 상태 코드(HTTP Status Code)
        - statusText: 서버 상태를 나타내는 문자열 정보
 
* 사용 시 주의사항
    + then()를 처리할 때는 ECMAScript6의 화살표 함수(Arrow Function)를 사용해야 함
         - 데이터를 수신한 후에 Vue 인스턴스 내부의 데이터를 변경해야 하는 경우가 많은데,<br/>
           데이터 옵션을 액세스하기 위해서는 this 객체가 Vue 인스턴스를 참조해야 함
         - then() 내부에서 화살표 함수를 사용하지 않으면 this가 Vue 인스턴스를 참조하지 않기 때문에<br/>
           밖에 별도의 변수에 this를 참조한 후에 클로저(Closure)로 접근해야 하는 불편함이 발생함