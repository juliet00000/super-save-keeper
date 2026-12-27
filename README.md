# 슈퍼 세이브! (Super Save Keeper)

전면 카메라와 MediaPipe PoseLandmarker로 양손 움직임을 인식해 즐기는 축구 골키퍼 미니 게임입니다.

- 60초 챌린지 / 서든데스 모드
- 난이도 조절 (쉬움 · 보통 · 도전)
- 카메라 민감도 설정
- 터치 연습 모드 (카메라 없이 화면을 터치해 연습)

## 개인정보 안내

카메라 영상은 브라우저 안에서만 처리되며 외부 서버로 전송·저장되지 않습니다. 포즈 인식 라이브러리와 모델만 CDN에서 불러오며, 게임 기록은 이 기기의 브라우저 저장소(localStorage)에만 저장됩니다.

## 플레이 방법

1. 아래 GitHub Pages 주소를 아이폰 사파리 또는 크롬에서 엽니다.
   - https://juliet00000.github.io/super-save-keeper/
2. 카메라 권한을 허용하면 게임이 시작됩니다.
3. 카메라가 차단될 경우: 로컬 파일(`file://`)이나 HTTP 페이지에서는 보안 정책상 카메라가 차단되므로 반드시 HTTPS 주소(GitHub Pages)로 접속하세요.

## 기술

- HTML / CSS / JavaScript 단일 파일 (`index.html`)
- MediaPipe Tasks Vision (PoseLandmarker) — CDN 로드
