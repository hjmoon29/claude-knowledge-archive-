---
name: project_photocull_app
description: "사진정리(PhotoCull) 아이폰 앱 — 사용자 기준으로 사진첩 자동 정리, Downloads\\PhotoCull, 미빌드"
metadata:
  node_type: memory
  type: project
  originSessionId: 710447bc-d06a-40d2-9ead-0afd41b20964
  modified: 2026-12-09T07:26:17.952Z
---

2026-12-09 시작한 개인용 아이폰 앱. 사진첩 사진을 휴대폰 안(Vision)에서 판단해 사용자가 말로 정한 기준("뒷모습은 남겨", "눈 감은 얼굴은 삭제")으로 남김/삭제.

사용자 결정(12/09): 휴대폰 사진첩 대상, 아이폰, 판단은 기기 안에서만(사진 외부 전송 X), 판정 즉시 삭제.

- 위치: `C:\Users\20020911\Downloads\PhotoCull` (SwiftUI, iOS 16+, XcodeGen project.yml, README)
- 기준은 위에서부터 첫 일치 규칙 적용, 없으면 남김. 즐겨찾기 보호 기본 켬. 엄격함 3단계.
- 아이폰 제약: 삭제 시 시스템 확인 창 1회 필수, '최근 삭제된 항목' 30일.

**Why:** Windows PC라 빌드·실기기 시험 불가 — Mac+Xcode 필요.
**How to apply:** 후속 요청 시 이 폴더 코드를 수정. 빌드 오류가 오면 사용자가 Mac에서 받은 메시지 기준으로 고침. 판정 기준값은 Rules.swift Strictness.
