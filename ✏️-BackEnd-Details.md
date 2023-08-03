## 📚 BackEnd Stacks

<img src="https://img.shields.io/badge/java 8-007396?style=for-the-badge&logo=openjdk&logoColor=white"> <img src="https://img.shields.io/badge/spring boot 2.7-6DB33F?style=for-the-badge&logo=springboot&logoColor=white">
<img src="https://img.shields.io/badge/mysql 8-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
<img src="https://img.shields.io/badge/hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white">
<br>
<br>
<img src="https://img.shields.io/badge/docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
<img src="https://img.shields.io/badge/aws-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white">
<img src="https://img.shields.io/badge/spring Rest Docs-6DB33F?style=for-the-badge&logo=spring&logoColor=white">
<img src="https://img.shields.io/badge/linear-5E6AD2?style=for-the-badge&logo=linear&logoColor=white">
<img src="https://img.shields.io/badge/gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white">

## API Specification
[Notion Link](https://puzzle-roarer-58b.notion.site/API-bc3567e01aa0482f81ad93507a6eb73c?pvs=4) 

## ♾️ Infra
### Infra & CI/CD Composite map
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
빌드 시간의 증가로 인해 배포에 대한 신속한 피드백이 저해되었습니다. 
이 문제를 해결하기 위해, Github Actions의 캐싱 기능을 도입하여 빌드 프로세스를 효과적으로 최적화하였습니다.

![](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Fa5e316ff-e3c2-4a2d-a4f5-e9a05e980f82%2FUntitled.png?table=block&id=bd08b710-b2bb-45fd-a6d1-db24e6324549&spaceId=5b5162e1-fb28-420c-acae-78efb764f3c3&width=2000&userId=fc9aa8fc-2f03-4a29-91a8-ae872fb91f04&cache=v2)
이미지 버전 관리를 위해 Git 해시를 활용하여 각 이미지에 태그를 붙여 ECR에 업로드하였습니다. 또한, 최신의 이미지를 기반으로 작업 컨테이너를 유지하기 위해 'latest' 태그를 추가했습니다. 이러한 방식의 이미지 관리는 배포 문제가 발생했을 때 롤백이 용이한 장점을 가지고 있습니다.
그러나, 현재 시스템은 Git 해시의 처음 7자리만을 이용해 태깅을 수행하고 있어, 많은 배포 버전이 존재할 경우 동일한 태그를 가진 이미지가 생성될 수 있는 문제점을 확인했습니다. 이를 해결하기 위해, Git 해시와 생성 날짜 등을 조합하여 태그를 수정하는 방향으로 개선 방안을 고려하고 있습니다.

컨테이너 인스턴스를 프리티어로 활용하기 위해 t2.micro를 선택하였고, 각 서비스 내의 작업에 CPU와 메모리 제한을 설정하는 과정이 복잡했습니다.

| Service | CPU    | Memory |
|---------|--------|--------|
| WAS     | 0.4 vCpu | 0.45 GB |
| WEB     | 0.2 vCpu | 0.2 GB  |
| MongoDB | 0.2 vCpu | 0.2 GB  |

t2.micro는 1 vCpu와 1 GB의 메모리를 갖고 있으며, 인스턴스의 기본 작동을 위한 여유 공간을 고려해야 했습니다. WAS가 가장 많은 자원을 소비하기 때문에, WAS에 약간 더 많은 가중치를 부여했습니다. 이렇게 설정하였지만, 언제든 컨테이너 인스턴스가 종료될 위험을 내포하고 있습니다. 이로 인해 수평적 확장과 수직적 확장에 대한 고려를 시작했습니다.
또한 컨테이너 외부에서 실행되는 인스턴스의 자원 사용량이 부족해질 수 있다는 우려가 생겼습니다. 이를 대응하기 위해, 디스크의 일정 부분을 스왑 메모리로 활용하는 방안을 검토 중입니다.


ELB를 활용하여 HTTPS를 적용했고, Listener rules를 추가하여 요청 포트에 따라 컨테이너를 분배하는 구조를 구현하였습니다. 현재 t2.micro 인스턴스를 사용하고 있지만, 최대 5개의 컨테이너만 유지 가능하므로 인스턴스가 종료되는 상황이 발생하였습니다. 이를 해결하기 위해 더 많은 vCpu 단위와 메모리를 제공하는 t3a.micro로 업그레이드할 계획입니다.

환경 설정은 application-local.yml과 application-prod.yml 두 파일로 분리하여 로컬과 배포 환경에 따라 적절하게 실행되도록 구성하였습니다. yml 파일의 키는 Jasypt로 암호화하였고, WAS 컨테이너 실행 시 환경 변수를 통해 전달하여 복호화하도록 만들었습니다.

먼저, 컨테이너의 네트워크 모드를 브릿지로 설정했을 때, 새로 배포하면서 컨테이너 간 포트 충돌 문제가 발생하였습니다. 이를 해결하기 위해 호스트 포트를 0으로 설정하였고, 이 경우 ELB가 포트를 자동으로 지정해줍니다. 그러나 이렇게 설정하면 보안 그룹에서 Docker가 선택한 포트를 열어줘야 한다는 점에 유의해야 합니다.

HTTP 요청이 들어올 때, ELB는 이를 HTTPS로 리다이렉트합니다. 그런 다음, 인스턴스와 컨테이너 네트워크는 여전히 80 포트를 사용하여 네트워킹을 진행합니다.

사용자가 처음 접속할 때 응답 시간이 느려서 로드 밸런서 설정을 검토하였습니다. 문제는 잘못된 로드 밸런서 설정이었는데, 요청의 상당 부분이 프라이빗 서브넷에 라우팅되어 손실되는 현상이었습니다. 이 문제를 인식하고 바로잡아야 합니다.

## 📘 DB
### ✋🏻 Detail
### ⚽ TroubleShooting

## 🌱 Project Retrospect
[BE-로이]()    
[BE-고뭉남]()

