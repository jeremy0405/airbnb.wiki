# Day 6 : API 관련 회의

오늘의 스크럼 마스터 : Mase

# 아침 스크럼

### 주말

- dale : 데일 고양이 너무 귀여움, 주말 놀고 이사준비, 2번 째 뷰, 검색화면 구현
- mase : 모델 설계, 집콕
- 제리 : 계속 쉬다가 일요일 저녁에 몰아서 공부함
- 쿠킴 : 토요일은 지인들과 집에서 놀고 일요일은 기묘한 이야기 시즌4 정주행

### 어제

### 컨디션

- dale : 잠은 못잤지만 컨디션은 괜찮음
- mase : 주말 간 작업을 많이 했지만 컨디션은 무난
- 제리 : 컨디션 좋음
- 쿠킴 : 피곤해 보이지만 컨디션은 좋음

### 지난 주 금요일, 주말 한 일

- iOS
    - PR
        
        [[[Team-13][iOS][Dale&Mase] Custom Observable 추상화 및 Alamofire를 이용한 네트워크 통신 구현 by sanghyeok-kim · Pull Request #99 · codesquad-members-2022/airbnb](https://github.com/codesquad-members-2022/airbnb/pull/99)
        
    - Network Model MVVM 패턴에 맞게 리팩토링
    - 초기 화면의 2번째 뷰 대략적인 구현
- BE
    - PR 1-1 리뷰 반영
        
        [[PR 1-1 : 요구사항, mockup api, 프로젝트 세팅, event,place API 구현](https://www.notion.so/PR-1-1-mockup-api-event-place-API-be83d0c7c0e544688fa1d95e86204807)

    - PR 1-2
        
        [https://github.com/codesquad-members-2022/airbnb/pull/64](https://github.com/codesquad-members-2022/airbnb/pull/64)
        

### 오늘 할 일

- iOS
    - 2번째 PR 피드백 개선
    - 첫번째 화면 출력을 위한 API Entity 모두 완성하기
    - 2번쨰 뷰 완성하기
- BE
    - PR 1-2 리뷰 반영
    - 배포
        - 스프링 서버
        - 네트워크 분리(public / private subnet - AWS)
        - 자동화 배포 (ci/cd, github actions)
    - 더미 데이터 추가

---

# 정기 회의

- /api/events
    - 이벤트 메인 / 리스트 조회
    - sync 맞추기

- 시간 거리 단위 변경
    - 1h30m → 90                  int minute
    - [x]  mockup api 수정
- 단일 데이터 배열로 줄 지, 리스트로 줄 지
    - 상황 : 이벤트 메인배너 조회할 때 (event?category_tag=main, event?category_tag=list)
    - 2가지 이유로 리스트로 결정
        - 메인, 리스트 api 모두 동일하게 데이터포맷 주기 위해
        - 메인이 2개이상일 수 있으니
    
- description 의 줄바꿈
    - admin 페이지의 관리자가 (데이터 입력하는 사람)의 역할이라 개행을 포함하는게 옳다고 생각함
    - [x]  mockup api 수정

- 지도검색 로직 (이론 설명)
    - 왼쪽위 오른쪽 아래 위경도 받기 vs 원점, km 받기
    - application 단에서 구현 vs db 기능 제공