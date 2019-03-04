### Representational State Transfer 
웹의 장점을 최대한 활용할 수 있는 아키텍처

### REST 구성
* resource = uri
* verb = http method (GET,POST,PUT,DELETE)
* representations

### REST API 규칙
* URI 정보의 자원을 표현해야함. 동사보다는 명사 사용
`GET /member/delete/1`  
* 자원에 대한 행위는 HTTP Method (GET,POST,PUT,DELETE 등)  
`DELETE /members/1`  

### HTTP METHOD 알맞은 역할
* POST 리소스 생성
* GET 리소스 조회, 도큐먼트에 대한 정보 가져옴
* PUT  리소스 수정
* DELETE 리소스 삭제

### URI 설계 시 주의점
* 마지막에 / 를 포함하지 않음
* 하이픈(-) 가독성을 높임
* 밑줄(_)은 URI에 사용하지 않는다.
* URI 경로는 소문자가 적함

`http://api.example.restapi.org/my-folder/my-doc`  
`HTTP://API.EXAMPLE.RESTAPI.ORG/my-folder/my-doc`  

위의 두 URI는 같은 URI입니다. 호스트에서는 대소문자를 구별하지 않기 때문이지요.   

`http://api.example.restapi.org/my-folder/my-doc`  
`http://api.example.restapi.org/My-Folder/my-doc`  

하지만 위의 두 URI는 다른 URI입니다. 뒤에 붙는 path가 대소문자로 구분되기 때문입니다.  
* 파일 확장자는 URI에 포함시키지 않음.  

### HTTP 응답 상태코드  
**200** 정상     
**201** 해당 리소스가 성공적으로 생성됨. (POST)    
**400** 요청이 부적절    
**401** 인증되지 않은 상태    
**403** 유저 인증상태와 관계없이 응답하고 싶지 않은 리소스를 요청했을 때   
**404** 클라이언트가 요청한 리소스에서는 사용 불가능한 Method를 이용했을 때  
**408** TIME - OUT  
**301** URI가 변경되었을 떄, 응답 시 Location header에 변경된 URI를 적어줘야함.  
**500** 서버에 문제가 있을 때


