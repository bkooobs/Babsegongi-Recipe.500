# 밥세공기 | 집밥레시피 — 집밥 간편 레시피 500선

두오 · 루코 · 판미와 함께하는 따뜻한 집밥 한 상.
찌개 · 국·탕 · 반찬 · 나물·무침 · 볶음·구이·조림 **전 5권 500선**과 **실패 방지 꿀팁 500편**을 한 손에 담은 모바일 레시피북입니다.

- 인스타그램: [@bab.segongi](https://www.instagram.com/bab.segongi/)
- 공개 주소: https://bkooobs.github.io/Babsegongi-Recipe.500/
- 저장소: https://github.com/bkooobs/Babsegongi-Recipe.500

## 주요 기능

- **500/500 레시피**: 권별 `No.01~No.100` 번호순 정렬, 카테고리 탭(찌개 / 국·탕 / 반찬 / 나물·무침 / 볶음·구이·조림) + 세부 카테고리 칩
- **실시간 검색**: 메뉴명 · 재료명 · 소개글 (공백 무시 검색 지원)
- **찜한 메뉴**: ♥ 를 누르면 방문자 브라우저(`localStorage` 키 `fav_<레시피 id>`)에 저장
- **상세 시트**: 요리 사진, 재료 체크리스트, 조리 순서(불 세기·시간 강조), 실패 방지 꿀팁 4종(불 세기·시간 / 맛의 원리 / 실패 복구 / 보관·재가열), 이전·다음 레시피 이동
- **전 5권 표지**: 표지를 누르면 해당 카테고리로 바로 이동

## 구성

```
.
├── index.html                 단일 페이지 앱 (HTML + CSS + JS + 500선 레시피 JSON 내장)
├── assets/
│   ├── group_clean.png        공식 목조 주방 삼총사 단체컷 (두오 · 루코 · 판미)
│   ├── trio_official.png      공식 삼총사 누끼 (히어로 · 표지 · 푸터)
│   ├── duo_front.png          두오 (푸터 · 아이콘)
│   ├── ruko_front.png         루코 (찜 빈 상태)
│   ├── panmi_front.png        판미 (검색 결과 없음)
│   ├── cover_v1.png ~ v5.png  제1~5권 표지
│   ├── og_cover.png           공유(OG) 커버 1200×630
│   ├── icon-512.png / icon-180.png / favicon-64.png
└── images/
    └── sheet-v1-1.jpg ~ sheet-v5-4.jpg   요리 사진 스프라이트 20장 (권별 5×5, 1800×1020)
```

- 외부 CDN · 웹폰트 · 추적 스크립트 없음. 외부 요청은 Instagram 프로필 링크뿐입니다.
- GitHub Pages 배포용 상대 경로(`./assets/...`, `images/...`)만 사용합니다.
- 표지·공유 커버·아이콘은 공식 캐릭터 이미지와 수록 요리 사진을 로컬에서 합성해 만들었습니다.

## 배포

GitHub Pages — 저장소 `bkooobs/Babsegongi-Recipe.500` 의 `main` 브랜치 / `(root)`.
`.nojekyll` 파일이 포함되어 있습니다.

## 안내

- 수록 요리 사진은 AI 생성 이미지입니다.
- 레시피 본문·사진의 무단 배포를 금지합니다.
