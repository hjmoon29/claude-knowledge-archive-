---
name: reference_learn_cache_20261210
description: 2026-12-10 Figma 63개 파일·위키 23개 스페이스 19,709페이지 전체 학습본(로컬 캐시) 위치와 검색 방법
metadata:
  type: reference
---
2026-12-10 사용자 요청으로 Figma·위키 전체를 받아 로컬 학습본으로 저장. 질문이 오면 기억보다 이 학습본을 grep 해서 답하고, 오래됐으면 다시 받기.

**Figma** `C:\Users\20020911\Downloads\figma_learn_20261210\`
- `sections_overview.md` 63개 파일 × 페이지 × 최상위 섹션(이름·ID)
- `md/<파일명>__<fileKey>.md` 섹션별 하위 프레임 + 화면 글자 전체 (약 48만 개 텍스트)
- `raw/<fileKey>.json.gz` 원본 / `index.json` 파일별 수정일·페이지·텍스트 수
- 제외: [메이크 테스트]IoT App Screen(P4lX…, REST 미지원). 신규 파일은 토큰 projects:read 없어서 감지 불가
- 수집 스크립트: 세션 scratchpad의 fig_full.py (bot-hub spec_doc.figma, 파일당 GET /files/{key})

**위키** `C:\Users\20020911\Downloads\wiki_learn_20261210\`
- `md/<스페이스>__목차.md` 페이지 트리(제목·ID·수정일·수정자), `md/<스페이스>__본문.md` 전체 본문(페이지당 2만 자까지)
- `raw/<스페이스>.jsonl` id·title·path·parent·ver·when·by·text
- `recent_since_1204.md` 12/04 이후 수정 88건
- 23개 스페이스: COWAYIHS 7,439(2024-08 이후 수정 없음) · CWFE 1,516 · CWIOTSVSDEV 1,514 · CWIOTPLATFORM 1,408 · MOBILEAPPDEV 1,131 · COWAYOFFICALSITE 1,106 · CWIOTSVC 1,030 · COWAY 1,011 · CWAMERICA 721 · CWITSERVICEDEV 598 · CWITSVCPLAN 453 · CWITSVCDEV 445 · CWERPSALES 403 · COWAYCTI 343 · COWAYITCENTER 209 · itpjtguide 117 · CWITQA 94 · CWDEVOFFICE 50 · CWCOWAYONE 44 · CWIOTDEV 41 · CWIOTDSK 29 · CWPROJECTVT 4 · SIM 3
- 받는 방법: PAT Bearer, GET /rest/api/content?spaceKey=&type=page&limit=50&expand=body.storage,version,ancestors, 요청 사이 1.5초 (약 10분, 서버 오류 0건). 제목 없는 상위 페이지(권한 제한)가 있으니 a.get('title') 처리

관련: [[project_wiki_cwiotsvc_structure]] [[project_iocare_figma]] [[figma_screen_sections]]
