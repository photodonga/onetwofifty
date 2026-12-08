# 1250 검색 노출 운영 체크리스트

- 배포 후 각 URL 및 sitemap.xml이 HTTP 200인지 확인. 언어별 canonical/hreflang, CSS, 다운로드 및 기존 #en/#ja/#support-* 링크 확인.
- Google Search Console 및 Bing Webmaster Tools에서 URL 접두어 https://photodonga.github.io/onetwofifty/를 등록하고 sitemap.xml 제출. 네이버 서치어드바이저 등록 가능 여부도 확인.
- robots.txt는 호스트 루트 https://photodonga.github.io/robots.txt 에서만 유효. 이 프로젝트 하위 경로에 robots.txt를 추가해도 크롤러 제어가 되지 않음. 루트 운영자가 기존 규칙을 검토하여 OAI-SearchBot 및 주요 검색 크롤러를 차단하지 않도록 설정. GPTBot 학습 허용 여부는 별도 결정. 방화벽/CDN 차단 여부도 확인.
- 구조화 데이터는 실제 표시되는 앱 정보와 일치하게 유지. 별점이나 리뷰 수는 고정 입력하지 않음. 리치 결과는 보장되지 않음.
- 후속 글: 실제 촬영 비교(원본/EXIF/기기/조명/버전), 실내 셔터 속도와 ISO, 무음 촬영 기기별 조건, IPTC/FTP 취재 워크플로. 검증된 데이터만 게시.
- 매주 일반 질문(아이폰 무음 카메라 추천, 아이 사진 카메라, 아이폰 셔터 속도 설정, silent camera for iPhone, iPhone 無音カメラ)으로 비개인화 검색의 출처와 노출 여부를 기록. 추천/색인 보장 없음.
- 공식 자료: https://developers.openai.com/api/docs/bots ; https://developers.google.com/search/docs/appearance/ai-features ; https://developers.google.com/search/docs/appearance/structured-data/software-app
