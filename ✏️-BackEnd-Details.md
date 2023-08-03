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

## API 명세서
[Notion Link](https://puzzle-roarer-58b.notion.site/API-bc3567e01aa0482f81ad93507a6eb73c?pvs=4) 

## ♾️ Infra
![인프라 구성도](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F5a1a2cd3-31dc-478d-9150-8a16b1dd0835%2FGit_Re.png?table=block&id=099e99e3-26b5-4dc7-8d9d-e16678feae40&spaceId=5b5162e1-fb28-420c-acae-78efb764f3c3&width=2000&userId=fc9aa8fc-2f03-4a29-91a8-ae872fb91f04&cache=v2)

인프라와 CI/CD 프로세스 상세 설명
GitHub Actions는 main 브랜치로의 업로드를 감지하며, 이에 따라 웹훅이 자동으로 작동합니다.
시스템은 be 패키지의 변동사항에 따른 업로드인지, fe 패키지의 변동사항에 따른 업로드인지를 분별합니다.
be 패키지의 변동사항이 있을 경우, 해당 패키지를 도커 이미지 파일로 빌드합니다. fe 패키지의 변동사항이 있을 경우, 이 역시 도커 이미지 파일로 빌드합니다.
빌드 완료된 이미지 파일은 AWS ECR로 업로드됩니다.
이후 ECS는 ECR에서 새로 업데이트된 이미지 파일을 다운로드합니다.
ECS는 각 서비스에 맞는 작업 정의를 사용하여 작업 컨테이너를 생성합니다.
오토스케일링을 통해 각 서비스에는 하나의 컨테이너만이 유지되도록 관리합니다.
사용자는 Nginx 컨테이너를 통해 서비스에 접속하며, 데이터는 WAS를 통해 리버스 프록시됩니다.

## 📘 DB

## ⚽ TroubleShooting

## 🌱 프로젝트 회고
[BE-로이 회고]()    
[BE-고뭉남 회고]()

