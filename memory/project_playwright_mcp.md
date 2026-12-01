---
name: playwright-mcp-setup
description: Playwright MCP 설치 완료(2026-12-01) — Node.js v26.14.0 winget 설치, user 범위 등록, 새 세션부터 사용
metadata:
  type: project
---

2026-12-01 설치: Node.js LTS v26.14.0(winget, 머신 범위·관리자 승인) → `claude mcp add playwright --scope user -- npx -y @playwright/mcp@latest` (패키지 0.0.86, Connected 확인).
- 계기: 오가현님 `/공지사항`(IMS 공지·점검 자동 등록)이 Playwright MCP 필수 — [[reference_iot_ims]]
- 브라우저는 기본 Chrome 채널 사용(Chrome·Edge 둘 다 설치됨). 문제 시 args에 `--browser msedge`
- 설치 전 Bash(Git Bash) PATH에는 node가 없었음 → 새 셸/재시작 후 반영
- IMS에 쓸 때는 [[feedback-ims-caution]] 준수(사용자 재허락 전 IMS 접근 금지)
