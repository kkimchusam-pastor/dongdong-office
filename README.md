# 동동 비서실 현황판

> 동동 사무실 오픈합니다^^

휴대폰에서 여는 **잠금된 개인 현황판**입니다. 화면의 모든 내용은 비밀번호로 잠겨 있고,
비밀번호를 넣어야만 복호화되어 보입니다.

## 화면

- **잠금 화면** — 🔒 동동 비서실 · 비밀번호 입력 · `이 기기에서 기억하기`
- **오피스 맵** — 3D 미니어처 사무실 위에 떠 있는 핀. 핀을 누르면 홈 탭의 해당 카드로 이동하며 테두리가 잠깐 반짝입니다.
- **홈 / 일정 / 체크** — 현황 카드, 다가오는 예약, 확인 대기 항목
- 헤더 오른쪽 `🔒 잠금` — 저장된 비밀번호를 지우고 잠금 화면으로 돌아갑니다.

## 잠금 방식

- `index.html` 에는 현황 데이터가 **한 글자도 들어 있지 않습니다.** 복호화 전에는 화면·소스 어디에도 개인 내용이 없습니다.
- `status.json` 은 아래 형식의 암호문입니다.

  ```json
  { "v": 1, "encrypted": true, "iterations": 100000,
    "salt": "<base64>", "iv": "<base64>", "data": "<base64>" }
  ```

- 키 유도 `PBKDF2-HMAC-SHA256` (100,000회, 16바이트 랜덤 salt),
  암호화 `AES-256-GCM` (12바이트 랜덤 IV, 인증 태그 포함) — 브라우저의 Web Crypto API 로 풉니다.
- `이 기기에서 기억하기` 를 체크하면 그 기기의 `localStorage` 에 비밀번호를 저장해 다음 접속 때 자동으로 열립니다.
- 검색엔진에는 잡히지 않도록 `robots.txt`(`Disallow: /`)와 `<meta name="robots" content="noindex, nofollow">` 를 두었습니다.

## status.json 갱신 방법

평문은 저장소에 두지 않습니다. 작업 공간의 `work/dongdong-office/` 폴더에서:

1. `status.plain.json` 을 오늘 내용으로 고칩니다. (`header` · `summary` · `home` · `schedule` · `checklist` · `howto`)
2. `python3 encrypt_status.py` 를 실행하면 이 폴더의 `status.json` 이 새로 만들어집니다.
3. `status.json` 만 커밋·푸시합니다.

| 키 | 내용 |
| --- | --- |
| `header` | 제목 · LIVE 표시 · 동동이 한마디 · 일러스트 경로 |
| `summary` | 요약 칸 (`label` · `value` · `unit` · `sub` · `tone`) |
| `home` | 홈 탭 카드 (`title` · `status` · `rows` · `progress`) |
| `schedule` | 일정 탭 목록 (`date` · `day` · `title` · `note` · `tag`) |
| `checklist` | 체크 탭 확인 대기 항목 (`title` · `note` · `owner`) |

`tone` 은 `amber` · `green` · `blue` · `rose` 중 하나입니다. `progress` 는 `current` / `total` / `label` / `note` 를 씁니다.
카드에 `pin` 값을 넣으면 오피스 맵 핀의 이름을 직접 정할 수 있습니다(없으면 제목에서 짧게 줄여 씁니다).

## 홈 화면에 추가

휴대폰 브라우저에서 이 주소를 연 뒤 **공유 → 홈 화면에 추가**를 누르면 주소창 없이 앱처럼 열립니다.
(`manifest.json`, `apple-touch-icon`, `apple-mobile-web-app-capable` 설정이 들어 있습니다.)

## 파일

```
index.html            잠금 화면 + 대시보드 (외부 라이브러리 없음, 단일 파일)
status.json           암호화된 현황 데이터
manifest.json         홈 화면 앱 설정
robots.txt            검색엔진 수집 차단
assets/               동동이 오피스 맵 일러스트 · 앱 아이콘
```

## 개인정보

공개 저장소입니다. 현황 데이터는 암호문으로만 올라가며, 비밀번호·평문 `status.json`·전화번호·주소·이메일·계정·토큰은 저장소에 넣지 않습니다.
