# 정주쌤 · AI 카드뉴스 모음

정주쌤(서정주)이 만든 AI 카드뉴스를 한곳에 모아 둔 저장소입니다.

- 주소: https://tyche3835.github.io/ai-cards/
- 첫 카드뉴스: https://tyche3835.github.io/ai-cards/2026-12-04-modu-ai/

## 구조

```
index.html                     목차 페이지 (네이비·골드 톤)
2026-12-04-modu-ai/            카드뉴스 1편
  index.html                   카드 넘기는 페이지 (og:url / og:image 는 GitHub Pages 주소 사용)
  og-thumb.png                 카카오톡·SNS 미리보기 이미지 (1200×630)
  card_01.png ~ card_05.png    카드 이미지 5장
2026-12-05-dots/               카드뉴스 2편 (챗GPT 닷츠(Dots))
2026-12-15-modu-ai-ppt/        '모두의 AI 사용법' 어르신 수업용 14장 PPT
  index.html                   슬라이드 페이지 (og:title/og:image 는 GitHub Pages 주소 사용)
  og-cover.png                 카톡·SNS 미리보기 이미지 (1200×630)
modu-ai/                       '모두의 AI' 어르신 수업 안내 (1장 요약 페이지)
morning-briefing/              아침 브리핑 프롬프트 페이지 (수강생 공유용)
```

## 배포 방식 (중요)

GitHub Pages 는 **`gh-pages` 브랜치**를 배포 대상으로 쓰고 있습니다.
(API 권한 제약으로 `main` 브랜치를 배포 소스로 지정하지 못해, `gh-pages` 브랜치를 만들어
Pages 가 그 브랜치로 켜지도록 했습니다. 두 브랜치의 내용은 현재 동일합니다.)

새 카드뉴스를 추가할 때는 아래처럼 **`main` 과 `gh-pages` 두 곳 모두**에 올려야 실제 사이트에 반영됩니다.

```bash
git add . && git commit -m "Add 2026-01-01 새 카드뉴스"
git push origin main
git push origin main:gh-pages
```

## 새 카드뉴스를 올릴 때

1. `YYYY-MM-DD-슬러그/` 폴더에 `index.html`, `card_NN.png`, `og-thumb.png` 를 넣습니다.
2. `index.html` 안의 `og:url`, `og:image`, `twitter:image` 를
   `https://tyche3835.github.io/ai-cards/YYYY-MM-DD-슬러그/...` 로 바꿉니다.
3. 루트 `index.html` 의 "최근 카드뉴스" 목록 맨 위에 새 항목을 추가합니다.
4. 위 배포 명령으로 두 브랜치에 push 한 뒤, 사이트에서 이미지까지 열리는지 확인합니다.

## 디지털 함께해요 (by 정주쌤) 공통 자산

- `gemini-map-3w/` — 제미나이 전체 기능 지도 · 3주 총정리 로드맵 (3주 과정 공용 허브)
- `2026-12-23-gemini-week1-3w/` — 1주차 3주 정리형 수강생 실습 노트 (3탭)
- `2026-12-30-gemini-week2-3w/` — 2주차 3주 정리형 수강생 실습 노트 (4탭 · 이미지·음악·동영상 창작 3종 · Canvas·태스크·에이전트)
- `assets/withssaem-logo.png` — 위드쌤 디지털 클래스 바람개비 로고 (투명 PNG, 640×640)
- `assets/withssaem-mark-gold.png` — 골드 워터마크용 마크
- `assets/gemini-screens/` — 무료(다크)·유료 AI Pro(라이트) 실제 폰 캡처 + 빨간 번호 콜아웃 (free-0N / paid-0N)

공통 규칙: 헤더는 **로고 이미지 + `디지털 함께해요 (by 정주쌤)`**, 색은 딥 네이비 `#0F213B` · 골드 그라데이션 `#D4AF37 → #F2D27A → #A8822A` · 웜 화이트 `#F8F7F4`.
