## 인원별 역할

어떤 역할을 맡기로 하셨는지 작성 해 주세요. 

사용자관리, 상품관리, 예약관리, 컨텐츠관리, 관리자페이지, 서버연동및구축

김영석: 상품관리, 관리자페이지

이민형: 사용자관리,  관리자페이지, 서버연동및구축

정성훈: 컨텐츠관리,  관리자페이지

고영민: 예약관리, 관리자페이지

Dto → 엔티티 + 행동 + request/response

카멜케이스, JSONPROPERTY

- api- controller

- admin- controller - product 

                                - member 

                                - content 

- biz- domain

      - repository

      - service

- dto

사용자 /api/login

관라자 /admin/register

# 실행 환경

- **Spring boot starter**: 2.7.3
- **Build**: Gradle
- **Jdk**: 11
- **Test**: Junit5
- **DataAccessLibrary**: Spring Data JPA

# 라이브러리 및 툴

- erd: erd클라우드
- DataBase : MySql
- jpa, querydsl, lombok, validation, swagger-ui
- jira + git + slack, notion
- jira는 공개이슈가 있어서 사용안함

## 프로젝트 기획 방향

전반적인 프로젝트 진행을 알기 위해 대략적인 설명을 작성해 주세요.

고투게더 서비스 관리자페이지 설계 및 제작

DB 설계 및 구현 (MySQL)

AWS 서버 구축 및 연동

<html>
<body>
<!--StartFragment--><h2>프로젝트 타임라인 및 일정표</h2>


9월 ~8일 | 기획
-- | --
9월 ~23일 | 개발 1차(조회-GET, 등록-POST),  Admin
9월 23일 | FE, BE 전체 배포 기능 확인
9월 ~30일 | 개발 2차(수정-PUT, 삭제-DELETE), Admin, User
9월 30일 | UXUI, FE, BE 전체 배포 기능 확인
10월 ~14일 | 트러블 슈팅, User
10월 10~12일 | UXUI, FE, BE 전체 배포 기능 확인


<!--EndFragment-->
</body>
</html>