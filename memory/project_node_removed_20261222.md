---
name: project-node-removed-20261222
description: 12/21 오후 Node.js(v26.14.0) 폴더·설치 기록이 PC에서 사라져 node 기반 MCP 3개(gmail·figmaWrite·playwright) 연결 실패, 12/22 winget 재설치 완료(새 세션부터 연결)
metadata:
  type: project
---

12/22 확인: `C:\Program Files\nodejs` 없음, 설치 목록에도 없음. 마지막 기록은 12/21 13:26 MsiInstaller 'Node.js 26.14.0 reconfigured'. 누가 지웠는지 불명(보안 솔루션 삭제 가능성, Ziggle exe 때와 비슷).
영향: gmail(@gongrzhe/server-gmail-autoauth-mcp)·figmaWrite·playwright(npx) MCP 전부 CONNECTION_CLOSED.
임시 우회: 메일 초안·조회는 scripts/lunch_status_mail.py의 Gmail OAuth(gmail.modify)로 REST 직접 호출 가능(12/22 개발 검토 요청 초안을 임시보관함에 넣음).
복구: Node 재설치는 머신 범위라 관리자 승인 필요(12/01 winget 설치 때도 승인). 보안 삭제였다면 IT 문의 먼저. 관련 [[project-playwright-mcp]]

12/22 재설치: winget OpenJS.NodeJS.LTS 26.14.0 --scope machine 성공, gmail·figmaWrite 서버 수동 기동 확인. 또 사라지면 보안 삭제 가능성 높음 → IT 문의 권유.
