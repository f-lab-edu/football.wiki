
## 📌 서비스 설명
football 프로젝트는 소속팀이 없더라도 원하는 장소, 시간에 축구나 풋살 경기를 진행할 수 있도록 경기를 매칭해주는 서비스입니다. 매치 진행은 매니저에 의해 진행되며 참가자와 매니저는 채팅을 통해 소통할 수 있는 서비스를 제공합니다.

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

## 📌 프로젝트 전체 구성도
<img width="100%" height="100%" alt="스크린샷 2022-09-23 오전 4 18 57" src="https://user-images.githubusercontent.com/77563468/191832885-7bf9e849-e8c0-4312-9219-ab482ece3100.png">

## 📌 아키텍처 설계 도안
![](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Fc85a877e-0c52-46c1-8f05-2db2a4db3104%2Farchitecture.drawio.png?table=block&id=dad3c153-f821-402a-a19c-ded9cec0e9a3&spaceId=74818e1f-1cd4-4adc-ae94-8afb88b31553&width=2000&userId=2f0da12b-1a66-4b50-bcbe-b24c58210e93&cache=v2) 

## 📌 AWS 인프라스트럭처 도안
![](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F0b669989-50c9-407f-a008-da2d1756969b%2Ffootball_aws.drawio.png?table=block&id=e2c95397-723e-4ec5-84b9-8631e1ea5b1c&spaceId=74818e1f-1cd4-4adc-ae94-8afb88b31553&width=2000&userId=2f0da12b-1a66-4b50-bcbe-b24c58210e93&cache=v2)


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
### ☑️ 핵심 트러블 슈팅
**Scale Out을 고려한 아키텍처 설계**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/09/19/Scale-Out%EC%9D%84-%EA%B3%A0%EB%A0%A4%ED%95%9C-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EC%84%A4%EA%B3%84.html)

**AWS를 활용한 배포 환경 구성**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/09/20/AWS%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%EB%B0%B0%ED%8F%AC-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%84%B1.html)

**멀티 모듈 구조를 통한 서비스 단위 서버 구분**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/09/12/%EB%A9%80%ED%8B%B0-%EB%AA%A8%EB%93%88-%EA%B5%AC%EC%A1%B0%EB%A5%BC-%ED%86%B5%ED%95%9C-%EC%84%9C%EB%B9%84%EC%8A%A4-%EB%8B%A8%EC%9C%84-%EC%84%9C%EB%B2%84-%EA%B5%AC%EB%B6%84.html)


**Github Actions를 활용한 CI/CD 구조 설계**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/09/13/Github-Actions%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-CI-CD.html)


### ☑️ 기타 트러블 슈팅
**환경에 따른 application.yml 파일 구분**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/09/20/%ED%99%98%EA%B2%BD%EC%97%90-%EB%94%B0%EB%A5%B8-application.yml-%ED%8C%8C%EC%9D%BC-%EA%B5%AC%EB%B6%84.html)


**Redis Cluster와 Replication 구조를 통한 분산 저장이 가능한 설계 구현**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/09/10/Redis-Cluster%EC%99%80-Replication-%EA%B5%AC%EC%A1%B0%EB%A5%BC-%ED%86%B5%ED%95%9C-%EB%B6%84%EC%82%B0-%EC%A0%80%EC%9E%A5%EC%9D%B4-%EA%B0%80%EB%8A%A5%ED%95%9C-%EC%84%A4%EA%B3%84-%EA%B5%AC%ED%98%84.html)


**웹소켓을 직접 활용한 채팅 서비스 구현**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/09/19/%EC%9B%B9%EC%86%8C%EC%BC%93%EC%9D%84-%EC%A7%81%EC%A0%91-%ED%99%9C%EC%9A%A9%ED%95%9C-%EC%B1%84%ED%8C%85-%EC%84%9C%EB%B9%84%EC%8A%A4-%EA%B5%AC%ED%98%84.html)


**비동기 방식으로 처리되는 메시지 및 푸시알림 전송 로직 구현**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/09/19/%EB%B9%84%EB%8F%99%EA%B8%B0-%EB%B0%A9%EC%8B%9D%EC%9C%BC%EB%A1%9C-%EC%B2%98%EB%A6%AC%EB%90%98%EB%8A%94-%EB%A9%94%EC%8B%9C%EC%A7%80-%EB%B0%8F-%ED%91%B8%EC%8B%9C%EC%95%8C%EB%A6%BC-%EC%A0%84%EC%86%A1-%EB%A1%9C%EC%A7%81-%EA%B5%AC%ED%98%84.html)


**지속적인 Health Check를 활용해 접속 가능 서버 확인이 가능한 설계 구현**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/09/19/%EC%A7%80%EC%86%8D%EC%A0%81%EC%9D%B8-Health-Check%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%B4-%EC%A0%91%EC%86%8D-%EA%B0%80%EB%8A%A5-%EC%84%9C%EB%B2%84-%ED%99%95%EC%9D%B8%EC%9D%B4-%EA%B0%80%EB%8A%A5%ED%95%9C-%EC%84%A4%EA%B3%84-%EA%B5%AC%ED%98%84.html)


**Redis의 특징을 고려해 접속 가능한 최우선 웹소켓 선정 방식 구현**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/09/20/Redis%EC%9D%98-%ED%8A%B9%EC%A7%95%EC%9D%84-%EA%B3%A0%EB%A0%A4%ED%95%B4-%EC%A0%91%EC%86%8D-%EA%B0%80%EB%8A%A5%ED%95%9C-%EC%B5%9C%EC%9A%B0%EC%84%A0-%EC%9B%B9%EC%86%8C%EC%BC%93-%EC%84%A0%EC%A0%95-%EB%B0%A9%EC%8B%9D-%EA%B5%AC%ED%98%84.html)


**Spring Security를 활용한 인증, 인가 처리 로직 구현**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/08/15/Spring-Security%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%EC%9D%B8%EC%A6%9D,-%EC%9D%B8%EA%B0%80-%EC%B2%98%EB%A6%AC-%EB%A1%9C%EC%A7%81-%EA%B5%AC%ED%98%84.html)


**Jwt Token에 담길 사용자 정보에 대한 결정과 표준에 대한 이해**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/08/17/Jwt-Token%EC%97%90-%EB%8B%B4%EA%B8%B8-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%A0%95%EB%B3%B4%EC%97%90-%EB%8C%80%ED%95%9C-%EA%B2%B0%EC%A0%95%EA%B3%BC-%ED%91%9C%EC%A4%80%EC%97%90-%EB%8C%80%ED%95%9C-%EC%9D%B4%ED%95%B4.html)


**@AuthenticationPrincipal을 통한 편리한 로그인 회원 정보 조회 기능 활용**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/08/18/@AuthenticationPrincipal%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%ED%9A%8C%EC%9B%90-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C.html)


**JPA를 활용한 객체 지향적인 설계를 위한 고민**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/08/19/JPA%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%EA%B0%9D%EC%B2%B4-%EC%A7%80%ED%96%A5%EC%A0%81%EC%9D%B8-%EC%84%A4%EA%B3%84%EB%A5%BC-%EC%9C%84%ED%95%9C-%EA%B3%A0%EB%AF%BC.html)


**N+1 쿼리 문제 해결을 위한 고민**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/08/20/N+1-%EC%BF%BC%EB%A6%AC-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0%EC%9D%84-%EC%9C%84%ED%95%9C-%EA%B3%A0%EB%AF%BC.html)
