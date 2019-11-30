## Spring REST Docs 란

Spring REST Docs는 RESTful 서비스에 대한 정확하고 읽기 쉬운 문서를 만들어주는데 도움을 주는 것을 목표로한다.

높은 수준의 문서를 작성하는 일은 매우 어렵다. 이런 어려운 작업을 쉽게 해주는 방법 중 하나는 그 일에 매우 적합한 도구를 사용하는 것이다. 이를 위해 Spring REST Docs는 Asciidoctor를 기본값으로 사용한다. Asciidoctor는 명백한 글자를 처리하고 HTML을 만들어주며 여러 요구사항에 따른 스타일링과 레이아웃을 나눠준다. 만약 Markdown이 편하다면 언제든지 설정 사항을 변경하면 된다.

Spring REST Docs는 snippet을 사용하는데 이는 Spring MVC's framework, Spring WebFlux's WebTestClient 또는 REST Assured 3로 작성된 테스트 코드에 의해 생성된다. 이런 테스트 기반 접근은 서비스의 문서화를 보다 정확하게 만들어줌을 보장한다. 만약 snippet이 부정확하다면 이를 생성한 테스트는 깨질 것이다.

RESTful 서비스를 문서화하는 것은 여러 자원을 명시하는 것과 매우 연관이 있다. 각 자원에 대한 명세의 두가지 주요 부분이 있는데 해당 자원들이 사용하는 HTTP 요청과 생성하는 HTTP 응답에 대한 세부 사항들이다. Spring REST Docs는 이런 자원들과 HTTP 요청, 응답과 함께 작업할 수 있도록 해준다. 동시에 서비스 구현 로직의 내부 세부 사항에 대한 문서로 독립적으로 유지시켜준다. 이런 분리는 구현 로직보단 서비스의 API를 문서화하는데 집중하게 해주며 또한 문서화의 재작업 없이 자유롭게 구현 로직을 발전시켜나갈 수 있게 해준다.

### Setting up Tests (Spring MVC + WebTestClient)

    @SpringBootTest
    @ExtendWith({RestDocumentationExtension.class, SpringExtension.class})
    public class SampleJUnit5ApplicationTests {
    
    private WebTestClient webTestClient;
    
    @BeforeEach
    public void setUp(RestDocumentationContextProvider restDocumentation) {
            this.webTestClient = WebTestClient.bindToServer()
                    .filter(documentationConfiguration(restDocumentation)
                            .operationPreprocessors()
                            .withRequestDefaults(prettyPrint())
                            .withResponseDefaults(prettyPrint()))
                    .build();
    }

### Invoking the RESTful Service

    this.webTestClient.get().uri("/").accept(MediaType.APPLICATION_JSON) 
    		.exchange().expectStatus().isOk() 
    		.expectBody().consumeWith(document("index"));

위 로직은 'index'라는 이름의 디렉토리안에 snippet을 작성하면서 서비스 콜에 대한 문서화 작업을 진행한다.
snippet은 `ExchangeResult`의 `Consumer`에 의해 작성된다.

### Request Parameters

    this.webTestClient.get().uri("/users?page=2&per_page=100") 
    	.exchange().expectStatus().isOk().expectBody()
    	.consumeWith(document("users", requestParameters( 
    			parameterWithName("page").description("The page to retrieve"), 
    			parameterWithName("per_page").description("Entries per page") 
    	)));

### Path Parameters

    this.webTestClient.get().uri("/locations/{latitude}/{longitude}", 51.5072, 0.1275) 
    	.exchange().expectStatus().isOk().expectBody()
    	.consumeWith(document("locations",
    		pathParameters( 
    			parameterWithName("latitude").description("The location's latitude"), 
    			parameterWithName("longitude").description("The location's longitude"))));

### 기본으로 생성되는 asciidoc (.adoc)

- `curl-request`
- `http-request`
- `http-response`
- `httpie-request`
- `request-body`
- `response-body`

그외 문서화 작업 수행 메서드에 이름에 맞춰 snippet이 생성된다.

위 Request Parameters, Path Parameters의 경우

`request_parameters.adoc` , `path_parameters.adoc` 가 생성된다.

### 문서화 작업

이렇게 생성된 snippet을 최종 문서로 만들기 위해 

문서화 모듈 경로 `src/main/docs/asciidoc` 에 XXX.adoc 파일을 생성한다.

    include::{snippets}/example/curl-request.adoc[]
    
    include::{snippets}/example/request-parameters.adoc[]
    
    include::{snippets}/example/http-request.adoc[]
    
    include::{snippets}/example/response-fields.adoc[]
    
    include::{snippets}/example/http-response.adoc[]
    
    // include::share-content.adoc[] 오픈 블럭을 이용해 다른 문서를 끼워넣는 asciidoc 문법이다.
    Spring REST Docs 에서 asciidoc를 사용하는 가장 큰 이유다. 
    	-> 다양한 문서를 쉽게 임포트할 수 있다는 장점