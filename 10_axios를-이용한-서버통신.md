
* SOP(Same Origin Policy)
    + HTML 문서에서 다른 외부 서버와 통신하려고 할 때 요청부터 응답 전송까지는 정상적으로 수행되지만<br/>
      브라우저로 로딩되는 단계에서 오류가 발생함
    + 크로스 도메인(Cross Domain) 문제라고 불러옴
    + 오리진 정보(문자열)가 한 글자라도 다르면 크로스 오리진 상태임

* SOP 문제 해결 방법
    1. 컨슈머 서버(Consumer Server) 측에 프록시 요소 생성
    2. 서비스 제공자(Service Provider) 측에서 CORS(Cross Origin Resource Sharing) 기능을 제공
    3. 서비스 제공자(Service Provider) 측에서 JSONP(JSON Pardding) 기능을 제공

