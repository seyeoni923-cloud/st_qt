# 석재 발주서

석재 발주서 작성 웹앱 (단일 `index.html`). PC·모바일 브라우저에서 사용하며, 여러 사람이 같은 발주서를 저장·수정하고 **모든 저장 기록이 남습니다**.

- 앱 주소 (GitHub Pages 켠 뒤): `https://seyeoni923-cloud.github.io/st_qt/`
- 개발 개요·기능 목록: [DEVELOPMENT.md](DEVELOPMENT.md)

## 처음 설정 (관리자 1회)

### 1. 앱 배포 — GitHub Pages
1. 이 저장소(`st_qt`) → **Settings → Pages**
2. Source: **Deploy from a branch** → Branch: 배포할 브랜치 / `(root)` → Save
3. 1~2분 뒤 위 주소로 접속

### 2. 데이터 저장소 만들기 — 반드시 비공개
`st_qt`는 공개 저장소라 발주 데이터를 여기 두면 거래처·연락처가 누구에게나 보입니다. 데이터는 별도 비공개 저장소에 저장합니다.

1. GitHub에서 새 저장소 `st_qt_data` 생성 → **Private** 선택 (README 추가 체크 권장)
2. 같이 쓸 직원이 각자 GitHub 계정을 쓴다면: `st_qt_data` → Settings → Collaborators 에 초대

### 3. 토큰 만들기 (사용자마다, 또는 공용 1개)
GitHub → 프로필 → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**
- Repository access: **Only select repositories** → `st_qt_data`
- Permissions → Repository permissions → **Contents: Read and write**
- 만료일은 회사 방침에 맞게 (만료되면 새로 만들어 앱 설정에 다시 붙여넣기)

### 4. 앱에서 연결
앱 상단 **☁ 목록 → 설정** 탭 → 내 이름 / 저장소 소유자 `seyeoni923-cloud` / 데이터 저장소 `st_qt_data` / 토큰 입력 → **연결 테스트** → **설정 저장**
(토큰·이름은 그 기기의 브라우저에만 저장됩니다. 휴대폰·PC 각각 한 번씩 설정)

## 사용법
| 버튼 | 기능 |
|---|---|
| ☁ 목록 | 공유된 발주서 목록·검색, 열기, ＋ 새 발주서 |
| 💾 공유 저장 (Ctrl+S) | 현재 발주서를 저장. 저장할 때마다 이름·시각과 함께 기록이 남음 |
| 🕘 기록 | 그 발주서의 저장 이력. **이 버전 열기** → 확인 후 공유 저장하면 그 버전으로 복원 |
| 상단 배지 | `☁ 현장명 · 저장됨/수정 중` — 공유 저장 이후 바뀐 내용이 있는지 표시 |

- 다른 사람이 먼저 같은 발주서를 저장했으면 저장 시 경고가 뜹니다. 덮어써도 상대방 저장본은 기록에 남아 언제든 다시 열 수 있습니다.
- 수정 중이 아닐 때 창으로 돌아오면 다른 사람이 저장한 최신본으로 자동 갱신됩니다.
- 공유 저장 전 내용은 기존처럼 브라우저에 자동 임시저장됩니다.

## 알려진 제한
- **📎 첨부 입력의 이미지/PDF AI 분석**은 claude.ai 아티팩트 안에서만 동작합니다(GitHub Pages에서는 API 키가 없어 실패). 엑셀·워드 첨부는 어디서나 동작합니다.
- 동시 편집은 구글 시트처럼 글자 단위 실시간 병합이 아니라 "저장 단위"입니다. 같은 발주서를 동시에 고치면 나중에 저장하는 사람에게 경고가 뜹니다.
