# 석재 발주서 — 개발 개요 (S03 이어받기용)

- 원본: claude.ai 아티팩트 「석재 발주서」 (slug `0d68fbd7-15ec-474c-a976-e2cce48684da`, 서버 버전 `1796386409-4c9a`, 공개 링크 상태)
- 앱 내 버전: **v269** (S03: GitHub 공유 자동 저장 + 모바일) — 기준선 v267
- 이 저장소의 `index.html` = 사용자 업로드 `order_form_v267.html` (아티팩트 소스와 <title> 외 동일, 5,701줄, 약 304KB)
- 단일 HTML 파일 앱(빌드 없음). 외부 라이브러리: SheetJS(xlsx 0.18.5), mammoth 1.6.0, Google Fonts

---

## 1. 목적

석재 회사(배화석재 계열, 저장 키 `baehwa_*`)의 **석재 발주서 작성 도구**.
현장별로 석종·마감·부위·두께·폭×길이·수량을 입력하면 헤베(㎡)·무게·가공 물량을 자동 계산하고,
가공업체 전달용 발주서(미리보기/인쇄/PDF), 엑셀, 이카운트(ERP) 업로드 자료로 내보낸다.

## 2. 데이터 모델

```
secs[]  = 구역(탭)  { id, name, date, rows[] }
row     = { stone 석종, finish 상부마감, loc 부위, thick T, w 폭, l 길이, qty 수량,
            gos 두께면마감 코드(U/D/L/R 조합, '0'=없음), gosType 두께면 가공종류,
            ns 논슬립 줄수,
            // 특수가공
            spType 가공종류 메모, spD1/spD2/spL1/spL2 면접기(좌폭/우폭/상길이/하길이: 0|top|bot|both),
            spDiag/spDiagSide/spDiagShape/spDiagLenL/R/spDiagMmL/R   길이쪽 사선절단,
            spDiagW/spDiagWSide/spDiagWLenL/R/spDiagWMmL/R           폭쪽 사선절단,
            spParaMm/spParaDir   마름모(평행사변형, 방향 vL/vR/hU/hD),
            spVcutU/D/L/R        V컷팅,
            spDomeU/D/L/R(+mm, note)  도메(0|top 윗도메|bot 뒷도메) }
헤더    = 발주처(업체/담당/연락처), 수신처(업체/담당/연락처), 현장명, 메모(h_memo)
```

도면 규칙: **길이(L)=가로, 폭(W)=세로** (v147 확정). 변 이름은 길이(上)/길이(下)/폭(左)/폭(右).

## 3. 계산 규칙

| 항목 | 식 |
|---|---|
| 헤베(㎡) | 폭/1000 × 길이/1000 × 수량 |
| 무게 | ㎡ × T/1000 × 2700kg (하단바는 톤, 소수 4자리) |
| 두께면마감(고스라) m | (폭면수×폭 + 길이면수×길이) × 수량 — `GOS_MAP` 15조합 |
| 논슬립 m | 길이 × 줄수 × 수량 |
| 면접기 m | 변별 면수(상/하=1, 모두=2) × 절단 반영된 실제 변 길이 × 수량 |
| 사선절단 | 코너 개수 × 수량 (EA), 45° 고정, 남김 mm 반영 |
| 도메 m / V컷팅 m | 적용 변 길이 합 × 수량 |
| 소계 | 석종·T·상부마감 같은 행끼리 묶음 (`calcSubtotals`) |

## 4. 기능 목록 (현재 구현됨)

### 입력 화면
- 발주처/수신처/현장/메모 헤더, **구역 탭**(추가·삭제·더블클릭 이름변경, 구역별 발주일)
- 행 입력: 엑셀식 드래그 채우기, 엑셀 붙여넣기로 행 자동 추가, N행 한번에 추가, 마지막 행 Enter=새 행, No칸 드래그로 행 순서 변경
- 두께면 마감: 사각형 4변 클릭 토글 + 가공종류 입력, 드래그 복사
- 특수가공 편집 모달: 면접기 / 사선절단(길이쪽·폭쪽, 좌·우·동시, 사다리꼴·마름모, 축 전환 안내) / 도메 / V컷팅, 실척 도형 실시간 미리보기, 드래그 복사
- 구역별 석종 소계, 하단 합계바(행·총수량·총면적·무게·두께면마감·논슬립)
- 구역 상단 "모아보기: 입력순/석종별/부위별/두께별" 토글 (v266)
- 석종·상부마감·T 같은 묶음은 같은 색(10색 순환, v251~252)
- 부위 열 너비 드래그/더블클릭 자동맞춤

### 미리보기 / 인쇄
- 열 토글(부위·헤베·무게·논슬립·특수가공 소계), 세로/가로, 글자 크기 70~160%, 열 경계 드래그 너비 조절(인쇄 반영)
- 두께면 마감: "표 안에 그림" / "부록으로" 선택
- 특수가공 부록 페이지: 평면도(실척), 도메 단면도, 3D 아이소메트릭 입체도(v216~238)
- 규격 표기 "폭 × 길이" 정렬 규칙(v253~260)
- **발주할 석종 선택 칩** — 고른 석종만 발주서로 (v267, 최신)

### 내보내기
- 엑셀 저장 (`doExport`, SheetJS) — 불러오기로 왕복 복원 가능
- 이카운트 변환: 판매입력 / 발주서입력 / 견적서입력(메모 단가로 공급가액·부가세), 날짜 모드, 가공정보 위치(PDF식/적요 분리), TSV 클립보드 복사 & xlsx 저장

