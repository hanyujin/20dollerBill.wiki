* http://start.spring.io 프로젝트 생성  

* 톰켓포트 설정  
 src/main/resources/application.properties 파일에서  
 server.port=9000   
* 커스텀 로그 레벨  
  logging.level.com.greglturnquist=DEBUG  

* jar파일로 구동하기  
`$ ./gredlew clean build  `  
`$ ls build/libs  `  
`$ java -jar /build/libs/learning-spring-boot-0.0.1-SNAPSHOT.jar  `  
`$ SERVER_PORT=8000 java -jar /build/libs/learning-spring-boot-0.0.1-SNAPSHOT.jar `   


