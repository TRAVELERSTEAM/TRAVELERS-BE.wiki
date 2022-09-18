<html>
<body>
<!--StartFragment--><h1>발표: 정성훈</h1>
<h1>고투게더 BE 설계</h1>
<ul>
<li>
<h2>프로젝트 개요</h2>
</li>
<li>
<p>프로젝트 관리</p>
<ul>
<li>git, docker, jenkins, aws-ec2, aws-s3, aws-rds, aws-cloudFront</li>
</ul>
</li>
<li>
<p>기술스택</p>
<ul>
<li><strong>Spring boot starter</strong>: 2.7.3</li>
<li><strong>Build</strong>: Gradle</li>
<li><strong>Jdk</strong>: 11</li>
<li><strong>Test</strong>: Junit5</li>
<li><strong>DataAccessLibrary</strong>: Spring Data JPA</li>
<li>querydsl</li>
<li>Mockito</li>
<li>erd: erd클라우드</li>
<li>DataBase : MySql</li>
<li>jpa, querydsl, lombok, validation, swagger-ui</li>
<li>erd: erd클라우드</li>
<li>DataBase : MySql</li>
<li>jpa, querydsl, lombok, validation, swagger-ui</li>
</ul>
</li>
<li>
<p>git 세팅(컨벤션, 전략)</p>
<p><a href="https://www.notion.so/git-c81ca7a63f224a36ba754b9f99116b00">git 전략</a></p>
<ul>
<li></li>
</ul>
</li>
<li>
<p>개발 구조 설계 내용</p>
<p><a href="https://www.notion.so/ER-0e3010772b9543ea9b85ff5243358b71">ER다이어그램</a></p>
<p><a href="https://www.notion.so/e2c43c11e63e4d95a880ed0827031f59">서버</a></p>
<p><a href="https://www.notion.so/API-1e1b1832df154f65b0de8ee985a46ab7">API명세서(금요일)</a></p>
</li>
<li>
<h2>결과물 점검표</h2>
</li>
</ul>
<h2>개발 일정 전체 타임테이블</h2>


날짜 | UXUI | UXUI | UXUI | Frontend | Frontend | Frontend | Frontend | Backend | Backend | Backend | Backend
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
이름 | 김동휘 | 송지은 | 오정연 | 박선홍 | 백송이 | 원윤희 | 최준석 | 고영민 | 김영석 | 이민형 | 정성훈
09월05일~08일 |   |   |   |   |   |   |   |   |   |   |  
09월13일~16일 |   |   |   |   |   |   |   |   |   |   |  
09월19일~23일 |   |   |   |   |   |   |   |   |   |   |  
09월26일~30일 |   |   |   |   |   |   |   |   |   |   |  
10월04일~07일 |   |   |   |   |   |   |   |   |   |   |  
10월 11일~14일 |   |   |   |   |   |   |   |   |   |   |  


<!--EndFragment-->
</body>
</html># 발표: 정성훈

# 고투게더 BE 설계

- 프로젝트 개요
    - 
- 프로젝트 관리
    - git, docker, jenkins, aws-ec2, aws-s3, aws-rds, aws-cloudFront
- 기술스택
    - **Spring boot starter**: 2.7.3
    - **Build**: Gradle
    - **Jdk**: 11
    - **Test**: Junit5
    - **DataAccessLibrary**: Spring Data JPA
    - querydsl
    - Mockito
    - erd: erd클라우드
    - DataBase : MySql
    - jpa, querydsl, lombok, validation, swagger-ui
    - erd: erd클라우드
    - DataBase : MySql
    - jpa, querydsl, lombok, validation, swagger-ui
- git 세팅(컨벤션, 전략)
    
    [[git 전략](https://www.notion.so/git-c81ca7a63f224a36ba754b9f99116b00)](https://www.notion.so/git-c81ca7a63f224a36ba754b9f99116b00)
    
    - 
- 개발 구조 설계 내용
    
    [[ER다이어그램](https://www.notion.so/ER-0e3010772b9543ea9b85ff5243358b71)](https://www.notion.so/ER-0e3010772b9543ea9b85ff5243358b71)
    
    [[서버](https://www.notion.so/e2c43c11e63e4d95a880ed0827031f59)](https://www.notion.so/e2c43c11e63e4d95a880ed0827031f59)
    
    [[API명세서(금요일)](https://www.notion.so/API-1e1b1832df154f65b0de8ee985a46ab7)](https://www.notion.so/API-1e1b1832df154f65b0de8ee985a46ab7)
    
- 결과물 점검표
    - 

## 개발 일정 전체 타임테이블

| 날짜 | UXUI | UXUI | UXUI | Frontend | Frontend | Frontend | Frontend | Backend | Backend | Backend | Backend |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 이름 | 김동휘 | 송지은 | 오정연 | 박선홍 | 백송이 | 원윤희 | 최준석 | 고영민 | 김영석 | 이민형 | 정성훈 |
| 09월05일~08일 |  |  |  |  |  |  |  |  |  |  |  |
| 09월13일~16일 |  |  |  |  |  |  |  |  |  |  |  |
| 09월19일~23일 |  |  |  |  |  |  |  |  |  |  |  |
| 09월26일~30일 |  |  |  |  |  |  |  |  |  |  |  |
| 10월04일~07일 |  |  |  |  |  |  |  |  |  |  |  |
| 10월 11일~14일 |  |  |  |  |  |  |  |  |  |  |  |

| 9월 ~8일 | 기획 |
| --- | --- |
| 9월 ~23일 | 개발 1차(조회-GET, 등록-POST),  Admin |
| 9월 23일 | FE, BE 전체 배포 기능 확인 |
| 9월 ~30일 | 개발 2차(수정-PUT, 삭제-DELETE), Admin, User |
| 9월 30일 | UI/UX, FE, BE 전체 배포 기능 확인 |
| 10월 ~14일 | 트러블 슈팅, User |
| 10월 10~12일 | UI/UX, FE, BE 전체 배포 기능 확인 |

## 업무 분담

|  | UI/UX | FE | BE |
| --- | --- | --- | --- |
| 회원관리 |  |  | 이민형 |
| 상품관리 |  |  | 김영석 |
| 콘텐츠관리 |  |  | 정성훈 |
| 예약관리 |  |  | 고영민 |
| 관리자페이지 |  |  | 고영민,김영석,이민형,정성훈 |
| 배포및서버관리
CI/CD |  |  | 이민형 |