# 1주차 과제

## 과제 1

강의에 나온 TCP 기능 말고 다른 기능들을 찾아 정리

- 흐름 제어
    
    데이터 속도를 조절하여 송신자가 너무 빠르게 데이터를 보내는 것을 방지
    
- 혼잡 제어
    
    네트워크가 혼잡해지면 전송 속도를 줄여 혼잡을 완화
    
- 신뢰성
    
    수신자가 ACK(확인 응답)를 보내서 데이터를 성공적으로 받았음을 알림, TCK를 받지 못한 데이터는 재전송
    
- 에러 검출 및 수정
    
    체크섬을 사용하여 데이터의 무결성을 확인하고 손상된 데이터는 재전송을 요청 하여 복구
    

## 과제 2

https에 대해 찾아 공부하고 정리

https : secure 기존의 http보다 안전

- 기능
    - 데이터 탈취 방지
    - 검증된 사이트 접속
- 대칭키
    - 암호화 복호화 방식(키)이 동일
    - 동일한 키 소유 하려면 1번의 통신 필요 → 탈취 가능
    
    ⇒ 비대칭키 
    
- 비대칭키(공개키)
    - 개인키
    - 공개키
    
    공개키로 암호화 해서 전송 → 개인키로 복호화
    
    CA에서 공개키를 인증해줌
    

## 과제 3

다음 API URI를 설계해보고 어떤 HTTP 메소드를 쓸 것인지 정리

- 친구 리스트로 조회 : /friends → GET
- 친구 개인으로 조회 : /friends/{Id} → GET
- 친구 추가 : /friends/{Id} → POST
- 친구 삭제 : /friends/{Id} → DELETE
- 친구 수정 : /friends/{Id} → PATCH

---


### 섹션 1. 소개

- [x]  소개 영상

### 섹션 2. 인터넷 네트워크

- [x]  인터넷 통신
- [x]  IP(인터넷 프로토콜)
- [x]  TCP, UDP
- [x]  PORT
- [x]  DNS

### 섹션 3. URI와 웹 브라우저 요청 흐름

- [x]  URI
- [x]  웹 브라우저 요청 흐름

### 섹션 4. HTTP 기본

- [x]  모든 것이 HTTP
- [x]  클라이언트 서버 구조
- [x]  Stateful, Stateless
- [x]  비 연결성(connectionless)
- [x]  HTTP 메시지

### 섹션 5. HTTP 메서드

- [x]  HTTP API를 만들어보자
- [x]  HTTP 메서드 - GET, POST
- [x]  HTTP 메서드 - PUT, PATCH, DELETE
- [x]  HTTP 메서드의 속성

### 섹션 6. HTTP 메서드 활용

- [x]  클라이언트에서 서버로 데이터 전송
- [x]  HTTP API 설계 예시

# 섹션 2. 인터넷 네트워크

## 인터넷 통신

- 인터넷에서 컴퓨터 통신
    - 인터넷 망을 통해서 통신
    - 어떤 규칙으로, 어떻게 넘어가는지 알아야 함 → 인터넷 프로토콜
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/e99812b6-a35a-42e6-a03c-8a4af557412c/image.png)
        

## IP(인터넷 프로토콜)

- IP 주소 부여
    - 지정한 IP 주소에 패킷 단위 데이터 전달
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/2e050446-2a5e-47d5-a3eb-a1cd7bf8426c/image.png)
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/2bc52ddf-ccfc-4207-a462-573f7d805737/image.png)
        
- IP 프로토콜의 한계
    - 비연결성
        - 대상이 서비스 불능이어도 패킷 전송
            
            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/529f163a-54ed-413c-b453-18ad50308bd5/image.png)
            
    - 비신뢰성
        - 패킷 소실
            
            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/e2389cd1-271b-4108-b00c-2b96bd163863/image.png)
            
        - 순서 문제
            
            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/d8370576-6e39-4600-ad18-c13c7ccfa83a/image.png)
            
    - 프로그램 구분

## TCP, UDP

- 인터넷 프로토콜 스택의 4계층
    - 애플리케이션 계층 - HTTP, FTP
    - 전송 계층 - TCP, UDP
    - 인터넷 계층 - IP
    - 네트워크 인터페이스 계층
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/a1cbe995-e3bd-4175-b571-63fa21d529c7/image.png)
    
