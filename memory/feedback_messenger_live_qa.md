---
name: feedback-messenger-live-qa
description: "개발팀 메신저 문의 시 방을 실시간 감시하며 새 질문마다 답변 초안 생성, 끝나면 그날 논의를 쉬운 표로 정리 (2026-12-17 요청)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 3dbb5dde-811a-4e9a-996c-0f8bf7505ac5
  modified: 2026-12-17T06:46:58.257Z
---

사용자가 "메신저 방 실시간 확인해줘"라고 하면: 방을 실시간 감시 → 새 메시지마다 무엇을 묻는지 짧게 + 붙여 넣을 답변 초안(기획 문서 근거) → 사용자가 보낸 답은 '확인' 한 줄 → 논의가 끝나면 **핵심 내용을 아주 쉬운 표(질문 | 결론)**로 정리하고, 원하면 docx로 저장.

**Why:** 좌욕스파 비데 개발 문의(IoT플랫폼·서비스·앱개발팀)가 메신저로 계속 와서, 읽고 답하는 데 시간이 많이 듦. 그날 논의를 나중에 다시 기억하려고 표 정리를 원함.

**How to apply:**
- 1순위: 업무봇 '메신저 문의 대응' 봇(bots/msg-watch, 12/17 추가) — [지켜보기 시작]에 방 이름 → 화면에 새 메시지·뜻 풀이·답변 초안, [이대로 보내기](확인 창 후 그 방에 전송)·복사·다시 만들기, [오늘 논의 정리]로 표·워드(Downloads\<방>_메신저논의정리_yymmdd.docx)+Q&A 기록 파일에 자동 추가. 방별 기준 문서·Q&A 파일은 runs/msg-watch/config.json(좌욕스파 비데 기본값 내장)
- 대화창에서 할 때: `cd ~/Downloads/bot-hub/bots/intimacy; python -I ~/scripts/messenger_watch/watch_room.py "<방 이름>" 240 > <scratchpad>/watch.log 2>&1` (run_in_background) + Monitor `tail -n 0 -f log | grep --line-buffered -E "NEW|Traceback|Error"`, 30분마다 다시 걸기. 봇 감시와 동시에 못 씀(같은 메신저 프로필)
- 지켜보는 동안 수시 갱신·메일·메신저 확인의 메신저 받기는 실패(프로필 잠금)
- 답변 전 이미 답한 내용 확인([[project-spa-bidet-dev-qa]])해서 말이 바뀌지 않게, 사용자가 보낸 답과 시트가 다르면 짚기
- 추정은 추정이라고 밝히기, 사적 대화 제외([[feedback_messenger_private]])
- (2026-12-24) 질의응답 방은 **'좌욕스파 비데'(4명: 서진봉·황혜련·홍민재님)**, '좌욕스파비데 PJT'(18명)와 혼동 주의. 메신저 목록은 최근 방 21개만 나와서 오래된 방은 메신저 검색으로 열어야 함 → watch_room.py에 검색 추가(백업 .bak_20261224). 업무봇 msg-watch/watcher.py는 아직 목록만 찾음
