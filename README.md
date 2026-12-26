# 불교 명상 곰 (སྒོམ།)

금암불학선원(쎄르닥링) 명상 지침서 1을 바탕으로 만든 **불교 명상 타이머 웹 앱(PWA)**입니다.
싱잉볼 타종, 7지좌법, 소연경(탱화), 수행 기록을 담았고, 홈 화면에 추가하면 오프라인에서도 타이머와 종소리가 동작합니다.

- **기관**: Serdrak Ling Buddhist Meditation Center (금암불학선원 · 쎄르닥링)
- **라이브 주소**: https://lobpon-dorje.github.io/gom-meditation/
- **블로그**: https://blog.naver.com/serdrak
- **문의**: svatantrika0816@gmail.com

## 아이폰(Safari) 홈 화면에 추가하기

1. 사파리에서 https://lobpon-dorje.github.io/gom-meditation/ 를 엽니다.
2. 화면 아래 가운데의 **공유 버튼**을 누릅니다.
3. 메뉴를 조금 내려 **「홈 화면에 추가」**를 누릅니다.
4. 오른쪽 위 **「추가」**를 누르면 홈 화면에 곰 아이콘이 생깁니다.

안드로이드(Chrome)는 오른쪽 위 `︙` → 「홈 화면에 추가」 → 「설치」를 누르면 됩니다.
더 자세한 안내는 [INSTALL_KO.md](INSTALL_KO.md)를 보세요.

## 구성 파일

- `index.html` — 앱 본체 (타이머, 싱잉볼, 7지좌법, 소연경, 수행 기록)
- `manifest.json` — PWA 매니페스트
- `sw.js` — 서비스 워커 (오프라인 캐시)
- `audio/*.mp3` — 싱잉볼 5종
- `images/shakyamuni-thangka.jpg` — 소연경 탱화
- `icons/*.png` — 앱 아이콘
- `INSTALL_KO.md` — 홈 화면 추가 안내

---
금암불학선원(쎄르닥링) · 불교 명상 곰
