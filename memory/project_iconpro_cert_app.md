---
name: project-iconpro-cert-app
description: 말련·태국향 아이콘 프로 인증용 앱(검증계 ITG) — Jira 3570/3572, IMS 세팅 완료, FE 윤혜원님 일정 회신 대기 (2026-12-16)
metadata:
  type: project
---
대만향(기획 2909·FE 3310)과 같은 방식으로 현지 인증용 앱을 검증계(ITG)에 제공.

- 말련향: Jira IOCARERENEW2023-3570 (담당 윤혜원님), FE Jira 3571 윤혜원님이 만들어 진행 중. POP 02GBP~02GBT, 프로젝트 ICON_PRO_MY. IMS 세팅 12/15 완료
- 태국향: Jira IOCARERENEW2023-3572 (12/16 생성, 에픽 3154, 담당 윤혜원님, 블로커). POP 02GCK(BK 대표)·02GCL(WT), 프로젝트 ICON_PRO_TH. IMS 세팅·검증 반영 12/16 완료(사용자가 "내가 하면 됨(네가 대신)"으로 지시), 코멘트로 윤혜원님 멘션·일정 회신 요청. **필요 시점 2027년 2~3월(말련보다 여유)** — 12/16 본문·정정 코멘트 반영. Jira 마크다운에서 `~`는 취소선·아래첨자로 깨지니 "2월부터 3월"처럼 풀어 씀
- 태국향은 IoT기능정의서에 열이 없어 대만향 기준 적용, 날씨(3157)·포토모드(3160) 확인 중
- 다음: FE 일정 회신 → Jira 반영 → 반영 후 IoT프레임워크개발팀에 시료 페어링 확인 요청 → 설치 경로·계정·페어링 방법 정리해 인증 부서 전달

**Why:** 사용자가 12/16 "메신저는 보내지 말고 말련향처럼 Jira 생성 후 코멘트로 전달"하기로 정함.
**How to apply:** 이 건 관련 FE 요청은 메신저 대신 Jira 코멘트(멘션)로. 우선순위 '블로커'는 API에서 이름 "Blocker"로 지정. 관련: [[reference-ims-iocare2-setting]], [[user_product_ownership]]
