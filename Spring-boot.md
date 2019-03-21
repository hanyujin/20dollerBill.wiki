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

* 리액티브 애플리케이션  
난블로킹, 비동기 오퍼레이션의 개념이다. 여기서 비동기란, 폴링이나 백엔드 이벤트에 의해 답변의 나중에 제공된다는 것을 의미한다. 난블로킹이란 응답을 기다리지 않는다는 것을 의미한다.    


* 푸시-기반 솔루션 대신 풀-기반 메커니즘을 사용해 전송되는 데이터양을 제어한다.    
예를들어 이미지 페이지를 요청하는 경우    
1) 일반적인 상황    
`public interface MyRepository{`  
 `   List<Image> findAll();`  
`}`  
2) 첫번째 솔루션 : 페이지의 크기와 원하는 페이지를 지정한다.  
`public interface MyRepository{`  
 `   Page<Image> findAll(Pageable p);`  
`}`  
3) 리액티브 스트림  
`public interface MyRepository{`  
 `   Flux<Image> findAll();`  
`}`   

* 리액터 타입 소개  
리액티브 애플리케이션을 빌드하기 위해 프로젝트 리액터를 사용한다. 
`Flux.just("alpha","bravo","charlie");  `  
1.Flux 는 리액트의 기본 타입으로 0..N 아이템을 저장하는 컨테이너  
클라이언트가 리액티브 스트림의 subscribe()메서드를 호출할 떄까지 그중 어느것도 사용하지 않는다.  
이 경우 컨테이너는 문자열 세트를 보유한다.  
2.just()는 고정 컬렉션을 구성하는 정적 헬퍼 메서드다.  
fromArray(),fromIterable()및 fromStream()과 같은 다른 정적 헬퍼도 사용할 수 있따.
따라서 기존 자바 컬렉션을 쉽게 연결할 수 있다.  

* 플럭스는 무엇인가  
비동기적으로 제공되는 여러 값을 의미한다. 이러한 값이 제공됐을 떄 모두 같은 스레드에 도착했다고 가정할 수 없다. 과거에는 자바가 단일 값 또는 동기식 블로킹 API에서 제공되는 컬렉션을 표현할 수 있었다.  
또한 비동기 값에 대해 단일 값 타입(Future 및 CompletableFuture)이 있다.  
다중처리, 난블로킹 값을 응집력 있게 처리하는 것이 프로젝트 리액터와 리액티브 스트림즈가 지향하는 것이다.

`Flux.just("alpha","bravo","charlie"). subsribe(System.out::println);  `    
일련의 함수 호출을 연결할 수 있다. 모든 함수 호출은 정확한 요소가 추출될 떄까지 지연된다. 
 
`Flux.just(`  
`Supplier<String>()->"alpha",    `  
`Supplier<String>()->"bravo",    `  
`Supplier<String>()->"charlie").    `  
`subsribe(supplier->System.out.println(supplier.get());`        


`Flux.just("alpha","bravo","charlie")  `  
`.map(String::toUpperCase)`  
`.flatMap(s->Flux.fromArray(s.split("")))`  
`.groupBy(String::toString)`  
`.sort((o1,o2)->o1.key().compareTo(o2.key()))`  
`.flatMap(group->Mono.just(group.key()).and(group.count)))`  
`.map(keyAndcount)->keyAndCount`  
`->keyAndCount.getT1()+ "=>"+ keyAndCount.getT2())`  
`.subscribe(System.out::println); `     

1. 처음 리액터 플럭스에 번들로 포함돼 시작한다.
2. 각 항목은 String::toUpperCase 를 사용해 대문자로 변환된다.
3. 개발문자로 flatMap 된다.  
flatMapping `["alpha","bravo"] -> [[ "a","l","p","h","a" ],[ "b","r","a","v","o" ]]  `  
그리고 `["a","l","p","h","a","b","r","a","v","o"]` 단일 컬렉션으로 병합된다.  
4. flatMap 그룹 키와 카운트 값을 한 쌍의 Mono 객체로 매핑한다.  