### 첨부 입력 (AI 파싱)
- 이미지/PDF/Excel/Word 업로드 → 엑셀·워드는 로컬 파싱(헤더 자동 매핑), 이미지·PDF는 Claude API(`claude-haiku-4-5`, stream) 호출
- 통석 견적서 "500H×600×1500" 패턴, 운송비 등 비석재 항목은 메모로, 특수가공 문구 파싱(`parseSpText`)

### 공유 자동 저장 (v268~v269, S03)
- 데이터: 비공개 저장소 `st_qt_data`의 `orders/<id>.json` (GitHub Contents API, 브라우저에서 직접 호출)
- 문서 형식: `{schema:1, app, id, title, client, recv, createdBy, createdAt, updatedBy, updatedAt, summary, state}` — `state`는 `snapshotState()` 그대로
- **자동 저장**: 입력 멈춤 4초(`AUTO_IDLE`) 뒤, 1인 최소 20초 간격(`AUTO_MIN_GAP`). 창 숨김·닫기 시 즉시. 미연결 새 문서는 현장명 입력 시 생성
- 저장 1회 = 커밋 1개(author = 설정한 이름) → 기록·과거 버전 열기/복원 = `GET /commits?path=` + `contents?ref=<커밋>`. 기록 화면은 같은 사람 15분 내 저장을 묶음
- **원격 반영**: 열린 문서는 20초(`POLL_MS`)마다 + 창 복귀 시 sha 확인. 수정 중이 아니면 최신본 적용(`applyStateKeepFocus`로 입력 칸·커서 유지)
- **자동 합치기**: 저장 시 sha 불일치(409) → `mergeStates(기준점, 내 화면, 서버 최신)` 3-way. 헤더·구역 속성·행 필드 단위, 행/구역은 id로 대응(추가·삭제 반영, 수정이 삭제보다 우선). 같은 칸 양쪽 수정 시 내 값 우선 → 상대 값은 커밋 기록에 남음. 최대 3회 재시도
- 기준점(`cloudBase`) = 마지막으로 서버와 맞춘 상태, localStorage `baehwa_cloud_base`에 보관(새로고침 후에도 합치기 가능)
- 행·구역 id: `nextRid()/nextSid()` 시각+난수 → 동시 행 추가 충돌 방지 (예전 저장분의 작은 id는 그대로 유지)
- '수정 중' 판단: 내용 지문(FNV 해시) 비교 — 탭 전환 등 화면 갱신은 수정으로 안 봄
- 과거 버전 보기 중에는 자동 저장 꺼짐, 배너의 '이 버전으로 복원'으로만 저장
- 설정(이름·저장소·토큰): localStorage `baehwa_cloud_cfg`, 열린 문서: `baehwa_cloud_doc`
- 코드: 파일 하단 `공유 저장 (v269)` 블록 — `cloudSave`, `cloudMergeAndSave`, `mergeStates`, `cloudCheckRemote`, `scheduleAuto`, `cloudOpen`, `cloudLoadHistory`
- 삭제 기능은 일부러 없음(기록 보존). 필요하면 GitHub에서 직접

### 모바일 (v268)
- 입력 화면용 `@media (max-width:600px)` 추가 — 기존 v122 규칙은 미리보기 iframe 문서 CSS 안에만 있어 입력 화면에 적용되지 않았음

### 브라우저 임시저장
- localStorage 자동저장(0.8초 debounce, 키 `baehwa_order_form_state`), 기동 시 복원, 🗑 전체 초기화
- localStorage 차단 환경(아티팩트 iframe 등) 감지 시 "자동저장 불가" 표시

## 5. 개발 원칙 (변경이력에서 확인된 사용자 결정)
- **하드코딩 시딩 금지** — 데이터는 사용자 엑셀/첨부가 유일 기준 (v178)
- 폭>길이 석재를 강제로 뒤집지 않음 (v204, v206)
- 정렬 버튼/정렬 색띠는 사용자 요청으로 제거됨 (v250) → 대신 "모아보기" 토글 (v266)
- v261~v265(모바일 카드·옮기기·석종별 분리 미리보기)는 **롤백됨** (v266)
- 변경이력 주석은 파일 맨 끝에 둘 것 (스크립트 차단 방지, v266)
- 용어: 윗도메/뒷도메, 두께면 마감(=고스라), 헤베(㎡)

## 6. 주요 함수 위치 (index.html)
- 데이터/계산: `mkRow`, `sqm`, `gosExt`, `weight`, `spEdgeLens`, `spExt`, `paraCalc`, `calcSubtotals`
- 렌더: `render`, `renderTabs`, `renderSecBody`, `renderRow`, `updateFooter`
- 특수가공 모달: `openSpModal`, `renderSpModal`, `spmDiagBlock`, `spmDomeBlock`, `spmVcutBlock`, `spTrapezoidSvg`
- 미리보기: `buildPreviewDoc`, `buildAppendix`, `renderPvStoneBar`, `printPreview`
- 내보내기: `doExport`, `openEcountModal`, `buildEcountRows`, `buildEcountTSV`
- 파싱: `handleParseFile`, `runParseXlsx`, `runParseDocx`, `runParseAPI`, `parseSpText`, `applyParsed`
- 저장: `snapshotState`, `saveNow`, `restoreState`, `clearAll`
- 변경이력: 파일 끝 HTML 주석 (v93 ~ v267)

## 7. 알려진 점 / 확인 필요
- AI 파싱의 `fetch('https://api.anthropic.com/v1/messages')`는 claude.ai 아티팩트 환경 의존 — 일반 웹 호스팅 시 API 키/프록시 필요
- 관련 참고자료(Drive): 「발주서 양식 시험적용 자동화」 시트, 「수입 석재 발주서」, 「타업체발주서양식(삼지석재).pdf」
