## 데일리 스크럼

### 어제 한 일

- iOS
    - Custom Rx 클래스 추상화 작업
    - 기본적인 네트워크 모델 설계 작업
- BE
    - /api/events 기능 구현
    - /api/place 기능 구현
        - 위치 기반 시간 계산 로직

### 오늘 할 일

- iOS
    - 네트워크 모델 설계 완성에 집중
    - PR
- BE
    - 배포
        - 스프링 서버
        - 네트워크 분리 (public / private subnet)
        - 자동화 배포 (CI / CD) → GitHub action
    - 더미 데이터 추가
    - PR


## 회의

### 기술
- 포스트맨 목업 api의 한계 공유
    - 다른 쿼리파라미터인데 동일하게 응답해줌
    - 동적으로 요청해주지 못함
- 쿼리 파라미터 vs request body
    - 쿼리 파라미터 사용시 요청 쿼리가 URI에 노출되는 문제
    - request body는 https 통신시 암호화되지만, RESTFul 하지 못함?