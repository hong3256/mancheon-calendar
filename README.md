# 만천초 행정실 업무 달력 (편람 19-1 + 홍뮤즈 대시보드 통합판)

`만천초 행정실 업무 달력` — 매월 학교 행정 업무를 달력으로 관리하는 단일 HTML 앱입니다.
2027 학교행정 업무편람 부록 **19-1 교육행정 연간 업무표**(편람 p.333~336) 101건과
홍뮤즈 일정표의 핵심 기능(시계·근무 진행률·다음 업무 카운트다운·퇴근 알림·주간 보기·자연어 빠른 추가)을 통합했습니다.
파일 2곳(`work/mancheon-calendar/index.html`, `mancheon-task-board/index.html`)은 항상 같은 내용입니다.

## 담는 것

- **매월 반복 업무 22건** (`hb_m_01`~`hb_m_22`): 편람 `매월` 항목. 하단 `🔁 매월 반복 업무` 카드에서 매월 확인·체크하고, 1일·4일·5일·8일·10일·7일/22일·12일/27일·3번째 수요일은 그 달의 실제 날짜로 달력 칸에도 표시됩니다. (3번째 수요일 = 사이버·보안진단의 날, 자동 계산)
- **1~12월 월별 업무 79건** (`hb_01_01`~`hb_12_07`): 편람의 월별·날짜·단위업무명·업무내용·비고를 그대로. `월말`은 그 달 마지막 날, `20~28일경`은 시작일에 표시하고 원문 날짜를 배지로 유지합니다.
- **기본·전년도 업무 186건** (`b*`, `k*`): 기존 앱의 문서등록대장 통합 업무 그대로.
- **직접 추가한 일정**: 이전에 직접 넣은 일정은 그대로 보존됩니다(기기 저장). 시간(`time`, 선택)을 넣을 수 있습니다.

## v2 — 오늘 & 퇴근 대시보드 (홍뮤즈 일정표 통합)

- **🕰️ 오늘 & 퇴근 대시보드** (접기/펼치기, 상태는 `mc_dash_open`에 저장 — 기본 펼침)
  - 실시간 디지털 시계(`#clockMain`) + 날짜·요일, 평일 퇴근 시각이 되면 시계가 `퇴근~~`으로 바뀝니다.
  - **홍뮤즈 캐릭터**(원본 `data:image/webp` 그대로 내장) + 말풍선(눌러서 오늘 업무·남은 근무시간 듣기, 추가/완료/알림 때 말풍선).
  - **근무 시간 진행률 바** (`workBar`/`workFill`/`workStatus`): 기본 **출근 08:40 → 퇴근 16:40**(홍뮤즈 일정표 원본 설정). `출근 08:40 → 퇴근 16:40 ✎` 버튼을 누르면 출퇴근 시각을 바꿔 저장할 수 있습니다(`mc_work_times`).
  - **다음 업무 카운트다운 카드** (`nextCard`): 오늘~다가오는 만천초 업무 달력의 미완료 업무 중 가장 가까운 업무를 자동으로 보여주고, 시간이 있는 업무는 실시간 카운트다운(시:분:초), 없는 업무는 D-Day/오늘/내일로 표시합니다.
  - **알림**: 평일 퇴근 시각(기본 16:40)에 퇴근 알림 모달 + 시간이 있는 업무는 그 시각에 “다 하셨어요?” 알림이 뜹니다. `🔔 알림 테스트` 버튼, `10분 뒤 다시`(스누즈) 지원.
  - **PC 종료 가이드 바** (`shutdownBar`): 평일 퇴근 5분 전(기본 16:35)부터 표시. `컴퓨터 종료` → 안내 2가지 + `shutdown /s /t 0` 명령 복사 버튼(`navigator.clipboard` 실패 시 `execCommand('copy')` fallback).
