# 설계 요약
치수함(TAKEOFFBOX) — 모델에서 자재 수량표를 뽑는 확장. 3D 설계 프로그램 SketchUp 안에서 쓰는 루비(Ruby) 확장으로, 모델의 그룹과 컴포넌트를 세어 자재 수량표를 만들고 반복 작업을 줄여 주는 도구를 Extension Warehouse에서 유료로 파는 1인 개발자용 판매 운영 도구의 설계다. 확장은 모델을 바꾸지 않고 읽기만 해서 수량표를 만들며, 모델 파일을 밖으로 보내지 않는다. 판매자는 직접 쓴 코드 확인, SketchUp 버전별 시험, 심사 담당자에게 줄 시험용 라이선스 준비, 라이선스 확인 방식, 판매와 문의, 업데이트를 한곳에서 관리한다. Trimble 수수료율, 개발자 계정 조건, 무료 버전 제약은 확인하지 못했다. 모바일 서비스.

## 저장소 원래 내용 (보존)
- 원래 docs/README.md: [PRJ-0382] 스케치업(SketchUp) 익스텐션 웨어하우스 유료 확장 판매
- 원래 설명: 3D 설계 프로그램 SketchUp 안에서 쓰는 작은 도구(예: 반복 작업 자동화, 자재 수량표 뽑기)를 루비 코드로 만들어 Extension Warehouse에서 판매. 근거: SketchUp 개발자 포럼 글에 유료 확장은 Trimble이 판매 수수료를 받고 개발자는 판매 수익을 얻는다고 나옴(수수료율 확인 못함, 실제 수익은 추정). 무자본 이유: 확장 개발은 루비 코드와 무료 SketchUp 체험 환경으로 시작 가능으로 보임(개발자 계정 조건과 무료 버전 제약은 확인 필요, 불가하면 제외 검토). 기존 PRJ-0380 등과 다른 플랫폼. 주의: 심사에 쓸 라이선스 접근 방법 제공 필요, 타인 코드 복제 금지. 출처: https://forums.sketchup.com/t/do-extension-developers-get-money-from-trimble/99122 , https://forums.sketchup.com/t/extension-warehouse-review-denied-because-paid-extension-requires-license-how-do-i-provide-reviewer-access/347199

## 모바일 서비스 설계 (docs 산출물, 첫 구현 기준)
- 코드가 아직 없어 app/core.js 엔진부터 새로 만든다.
- 디자인: 주요색 #3B3B58 + 강조색 #E9C46A, Pretendard, 카드 18px, 하단 탭 5개(오늘 / 확장 / 심사 / 판매 / 설정).
- 자세한 내용: UI·기능정의서·API·디자인시스템 docx 4종, 모바일 프로토타입 html, 디자인 이미지 3장.
