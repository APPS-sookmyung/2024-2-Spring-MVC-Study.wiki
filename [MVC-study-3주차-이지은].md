
### 섹션 2. 웹 애플리케이션 이해

- [x]  동시 요청 - 멀티 쓰레드
- [x]  HTML, HTTP API, CSR, SSR
- [x]  자바 백엔드 웹 기술 역사

### 섹션 3. 서블릿

- [x]  프로젝트 생성
- [x]  Hello 서블릿

# 섹션 2. 웹 애플리케이션 이해

## 동시요청 - 멀티 쓰레드

클라이언트 요청 → tcp/ip 연결 — 쓰레드 —> 서블릿 호출

### 쓰레드

: 애플리케이션 코드를 하나하나 순차적으로 실행

자바 메인 메서드 처음 실행 → main 쓰레드가 실행 (쓰레드가 없다면 자바 애플리케이션 실행 불가능)

하나의 코드 라인말 수행 → 동시 처리 필요시 쓰레드 추가 생성 필요

- 다중 요청 - 쓰레드 하나
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/2bccc57d-1485-4242-90ee-abdf61b8acab/image.png)
    
    → 요청 둘 다 죽음(오류 발생)
    
    해결 : 요청마다 신규 쓰레드 생성
    

### 요청마다 쓰레드 생성

- 장점
    - 동시요청 처리 가능, 리소스 허용 시까지 처리 가능, 하나의 쓰레드가 지연되어도 나머지 정상 동작
- 단점
    - 쓰레드 생성 비용 높음 → 응답 속도 늦어짐
    - cpu가 쓰레드 전환 필요 → 컨텍스트 스위칭 비용 발생
    - 생성 제한 x → 고객 요청 많이 오면 모두 처리하려고 함 → 서버 죽음

### 쓰레드 풀

: 요청 시 쓰레드 풀에서 사용, 사용 완료 후 쓰레드 풀에 반납

→ 최대 쓰레드 개수 설정 가능 (톰갯 : 최대 200개)

- 장점
    - 쓰레드 미리 생성 → 쓰레드 생성, 종료 비용 절약, 응답 시간 빠름
    - 최대치 존재 → 안전하게 처리
- 실무 팁
    - WAS의 주요 튜닝 포인트 : 최대 쓰레드 수
        - 너무 낮게 설정
            
            : 요청은 쌓임(→ 클라이언트 응답 지연이 금방 옴), cpu가 조금만 사용됨(서버 리소스 여유로움)
            
        - 너무 높게 설정
            
            : CPU, 메모리 리소스 임계점 초과로 서버 다운
            
    - 적정 숫자 찾기
        
        : 애플리케이션 로직의 복잡도, CPU, 메모리, IO 리소스 상황에 따라 모두 다름
        
        → 성능 테스트 필요 (nGrinder 등 이용)
        
- 핵심
    
    : WAS가 멀티 쓰레드 대부분 처리 → 개발자는 신경쓸 필요 x
    
    개발자는 서블릿의 로직만 신경쓰면 됨 (싱글톤 객체(공유 변수 등)는 주의해서 사용)
    

## HTML, HTTP API, CSR, SSR

### 정적 리소스

: 고정된 HTML 파일, CSS, JS, 이미지, 영상 등

이미 생성된 리소스 파일을 웹 브라우저에 띄워주는 것

### HTML 페이지

: 동적으롤 html 생성 (jsp, 타임리프 등) → 웹 브라우저가 html 해석해서 띄워줌

### HTTP API

: html이 아닌 데이터를 전달

대부분 json 형식의 데이터 전달

→ 클라이언트가 별도로 ui 만들어서 처리

- 웹 클라이언트 to 서버, 앱 클라이언트 to 서버, 서버 to 서버 가능

### SSR - 서버 사이드 렌더링

: 서버에서 동적으로 html 생성해서 클라이언트에 전달

주로 정적인 화면에 사용

jsp, 타임리프 등 사용

### CSR - 클라이언트 사이드 렌더링

:  html 결과를 자바스크립트를 사용해 웹 브라우저에서 동적으로 생성해 적용

필요한 부분부분 변경 가능

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/b2f012c7-7ac2-4186-992d-3401e6caa9d3/image.png)

## 자바 백엔드 웹 기술 역사

- 서블릿 : html 생성이 어려움 → jsp
- JSP : 최종적으로 서블릿으로 변경됨, html 생성은 편리하지만 비즈니스 로직까지 너무 많은 역할 담담 ⇒ 서블릿과 jsp를 조합해서 mvc 패턴 사용
- mvc
    
    모델, 뷰 컨트롤러로 역할을 나누어 개발
    
    (비즈니스 로직 관련, 화면 관련을 나눔)
    
    → 수많은 프레임워크가 생겨남
    
    ⇒ mvc 패턴 자동화, 복잡한 웹 기술 편리하게 사용
    