- **⚡ 한 줄로 일정 추가** (`nlInput`): `내일 14시 물품검수`, `1월 15일 10시 학운위 회의`, `다음주 월요일 오전 9시 회의` 같은 문장을 날짜·시간을 알아서 파싱해 직접 추가 일정(`mc_task_c_*`, `mc_custom_ids`)으로 넣습니다. 입력 중 미리보기(`→ 2027년 1월 15일 (금) 오전 10:00 · 학운위 회의`) 표시. 시간을 적으면 `time` 필드(`HH:MM`)에 저장됩니다.
- **📅 주간 보기** 탭: 이번 주 일~토 7일 업무를 한눈에 보고 체크·해제, 각 날짜의 `＋ 추가`로 바로 추가. 이전 주/다음 주/이번 주 이동, 날짜(12/31)를 누르면 달력의 그 날로 이동. 모바일에서는 세로 목록으로 펼쳐집니다.
- **📅 달력·수정 모달**: 선택한 날짜에 바로 추가할 때 `🕐 시간 (선택)` 입력, 수정 모달에도 `시간 (선택)` 추가. 기존 `mc_task_*` 저장값(시간 없음 포함)은 그대로 동작합니다.

## v3 — 구글 시트 실시간 동기화 + 작년 문서 표시 개선

### ☁ 구글 시트 동기화 (PC GitHub Pages ↔ 피클 미니앱 같은 시트)

- 백엔드: 비공개 시트 **만천초_업무달력_DB** (`1MjedscqJ0hXzJag5zVH46fP4_q01ngW2mwTv6Uvg9v0`) — `Tasks` 탭(15건) · `Meta` 탭(`mc_custom_ids` 11개)
- 서버: Apps Script `work/mancheon-calendar/gas/Code.gs` (v1.0.0) — 프로젝트 `만천초 업무달력 동기화`로 배포됨 (배포 ID `AKfycbxl9nqr_psqcYCrF1tfXRtjp1g_BC2HWRADvtF1LtlzdXmJ5bRwvRlki0BZvR4odYNM`)
- 웹 앱 URL은 `tools/app_template.html` 의 `GAS_API_URL` 상수에 들어 있고, 빌드한 `index.html` 도 그대로 씁니다. (배포 방법·API·curl 확인은 `gas/README.md`)
- 앱 상단 배지: `☁ 동기화됨` / `⏳ 동기화 중…` / `⚠ 오프라인(로컬 저장)` / `☁ 동기화 설정` — 배지를 누르면 **동기화 설정** 모달(URL 보기·변경, `🔄 지금 동기화`, `⬆ 로컬 항목 전부 올리기`, `로컬만 쓰기`)
- 동작: `localStorage` 로 화면을 먼저 그린 뒤 백그라운드로 `GET ?action=load` → 최신 `updatedAt` 우선으로 병합 → 로컬이 더 최신/로컬에만 있는 항목은 `POST upsert`(1건)/`upsertBatch`(여러 건, `text/plain` — preflight 없음)로 올림 → 실패하면 `mc_sync_queue` 에 남겨 30초마다·`online` 때 재시도. 서버가 더 최신이라 건너뛴(`skipped`) 항목은 서버 값을 채택.
- 127.0.0.1·localhost(로컬 테스트 서버)에서는 빌드에 넣은 URL 로 자동 동기화하지 않습니다. 설정 모달에서 URL 을 넣은 경우(`mc_sync_url`)에만 동기화.
- 새로 쓰는 localStorage 키: `mc_sync_url`, `mc_sync_off`, `mc_sync_ts`, `mc_sync_queue`, `mc_sync_last` — 기존 `mc_task_*`·`mc_custom_ids`·`mc_work_times`·`mc_dash_open`·`mc_quit_state` 는 그대로 호환.
- 개인 일정은 시트에만 있고 `index.html` 에는 한 건도 없습니다(빌드 후 grep 0건 확인).

### 📄 작년 문서(문서등록대장 166건) 표시 개선

- 상단 출처 칩에 **`📄 작년 문서 (166)`** 추가 (`filter.source === 'lastyear'`)
- 목록·검색 탭에서 작년 문서 칩을 켜면 **2027년 작년문서 166건 전체**를 날짜순으로 표시 (달력이 2026년이어도). 검색어를 넣으면 그 해 전체에서 검색.
- 달력 칸 `.dot.lastyear` 주황(`#ea580c`, `.mini-pill.lastyear`·`.tag-lastyear` 와 통일) + 달력 아래 한 줄 **범례**(기본·전년도 / 편람 19-1 / 📄 작년문서 / 직접 추가 / ⭐ 중요 / ↻ 매월 n)
- 2026년 12월처럼 작년문서가 없는 달: `#lastYearHint` 안내 + **`2027년 1월 보기`** · **`📄 작년문서만 보기`** 바로가기 버튼
- 달력·주간·목록 배지 **`📄 작년문서`** (주간 보기 항목 메타에도 표시), CSV 출처 열에도 `작년문서`
- 목록(작년문서 전체)에서 체크해도 제목이 지워지지 않도록 `currentTask()` 가 작년문서 연도(2027)도 찾도록 수정