* 모노/플럭스-기반 엔드포인트 표시  
`@GetMapping(API_BASE_PATH + "/images")`  
`Flux<Image> images(){`  
  `return Flux.just(`  
     `new Image("1","learning-spring-boot-cover.jpg"),`  
     `new Image("2","learning-spring-boot-2nd-edition-cover.jpg"),`  
     `new Image("1","bazinga.png")`  
   `);`  
`}`  
Flux.just() 헬퍼를 사용해 다소 인위적인 목록을 리턴한다.  
스프링 컨트롤러는 Flux<Image> 리액터 타입을 리턴하고, 적절한 시기에 이플로를 구둑하는 책임을 스프링에게 떠넘긴다.  
`@Data`  
`@NoArgConstructor`  
`public class Image{`  
   `private String id;`  
   `private String name;`  
`public Image(String id,String name){`  
`this.id = id;`  
`this.name =name;`  
`}`  
`}`  
NoArgConstructor 인수가 없는 생성자를 생성하는 롬복 어노테이션    
`@PostMapping(API_BASE_PATH + "/images")`  
`Mono<Void> create(@RequestBody Flux<Image> images){`  
`return images`  
`.map(image->{`  
`log.ingo("we will save" + image + "to a reactive database soon!");`  
`return image;`  
`})`  
`.then();`  
`}`  
RequestBody는 HTTP 요청 본문에서 데이터를 가져오도록 스프링에 지시한다.    
수신 데이터의 컨테이너는 Image 객체의 또 다른 Flux다.      
로깅 오퍼레이션을 프라미스와 함께 처리하려면 Monx<Void>를 제공하는 Flux.then()을 호출해야 한다.  
스프링 웹 플럭스는 클라이언트가 요청할 때 결과를 구독해 프라미스를 잘 이행할 것이다.  

* 리엑티브 ImageService 생성하기  
스프링 컨트롤러를 가능한 가볍게 유지한다. http 트래픽과 시스템 사이의 컨버터로 생각할 수 있다.  
`@Service  `  
`public class ImageService{`  
 `private static String UPLOAD_ROOT = "upload-dir";`  
 `private final ResourceLoader resourceLoader;`  
 `public ImageService(ResourceLoader resourceLoader){`  
`this.resourceLoader = resourceLoader;`  
`} `  
`...`  
`}`  
@Service 서비스로 사용되는 스프링 빈이라는 것을 나타낸다.   
스프링 부트는 이 클래스를 자동으로 검사해 인스턴스를 생성한다.    
ResourceLoader 파일을 관리하는 데 사용되는 스프링 유틸리티 클래스다.  
스프링 부트에 의해 자동으로 생성돼 생성자 주입을 통해 서비스에 주입된다.   
UPLOAD_ROOT 이미지가 저장될 기본 폴더  
`@Bean  `  
`CommandLineRunner setUp() throws IOException{`  
`return (args) -> { `  
`FileSystemUtils.deleteRecursively(new File(UPLOAD_ROOT));   `  
`Files.createDirectory(Paths.get(UPLOAD_ROOT));  `  
`FileCopyUtils.copy("test file",new FileWriter(UPLOAD_ROOT+"/image.jpg"));`  
`FileCopyUtils.copy("test file2",new FileWriter(UPLOAD_ROOT+"/bazinga.png"));`  
`};`  
`}`  
@Bean은 ImageService가 생성될 때 이 메서드가 스프링 빈으로 등록될 객체를 리턴한다는 것을 나타낸다.  
리턴된 Bean은 CommandLineRunner 이다. 애플리케이션 컨텍스트가 완전히 실현된 후에 스프링 부트는 모든
 CommandLineRunner을 실행한다.  
`public Flux<Image> findAllImage(){`  
`try{`  
`return Flux.fromIterable( Files.newDirectroryStream( Paths.get( UPLOAD_ROOT)))`  
      `.map ( path -> new Image( path.hashCode(), path.getFileName().toString()));`  