### 현재 사용 기술

- 애노테이션 기반의 스프링 MVC 등장
    
    : @Controller
    
    단점x → 통일됨
    
- 스프링 부트의 등장
    
    서버를 내장 → 빌드 배포 단순화
    

### 최신 기술 - 스프링 웹 기술의 분화

- Web Servlet - **Spring MVC**
- Web Reactive - Spring WebFlux
    - Spring WebFlux
        
        : 비동기 넌 블러킹 처리 
        
        최대 쓰레드로 최대 성능 → 컨텍스트 스위칭 비용 효율화
        
        함수형 스타일로 개발 → 동시처리 코드 효율화
        
        서블릿 기술 사용 x
        
        but 기술적 난이도 매우 높음, rdb 지원 부족, 일반 mvc의 쓰레드 모델도 충분히 빠름, 실무에서 아직 많이 사용 x
        

### 자바 뷰 템플릿 역사

: html을 편리하게 생성

- JSP
    
    속도 느림, 기능 부족
    
- 프리마커, 벨로시티
    
    빠름, 다양한 기능
    
- 타임 리프
    
    html의 모양을 유지하면서 뷰 템플릿 적용 가능
    
    스프링 mvc와 강력한 기능 통합 → 프리마커와 벨로시티가 성능은 좋지만 타임리프를 선택하는 것이 좋음
    

# 섹션 3. 서블릿

서블릿 : http 요청과 응답 처리를 어떻게 할 것인지에 관련 → http 요청 데이터, 응답 데이터에 대한 내용 학습

## 프로젝트 생성

서블릿은 원래 스프링 필요 x

but 스프링은 톰캣(was) 내장 → 스프링 거의 사용하지 않지만 스프링으로 프로젝트 생성

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/a2427ffb-aa92-4136-8ad3-9b1e27238266/image.png)

- packaging : war 여야 jsp 가능

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/d3c0e94c-504b-43a9-bac1-7778d4f93735/image.png)

- gradle 설정 및 java 17 선택

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/feac39ae-9638-4819-81fa-e10fa9c1f04d/image.png)

- 롬복 플러그인 설치

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/0f9f93a4-8225-47a9-97bf-b604f65809aa/image.png)

- enable annotation processing 선택해주기

## Hello 서블릿

서블릿은 was 위에서 작동해야 하므로 스프링에서 사용

```java
@WebServlet(name = "helloServlet", urlPatterns = "/hello")
public class HelloServlet extends HttpServlet {
    @Override
    public void service(ServletRequest req, ServletResponse res) throws ServletException, IOException {
        System.out.println("HelloServlet.service");
    }
}
```

- HttpServlet 상속 받아서 사용
- WebServlet 어노테이션 사용 → name(서블릿 이름), urlpattern(url 매핑) 지정
- ctrl+O로 service 오버라이드 → 서블릿이 호출되면 해당 service 내에서 호출
- soutm → 클래스 or 메서드 명 출력하는 단축키
 → `System.*out*.println("HelloServlet.service");`
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/1f8ef90e-7a64-4883-9e3e-6a1786ee2c4b/image.png)
    

⇒ [[localhost:8080/hello](http://localhost:8080/hello)](http://localhost:8080/hello)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/a3399d29-018c-4779-b070-57bcc087c348/image.png)

콘솔에 찍힘

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/4ba8eb2b-be79-4d03-9847-34e1402411ab/image.png)

`System.*out*.println("request = " + request);`

`System.*out*.println("response = " + response);`

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/59313c3c-a60d-4a98-84b3-9c0cf3de69e8/image.png)

- 톰캣 등 was 서버의 구현체
- 쿼리 파라미터 받아오기 (서블릿에서 지원)
    - [[localhost:8080/hello?username=lee](http://localhost:8080/hello?username=lee)](http://localhost:8080/hello?username=lee)
    
    ```java
    String username = request.getParameter("username");
            System.out.println("username = " + username);
    ```
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/27f80eca-d8c2-43d7-9796-c6ff0700f479/image.png)
    
- content-type, 인코딩 형식 지정 → 헤더에 들어감

```java
response.setContentType("text/plain");
response.setCharacterEncoding("utf-8");
```

- 응답 바디에 작성하는 코드

```java
response.getWriter().write();
```

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/38beae6e-324a-4811-9ada-b2dd7833bbe3/image.png)

- index.html
    
    main/webapp 에 index.html을 두면 [[localhost:8080](http://localhost:8080/)](http://localhost:8080) 호출시 열림
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/168c4c46-b7db-46f1-b6bf-c574a852587d/image.png)