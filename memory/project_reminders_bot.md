---
name: project-reminders-bot
description: "업무봇 '알림 예약' 봇(bots/reminders) — 예정 알림 보기·추가·삭제, 대화창 알림 요청도 여기로 (2026-12-17)"
metadata:
  node_type: memory
  type: project
  originSessionId: bdd28fef-4260-4463-88ac-d108dd6f77f4
  modified: 2026-12-16T23:25:26.189Z
---

2026-12-17 사용자 요청으로 IoT업무봇 '내 업무' 그룹에 🔔 알림 예약 봇 추가 ([[project-work-bot]]).

- 데이터 `bot-hub/runs/reminders/reminders.json`, 보낸 기록 `sent.jsonl`, 발송은 작업 스케줄러 `IoTWorkBot_Reminders`(5분마다 `reminders.py tick`), 메일(gmail.json) + 메신저(works_send.send_self)
- 화면: 예약 알림(지금 보내기·삭제) / 정기 자동 알림(WorkBotDocSync·WorkBotTeamLeave 켜기·끄기, Startup·회의록은 표시만) / 예전 Claude_Remind_* 작업 목록·삭제 / 보낸 기록
- 반복: 한 번·매일·평일·매주 같은 요일

**Why:** 12/15에 대화창에서 만든 1회성 예약 작업(Claude_Remind_Hyewon_20261216)이 메일을 보냈는데, 언제 무엇이 갈지 사용자가 볼 수 없었음.
**How to apply:** 대화창에서 "~시에 알려줘" 류 요청이 오면 Claude_Remind_* 작업·별도 스크립트를 만들지 말고 `reminders.add({...})`(bots/reminders/reminders.py)로 넣어 업무봇 화면에 보이게 할 것. 새로 정기 알림을 보내는 봇을 만들면 reminders.py의 AUTO/EVENT 목록에도 추가.
