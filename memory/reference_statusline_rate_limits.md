---
name: statusline-rate-limits
description: Claude Code statusline stdin에 공식 rate_limits(5h/7d 사용률·리셋 epoch) 포함 — 토큰 표시는 이 값 기준
metadata:
  node_type: memory
  type: reference
  originSessionId: 6411b491-6e7f-4b64-a69b-e2296efca53c
  modified: 2026-11-23T01:42:44.931Z
---

Claude Code가 statusline 스크립트 stdin JSON에 `rate_limits.five_hour/seven_day.{used_percentage, resets_at}`를 넘겨줌 (계정 전체·전 PC 합산, 2026-10-08 확인).
- `scripts/statusline.py`: 이 값 우선 사용, `~/.claude/rate-limits-cache.json`에 캐시 저장
- `scripts/session_token_usage.py`(SessionStart): 그 캐시를 읽어 5h/주간 표시 (없으면 로컬 jsonl 추정)
- 로컬 jsonl 추정은 다른 PC(Mac) 사용량이 빠져 크게 틀림 (주간 45% vs 실제 84%, 리셋 18:00 vs 실제 18:40)
- 사용자 선호: 오늘 누적 대신 5h(맨 앞·강조·리셋시각) + 주간 표시
- (2026-11-23 추가 요청) **주간 % 바로 앞에 '오늘(이 PC)' 토큰 전체 숫자** 표시 — `scripts/today_tokens.py`(projects/**/*.jsonl, KST 0시~, message.id+requestId 중복 제거)를 statusline·SessionStart 둘 다 사용. 백업 *.bak_20261123
- 테스트 시 가짜 rate_limits를 stdin으로 넣으면 rate-limits-cache.json이 오염됨 → 테스트 후 캐시 삭제
- (2026-12-01) statusline.py 반응형: 창 너비(CONOUT$, COLUMNS 우선)에 맞춰 1줄→2~3줄 줄바꿈 후 단계적 축약(막대·요일·'(이 PC)'·폴더명 순), 토큰 숫자는 전체 표기 유지. 백업 statusline.py.bak_20261201. 같은 날 mcp-health-hook.ps1에 UTF-8 출력 추가(한글·이모지 깨짐 수정, 백업 .bak_20261201)
- (2026-12-01) 맨 앞에 **현재 세션 항목** 추가: ▶ 지금 작업(마지막 도구 description, 대기 시 ✓ 대기) · ⌛ 이번 요청 경과(대기 시 cost.total_duration_ms 세션 시간) · 세션 토큰 전체 숫자. `scripts/session_status.py`(transcript_path 증분 읽기, 캐시 ~/.claude/statusline-session-cache.json). 백업 statusline.py.bak_20261201_session
