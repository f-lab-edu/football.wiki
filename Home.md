
## 📌 서비스 설명
소속팀이 없더라도 원하는 장소, 시간에 축구나 풋살 경기를 진행할 수 있도록 경기를 매칭해주는 서비스입니다.

## 📌 사용 기술 스택
- Java / Spring Boot / Gradle
- JPA
- MySQL / Redis / Flyway
- Docker / Docker-compose
- Elasticsearch
- AWS
- Github Actions

## 📌 ERD
![football_add_chat](https://user-images.githubusercontent.com/77563468/179156877-057c161e-eab5-4d0f-afdf-554781360aa8.png)

## 📌 Use Case
**User**
- 사용자는 회원가입, 로그인, 로그아웃을 할 수 있습니다.
- 회원가입 및 로그인을 한 회원만이 이후 서비스를 이용할 수 있습니다.

**Match**
- 사용자는 원하는 매치를 선택할 수 있습니다.
- 매치는 날짜, 장소, 성별, 난이도에 따라 구분됩니다.
- 선택한 매치에 대해선 매치포인트, 예상 평균 레벨, 경기장 정보, 매치 안내를 확인할 수 있습니다.
- 사용자는 선택한 매치에 참여신청을 할 수 있습니다.
- 참여신청을 희망할 경우, 캐시를 충전하고 결제를 진행합니다.

**Manager**
- 매니저의 권한을 가지고 있는 사용자는 특정 장소와 시간에 맞게 매치를 생성할 수 있습니다.
  - 매치 생성시 필요한 입력 정보
  - 구장 및 진행 시간
- 매치 진행시 필요한 제한사항 참가자 레벨, 성별, 최소인원~최대인원, 풋살화/운동화 or 축구화 가능 여부, 매치 진행 규칙

**Chatting**
- 매칭이 완료되면 관리자 혹은 매니저에 의해 참가자들과의 채팅방이 개설된다.
- 개설된 채팅방엔 매니저와 참가자들이 포함된다.
- 채팅방 내에서는 경기날 참고할 내용을 매니저가 자유롭게 공지할 수 있다.
- 참가자들도 자유롭게 매니저에게 궁금한 내용을 질문하거나 참가자들끼리 자유롭게 소통할 수 있다.
- 채팅방에 접속하지 않은 상태의 사용자에겐 새로 생겨난 메시지에 대한 푸시 알림을 전송한다.

**Payment**
- 결제는 매치당 지불 가격에 대해 캐시로 지불합니다.
- 캐시 현금 결제를 통해 충전할 수 있습니다.
- 충전된 캐시가 부족하면 알림 메시지와 함께 캐시 충전 페이지로 이동합니다.

## 📌 Trouble Shooting
### 📌 핵심 트러블 슈팅

**Scale Out을 고려한 아키텍처 설계**
> 블로그 글로 이동을 원하시면 [링크](https://kimcno3.github.io/f-lab/2022/09/19/Scale-Out%EC%9D%84-%EA%B3%A0%EB%A0%A4%ED%95%9C-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EC%84%A4%EA%B3%84.html)를 클릭하세요.

**AWS를 활용한 배포 환경 구성**(작성 예정)
> 블로그 글로 이동을 원하시면 [링크]()를 클릭하세요.

**멀티 모듈 구조를 통한 서비스 단위 서버 구분**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project3/troubleShooting/6_multiModule.md)를 클릭하세요.


**Github Actions를 활용한 CI/CD 구조 설계**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project3/troubleShooting/7_cicd.md)를 클릭하세요.


### 📌 기타 트러블 슈팅

**환경에 따른 application.yml 파일 구분**(작성 예정)
> 블로그 글로 이동을 원하시면 [링크]()를 클릭하세요.


**Redis Cluster와 Replication 구조를 통한 분산 저장이 가능한 설계 구현**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project3/troubleShooting/8_redisclusterAndReplication.md)를 클릭하세요.


**웹소켓를 직접 활용한 채팅 서비스 구현**(작성 예정)
> 블로그 글로 이동을 원하시면 [링크]()를 클릭하세요.


**비동기 방식으로 처리되는 메시지 및 푸시알림 전송 로직 구현**(작성 예정)
> 블로그 글로 이동을 원하시면 [링크]()를 클릭하세요.


**지속적인 Health Check를 활용해 접속 가능 서버 확인이 가능한 설계 구현**(작성 예정)
> 블로그 글로 이동을 원하시면 [링크]()를 클릭하세요.


**Redis의 특징을 고려해 접속 가능한 최우선 웹소켓 선정 방식 구현**(작성예정)
> 블로그 글로 이동을 원하시면 [링크]()를 클릭하세요.


**Redis의 특징을 이해한 효과적인 로직 설계**(작성 예정)
> 블로그 글로 이동을 원하시면 [링크]()를 클릭하세요.


**Spring Security를 활용한 인증, 인가 처리 로직 구현**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project3/troubleShooting/4_springSecurity.md)를 클릭하세요.


**Jwt Token에 담길 사용자 정보에 대한 결정과 표준에 대한 이해**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project3/troubleShooting/5_registeredClaims.md)를 클릭하세요.


**@AuthenticationPrincipal을 통한 편리한 로그인 회원 정보 조회 기능 활용**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project3/troubleShooting/3_authenticationPrincipal.md)를 클릭하세요.


**JPA를 활용한 객체 지향적인 설계를 위한 고민**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project3/troubleShooting/2_jpa.md)를 클릭하세요.


**N+1 쿼리 문제 해결을 위한 고민**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project3/troubleShooting/1_nPlusOneQuery.md)를 클릭하세요.
