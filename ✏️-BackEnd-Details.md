## 📚 BackEnd Stacks

<img src="https://img.shields.io/badge/java 11-007396?style=for-the-badge&logo=openjdk&logoColor=white"> <img src="https://img.shields.io/badge/spring boot 2.7-6DB33F?style=for-the-badge&logo=springboot&logoColor=white">
<img src="https://img.shields.io/badge/mysql 8-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
<img src="https://img.shields.io/badge/JPA-59666C?style=for-the-badge&logo=hibernate&logoColor=white">
<br>
<br>
<img src="https://img.shields.io/badge/docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
<img src="https://img.shields.io/badge/aws-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white">
<img src="https://img.shields.io/badge/spring Rest Docs-6DB33F?style=for-the-badge&logo=spring&logoColor=white">
<img src="https://img.shields.io/badge/linear-5E6AD2?style=for-the-badge&logo=linear&logoColor=white">
<img src="https://img.shields.io/badge/gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white">

## API Specification
[Notion Link](https://lunar-count-633.notion.site/second-hand-API-d7c62ca692894ece9a27bace0a6f7a31?pvs=4) 

## ♾️ Infra
### 🗺️ Infra & CI/CD Composite map
![](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F5a1a2cd3-31dc-478d-9150-8a16b1dd0835%2FGit_Re.png?table=block&id=099e99e3-26b5-4dc7-8d9d-e16678feae40&spaceId=5b5162e1-fb28-420c-acae-78efb764f3c3&width=2000&userId=fc9aa8fc-2f03-4a29-91a8-ae872fb91f04&cache=v2)

### ✋🏻 Detail
* GitHub Actions는 main 브랜치로의 업로드를 감지하며, 이에 따라 웹훅이 자동으로 작동합니다.
* 시스템은 be 패키지의 변동사항에 따른 업로드인지, fe 패키지의 변동사항에 따른 업로드인지를 분별합니다.
* be 패키지의 변동사항이 있을 경우, 해당 패키지를 도커 이미지 파일로 빌드합니다. fe 패키지의 변동사항이 있을 경우, 이 역시 도커 이미지 파일로 빌드합니다.
* 빌드 완료된 이미지 파일은 AWS ECR로 업로드됩니다.
* 이후 ECS는 ECR에서 새로 업데이트된 이미지 파일을 다운로드합니다.
* ECS는 각 서비스에 맞는 작업 정의를 사용하여 작업 컨테이너를 생성합니다.
* 오토스케일링을 통해 각 서비스에는 하나의 컨테이너만이 유지되도록 관리합니다.
* 사용자는 Elastic Load Balancer(ELB)를 통해 서비스에 접속하며, 이 연결 과정은 HTTP 프로토콜을 기반으로 진행됩니다. URI가 '/api'로 시작하는 요청은 애플리케이션 서버로 라우팅되고, 이외의 요청들은 Nginx에 의해 처리됩니다. 이는 로드 밸런싱과 리버스 프록시 역할을 동시에 수행하도록 구성되어 있습니다.

### ⚽ TroubleShooting

#### 1. 빌드 시간 최적화
빌드 시간의 증가로 인해 배포에 대한 빠른 피드백이 어려웠습니다. 
이 문제를 해결하기 위해, Github Actions의 캐싱 기능을 도입하여 빌드 프로세스를 효과적으로 최적화하였습니다.

#### 2. 이미지 버전 관리
![Image](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Fa5e316ff-e3c2-4a2d-a4f5-e9a05e980f82%2FUntitled.png?table=block&id=bd08b710-b2bb-45fd-a6d1-db24e6324549&spaceId=5b5162e1-fb28-420c-acae-78efb764f3c3&width=2000&userId=fc9aa8fc-2f03-4a29-91a8-ae872fb91f04&cache=v2)

- #### 이미지 버전 관리의 필요성

이미지 버전 관리의 중요성을 깨닫게 된 계기는 배포 버전 관리를 하지 않아서 발생했던 문제였습니다. 현재 배포된 버전이 무엇인지 확인할 수 없어 롤백하기 어려웠던 경험으로부터, 버전 관리의 필요성을 느꼈습니다. 다양한 버전 관리 방법을 조사하던 중, **시멘틱 버전 관리 방법**을 알게 되었으나 이 방식은 수동으로 버전을 관리해야 하는 단점이 있었습니다. 그래서 자동화된 방식을 찾아보던 중, **Git 해시**를 활용한 버전 관리 방법에 주목하게 되었습니다.

- #### 적용한 방법

이에 따라, 이미지 버전 관리를 위해 Git 해시를 활용하여 각 이미지에 태그를 붙여 ECR에 업로드하기 시작하였습니다. 또한, 최신의 이미지를 기반으로 작업 컨테이너를 유지하기 위해 '**latest**' 태그를 추가했습니다. 이러한 방식의 이미지 관리는 배포 문제가 발생했을 때 롤백이 용이한 장점을 가지고 있습니다.

- #### 문제점 및 개선 방안

그러나, 현재 시스템은 Git 해시의 처음 7자리만을 이용해 태깅을 수행하고 있어, 많은 배포 버전이 존재할 경우 동일한 태그를 가진 이미지가 생성될 수 있는 문제점을 확인했습니다. 이를 해결하기 위해, Git 해시와 생성 날짜 등을 조합하여 태그를 수정하는 방향으로 개선 방안을 고려하고 있습니다.


#### 3. 컨테이너 인스턴스 설정

- #### 인스턴스 선택 및 초기 자원 할당
인스턴스를 프리티어로 활용하기 위해 `t2.micro`를 선택하였고, 각 컨테니어 서비스 작업에 필요한 CPU와 메모리 제한을 설정하는 과정이 복잡했습니다.

| Service  | CPU      | Memory |
|----------|----------|--------|
| WAS      | 0.4 vCpu | 0.45 GB |
| WEB      | 0.2 vCpu | 0.2 GB  |

- #### t2.micro의 자원 한계 및 가중치 부여
`t2.micro`는 1 vCpu와 1 GB의 메모리를 갖고 있으며, 호스트 인스턴스의 기본 작동을 위한 여유 공간을 고려해야 했습니다. WAS가 가장 많은 자원을 소비하기 때문에, WAS에 약간 더 많은 가중치를 부여했습니다. 이렇게 설정하였지만, 무중단 배포를 위해 업데이트 방식을 롤링 업데이트로 설정해 놓았기 때문에 WAS 컨테이너와 WEB 컨테이너가 동시에 배포된다면 가용 자원이 부족해 배포에 실패하는 문제가 있었습니다. 이로 인해 수평적 확장과 수직적 확장에 대한 고려를 시작했습니다.    
- #### 확장성 고려와 자원 부족 문제 대응
또한, 컨테이너 내외부의 자원을 고려했을때 지속적인 문제가 발생할 가능성에 대비해 스왑 메모리를 일부 활용하는 방안을 검토했습니다. 그러나 vCpu의 부족함을 고려하여 결국 `t3.micro`로 업그레이드 결정을 내렸습니다.

#### 4. ELB 활용 및 관련 이슈

- #### ELB를 통한 HTTPS 적용
AWS의 ELB를 사용하여 웹 서비스에 HTTPS 보안 프로토콜을 적용하였습니다.

- #### 리스너 규칙을 이용한 컨테이너 라우팅 구현
Listener rules를 활용하여 들어오는 요청 URL 패턴에 따라 특정 컨테이너로의 라우팅 구조를 구현하였습니다.

- #### 컨테이너 네트워크 설정 문제 및 해결 전략
컨테이너의 네트워크 모드를 브릿지로 설정한 결과, 새로운 배포 과정에서 컨테이너 간의 포트 충돌 이슈가 발생하였습니다. 이 문제를 극복하기 위해, 컨테이너의 호스트 포트를 0으로 지정하였습니다. 이렇게 하여 Docker 엔진이 새로운 컨테이너의 포트 번호를 자동으로 할당하게 되고 해당 인스턴스의 모든 포트를 ELB에게 열려 있도록 보안 그룹 설정을 하였습니다.

#### 5. 환경 설정 및 보안

- **설정**: `application-local.yml` 및 `application-prod.yml` 분리
- **보안**: yml 파일 키 Jasypt로 암호화 및 WAS 컨테이너 실행 시 복호화 설정

#### 6. 네트워크 및 로드 밸런서 설정

- **문제점**: 브릿지 네트워크 모드에서의 포트 충돌, 잘못된 로드 밸런서 설정으로 인한 요청 손실
- **개선 방안**: 호스트 포트 0 설정, ELB HTTPS 리다이렉트 및 네트워크 80 포트 사용, 로드 밸런서 설정 검토

## 📘 DB
![ERD](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F6a47e681-bec2-463e-9588-3b55db1d0a0a%2F%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2023-06-15_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_4.51.38.png?table=block&id=89e91623-3c2e-4ef1-aadb-e5867be40ed4&spaceId=5b5162e1-fb28-420c-acae-78efb764f3c3&width=2000&userId=fc9aa8fc-2f03-4a29-91a8-ae872fb91f04&cache=v2)

<!--
### ✋🏻 Detail
### ⚽ TroubleShooting
-->

## 🌱 Project Retrospect
[BE-로이](https://rovictory.tistory.com/201)    
[BE-고뭉남]()

