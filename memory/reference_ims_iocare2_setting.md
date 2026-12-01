---
name: reference-ims-iocare2-setting
description: "IMS에서 제품별 'IoCare 앱 2.0 운영' 체크 위치 = IoCareApp 관리 > 제품 관리 > 기준 정보 > 각 행 수정(연필) (POP 코드 관리 아님)"
metadata:
  node_type: memory
  type: reference
  originSessionId: d11aa551-b6e4-4b1d-ba68-d68abab39029
  modified: 2026-12-01T06:21:29.499Z
---

IMS에서 제품(POP 코드)별 **IoCare 앱 1.0/2.0 운영 여부**를 바꾸는 곳은 **IoCareApp 관리 > 제품 관리 > 기준 정보** 탭이다 (사용자 안내, 2026-12-01). 경로: `/ioCareAppMgmt/appProductMgmt`.

- 작업 방법: 위 필터 '모델명'(예: BASH53-A)으로 검색 → 각 행 **수정(연필)** → 'IoCare 앱 운영 여부'의 **IoCare 앱 2.0 운영** 체크 → 저장("저장이 완료되었습니다." 토스트). 행마다 한 번씩 반복.
- 확인 방법: 위 필터 'IoCare 앱 2.0 운영' = Y로 검색. 목록 맨 끝 Y/N 열은 **대표 모델** 표시라 2.0 운영 여부가 아님.
- 기기 관리 > POP 코드 관리의 수정 창에는 이 체크박스가 없음. 아래쪽 "IoCare 앱 1.0 운영: N / 2.0 운영: N" 안내는 바꿀 수 없는 표시용이다.
- 처리 이력: 2026-12-01 개발계(ims.iot.coway.dev)에서 좌욕스파 비데 3건(02G8A·02GBW·02GBX)에 2.0 운영 체크·저장 완료, 필터로 3건 확인.
- 주의: IMS 접근 범위는 [[feedback-ims-caution]]을 따른다. 저장 작업은 사용자가 지시한 것만 한다. 관련: [[IoT IMS (IoCare 통합관리시스템)]]