- TCP 패킷 정보
    - 출발지 PORT
    - 목적지 PORT
    - 전송 제어
    - 순서
    - 검증 정보 등을 포함
- TCP : 전송 제어 프로토콜 (Transmission Control Protocol)
    - 연결 지향
        - TCP 3way handshake
            1. SYN (싱크로나이즈) (클라이언트 → 서버)
            2. SYN+ACK (서버 → 클라이언트)
            3. ACK (클라이언트 → 서버)
                
                연결 확인 후 데이터 전송
                
                (가상 연결, 개념적 연결)
                
    - 데이터 전달 보증
        - 서버에서 데이터를 잘 받아다고 알려줌
    - 순서 보장
        - 서버에서 도착 순서를 확인하고 잘못온 순서부터 다시 보내도록 요청
- UDP : 사용자 데이터그램 프로토콜 (User Datagram Protocol)
    - 기능이 거의 없음 → IP와 유사 but PORT, 체크섬 정도가 추가됨
    - 장점 : TCP와 달리 단순하고 빠름 (TCP는 정보가 추가되기 때문에 데이터 양도 크고 전송 속도도 느림 but 고쳐서 성능을 빠르게 하기 힘들다 → UDP 사용)

## PORT

한 번에 둘 이상 연결해야 한다면?

→ 클라이언트가 여러 개 통신 필요 → 패킷을 어떻게 구분할 것인가?

- TCP/IP 패킷 내
    - 출발지 IP, PORT
    - 목적지 IP, PORT …
- PORT
    
    : 같은 IP 내에서 프로세스 구분
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/277d02b1-6fb9-4f2f-b76f-ae687ec5b3a8/image.png)
    
    - 할당 가능 : 0 ~ 65535
        - ~ 1023 : 잘 알려진 포트여서 사용하지 않는 것이 좋다
            - FTP - 20, 21
            - TELNET - 23
            - HTTP - 80
            - HTTPS - 443

## DNS

IP가 기억하기 어렵고 바뀌는 경우가 많음 → DNS 사용

- DNS : 도메인 네임 시스템 (Domain Name System)
    - 도메인 명을 IP 주소로 변환해줌
    - DNS 서버에 도메인 등록 → 도메인 명으로 주소를 찾아감

# 섹션 3. URI와 웹 브라우저 요청 흐름

## URI

: Uniform Resource Identifier

- URI? URL? URN?
    - URI → locator, name으로 추가 분별 (다른 항목과 구분하는데 필요한 정보를 locate 또는 name으로 사용)
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/839e812b-7d3e-4415-833f-0b5758647ce5/image.png)
        
        - 리소스의 위치, 리소스의 이름으로 구별
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/3ce347c1-7587-440f-84b2-6480b5327e66/image.png)
        
- URL : 리소스가 있는 위치를 지정 → 변경 가능
- URN : 리소스에 이름 부여 → 변하지 않음 (이름만으로 실제 리소스를 찾기 어려움)

- URL 문법
    
    scheme://[userinfo@]host[:port][/path][?query][#fragment]
    
    프로토콜               호스트명 포트번호 패스  쿼리파라미터
    
    - scheme
        
        주로 프로토콜 사용
        
        어떤 방식으로 자원에 접근할 것인가 하는 약속 규칙 (http, https, ftp)
        
        프로토콜 따라서 포트 작성 (생략 가능)
        
        https는http에 보안 추가
        
    - userinfo
        
        URL에 사용자 정보를 포함해서 인증하는 것이나 거의 사용 X
        
    - host
        
        도메인 명이나 IP 주소 작성
        
    - port
        
        보통 생략
        
    - path
        
        리소스 경로로 계층적 구조
        
        ex) /members/100
        
    - query
        
        key=value 형태 (q=hello)
        
        ?로 시작, &로 추가
        
        쿼리 파라미터, 쿼리 스트링으로 부름
        
    - fragment
        
        html 내부 북마크 등에 사용되는 정보로 서버에 전송하는 정보는 아니다
        

## 웹 브라우저 요청 흐름

URL 분석하여 웹 브라우저가 HTTP 메시지 생성