`} catch (IOException e){`  
 `return Flux.empty();`  
`}`  
`}`  
이미지 컨테이너 Flux<Image> 를 리턴한다.   
해당 Files.newDirectroryStream()의 레이지 DirectroyStream 을 여는데 사용됨. 레이지 이터러블이므로 next()가 호출될 때까지 아무것도 가져오지 않아 리엑티브 플럭스에 적합.  
`public Mono<Resource> findOneImage(String filename){`    
`return Mono.fromSupplier(()->`   
`resourceLoader.getResource(`  
`"file:"+UPLOAD_ROOT+"/"+filename));`  
`}`  
이미지 한개만 처리하므로  Mono<Resource> 를 리턴한다. Mono는 하나의 컨테이너다. Resource는 파일의 추상타입이다. 클라이언트가 구독할 떄까지 파이리 가져오기를 지연시키려면 Mono.fromSupplier()로 래핑하고 getResource()를 람다 안에 넣는다.  
Mono.just(resourceLoader.getResource(...)) 작성하면 메서드가 호출될 때 리소스 가져오기가 즉시 실행된다.    
`public Mono<Void> createImage(Flux<FilePart> files){`  
  `return files.flatMap(file ->file.transferTo(`  
`Paths.get(UPLOAD_ROOT,file.filename()).toFile())).then();`  
`}`  
이 메서드는 결과값이 없음을 나타내는 Mono<Void> 를 리턴한다. 이 오퍼레이션을 실행하려면 구독을 위한 핸들이 필요하다.  
들어오면 FilePart 객체의 Flux는 flatMap으로 매핑되므로 각 객체를 처리할 수 있다.  
각 파일이 비어있는지 확인하기 위해 테스트한다.  
코드의 핵심은 FilePart가 UPLOAD_ROOT 안에 새로운 파일로 저장되도록 콘텐츠를 전송하는것이다.  
then()은 Mono<Void>를 리턴하는 Flux가 끝날 때까지 기다린다.  
`public Mono<Void> deleteImage (String filename) {`  
`return Mono.fromRunnable(() -> {`  
`try {`  
`File.deleteIfExists(Paths.get(UPLOAD_ROOT , filename));`  
`}catch(IOException e) {`  
 `throw new RuntimeException(e);`  
`}`  
`});`  
`}`  
구독할 때까지 실행하지 않으려면 Mono.fromRunnable()을 사용해 코드를 래핑하고 Runnable 을 강제 실행할 수 있는 람다식을 사용해야한다. 이것은 실행할 준비가 될 때까지 코드를 무시하도록 한다.   

