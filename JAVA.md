# JAVA 메모리 관리
### Stack
* Heap 영역에 생성된 Object 타입의 데이터의 참조값이 할당된다.
* 원시타입의 데이터가 값과 함께 할당된다.
* 지역변수들은 scope 에 따른 visibility 를 가진다.
* 각 Thread 는 자신만의 stack 을 가진다.

`public class Main {`  
    `public static void main(String[] args) {`  
        `int argument = 4;`  
        `argument = someOperation(argument);`  
    `}`  

    `private static int someOperation(int param){`  
        `int tmp = param * 3;`  
        `int result = tmp / 2;`  
        `return result;`  
    `}`  
`}`    

- STACK 에 데이터 쌓는 순서  
argument  = 4 **->** param=4 **->** tmp  = 12** ->** result=6   
함수가 종료되어 지역변수들이 모두 pop되고 함수를 호출했던 시점으로 돌아가면
스택의 상태는 argument  = 6 이된다.  

### Heap

* Heap 영역에는 주로 긴 생명주기를 가지는 데이터들이 저장된다.  
(대부분의 오브젝트는 크기가 크고, 서로 다른 코드블럭에서 공유되는 경우가 많다)
* 애플리케이션의 모든 메모리 중 stack 에 있는 데이터를 제외한 부분이라고 보면 된다.
* 모든 Object 타입(Integer, String, ArrayList, ...)은 heap 영역에 생성된다.
* 몇개의 스레드가 존재하든 상관없이 단 하나의 heap 영역만 존재한다.
Heap 영역에 있는 오브젝트들을 가리키는 레퍼런스 변수가 stack 에 올라가게 된다.

