# Tanding-page: COMFY CHAIR Professional Landing Page

**COMFY CHAIR**의 브랜드 가치를 전달하고 구매 문의를 유도하는 프리미엄 랜딩 페이지 프로젝트입니다.

## 📂 프로젝트 폴더 구조

```
Tanding-page/
├── index.html           # 한국어 랜딩 페이지
├── en.html              # 영어 랜딩 페이지
├── css/
│   └── style.css       # 스타일시트 (디자인 시스템, 반응형, 애니메이션)
├── js/
│   └── main.js         # 자바스크립트 (메뉴 토글, 스크롤 효과, 폼 검증)
├── images/              # (이미지가 없을 경우 placeholder 박스가 표시됨)
│   ├── chair-hero.png
│   ├── chair-detail-1.png
│   ├── chair-detail-2.png
│   ├── chair-lifestyle-1.png
│   ├── chair-lifestyle-2.png
│   └── chair-material.png
└── README.md            # 프로젝트 가이드
```

## 🚀 로컬 실행 방법

1. `Tanding-page` 폴더 내의 `index.html` 파일을 크롬 등 브라우저로 엽니다.
2. 상단 메뉴의 "English"를 클릭하여 영문 버전(`en.html`)을 확인할 수 있습니다.
3. 현재 이미지가 없더라도 `css/style.css`에 정의된 프리미엄 플레이스홀더가 레이아웃을 유지해 줍니다.

## 🎨 디자인 수정 가이드 (`css/style.css`)

- **컬러 스킴**: `:root` 섹션의 컬러 변수를 수정하여 브랜드 컬러를 즉시 변경할 수 있습니다.
- **이미지 배치**: `images/` 폴더에 권장 규격의 이미지를 넣으면 플레이스홀더 대신 실제 이미지가 표시됩니다.
- **애니메이션**: `js/main.js`의 Intersection Observer 설정과 CSS의 `reveal` 관련 속성을 조절하여 애니메이션 속도를 변경할 수 있습니다.

## 🖼️ 권장 이미지 규격 및 프롬프트

이미지 생성 AI(Midjourney, DALL-E 등)를 사용하여 아래 프롬프트로 이미지를 생성해 보세요.

1.  **Main Hero**: `Premium minimalist ergonomic office chair, light oak wood frame, ivory fabric, soft natural lighting, high-end furniture photography, 4k, wide shot.`
2.  **Backrest Detail**: `Close-up shot of a curved ergonomic chair backrest, focused on wood texture and stitching, soft focus background, professional lighting.`
3.  **Seat Detail**: `Close-up of a soft, wide chair seat cushion, beige fabric texture, comfortable and high-density foam appearance, minimalist style.`
4.  **Material**: `Close-up of premium furniture materials, light oak wood grain and textured ivory fabric side by side, macro photography.`
5.  **Lifestyle 1 (Office)**: `Modern home office setup with a minimalist wooden desk and a premium ergonomic chair, large window with sunlight, aesthetic workspace.`
6.  **Lifestyle 2 (Living)**: `Cozy living room corner with a reading chair, warm wooden floor, a small side table with a cup of coffee, sunlit interior.`