* 리액티브 파일 컨트롤러 생성하기  
`@Controller   `  
`public class HomeController {  `  
`private static final String BASE_PATH = "/images";`  
`private static final String FILENAME = "{filename:.+}";`    
`private final ImageService imageService;`   
`public HomeController (ImageService imageService) {`  
`this.imageService = imageService ; `  
`}`  
FILENAME은 네고시에이션을 사용한다. "."을 포함한 파일명 패턴    
`@GetMapping(value= BASE_PATH + "/" + FILENAME + "/raw" ,produces= MediaType.IMAGE_JPEG_VALUE)`  
`@ResponseBody  `  
`public Mono<ResponseEntity<?>> onRawImage( @PathVariable String filename ) {`  
`return imageService.findOneImage( filename )`  
`.map(resource-> {`  
`try {`  
`return ResponseEntity.ok()`  
`.contentLength( resource.contentLength() ).body (new InputStreamResource(`  
`resource.getInputStream()));`  
`} catch(IOException e){`  
`return ResponseEntity.badRequest().body("couldn't find "+filename+ e.getMessage());`  
`}`  
`});`  
`}`  
@ResponseBody  이 메서드의 응답이 http 응답 본문에 직접 작성됨을 나타낸다.  
@PathVariable 플래그는 입력 filename이 경로의 {filename} 속성에서 추출된다.    
Mono<ResponseEntity<?>> 는 단일 응답을 리액티브적으로 리턴한다는 것을 나타낸다.  
ResponseEntity<?> 는 일반 HTTP 응답을 설명한다.   
`@PostMapping (value =  BASE_PATH)`  
`public Mono<String> createFile (@Request (name = "file" ) Flux<FilePart> files ) {`  
`return imageService.createImage (files).then(Mono.just("redirct:/"));`  
`}`  
들어오는 FilePart 객체의 컬렉션은 Flux 로 표현된다.   
파일의 플럭스는 처리할 이미지 서비스로 직접 전달된다.  
.then()은 메서드가 완료되면 리턴하고 html 을 / 로 리다이렉트한다.  
`@DeleteMapping(BASE_PATH+ "/"+ FILENAME)  `  
`public Mono<String> deleteFile (@PathVariable String filename){`  
`return imageService.deleteImage(filename).then(Mono.just("redirect:/"));  `  
`}`  
then을 이용해 삭제가 완료될 때까지 대기하고 Mono로 래핑된 redirect:/지시어를 되돌린다.
`@GetMapping("/")`  
`public Mono<String> index(Model model) {`  
`model.addAttribute("images", imageService.findAllImages());`  
`return Mono.just("index");`  
`}`  
Model 객체를 받아들여 데이터를 리액티브적으로 로드할 수 있는 공간을 제공한다.  
addAttribute()를 사용하면 이미지 서비스의 findAllImages() 플럭스를 템플릿 모델의 images 속성에 할당할 수 있다.  
이 메서드는 Mono로 감싸진 index를 리턴해 스프링 웹 플럭스가 템플릿을 렌더링하기 위해 구독할 때 모든 것을 처음부터 끝까지 함께 묶어 준다.  
템플릿 모델의 이미지 속성에 이미지 목록을 할당하지 않는다는 것을 이해하는 것이 중요하다. 그 대신 리액티브 스프링이 데이터를 구독할 때까지 모델에 실제 데이터가 채워지지 않는 레이지 플럭스 이미지를 할당한다. 그래야만 코드가 실제로 이미지 데이터를 가져오기 시작한다.  

* 리액티브 프로그래밍을 사용해야 하는 이유  
명령형 프로그래밍을 통해 입력받은 과정, 중간 컬렉션을 빌드하는 과정과 다른 단계들은 종종 많은 중간 상태를 남긴다. 그중 일부는 잠재적으로 차단된다. 함수형 스타일을 사용하면 이 상태를 비효율적으로 만들 위험으로부터 벗어나 데이터 스트림을 생성하는 것으로 전환된다. 그리고 리액터의 오퍼레이션은 하나의 스트림이 다른 방식으로 공급되도록 했다. 스트림을 병합하고 필터링하고 변환할 수 있다.  
추상화 레벨은 리액티브 프로그래밍을 사용할 때 한 단계 올라간다. 작은 함수를 만드는데 중점을 둔다.   
리액터는 입력을 출력에 연결하는 이러한 연계 오퍼레이션 플로를 구축해 필요할 때 코드를 호출하고 리소스를 가능한 효율적으로 요청/해제할 수 있다. 또한 본질적으로 비동기식이며 난블로킹을 가짐으로써 프레임워크(리엑터)는 스케줄러와의 대화를 관리할 수 있따. 우리는 플로 중에 일어나는 일에 집중할 수 있고 프레임워크는 그것을 처리한다.  
1. 비효율적인 중간 상태 피하기  
2. 데이터 스트림 구축에 중점  
3. 데이터 스트림을 병합, 필터링 및 변환하는 기능을 제공  
4. 리액터가 결정할 때 각 단계에서 일어나는 일에 초점을 맞춘다.  

* 타임리프 템플릿과 상호작용   
클래스패스에 타임리프를 넣으면 전체 리액티브 뷰 리졸버는 이미 구성된다.  
/src/main/resources/templates 아래의 index.html 만든다.     

