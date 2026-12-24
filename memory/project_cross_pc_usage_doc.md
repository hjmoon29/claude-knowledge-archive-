---
name: Claude 멀티 PC 사용량 공유 저장소 Doc
description: Mac·Windows 등 여러 PC의 Claude Code 일일 사용량을 하나의 Claude Doc에 모아 교차 집계하는 시스템 (2026-10-08)
type: project
originSessionId: 8ce9232a-cdfb-4b01-be53-d8aee2ebf4cb
modified: 2026-12-17T23:19:07.784Z
---
# 설계

여러 PC에서 같은 Claude 계정을 쓸 때 PC별로 분산된 사용량을 하나로 모아 보기 위한 공유 저장소.

## 핵심 자원
- **공유 저장소 Doc**: https://claude.ai/code/artifact/12cf0fc0-a090-4f98-84e3-90fa39cc8797 ("Claude 일일 사용량 공유 저장소")
- **집계 스크립트**: 각 PC의 `claude_daily.py` (Windows: `C:\Users\20020911\scripts\claude_daily.py`, Mac: `~/Downloads/claude-daily-summary/claude_daily.py`)
- **Doc 내부 섹션**: `저장소 (usage)` 테이블 / `tools/claude_daily.py` / `tools/README.md` / `운영 메모`

## 데이터 네이밍
`<pc>__<YYYY-MM-DD>` 형식 (예: `win__2026-10-08`, `mac__2026-10-08`). PC 라벨은 OS로 자동 추론 (`Darwin→mac`, `Windows→win`), `CLAUDE_PC_LABEL` env로 덮어쓰기 가능.

## 운영 흐름
1. 각 PC 23:58 KST — `claude_daily.py` 실행 → `last_run.log`에 JSON + 복붙용 markdown 1행 생성
2. 다음 Claude 세션에서 사용자가 "오늘 1행 공유 저장소에 추가" 요청 → Claude가 docs 툴로 Doc 저장소 테이블에 append
3. 완전 자동 push는 불가 (Claude Docs는 Claude 세션 안에서만 수정 가능, 외부 REST 없음)

## 제약·주의
- Claude Docs에 사용량 수치 쓸 때 permission hook이 "data exfiltration"으로 처음 블록함. 사용자가 승인해야 통과 (2026-10-08 승인 완료).
- 비용 수치는 Opus 요율 상한 기준이라 실제 Sonnet/Haiku 혼용 시 1/3~1/5 수준.

**Why**: 여러 PC를 번갈아 쓰며 일하는데 로컬 `daily_summary.py`는 그 PC 세션만 봐서 전체 사용량이 안 잡힘. 사내 공유 폴더(A안)·NAS가 Mac에서 접근 불편해 Claude Doc으로 선회.
**How to apply**: 사용자가 "다른 PC 사용량까지 포함" 요청하면 이 Doc 링크 공유 + 저장소 테이블에 PC별 행 append. 새 PC 추가 시 Doc 안 `tools/README.md` 가이드대로 세팅 요청.

## 2026-10-12 갱신: 공유 DB 방식으로 전환
- 화면 https://claude.ai/artifact/3KiDAHTUN4KELhGbWQwtia 의 db 컬렉션 `usage`(문서 `<pc>__YYYY-MM-DD`), `account`(`acct__<pc>__날짜`)
- 절차는 아티팩트 파일 `tools/README.md`. 이 PC 이름은 **windows**, 작업폴더 `~/Downloads/claude-daily-summary/` (summaries.json에 세션 요약)
- "데일리써머리 업데이트" = export --machine windows → ArtifactData batch set (기존 문서는 if_version)
- 이 PC엔 `~/.claude/usage-snapshots.jsonl` 없음 → account 업로드 없음 (statusline은 rate-limits-cache.json만 저장)
- 메일 설정: ~/.config/claude-daily/gmail.json (daily_summary.py 자격 재사용, 2026-10-12). 전체 메일: DB usage+account를 out_dir로 받고 send all --from <dir>
- 17:10 자동 합산 메일 (2026-10-12): 작업 스케줄러 `ClaudeAllPCsSummary` → scripts/daily_all_pcs.ps1 → Downloads/claude-daily-summary/send_all_pcs.py (이 PC 새 export + `db_cache/` 사본 합산 → send 오늘)
- 헤드리스 `claude -p`에는 ArtifactData 없음(테스트 확인) → db_cache는 대화 세션에서 "데일리써머리 업데이트" 시 ArtifactData list(out_dir=db_cache)로 갱신해야 함
- 기존 `ClaudeDailySummary`(이 PC 전용 메일)도 17:10에 그대로 돌아감
- Mac 자동 반영 (2026-10-12): 통로 = Google Drive `G:/내 드라이브/claude-daily/{mac,mac-account,windows}`. Mac은 `mac_setup.sh`(같은 폴더) 1회 실행 → launchd 17:00 export+복사. send_all_pcs.py는 Drive·db_cache 중 generated 최신 파일 사용. Mac 설치 실행 여부 미확인

