---
name: project_iconpro_thai_app_strings
description: "아이콘 프로 태국향 사용설명서 39p 태국어 앱 문구 9건 = 태국법인 확정본(12/11), IoCare+ 앱 태국어 번역에 그대로 적용해야 함"
metadata:
  node_type: memory
  type: project
  originSessionId: 05f412dd-e0c9-4127-b460-78bef704c2e7
  modified: 2026-12-14T01:05:29.289Z
---

2026-12-11 태국법인(예슬/Kavintra님, 문성민님 대리)이 검토해 확정한 IoCare+ 태국어 문구입니다. 앱 다국어 번역할 때 아래 문구를 그대로 씁니다(새로 번역 X).

| 한국어 | 영어 | 태국어 (확정) |
|---|---|---|
| 주변에 연결 가능한 제품이 1대 있어요. | Found 1 product(s) available for pairing. | พบผลิตภัณฑ์ 1 รายการ ที่พร้อมเชื่อมต่อ |
| 새로고침 | Refresh | รีเฟรช |
| 연결하기 | Connect | เชื่อมต่อ |
| {이름}님, 등록된 제품이 없어요 | {Name}, you don't have any registered products. | คุณ {Name} ยังไม่มีผลิตภัณฑ์ที่ลงทะเบียนไว้ ← 유일한 수정(끝에 ไว้ 추가) |
| 제품을 등록하면 사용 타입을 알 수 있어요. | Please register a product to personalize your experience | ลงทะเบียนผลิตภัณฑ์เพื่อดูรูปแบบการใช้งาน |
| 제품 등록하기 | Register Product | ลงทะเบียนผลิตภัณฑ์ |
| 주변 제품 찾기 | Find Nearby Products | ค้นหาผลิตภัณฑ์ใกล้เคียง |
| 바코드 스캔 | Scan Barcode | สแกนบาร์โค้ด |
| 목록에서 제품 선택 | Select Product from List | เลือกผลิตภัณฑ์จากรายการ |

시트 위치 (2026-12-14 확인, BE&FE v.4.09_20261211 `1ZhIm5tWazMSULx2lHo7AX5VzftHRpz8WMO4Bs8XhYP0`): **태국어(th) 열 자체가 없음**(ko~fr 10개 언어만, 콘텐츠 v0.97도 동일). 열이 생기면 넣을 행:
00_FE_Common 1069(제품이 {{1}}대, 단수형 1066도 같은 뜻)·564/1077(새로고침)·566/1068/1070(연결하기)·543~545(등록 방식 3종), 01_FE_Today 66({{1}}님, <br>등록된 제품이 없어요 → คุณ {{1}} <br>ยังไม่มีผลิตภัณฑ์ที่ลงทะเบียนไว้)·67·69. 이미지는 숫자 1·Coway로 그렸지만 시트는 {{1}} 변수.

**Why:** 12/9 메일에서 "확인된 문구는 IoCare+ 앱 태국어 번역에도 동일하게 적용하겠다"고 법인에 약속했습니다. 사용설명서 이미지와 앱 문구가 다르면 안 됩니다.
**How to apply (사용자 지시 12/14):** 나중에 이어서 진행할 때는 먼저 Jira IOCARERENEW2023-3515의 설명과 코멘트(1092533)를 읽고 그 내용을 기준으로 진행합니다.
그 밖에도 태국어 번역 작업(coway-translation 등)에서 이 한국어 원문이 나오면 위 태국어를 씁니다. 이미 시트에 다른 번역이 있으면 차이를 짚어 드립니다. 확정 이미지는 Downloads\아이콘프로_사용설명서_IoT수정_태국어확정_261214에 있습니다. 관련 메모: [[project_iconpro_manual_iot]], [[project_translation_settlement]]