- HTTP 요청 메시지
    
    ex) GET /search?q=hello&hl=ko HTTP/1.1 HOST: [www.google.com](http://www.google.com/)
    

⇒ SOKET 라이브러리를 통해 전달

⇒ TCP/IP 패킷 생성, HTTP 메시지 포함

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/cf642dbf-6689-49a6-9a16-7e60b0ecb59a/image.png)

패킷 내의 전송 데이터 → HTTP 메시지

- HTTP 응답 메시지
    
    ex) HTTP/1.1 200 OK
    
    Content-Type: text/html;charset=UTF-8
    
    Content-Length: 3423
    
    <html>
    
    <body>…</body>
    
    </html>
    

# 섹션 4. HTTP 기본

## 모든 것이 HTTP

HTTP : HyperText Transfer Protocol

- HTTP 메시지에 모든 것을 전송
    - 거의 모든 형태의 데이터 전송 가능
    - 서버간에 데이터를 주고 받을 때도 대부분 HTTP 사용
- HTTP/1.1 버전 대부분 사용
- TCP : HTTP/1.1, HTTP/2 기반 프로토콜
- UDP : HTTP/3 기반 프로토콜

## 클라이언트 서버 구조

- Request Response 구조
    
    클라이언트 —요청—> 서버, 응답 대기
    
    서버 : 요청에 대한 결과를 만들어서 응답
    
    ⇒ 클라이언트, 서버 분리
    
    클라이언트 : UI 집중, 서버 : 비즈니스 로직, 데이터 집중
    

## 무상태 프로토콜 Stateless

: 서버가 클라이언트의 상태를 보존 X (이전 상태를 기억하지 않음)

- 상태 유지
    - 중간에 점원이 바뀌면 정보를 알 수 없음
- 무상태
    - 중간에 점원이 바뀌어도 됨 (클라이언트에서 추가 데이터 전송해주기 때문)
    - 갑자기 고객이 증가해도 점원을 대거 투입할 수 있다 → 서버 확장성이 높다
- Stateless 실무 한계
    - 로그인과 같이 상태 유지가 필요한 경우가 있다
    
    → 상태 유지는 최소한만 유지
    

## 비연결성 (connectionless)

연결 유지 모델 → 서버는 연결을 꼐속 유지하므로 서버 자원이 소모된다

요청, 응답 후 연결 끊음 → 서버는 연결을 유지하지 않으므로 최소한의 자원만 사용

- HTTP : 기본이 연결 유지 X 모델
- 응답 : 일반적으로 초 단위 이하의 빠른 속도로 응답 → 1시간 동안 수천명이 서비스를 사용해도 실제 서버에서 동시에 처리하는 요청은 수 십개 이하로 작음
- 한계
    - TCP/IP 연결마다 3 way handshake 필요
    - 요청 때마다 수많은 자원이 함께 다운 로드
    
    ⇒ 지속 연결 (persistent connections)로 문제 해결
    

대용량 트래픽에 대비하기 위해 Stateless 중요

## HTTP 메시지

- 요청 메시지, 응답 메시지가 있음
- HTTP 메시지 구조
    
    = start-line
    
    *( header-field CRLF)
    
    CRLF
    
    [ message-body ]
    

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/c643e73a-7561-43e1-bb80-ae980744afd8/image.png)

 공백 라인 필수

### 요청 메시지

- 시작 라인
    
    request-line이랑 status-line으로 나뉨
    
    요청 메시지에서는 **request-line**
    
    - **request-line**
        
        메서드, 타겟, HTTP 버전 총 3가지 정보가 들어감
        
        - HTTP 메서드
            
            종류 : GET, POST, PUT, DELETE
            
            서버가 수행해야 할 동작을 지정
            
        - 요청 대상
            
            절대경로 + 쿼리로 구성
            
            절대경로 : “/”로 시작하는 경로
            
        - HTTP 버전

### 응답 메시지

- 시작라인
    - **status-line**
        
        HTTP 버전, 상태 코드, 이유 문구 (상태 코드 설명)
        

### HTTP 헤더

= field-name”:”OWS field-value OWS (OWS : 띄어쓰기 허용)

field-name 다음 “:” 는 띄어쓰기 하면 안됨

HTTP 전송에 필요한 모든 부가정보가 들어가 있음

### HTTP 메시지 바디

실제로 전송할 데이터

byte로 표현할 수 있는 데이터(HTML 문서, 이미지, 영상, JSON 등) 모두 전송 가능 