## 2026-10-14: 토큰 합계 기준 = 입력+출력+캐시 쓰기+캐시 읽기 전부 포함 (최종)
- 오전에 잠시 "캐시 읽기 제외(basis: no_cache_read)"로 바꿨다가, 사용자가 Mac에서 전부 포함으로 되돌림 → Windows도 동일 적용
- Windows claude_daily.py = 화면 tools/claude_daily.py(Mac 버전)와 동일. load_docs의 normalize()가 no_cache_read 문서를 전부 포함 기준으로 환산
- Windows usage 10/14까지 DB 재업로드 완료. 화면도 Mac이 이미 원래 기준으로 재게시함

## 2026-10-16: 화면에 'PC별 비교' 섹션 추가 (v12)
- 기간(최근30일/이번달/전체)별 PC 합계 타일 + 날짜×PC 표(전체 숫자) + 비중 막대, PC별 마지막 업데이트 시각(24h 초과 시 빨간 '갱신 필요')
- 확인: Drive `mac/` 폴더는 비어 있음(10/14 17:00에 mac-account만 복사됨) → Mac launchd의 usage 복사가 안 되는 상태, Mac 쪽 점검 필요

## 2026-10-22: Drive 자동 업로드 10:00·16:30
- Windows: 작업 스케줄러 `ClaudeDriveUpload` → scripts/upload_daily_drive.ps1 (export → G:/내 드라이브/claude-daily/windows, 로그 scripts/logs/drive_upload.log, PS 5.1용 UTF-8 BOM 필수)
- Mac: Drive의 mac_setup.sh를 10:00·16:30 launchd로 수정 — Mac에서 `bash mac_setup.sh` 1회 재실행해야 적용 (이전 17:00 예약을 덮어씀)
- 업무 봇 기간 리포트(report)는 Drive 폴더·db_cache 중 최신을 읽음
- 합산 메일 주간 전환 (2026-10-27, 사용자 요청): `send <날짜>` 단일일 모드가 이제 **주간 한도 구간(계정 전체 d7r 기준, 초기화시각-7일 ~ 지금) 모든 PC 합산 토큰**으로 발송. 제목 `[클로드 데일리 써머리] 주간 MM/DD~MM/DD · 한도 N% · 총 N 토큰`. 첫날은 초기화 시각 이후 시간대만(trim_day). Windows는 usage-snapshots.jsonl 대신 `~/.claude/rate-limits-cache.json`을 export_account에 누적. 백업: claude_daily.py.bak_20261027. PC 꺼져 있으면 17:10분이 다음날 아침 실행됨(StartWhenAvailable).

