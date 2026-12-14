---
name: feedback-output-word
description: 문서형 결과물(초안·정리본)은 md가 아니라 워드(docx)로 만들어 Downloads에 저장
metadata:
  node_type: memory
  type: feedback
  originSessionId: afc061ba-45d2-462c-99cd-3a6b87df6851
  modified: 2026-12-14T00:48:59.773Z
---

초안·정리 문서 등 사용자가 읽을 결과물은 처음부터 워드(.docx)로 만든다. md 파일은 쓰지 않는다.

**Why:** 2026-12-14 md로 만든 답변 초안을 사용자가 열 방법을 몰랐음 (PC에 md 뷰어·VS Code·pandoc 없음, 메모장은 표가 깨져 보임).
**How to apply:** python-docx(설치됨)로 생성하고 맑은 고딕, 표는 Table Grid, 【확인 필요】는 빨간 굵은 글씨. 저장 위치는 [[feedback_save_to_downloads]]. 만든 뒤 바로 열어 주면 좋음.
