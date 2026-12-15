---
name: feedback-openpyxl-richtext
description: 남의 엑셀(부분 서식 있는 xlsx) 수정은 openpyxl 말고 Excel COM(PowerShell)으로 — openpyxl rich_text=True 저장본은 Excel에서 안 열리고, 기본 로드는 부분 서식을 지움
metadata:
  type: feedback
---

상품기획 기능정의서처럼 셀 안 부분 서식(일부만 색·취소선)이 있는 xlsx를 고칠 때는 **Excel COM(PowerShell `New-Object -ComObject Excel.Application`)으로 직접 편집·SaveAs(51)** 한다.
- openpyxl 기본 로드 → 부분 서식이 평문으로 합쳐짐 (취소선 사라져 'O X'처럼 보임)
- openpyxl `rich_text=True` 로드→저장 → 아무것도 안 고쳐도 **Excel에서 열리지 않는 파일**이 됨 (3.1.5 확인)
- openpyxl 내부 하이퍼링크를 `'#시트!셀'` 문자열로 넣으면 외부 링크로 저장되고, insert/delete_rows 시 하이퍼링크는 안 따라 움직임
- 검증은 COM `Workbooks.Open(path,0,$true)` 성공 여부 + 원본 대비 부분 서식 셀 수 비교
- ps1에 한글이 있으면 utf-8-sig(BOM)로 저장해 `powershell -File`로 실행. 병합 셀은 `.MergeArea.ClearContents()`

**Why:** 2026-12-14 대만향 비데 IoT 기능정의서 v0.2가 사용자 PC에서 문제 파일로 열림 → Excel COM으로 원본부터 다시 만든 v0.3은 정상.
**How to apply:** 새로 만드는 xlsx(내가 처음부터 작성)는 openpyxl 써도 되지만, 받은 파일 수정은 COM. 관련: [[feedback-edit-marking]]
