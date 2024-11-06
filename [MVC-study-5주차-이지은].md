## 섹션 4. 서블릿, JSP, MVC 패턴

- [x]  회원 관리 웹 애플리케이션 요구사항
- [x]  서블릿으로 회원 관리 웹 애플리케이션 만들기
- [x]  JSP로 회원 관리 웹 애플리케이션 만들기
- [x]  MVC 패턴 - 개요
- [x]  MVC 패턴 - 적용
- [x]  MVC 패턴 - 한계
- [x]  정리

# 회원 관리 웹 애플리케이션 요구사항

→ 핵심 비즈니스 로직 

- 회원 정보 : username, age
- 기능 요구 사항
    - 회원 저장
    - 회원 목록 조회

# 서블릿으로 회원 관리 웹 애플리케이션 만들기

→ 서블릿으로 기능 구현

- 회원 등록 홈 html 생성
    
    ```java
     w.write("<!DOCTYPE html>\n" +
                    "<html>\n" +
                    "<head>\n" +
                    "    <meta charset=\"UTF-8\">\n" +
                    "    <title>Title</title>\n" +
                    "</head>\n" +
                    "<body>\n" +
                    "<form action=\"/servlet/members/save\" method=\"post\">\n" +
                    "    username: <input type=\"text\" name=\"username\" />\n" +
                    "    age:      <input type=\"text\" name=\"age\" />\n" +
                    "    <button type=\"submit\">전송</button>\n" +
                    "</form>\n" +
                    "</body>\n" +
                    "</html>\n");
    ```
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/2c12dd04-d6d5-4886-aa1d-f1907ba6d73f/image.png)
    
    지금은 전송 누르면 error 뜸 → /servlet/members/save로 이동하도록 되어있는데 안 만들어져있기 때문
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/3814cdd9-4e49-47d5-a705-147f2cbb59ac/image.png)
    
- 회원 저장
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/6000be05-a856-449d-b41c-3552e5d37364/image.png)
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/47628a57-1886-4772-b82c-4762159ffc5d/image.png)
    
- 멤버 전체 조회
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/fa34af12-581c-4b91-a997-cc168a458684/image.png)
    
    for문으로 돌면서 html에 정보 추가
    

→ html 작성하는게 너무 힘듦

⇒ 템플릿 엔진 사용

: html에 java 코드를 추가하는 것 (위에서 한건 java 코드에 html 넣기)

# JSP로 회원 관리 웹 애플리케이션 만들기

→ 서블릿 불편한 점을 개선하여 JSP 사용

- jsp 사용하려면 라이브러리 추가 필요
- java 아니고 jsp이므로 webapp 밑에 개발해야 함
- <%@ page contentType="text/html;charset=UTF-8" language="java" %> → 이 줄이 있어야 jsp 임을 나타냄
- html 처럼 작성하면 됨
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/177b70b8-13b9-43a5-906e-2c945f44f0ea/image.png)
    
- form 전송하면 → /jsp/members/save.jsp로 이동
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/5a4c0326-ca1f-4a12-a039-33febda9c0d1/image.png)
    
- <% 이 표시 넣으면 사이에 java 코드 추가 가능 → 이 표시가 없는 부분은 다 response에 담겨서 화면에 보이게 됨
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/018f0df4-25fa-42f6-a243-87ddf14c9aa9/image.png)
    
- 회원 목록 조회
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/153e2b5e-9071-49b2-a08d-b86f1b7c2adc/image.png)
    

# MVC 패턴 - 개요

- 서블릿, jsp → 비즈니스 로직, 뷰 렌더링 모두 처리 필요 ⇒ 유지 보수 어려움
- 변경 라이프 사이클 분리 중요
- Model View Controller
    - Controller : HTTP 요청을 받아서 파라미터 검증, 비즈니스 로직 실행, 뷰에 전달한 결과 데이터를 조회해서 모델에 담음
        - 컨트롤러에 비즈니스 로직을 두는건 안좋음 → 서비스 계층을 새로 만들어서 처리
    - Model : 뷰에 출력할 데이터를 담아둠 → 뷰는 화면 렌더링에만 집중 가능
    - View : 모델에 담겨있는 데이터를 사용해서 화면을 그림

# MVC 패턴 - 적용

→ JSP에서도 불편한 점 개선하여 MVC 패턴 사용

JSP는 ${} 문법을 제공 → request의 attribute에 담긴 데이터를 편리하게 조회

MVC 적용 ⇒ 뷰랑 비즈니스 로직 확실히 분리됨

# MVC 패턴 - 한계

중복, 필요 없는 코드 많음

- viewPath, dispatcher 중복
- response 사용 x
- 공통 처리 어려움

⇒ 프레임워크

Q1. 서버끼리 내부호출이 일어나고 제어권을 넘겨주는 코드 한 줄

```java
 dispatcher.forward(request, response);
```

hint

1. viewPath 경로를 다시 호출
2. 다른 서블릿이나 JSP로 이동할 수 있는 기능