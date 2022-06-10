### 어제 한 일

- iOS
    - 달력 체크인/아웃 날짜 선택 기능 구현
    - 가격 범위 설정하는 그래프 및 슬라이더 구현
- BE
    - 실서버 db 배포
        - 트러블 슈팅
    - 룸 리스트 조회 삽질

### 오늘 할 일

- iOS
    - 슬라이더 로직 연결, 인원 선택 뷰 완성해보기
- BE
    - 룸 리스트 조회 기능 구현


# 정기 회의

- API 변동
    - histogram ⇒ histogramBins 로 변경
    - 룸 리스트 조회 시 쿼리파라미터로 category_tag=list 필수 항목 추가

`GET api/rooms?category_tag=list&lat={}&lng={}&offset={}&limit={페이지에 표시할 룸 리스트의 개수}&cached_count={}`

### 숙소 리스트, 페이징 요청

1. 첫 번째 요청 : `GET api/rooms?category_tag=list&lat={}&lng={}&offset={}&limit={}`
2. 두 번째 요청 : `GET api/rooms?category_tag=list&lat={}&lng={}&offset=1&limit=10&cached_count=3000`