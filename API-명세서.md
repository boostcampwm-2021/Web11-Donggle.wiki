## API
- API 명세서 작성
    - 회원가입(프론트엔드에서 access token 다 받은 후)
        - request: GET /api/auth/sign-up
        - response: 로그인 페이지로 redirect

    - 로그인
        - request: GET /api/auth/sign-in
        - response: true/false

    - MAP
        - request: GET /api/map?현재 한단계위 시/군/구 
        - response: 그 시/군/구에 있는 한단계 아래 모든 동네 총 별점, 카테고리별 별점, 상위 3개 태그
            - 축적이 구 단위이면 가져오는 정보는 현재 구가 포함된시에 있는 모든 구 폴리곤 정보를 가져온다
            - 축적 레벨에 따라서 가져오는 정보를 한 단계 위(지도 꽉 채우기)로 또는 한 단계 낮게(지도 여백 남기기) 둘 중 하나 정하기

    - 사이드바(Map 클릭 시)
        1. 후기
            - request: GET /api/postscripts?선택된 동네
            - response: 현재 동네의 후기 정보 상위 5개 
        2. 게시글
            - request: GET /api/articles?선택된 동네
            - response: 현재 동네의 게시글 정보 상위 5개

    - 후기 작성 Modal
        - request: POST /api/postscripts
            - Body : 선택 동네, 평점
        - response: 후기 정보 DB 저장 결과 

    - 랭킹 modal
        - request: GET /api/ranking?시&구
        - response: 해당 단위의 동네들의 이름,총평점과 세부평점
            - 1. 현재 있는 지도 위치를 기준으로 동네 별 랭킹 처음 보여주기
            - 2. 프로필 거주지 위치를 기준으로 동네 별 랭킹 처음 보여주기
            - 나중에 1번과 2번 중 로직을 살펴서 선택하기
            - 시, 구로 나누어서 '전체'를 둠

    - 게시글 작성
        - request: POST /api/articles
            - Body: 선택 동네, Title, Content, Images, categories
        - response: 게시글 작성 DB 저장 결과

    - 게시글 업데이트
        - request: PATCH /api/articles/:id
            - Body: Title, Content, Images, categories
        - response: 게시글 업데이트 DB 저장 결과
    
    - 게시글 삭제
        - request: DELETE /api/articles/:id
        - response: 게시글 삭제 DB 저장 결과
    
    - 게시글 상세정보
        - request: GET /api/articles/:id
        - response: 선택 동네, 제목, 내용, 이미지, 작성자, 시간
    
    - 게시글 페이지
        - request: GET /api/articles
        - response: 선택 동네, Title, Category, Image, 시간

    - 프로필 거주지 변경
        - request: PATCH /api/profile
            - 거주지 String Text, 위/경도
        - response: 프로필 거주지 변경 결과 

    - 프로필 이미지 업로드
        - request: POST /api/profile
            - body: 이미지 url(object storage)
        - response: True/False
