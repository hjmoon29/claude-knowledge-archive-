---
name: feedback-schedule-sources
description: 제품 일정 취합(주간보고 등) 시 위키·메일뿐 아니라 네이버웍스 메신저 대화도 반드시 포함
metadata:
  type: feedback
---
일정 정보를 취합할 때는 위키·메일·Jira와 함께 **메신저(네이버웍스) 대화도 반드시 확인**한다 (2026-12-01, 주간보고 좌욕스파 비데 일정 업데이트 때 사용자 지시).

**Why:** 개발 담당자가 최신 일정(예: LPP 변경)을 메신저로만 알려 주는 경우가 많아, 위키만 보면 낡은 값이 들어감.
**How to apply:** Playwright 프로필(~/.playwright-works-profile) + bot-hub intimacy 모듈의 LIST/READ_ROOM으로 최근 대화방을 키워드 검색(스크립트 예: 세션 scratchpad msg/read_msg.py). 사적 대화는 제외 [[feedback_messenger_private]]. 출처(누가·언제)를 함께 적는다.