## 2026-11-09: 새 노트북에서 작업폴더 누락 → 복원
- 새 PC 복원 시 `Downloads\claude-daily-summary`가 빠져 11/05 16:30부터 ClaudeDriveUpload 실패(claude_daily.py 못 찾음). 이사 키트 claude-backup-20261105-0940.zip에서 폴더 복원 → 정상화
- 구 PC의 짧은 세션 3개(10/29 fdc026b7, 10/30 40ca8bce, 11/02 59244316)는 새 PC에 기록이 없어 재export하면 값이 조금 줄어듦 → 해당 날짜는 DB 값 유지(덮어쓰지 말 것). Drive 사본도 DB 값으로 되돌림
- 11/05·11/09 usage·account DB 업로드 완료, db_cache 갱신
- 11/10 08:00: 11/09(전일 최종)·11/10 usage·account 업로드, db_cache 갱신 (11/05 이전은 DB 값 유지 원칙대로 미변경)
- 11/11 08:00: 11/10(전일 최종)·11/11 usage·account 업로드, db_cache 갱신, 11/10 세션 요약 3건 summaries.json 추가
- 11/12 08:05: 11/11(전일 최종, 81,457,888 토큰)·11/12 usage·account 업로드, db_cache 갱신, 11/11 세션 요약 2건 summaries.json 추가
- 11/13 08:55: 11/12(전일 최종, 48,798,173 토큰)·11/13 usage·account 업로드, db_cache 갱신
- 11/16 08:15: 11/13(전일 최종, 16,102,387 토큰)·11/16 usage·account 업로드, db_cache 갱신, 11/13 세션 요약 2건 summaries.json 추가
- 11/19 08:05: 11/16(최종 보정 362,436→25,241,054)·11/17(461,274)·11/18(28,832,177)·11/19 usage·account 업로드(11/17·18은 누락돼 있었음), db_cache 갱신
- 11/20 08:12: 11/19(전일 최종, 32,736,258 토큰)·11/20 usage·account 업로드, db_cache·Drive 갱신
- 11/24 08:20: 11/23(전일 최종, 96,852,949 토큰)·11/24 usage·account 업로드(11/19·20은 DB와 동일해 유지), db_cache·Drive 갱신, 11/16~11/24 세션 요약 13건 summaries.json 추가
- 11/25 08:10: 11/24(전일 최종, 94,658,858 토큰)·11/25 usage·account 업로드, db_cache·Drive 갱신
- 11/26 08:15: 11/25(전일 최종, 140,144,111 토큰)·11/26 usage·account 업로드, db_cache·Drive 갱신
- 11/30 08:20: 11/26(전일 최종 보정 148,457→73,418,091)·11/27(30,384,258)·11/30 usage·account 업로드 (11/28·29는 사용 없음), db_cache·Drive 갱신
- 12/01 08:15: 11/30(전일 최종, 79,033,400 토큰)·12/01 usage·account 업로드, db_cache·Drive 갱신
- 12/01 16:22: 12/01 usage·account 재업로드(67,057,054 토큰, DB v2[10:00 값]→v3), Drive·db_cache 갱신 (12/01 Mac 문서도 있음)
- 12/02 08:10: 12/01(전일 최종, 72,015,577 토큰, v3→v4)·12/02 usage·account 업로드, db_cache·Drive 갱신
- 12/03 08:20: 12/02(전일 최종, 26,117,285→29,429,605 토큰, v2→v3)·12/03 usage·account 업로드(12/02 account는 DB와 동일해 유지), db_cache·Drive 갱신
- 12/04 08:15: 12/03은 DB에 이미 최종값(25,860,013 토큰, 16:30 export, v2)으로 올라가 있어 유지, 12/04 usage·account 신규 업로드(v1), db_cache·Drive 갱신
- 12/07 08:10: 12/04(전일 최종, 416,931→30,617,239 토큰, v1→v2)·12/07 usage·account 업로드 (12/05·06은 사용 없음), db_cache·Drive 갱신
- 12/08 08:10: 12/07(전일 최종, 409,315→40,099,205 토큰, v1→v2)·12/08 usage·account 업로드, db_cache·Drive 갱신
- 12/09 08:15: 12/08(전일 최종, 429,715→52,885,090 토큰, v1→v2)·12/09 usage·account 업로드, db_cache·Drive 갱신 (artifact 도구 slug는 UUID 12cf0fc0-… 또는 URL로 지정)
- 12/10 08:05: 12/09(전일 최종, 346,390→167,166,072 토큰, v1→v2)·12/10 usage·account 업로드, db_cache·Drive 갱신 (db_cache에 Mac 12/09 문서도 추가). 도구: db_query(where date>=)로 버전 확인 → db_write set(ifVersion)
- 12/14 08:30: 12/10(전일 최종, 449,794→29,519,323 토큰, v1→v2)·12/14 usage·account 업로드 (12/11~13은 사용 없음), db_cache·Drive 갱신
- 12/15 08:10: 12/14(전일 최종, 630,825→64,698,767 토큰, v1→v2)·12/15 usage·account 업로드, db_cache·Drive 갱신
- 12/16 08:05: 12/15(전일 최종, 58,284,652→135,065,726 토큰, v2→v3)·12/16 usage·account 업로드. 주의: Mac 세션이 Drive의 Windows 16:30 파일을 먼저 DB에 올려 버전이 바뀌어 있었음(409) → 재조회 후 ifVersion 갱신. db_cache에 Mac 12/15·16 DB 최종값 반영
- 12/17 08:10: 12/16(전일 최종, 206,546→137,626,288 토큰, v1→v2)·12/17 usage·account 업로드(acct 12/16도 16:30 스냅샷 4건으로 v2), db_cache·Drive 갱신
- 12/18 08:15: 12/17(전일 최종, 266,075→92,377,002 토큰, v1→v2)·12/18 usage·account 업로드, db_cache(Mac 12/17·18 포함)·Drive 갱신. db_cache 구조는 `usage/`·`account/` 두 폴더(PC별 폴더 아님)
- 12/18 08:20: 요약 없던 세션 57건(11/24~12/18) summaries.json 추가(백업 .bak_20261218), 개인 질문 세션은 '개인 질문(주제)'로만 표기. DB는 12/17(v3)·12/18(v2)만 제목 반영, 11/24~12/16 DB 문서 제목은 아직 '(요약 전)'
- 12/21 08:10: 12/18(전일 최종, 1,693,093→12,584,517 토큰, v2→v3)·12/21 usage·account 업로드(acct 12/18 스냅샷 4건 v2, 12/19·20은 사용 없음), db_cache(Mac 12/18·21 포함)·Drive 갱신. 요약 전 세션 3건(12/18 f076f114, 12/21 329d85a8·48140eb1) 남음
- 12/22 10:50: 12/21(전일 최종, 750,061→84,059,410 토큰, v1→v2)·12/22(10:47 기준 11,746,717, v1) usage·account 업로드(12/18은 DB와 동일해 유지), db_cache(Mac 12/21·22 포함)·Drive 갱신. 요약 전 세션 10여 건(12/18~12/22) 남음. 도구: db_write_files로 export 파일 그대로 올리면 됨
- 12/23 08:05: 12/22(전일 최종, 11,746,717→55,228,897 토큰, v1→v2)·12/23 usage·account 업로드(12/21은 DB와 동일해 유지), db_cache(Mac 12/21~23 포함)·Drive 갱신. 요약 전 세션 13건(12/18~12/23) 남음. 주의: `claude_daily.py export --help`도 실제 export로 실행됨
- 12/24 08:10: 12/23(전일 최종, 189,514→32,625,857 토큰, v1→v2)·12/24 usage·account 업로드, db_cache(Mac 12/22·23 포함) 갱신. **주의: 이 PC의 큰 세션 기록 파일(12/21 440b72fe·b45f0e4e, 12/22 ca46bf10·b920b88d 등)이 사라져 재export 값이 줄어듦(12/21 84M→18M, 12/22 55M→14M), 원인은 삭제가 아니라 Privacy-i의 .pia 변환([[reference-privacy-i-pia]], 매주 수요일 11시대) → 업로드 전 DB와 비교해 줄어든 날짜는 DB 값 유지.** Drive 사본은 복원했고, upload_daily_drive.ps1이 합계가 줄어든 날짜는 덮어쓰지 않도록 수정함(백업 .bak_20261224, 로그에 '기존 값 유지')
- 12/24 집계 보완: claude_daily.py가 응답별 토큰 숫자를 `usage_ledger.json`에 보관(대화 내용 없음)해 세션이 .pia로 바뀌어도 값이 줄지 않음. 보관함 이전 날짜는 db_cache 합계를 하한으로 사용(keep_cached) → **DB에 올린 뒤 db_cache 갱신 필수**. 백업 claude_daily.py.bak_20261224. bot-hub 동봉 사본·Mac에는 미적용. 남은 틈: 수요일 10:00 집계 후~11시대 검사 사이 사용분
