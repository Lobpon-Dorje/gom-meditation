# 불교 명상 곰 (སྒོམ།) — 홈 화면에 추가하기 (웹 앱)

이 폴더는 그대로 정적 호스팅에 올리면 되는 **PWA 웹 앱**이며, 지금은 GitHub Pages에 배포되어 있습니다.

- **라이브 주소**: https://lobpon-dorje.github.io/gom-meditation/
아이폰·안드로이드 모두 브라우저에서 열고 "홈 화면에 추가"만 하면 앱처럼 쓸 수 있습니다.
(앱스토어·플레이스토어 설치가 아닙니다. 한 번 열어 두면 인터넷이 없어도 타이머와 종소리가 동작합니다.)

## 아이폰 (Safari) — 네 번만 누르면 끝

1. 아이폰 **사파리(Safari)** 주소창에 **https://lobpon-dorje.github.io/gom-meditation/** 를 입력해 엽니다.
   (카카오톡·문자로 받은 주소라면 오른쪽 위 `⋯` → `Safari로 열기`)
2. 화면 **아래 가운데**의 **공유 버튼**(네모에서 화살표가 위로 나온 모양)을 누릅니다.
3. 올라오는 메뉴를 아래로 조금 내려 **「홈 화면에 추가」**를 누릅니다.
   (안 보이면 맨 아래 「더 보기」)
4. 오른쪽 위 **「추가」**를 누르면 홈 화면에 곰 아이콘이 생깁니다.

인쇄해서 나눠 드릴 수 있는 1쪽 안내문: `downloads/sgom-iphone-install-guide.pdf`

## 안드로이드 (Chrome)

오른쪽 위 `︙` → **「홈 화면에 추가」** → **「설치」**
(※ Android 사용자용 Google Play 스토어 앱은 별도로 준비 중입니다.)

## 실참 화면에서 알아 두실 점

- **화면 켜짐 유지**: 실참(입정 준비·실참)을 시작하면 화면이 저절로 꺼지지 않도록 유지합니다. (지원되는 브라우저에서만 동작, 권한이 거부돼도 타이머는 그대로 진행됩니다.)
- **화면 밝기**: 웹 브라우저에서는 기기의 실제 밝기를 바꿀 수 없어, 화면 위에 **어두운 필터**를 덮는 방식으로 어둡게 합니다.
  타이머 화면의 「실참 중 화면 밝기」에서 `기본(100%) / 조금 어둡게(60%) / 어둡게(30%) / 최소 밝기(12%)` 중 고를 수 있고, 고른 값은 기기에 저장됩니다. 기본값은 `어둡게(30%)`입니다.
- **다시 밝게 보기**: 실참 중에 화면을 **한 번 탭**하면 5초 동안 원래 밝기로 보이고 다시 부드럽게 어두워집니다. (일시정지·초기화·종료하면 즉시 원래 밝기로 돌아옵니다.)
- **문의 메일**: 설정 시트의 「선원장 메일」은 이제 메일 앱을 여는 일반 `mailto:` 링크입니다. (svatantrika0816@gmail.com)

## 배포 방법 (무료 정적 호스팅, 1줄)

- **Cloudflare Pages** (가장 간단): `npx wrangler pages deploy dist/sgom-pwa --project-name sgom-pwa` → `https://sgom-pwa.pages.dev`
- **GitHub Pages** (현재 배포): `dist/sgom-pwa` 폴더 내용을 `Lobpon-Dorje/gom-meditation` 저장소 `main` 브랜치(루트)에 올리고 Settings → Pages → Branch `main` / `/ (root)` 저장 → `https://lobpon-dorje.github.io/gom-meditation/`
- 두 방식 모두 별도 서버 설정 없이 `index.html`·`sw.js`·`manifest.json`이 상대 경로로 동작합니다. (HTTPS라서 Service Worker·Wake Lock이 모두 켜집니다.)

## 폴더 구성

```
index.html            앱 본체 (웹 보정 + Wake Lock + 화면 밝기 필터)
manifest.json         PWA 매니페스트 (name·short_name·standalone·#f7f6f2·icon 192/512/maskable)
sw.js                 서비스 워커 (sgom-pwa-v1 프리캐시 → 오프라인 동작)
audio/*.mp3           싱잉볼 5종 (bowl-3, bowl-3-delay10, bowl-3-delay30, bowl-single, silence-loop)
images/shakyamuni-thangka.jpg   소연경 탱화
icons/                icon-192 · icon-512 · icon-192-maskable · icon-512-maskable · apple-touch-icon(180) · favicon-32
INSTALL_KO.md         이 안내문
```

## 나중에 앱을 고칠 때

`index.html`·아이콘·음원을 바꿨다면 `sw.js`의 `CACHE_VERSION`(`sgom-pwa-v1`)을 `sgom-pwa-v2`처럼 올려 주세요.
사용자의 브라우저가 새 파일을 받아오도록 캐시가 갱신됩니다.
(원본 피클 미니앱 `mini-apps/serdrak-meditation/`은 건드리지 않았습니다. 재빌드용 스크립트는 `scripts/sgom-pwa/`에 있습니다.)
