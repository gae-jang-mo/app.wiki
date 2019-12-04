아직 미완성입니다. 계속 공부하면서 공유하고 추가하겠습니다.

# 목차

- [1. 스프링 시큐리티란?](#1-스프링-시큐리티란)
- [2. 스프링 시큐리티 구조](#2-스프링-시큐리티-구조)
  - [2.1 ServletFilter에서 동작](#21-servletfilter에서-동작)
  - [2.2 SecurityContextHolder](#22-securitycontextholder)
- [3. 시작하기](#3-시작하기)
  - [3.1 의존성 추가](#31-의존성-추가)
  - [3.2 WebSecurityConfigurerAdapter 상속](#32-webSecurityconfigureradapter-상속)
  - [3.3 설정 예시](#33-설정-예시)
  - [URL pattern 설정 방법](#331-url-pattern-설정-방법)
- [4. 테스트 방법](#4-테스트-방법)
- [5. Controller에서 활용](#5-controller에서-활용)
   - [5.1 Principal 활용](#51-principal-활용)

# 1. 스프링 시큐리티란?

응용 프로그램 보안의 두 가지 주요 영역은 **Authentication, Authorization(또는 "access-control")** 입니다. 웹 애플리케이션인 경우 CSRF, XXS, 세션 변조, Clickjacking 등 다양한 웹 보안 관련 이슈에 대응하는 것도 반드시 필요합니다.

스프링 시큐리티를 이용하면 개발시에 필요한 사용자의 인증, 권한, 보안 처리를 간단하지만 강력하게 구현 할 수 있습니다. 게다가 단 몇십줄의 코드만으로도 대형 웹서비스사와 비슷한 수준의 보안을 유지할 수 있다는 장점이 있습니다. 물론 진짜로 비슷한 수준을 유지하려면 적정 수준의 튜닝이 필요합니다.

***

# 2. 스프링 시큐리티 구조

## 2.1 ServletFilter에서 동작

웹에서 스프링 시큐리티는 기본적으로 아래와 같이 필터 기반으로 동작합니다. 또한 스프링 시큐리티는 세션-쿠키방식으로 인증합니다.

![](https://xmfpes.github.io/images/spring/security-filters.png)
이미지 출처: https://xmfpes.github.io/spring/spring-security/

### SecurityFilterChain

Security와 관련한 서블릿 필터도 실제로는 연결된 여러 필터들로 구성 되어 있습니다. 이러한 모습때문에 Chain(체인)이라는 표현을 쓰고 있습니다. 해당 필터들의 역할과 흐름을 알고 있어야 필터의 커스터마이징을 진행 할 수있습니다.

![SecurityFilterChain](https://user-images.githubusercontent.com/43020390/70059791-bc2e3500-1624-11ea-963e-a6d7a5be0db5.png)
이미지 출처: https://atin.tistory.com/590

## 2.2 SecurityContextHolder 
(추후 추가 예정)

***

# 3. 시작하기

## 3.1 의존성 추가
```
implementation 'org.springframework.boot:spring-boot-starter-security'

testImplementation 'org.springframework.security:spring-security-test'
```

## 3.2 WebSecurityConfigurerAdapter 상속
```java
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
}
```

## 3.3 설정 예시
```java
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {

    @Override
    public void configure(WebSecurity web) throws Exception {
        web.ignoring().requestMatchers(PathRequest.toStaticResources().atCommonLocations());
    }

    @Override
    protected void configure(final HttpSecurity http) throws Exception {
        http.authorizeRequests()   // 인가 설정
                .antMatchers("/", "/info").permitAll()
		.antMatchers(HttpMethod.POST, "/account/**").hasRole("USER")
                .antMatchers("/admin/**").hasRole("ADMIN")
                .antMatchers("/user/**").hasRole("USER")
                .anyRequest().authenticated();

        http.formLogin().permitAll();

	http.logout().logoutSuccessUrl("/");

        http.httpBasic();

	http.csrf().disable();
    }
}
```

### 3.3.1 URL pattern 설정 방법 
`.antMatchers("/admin/**")` 의 url 설정 방법
- `?`는 단일 문자와 일치한다.
- `*`는 /를 제외하는 0자 이상의 문자와 일치한다.
- `**`는 경로의 0개 이상의 디렉터리와 일치한다.

##### ex)

`/event/**` 
- 일치: `/events`,  `/events/`,  `/events/1`, `/events/1/form?test=1`
- 불일치: `/events123`

 `/events*`  
- 일치: `/events`,  `/events123`
- 불일치:  `/events/` 또는  `/events/1`

 `/events*/**` 
- 일치: `/events`,  `/events/`,  `/events/1`, `/events/1/form?test=1`, `/events123`,  `/events123/456`

***

# 4. 테스트 방법
```java
@SpringBootTest
@AutoConfigureMockMvc
class SampleControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Test
    @WithAnonymousUser
    void info_anonymous() throws Exception {
        mockMvc.perform(get("/info"))
                .andDo(print())
                .andExpect(status().isOk());
    }

    @Test
    @WithAnonymousUser
    void user_anonymous() throws Exception {
        mockMvc.perform(get("/user"))
                .andDo(print())
                .andExpect(status().isUnauthorized());
    }

    @Test
    @WithMockUser
    void user_user() throws Exception {
        mockMvc.perform(get("/user"))
                .andDo(print())
                .andExpect(status().isOk());
    }

    @Test
    @WithMockUser(roles = "USER")
    void admin_user() throws Exception {
        mockMvc.perform(get("/admin"))
                .andDo(print())
                .andExpect(status().isForbidden());
    }

    @Test
    @WithMockUser(username = "daejun", roles = "ADMIN")
    void admin_admin() throws Exception {
        mockMvc.perform(get("/admin"))
                .andDo(print())
                .andExpect(status().isOk());
    }
}
```
예제 코드 : https://github.com/dpudpu/TIL/tree/master/springboot/security-exam

인증과 인가가 필요한 경우를 위해서 spring-security-test는 `@WithAnonymousUser`, `@WithMockUser`를 제공합니다. 
`@WithAnonymousUser`는 비로그인 상태로 접근함을 명시하기 위해서 사용합니다. (따라서 굳이 넣어주지 않아도 됩니다)
`@WithMockUser`는 인증과 인가를 위해서 사용하는데 이 때 User는 Mock 객체로, DB에 존재하지 않아도 됩니다. 따라서 필요한 경우가 아니면 `username`과 `password`를 입력해주지 않아도 됩니다. 
따로 권한 테스트가 필요한 경우 `roles`를 통하여 권한을 설정해줄 수 있습니다.(default는 USER)

***

# 5. Controller에서 활용 
(추후 추가 업데이트 예정)
### 5.1 Principal 활용
```java
    @Controller
    public class SampleController {
    
        @GetMapping("/")
        public String index(Model model,  Principal principal) {
            if (principal == null) {
                model.addAttribute("message", "Hello Spring Security");
            } else {
                model.addAttribute("message", "Hello, " + principal.getName());
            }
            return "index";
        }
```

# References

- [공식 레퍼런스](https://docs.spring.io/spring-security/site/docs/4.2.7.RELEASE/reference/htmlsingle/#getting-started)
- [spring security 파헤치기](https://sjh836.tistory.com/165) - 2번까지 읽으면 전체적인 흐름 알기 좋음
- [스프링 시큐리티란?](http://egloos.zum.com/springmvc/v/504862)
- [백기선님의 스프링 시큐리티](https://www.inflearn.com/course/%EB%B0%B1%EA%B8%B0%EC%84%A0-%EC%8A%A4%ED%94%84%EB%A7%81-%EC%8B%9C%ED%81%90%EB%A6%AC%ED%8B%B0#)