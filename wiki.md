# 개발자 장비 모임 기획


### 팀 규칙

* 지각 시, 5000원씩 장부에 기록한다. 지각의 기준은 오전 10시 00분에 책상에 앉아있어야 한다.
* 매일 오후 5시에 코드 리뷰를 진행한다. PR은 보내고 싶을 때 보내고, 자기 분담이 끝나면 다른 사람들 코드 보면서 코멘트 남기는 방식으로
팀 간 이견 발생 시 해결 방식: 시간을 정해놓고 차차 맞춰가자.


### 컨벤션

1. 브랜치명
   * 기능을 구현하기 전에 우선 이슈를 발행한다
   * 이슈에 관한 브랜치를 판다
   * 스쿼시 커밋으로 해보고 싶다
   * http://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html

2. 클래스명
   * 첫 줄 개행: 어노테이션이 있으면 하고 없으면 붙인다
   * final을 어디까지 붙일 것인가
      * 필드
      * 파라미터
   * String 관련 Util 클래스 만들기 (ex - isBlank(), isNull() )

3. 메서드명
   * Controller 레이어
   * Service: JPA가 지원하는 메서드명 그대로
   * DTO 클래스명은 ‘블라블라 + Dto’라고 붙여쓴다
   * DTO 변환은 Service 레이어 단에서 시행한다.
   * 단일 도메인으로 로직을 수행할 수 없을 때, 엔티티 id만 갖고 로직을 처리할 수 있게 해보자 
      => 이렇게 하면 엔티티나 DTO가 왔다리갔다리 할 필요가 없다
   * https://www.slipp.net/questions/79
4. 테스트 코드 메서드명
   * @DisplayName을 사용하지 않고 한글로..
5. 커밋 메시지
   * 커밋 메시지 앞에 헤더를 붙인다
      `feat, refactor, test, fix, docs, style`
   * 커밋 메시지는 한국어로 작성한다



### 기술 스택

#### Server-side
* Spring Boot 2.2.1
* Spring Data JPA
* H2 -> MySQL 5.7
* JUnit5
* Nginx
* Jenkins
* Util 라이브러리
* mem cache (추후 추가 예정)

#### Client-side
* Vue.js
* webpack3
* sass


#### 공부해서 남주자
 
_11월 26일 금요일에 공유_

|              주제             | 이름 |
|:-----------------------------:|:----:|
|        Spring Security        | 베디 |
|          Github OAuth         | 규동 |
|        Spring Rest Docs       | 이바 |
| Util 라이브러리 어떻게 만들까 | 제이 |
|            Webpack3           | 에헴 |



### 프로젝트 개발 계획

#### main 페이지
* 가장 많이 사용하는 장비
* 다른 개발자에게 좋아요를 누를 수 있음
* 개발자 및 장비 검색 기능
* 모든 사용자를 페이지에 다 출력

#### mypage 페이지
* 내가 쓰는 장비에 대한 모달
* 나를 좋아하는 사람 수
* 장비 히스토리

#### 사용자 페이지
* 정보 수정
* 사진 수정
* 장비 수정

#### 세부 계획

##### main 페이지


##### mypage 페이지


##### 사용자 페이지


