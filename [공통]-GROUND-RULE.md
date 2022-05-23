
### 스크럼 & 회의

- 데일리 스크럼
    - 팀원 전체 컨디션 공유
    - 스크럼 마스터 : 늦은사람
- 회의
    - iOS/BE 프로젝트 진행사항 공유(어제 한 일 / 오늘 할 일)

### 코어타임

- 10:00 ~ 12:00 , 14:30 ~ 18:00

### Git & Github

- 저장소 주인
    - 제리 ([https://github.com/jeremy0405/airbnb](https://github.com/jeremy0405/airbnb))
- 깃허브 프로젝트, PR, Issues 관리
    - 팀별 프로젝트 생성 - `team 별 각자 생성`
    - 마일스톤 - `team 별 각자 생성`
    - issue - `dale`
- 템플릿 (PR, Issues) - `제리`

### 브랜치 & 커밋 전략

- 브랜치
    
    ```bash
    └── **team13**
         ├── **dev-iOS**
         │    ├── iOS-feature/xxx1
         │    └── iOS-feature/xxx2
         └── **dev-BE** 
               ├── BE-feature/xxx1
               └── BE-feature/xxx2
    
    # 브랜치 네이밍: 
    # [BE|iOS]-<feature>/<세부내용>
    # 예시: BE-feature/xxx
    ```
    
- 커밋양식
    - Angular JS 컨밴션
        
        [https://docs.google.com/document/d/1QrDFcIiPjSLDn3EL15IJygNPiHORgU1_OOAqWjiDU5Y/edit](https://docs.google.com/document/d/1QrDFcIiPjSLDn3EL15IJygNPiHORgU1_OOAqWjiDU5Y/edit)
        
    
    ```html
    <type>(<scope>): <subject>
    <BLANK LINE>
    <body>
    <BLANK LINE>
    <footer>
    
    feat: View 그리기
    
    가나다라마바사 아자차카타파하
    
    Closes #5
    ```
    
    - feat: 새로운 기능 추가
    - refactor: 코드 리팩토링
    - docs: 문서 관련
    - chore: 그 외 자잘한 수정
    - fix: 버그 수정
    - style: 스타일 변경 (포매팅 수정, 들여쓰기 추가, …)
    - test: 테스트 관련 코드
    - build: 빌드 관련 파일 수정
    - perf: 성능 개선

- 폴더구조
    
    ```sql
         ├── .github
         ├── README.md
         ├── **iOS**
         │    └── ...
         └── **BE** 
               ├── BE-feature/xxx1
               └── BE-feature/xxx2
    
    ```
    
- 문서 작성
    - README.md - `kukim`
        - 팀원소개
        - wiki 링크
    - ground rule github - `kukim`

- 위키 제목 컨밴션
    
    ```
    [공통] GROUND RULE
    [iOS] 제목
    [BE] 제목
    ```
    

### 데일리 스크럼 & 회의 내용

- 쿠킴 → 제리 → dale → mase