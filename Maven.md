## 자바 프로젝트의 빌드를 자동화 해주는 빌드 툴
즉, 자바소스를 Compile하고 package해서 deploy 하는 일을 자동화 해준다.

## 설정 파일
### 1. setting.xml
maven 자체에 관련된 설정 /MAVEN_HOME/conf/아래에 위치함. 거의 수정하지 않음.
### 2. pom.xml
프로젝트 내에 빌드옵션 설정

`<modelVersion>4.0.0</modelVersion>`  
`<groupId>com.xxx</groupId>`  
`<artifactId>api-dct2</artifactId>`  
`<packaging>war</packaging>`  
`<version>0.0.1-SNAPSHOT</version>`  
`<name>api-dct2</name>`  

1) modelVersion  
4.0.0 maven의 pom.xml의 모델 버전  
2) groupId  
프로젝트 생성한 조직 또는 그룹명, URL 의 역순으로 지정  
3) artifactId  
프로젝트에서 생성되는 기본 아티팩트의 고유 이름이다.    
 메이븐에 의해 생성되는 일반적인 artifact는 <artifact>-<version>.<extention>이다. (ex demo-0.0.1-SNAPSHOT.jar)  
4) packaging    
jar, war, ear, pom등 패키지 유형을 나타낸다.  
5) version  
애플리케이션의 버전. 접미사로 SNAPSHOT이 붙으면 아직 개발단계라는 의미
메이븐에서 라이브러리를 관리하는 방식이 다르다고 한다.

`<properties>`  
`<project.build.sourceEncoding>utf-8</project.build.sourceEncoding>`  
`<spring.version>3.2.6.RELEASE</spring.version>`  
`<java.version>1.7</java.version>`  
`<findbugs.version>2.5.2</findbugs.version>`    
`<pmd.version>3.0.1</pmd.version>  `  
`</properties`  

중복해서 사용되는 설정 값(상수)들을 지정해놓는 부분. 다른 위치에서 ${...}로 표기해서 사용할 수 있다.

`<dependency>`  
    `<groupId>org.apache.velocity</groupId>`  
    `<artifactId>velocity</artifactId>`  
    `<version>1.6.3</version>`  
`</dependency>`  
`<dependency>`  
    `<groupId>org.apache.velocity.tools</groupId>`  
    `<artifactId>velocity-tools</artifactId>`  
    `<version>2.0-alpha1</version>`  
`</dependency>`  

최소한 groupId, artifactId, version 정보가 필요하다.