## 구분 색 · 필터

- 달력 칸: 파랑=기본·전년도, 초록=편람 19-1, 주황=📄 작년문서, 보라=직접 추가, 노란 별=중요, `↻ 매월 n`= 그 날짜에 걸리는 매월 업무 수
- `필터` → 출처(`전체`/`편람 19-1`/`📄 작년 문서 (166)`/`기본·전년도`/`직접 추가`)·구분·상태로 걸러 보기
- `📋 목록·검색` 탭: 월별 목록, 검색어 입력 시 1년 전체에서 검색
- 체크·중요·수정·삭제는 매월 반복 포함 전체 항목에 가능하고, 지운 항목은 `💾 백업`에서 되돌릴 수 있습니다.

## 저장 위치

체크·추가·수정은 브라우저 저장소(`mc_task_*`, `mc_custom_ids` — 기존 앱과 동일한 키)에 저장되고,
`GAS_API_URL` 이 있으면 같은 내용이 비공개 Google Sheet(**만천초_업무달력_DB**)로도 자동 동기화됩니다(위 v3 절).
v2 설정 키: `mc_work_times`(출퇴근 시각), `mc_dash_open`(대시보드 펼침), `mc_quit_state`(퇴근 알림/스누즈 날짜별 상태).
`💾 백업`의 JSON 내보내기/불러오기는 그대로 있습니다.

## 배포 (GitHub Pages)

1. 새 공개 저장소(예: `hong3256/mancheon-calendar`)를 만들고 이 폴더의 `index.html`을 올립니다.
2. 저장소 Settings → Pages → Branch `main` / `(root)` → Save.
3. `https://hong3256.github.io/mancheon-calendar/` 로 접속.
   (`manifest.json`·`config.js`·아이콘은 별도 동기화 버전용 파일이라 없어도 앱 동작에는 영향이 없습니다.)

외부 CDN·네트워크 의존성 0개 — 오프라인에서도 동작합니다. (홍뮤즈 이미지도 `data:` URI로 파일 안에 내장)

## 재생성

```
python3 work/mancheon-calendar/tools/build_handbook_data.py   # 편람 19-1 표 추출
python3 work/mancheon-calendar/tools/build_app.py             # index.html 생성(2곳 동일 반영, muse_image.txt 내장)
LD_LIBRARY_PATH=/workspace/tmp/chlibs python3 work/mancheon-calendar/tools/test_app.py       # Playwright v1 (60항목)
LD_LIBRARY_PATH=/workspace/tmp/chlibs python3 work/mancheon-calendar/tools/test_app_v2.py    # Playwright v2 (134항목)
LD_LIBRARY_PATH=/workspace/tmp/chlibs python3 work/mancheon-calendar/tools/test_app_v3.py    # Playwright v3 (127항목 — 작년문서·동기화 모킹)
LD_LIBRARY_PATH=/workspace/tmp/chlibs python3 work/mancheon-calendar/tools/test_app_live.py  # 실제 배포된 /exec 로 라이브 동기화 (12항목, 시트 상태 변경 → 원복)
```

- `tools/app_template.html`: 앱 본문 템플릿(자리표시자 `__HANDBOOK_DATA__`, `__BASE_TASKS__`, `__MUSE_IMG__`)
- `tools/muse_image.txt`: 홍뮤즈 캐릭터 이미지(data URI, 원본 홍뮤즈 일정표의 1장 그대로)
- 개인·가족 일정(원본 `GOOGLE_EVENTS` 57건)과 외부 CDN 링크는 넣지 않았습니다.

출처: 강원특별자치도교육청 「2027 학교행정 업무편람」 부록 19-1 교육행정 연간 업무표 (p.333~336)
