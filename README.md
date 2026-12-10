# 전역일 계산기 (enp-dday)

입대일만 넣으면 **전역일·복무율·D-200/100/50/10/1 카운트다운**을 한 화면에 보여 주는 군 복무 D-day 웹앱.
순수 정적 HTML/CSS/JS 한 장이라 빌드 없이 GitHub Pages에 그대로 올라갑니다.

- **라이브: https://e0ruv.github.io/enp-dday/**
- 로컬 실행: `python3 -m http.server 8000` → `http://localhost:8000/`

기본값은 육군·해병대 기준 **입대 2026-01-05 · 전역 2027-07-04(18개월)**.

## 기능

| 영역 | 내용 |
| --- | --- |
| 메인 D-day | 전역일까지 남은 일수(`D-207` → `D-DAY` → `D+n`), 날짜·요일 표시 |
| 실시간 카운트다운 | 일·시간·분·초 4칸, 1초마다 갱신. 자정이 지나면 날짜 값도 자동으로 다시 계산 |
| 복무율 | 입대일~전역일 중 지난 날 비율(%), 복무한 날 / 총 복무일, 남은 날 |
| 남은 주말·월요일·식사 | 전역일까지 남은 토·일(주말 단위), 월요일 수, 끼니 수(남은 날 × 3) |
| 다음 마일스톤 | 아직 안 지난 가장 가까운 D-day와 그 날짜, 남은 일수 |
| 표지판 | D-200 · D-100 · D-50 · D-10 · D-1 · D-DAY 기본 6개 + 커스텀 D-day 추가·삭제, 지난 것은 흐리게 |
| 날짜 설정 | 전역 예정일 저장, 군별 기준(육군·해병 18 / 해군 20 / 공군·공익 21개월)으로 입대일 자동 계산, 입대일 직접 수정 |
| 테마 | 기기 설정(라이트/다크)을 따라가고, 버튼으로 직접 바꾸면 그 선택을 기억 |
| 저장 | `localStorage`에 전역일·입대일·군별·커스텀 D-day·테마 저장(서버 전송 없음) |
| PWA | `manifest.webmanifest` + 3D 앱 아이콘(192/512/maskable/apple-touch 180) + PNG 파비콘(32/48) |
| 반응형 | iPhone 세이프 에어리어(`env(safe-area-inset-*)`) 대응, 모바일 1단 / 820px 이상 2단 |

## 구조

```
index.html             화면 + 스타일 + 로직 (외부 라이브러리 없음)
manifest.webmanifest   PWA 매니페스트
preview-mobile.png     미리보기 (모바일 다크)
preview-desktop.png    미리보기 (데스크톱 라이트)
icons/                 앱 아이콘 (에메랄드 3D 유리 달력·금빛 별 심볼)
  icon-192.png  icon-512.png  icon-1024.png  maskable-512.png
  apple-touch-icon.png  favicon-32.png  favicon-48.png  brand-120.png(헤더 로고)
work/                  아이콘 생성 스크립트 (배포에 영향 없음)
.nojekyll              GitHub Pages에서 Jekyll 처리 건너뛰기
```

## 날짜 계산 규칙

- D-day = 전역일 − 오늘 (일 단위). 오늘이 전역일이면 `D-DAY`, 지났으면 `D+n`
- 복무율 = (오늘 − 입대일) ÷ (전역일 − 입대일), 0~100%로 자름
- 마일스톤 날짜 = 전역일 − N일 (D-200이면 전역 200일 전)
- 남은 주말 = 전역일까지 남은 토·일 수 ÷ 2
- 남은 식사 = 남은 날 × 3

## 배포 (GitHub Pages)

```bash
git remote add origin https://github.com/e0ruv/enp-dday.git
git branch -M main
git push -u origin main
# Settings > Pages > Source: Deploy from a branch > main / (root) > Save
```

모든 경로가 상대 경로라 `https://e0ruv.github.io/enp-dday/` 하위 경로에서 그대로 동작합니다.
