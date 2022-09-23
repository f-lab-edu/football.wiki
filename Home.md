# ⚽️ footall

<br>

## 📌 서비스 설명
**football 프로젝트**는 소속팀이 없더라도 원하는 장소, 시간에 축구나 풋살 경기를 진행할 수 있도록 경기를 매칭해주는 서비스입니다. 

매치 진행은 매니저에 의해 진행되며 참가자와 매니저는 채팅을 통해 소통할 수 있는 서비스를 제공합니다.

## 📌 사용 기술 스택
- Java / Spring Boot / Gradle
- JPA / MySQL / Flyway / Redis
- Elasticsearch
- Docker
- AWS
- Github Flow / Github Actions

## 📌 프로젝트 주요 관심사
- 아키텍처 설계 단계부터 확장 가능성을 고려해 Scale Out이 가능한 구조로 설계하기 위해 노력했습니다.
- API 서버와 채팅 서버를 독립적인 프로세스로 동작하도록 구성해 효율적으로 리소스가 분리되어 관리되도록 노력했습니다.
- AWS을 이용해 원격 서버에 배포 환경을 구성하기 위해 고민했습니다.
- Github Acions를 활용해 CI/CD를 구성해 자동화된 빌드 및 배포가 가능하도록 노력했습니다.
- JPA를 활용해 쿼리문 의존적인 코드에서 벗어나 객체 페러다임에 맞춘 코드를 작성하기 위해 노력했습니다.

## 📌 프로젝트 전체 구성도
<img width="100%" height="100%" alt="스크린샷 2022-09-23 오전 4 18 57" src="https://user-images.githubusercontent.com/77563468/191832885-7bf9e849-e8c0-4312-9219-ab482ece3100.png">

### 📎 다른 설계 도안이 궁금하다면?
☑️ **아키텍처 설계 도안**
> ➡️ [링크](https://github.com/f-lab-edu/football/wiki/Application-Architecture)로 이동해주세요.

☑️ **AWS 인프라스트럭처 도안**
> ➡️ [링크](https://github.com/f-lab-edu/football/wiki/Application-Architecture)로 이동해주세요.

## 📌 ERD
![football_add_chat](https://user-images.githubusercontent.com/77563468/179156877-057c161e-eab5-4d0f-afdf-554781360aa8.png)

## 📌 Use Case
>  ➡️ [상세 설명](https://github.com/f-lab-edu/football/wiki/Use-Case)

## 📌 Trouble Shooting
> ➡️ [상세 설명](https://github.com/f-lab-edu/football/wiki/Trouble-Shooting)