HTTP, HTTP 메시지 단순 → 확장 가능

# 섹션 5. HTTP 메서드

## HTTP API를 만들어보자

요구 사항 → API URI 설계

- 리소스 식별이 중요
    
    회원 등록, 수정, 조회에서는 리소스 = 회원
    
    회원 리소스만 식별하면 됨 → URI에 회원 리소스만 매핑
    
    ⇒ 어떻게 구별하는지 문제가 발생
    
- 리소스와 행위를 구별
    
    URI는 리소스만 식별
    
    행위 : 조회, 등록, 삭제, 변경 = 메서드
    

⇒ URI는 리소스만 식별하고 HTTP 메서드를 이용해서 행위를 설정

## HTTP 메서드 - GET, POST

HTTP 메서드 : 클라이언트가 서버에 요청할 때 기대하는 행위

- 주요 메서드
    - GET: 리소스 조회
    - POST: 요청 데이터 처리, 주로 등록에 사용
    - PUT: 리소스를 대체, 해당 리소스가 없으면 생성
    - PATCH: 리소스 부분 변경
    - DELETE: 리소스 삭제

### GET

: 리소스 조회

서버에 전달하고 싶은 데이터는 쿼리를 통해서 전달

메시지 바디를 사용해서 데이터를 전달할 수 있지만 권장X

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/eccba8c8-37c0-47cb-bd29-60a759edb387/image.png)

- 요청 메시지
    - URI에서 리소스 100번 회원 조회 전달
- 응답 메시지
    - 100번 회원의 데이터를 json으로 바디에 담아서 응답

### POST

: 요청 데이터 처리

클라이언트에서 바디에 데이터를 담아서 서버로 전달 → 서버가 데이터 처리

- 바디에 담긴 데이터를 기반으로 새로운 회원을 등록하는 예시

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/16ed9bff-5742-4604-977f-329638105a66/image.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/fe0d89dc-ba29-4517-b9aa-8ebc158979f0/image.png)

- 대상 리소스가 리소스의 고유 한 의미 체계에 따라 요청에 포함 된 표현을 처리하도록 요청
    
    → 이 리소스 URI에 POST 요청이 오면 요청 데이터를 어떻게 처리할지 리소스마다 따로 정해야 한다
    
    - 새 리소스 생성
    - 요청 데이터 처리
        - 프로세스를 처리해야 하는 경우도 있음
            
            (단순히 값 변경을 넘어 프로세스의 상태가 변경되는 경우)
            
        - 결과로 새로운 리소스가 생성되지 않을 수도 있음
        - 예) POST /orders/{orderId}/start-delivery(컨트롤 URI)
    - 다른 메서드로 처리하기 애매한 경우
        - 조회이지만 JSON 데이터를 넘기는 경우
            
            GET은 사용이 어려움 → POST 사용 가능
            
        - 애매하면 POST

## HTTP 메서드 - PUT, PATCH, DELETE

### PUT

: 리소스를 대체

없으면 생성

- 클라이언트가 리소스를 식별 (전체 위치를 클라이언트가 알고 있음)
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/fa98b7b2-f888-4eb1-b56c-5084bd537664/image.png)
    
    - 클라이언트가 100에 넣겠다고 지정 (POST와 다른 점)
- 리소스를 완전히 대체
    
    원래 username, age 필드가 있었는데 age 필드만 같은 자리로 보내면 username 필드 삭제됨 → 부분 변경 불가 ⇒ PATCH
    

### PATCH

: 리소스 부분 변경

put과 다르게 age만 보내면 age만 수정됨

- PATCH가 지원 안되는 경우도 있음

→ POST 사용하면 됨

### DELETE

: 리소스 제거

## HTTP 메서드의 속성

- 안전
    
    : 호출해도 리소스를 변경하지 않음
    
    DELETE, PUT 등 변경이 잃어나는 경우 안전하지 않음
    
    GET은 조회만 하므로 안전
    
    안전은 리소스만 고려
    
- 멱등
    
    : 한 번 호출하든 두 번 호출하든 100번 호출하든 결과가 똑같다
    
    GET, PUT, DELETE 는 멱등 메서드
    
    POST는 멱등 아님 ex) 결제 (여러 번 호출 시 여러 번 결제됨)
    
    - 자동 복구 매커니즘 사용 가능
    - 외부 요인으로 리소스 변경은 고려 X
