<h1> REST API  규칙 </h1>
1. URI는 정보의 자원을 표현 ( 동사보다는 명사 )   
`GET /member/delete/1`  
2. 자원을 표현하는 데 중점을 둔다.   
자원에 대한 행위는 HTTP Method (GET, POST, PUT, DELETE 등)로 표현  
`DELETE /members/1`  
회원정보를 가져오는 URI  
`GET /member/1`  
회원을 추가할 때  
`POST /members/2`  
<h1> http method 알맞은 역할 </h1>
POST를 통해 해당 URI를 요청하면 리소스를 생성합니다.  
GET을 통해 해당 리소스를 조회합니다. 해당 도큐먼트에 대한 정보도 조회  
PUT을 통해 해당 리소스를 수정  
DELETE를 통해 리소스를 삭제합니다.  

