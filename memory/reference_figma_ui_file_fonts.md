---
name: reference-figma-ui-file-fonts
description: "디자인 UI 파일(99_COWAY-IoCare-UI) API 수정 시 글꼴 — Noto Sans CJK KR 불가, 수정 글자만 Noto Sans KR로 바꿔 편집 (2026-12-22)"
metadata:
  node_type: memory
  type: reference
  originSessionId: ca46bf10-5e11-4717-83e4-1b7f8f00caeb
  modified: 2026-12-22T02:03:17.566Z
---

디자인 UI 파일 W4otXL4eDpMf1Xex7lqWUV(99_COWAY-IoCare-UI) 글자는 대부분 `Noto Sans CJK KR`인데, use_figma(claude.ai Figma 커넥터)는 Figma 서버에서 실행돼 Google Fonts + 조직 공유 글꼴만 불러올 수 있다 → CJK KR 로드 불가, 로컬 PC 설치는 효과 없음.

- 사용자 승인 방식(12/22): 수정하는 텍스트만 `fontName`을 `Noto Sans KR`(같은 굵기: Medium/Regular)로 바꾼 뒤 characters 수정. 근본 해결은 Figma 관리자가 CJK KR을 조직 공유 글꼴로 업로드(OFL, Org 이상 요금제).
- Noto Sans KR 로드가 가끔 일시 실패(Regular/Medium/Bold FAIL) → 잠시 후 재시도하면 됨.
- Btn/Box 변형을 State=Disable로 바꾸면 라벨이 기본 '버튼명'으로 돌아감 → 라벨 텍스트를 다시 '동의'로 써야 함.
- 디자인 시스템: Checkbox 컴포넌트 key 2e04e8f8aef1b59035b7a103f68f3b9520bd3263(Size=20, State=None), Btn/Box set 43452:46222(State Default/Pressed/Disable).
- 첫 적용: 동의 팝업 6개(Jira IOCARERENEW2023-3608) → [[project-consent-checkbox-20261221]]