- 캐시 가능
    
    : 응답 결과 리소스를 캐시해서 사용해도 되는가?
    
    GET, HEAD, POST, PATCH 캐시 가능
    
    GET, HEAD 정도만 캐시 사용
    

# 섹션 6. HTTP 메서드 활용

## 클라이언트에서 서버로 데이터 전송

- 데이터 전달 방식
    1. 쿼리 파라미터를 통한 데이터 전송
        
        GET
        
    2. 메시지 바디를 통한 데이터 전송
        
        POST, PUT, PATCH
        

### 정적 데이터 조회

이미지, 정적 텍스트 문서

- GET 사용
- 쿼리 파라미터 없이 리소스 경로만으로 조회 가

### 동적 데이터 조회

주로 검색, 게시판 목록에서 정렬 필터(검색어)

ex) ?q=hello&hl=ko

쿼리 파라미터를 기반으로 정렬 필터 → 결과 동적 생성

- GET 사용

### HTML Form을 통한 데이터 전송

회원 가입, 상품 주문, 데이터 변경

HTML form 태그 → Content-Type: application/x-www-form-urlencoded로 POST 요청 메시지 생성돼서 전달됨, 내용을 메시지 바디에 담아서 전송

GET으로 태그를 작성한 경우 input 내용이 바디에 담기는 것이 아닌 쿼리 파라미터에 담겨서 전송됨 (조회에서만 사용)

### HTML API를 통한 데이터 전송

회원 가입, 상품 주문, 데이터 변경

서버 to 서버, 앱 클라이언트, 웹 클라이언트

- POST, PUT, PATCH : 메시지 바디를 통해 데이터 전송
- GET : 조회, 쿼리 파라미터로 데이터 전달

## HTTP API 설계 예시

### HTTP API - 컬렉션 post 기반 등록

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/31bfa086-1d74-4b9b-81e5-6fd6303d8f04/image.png)

- 회원 목록
    
    목록 검색 시 필터 조건이 필요하다면 쿼리 파라미터에 작성
    
- 회원 등록
    
    바디에 데이터를 넣어서 Post로 요청하면 새로운 회원을 등록
    
    - 클라이언트는 등록될 리소스의 URI 모름 (서버가 결정)
    
    ⇒ 컬렉션 
    
    : 서버가 관리하는 리소스 디렉토리
    
    서버가 리소스의 URI를 생성하고 관리
    
    위의 예에서 컬렉션 /members 
    
- 회원 수정
    - PATCH : 부분 수정
    - 다 덮어도 되는 경우면 PUT 사용 가능 but 클라이언트에서 많은 정보를 넣어줘야 하므로 PATCH 권장
        - 게시판 같은 경우 PUT 사용 가능
    - 애매한 경우 POST 사용

### HTTP API - 스토어 put 기반 등록

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/241990e0-b5e9-4200-8628-9c40a04f9282/image.png)

- 파일 등록
    
    클라이언트가 {filename} 지정해서 등록 → PUT 사용
    
    → 클라이언트가 리소스 URI를 알고 있어야 함 
    
    ⇒ 스토어
    
    : 클라이언트가 관리하는 리소스 저장소
    
    클라이언트가 리소스의 URI를 알고 관리
    
    위의 예에서 스토어는 /files 
    

### HTML FORM 사용 (GET, POST)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/b526a93d-6bf1-406c-8b8e-4f93f5839e02/image.png)

- 회원 삭제
    
    HTML FORM이 GET, POST만 지원하므로 DELETE 사용 불가
    
    → 컨트롤 URI 사용
    

### 참고하면 좋은 URI 설계 개념

- 문서(document)
• 단일 개념(파일 하나, 객체 인스턴스, 데이터베이스 row)
• 예) /members/100, /files/star.jpg
- 컬렉션(collection)
• 서버가 관리하는 리소스 디렉터리
• 서버가 리소스의 URI를 생성하고 관리
• 예) /members
- 스토어(store)
• 클라이언트가 관리하는 자원 저장소
• 클라이언트가 리소스의 URI를 알고 관리
• 예) /files
- 컨트롤러(controller), 컨트롤 URI
• 문서, 컬렉션, 스토어로 해결하기 어려운 추가 프로세스 실행
• 동사를 직접 사용
• 예) /members/{id}/delete