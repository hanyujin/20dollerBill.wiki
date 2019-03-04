<h1> REST API  규칙 </h1>    
* URI는 정보의 자원을 표현 ( 동사보다는 명사 )   
 `GET /member/delete/1 `  
* 자원을 표현하는 데 중점을 둔다.       
자원에 대한 행위는 HTTP Method (GET, POST, PUT, DELETE 등)로 표현      
`DELETE /members/1`    
* 회원정보를 가져오는 URI      
`GET /member/1 `      
* 회원을 추가할 때      
`POST /members/2 `     

<h2> http method 알맞은 역할 </h2>  
POST를 통해 해당 URI를 요청하면 리소스를 생성합니다.    
GET을 통해 해당 리소스를 조회합니다. 해당 도큐먼트에 대한 정보도 조회    
PUT을 통해 해당 리소스를 수정    
DELETE를 통해 리소스를 삭제합니다.    
  
<h2>URI 설계 시 주의할 점</h2>  
1. 슬래시 구분자(/)는 계층 관계를 나타낸다.  
2. URI 마지막 문자로 /를 포함하지 않는다.  
3. 하이픈(-)은 URI가독성 높이는데 사용  
4. 밑줄(_)은 URI에 사용하지 않는다.  
5. URI 경로에는 소문자가 적합하다.  
6. 파일 확장자는 URI에 포함시키지 않는다.  

