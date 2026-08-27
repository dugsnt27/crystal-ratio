# crystal-ratio

철강 원료/부산물의 화학조성과 XRD 정성분석 기반으로 결정상 정량 비율을 추정하는 AI Agent 요구사항 저장소입니다.

## 포함 내용

- `/docs/agent-requirements.ko.md`: 분석 원칙, 단계별 workflow, iterative 제거/재계산 규칙, 출력 형식
- `/data/crystal_phases_100.json`: 실무 우선 검토용 100개 결정상 레퍼런스 데이터

## 목적

- XRD 기반 후보 중심의 화학량론 정량 추정
- 임계값 기반 결정상 반복 선별(제거 후 재계산)
- 계산 가능성/유일해/신뢰도 명시
- 비정질 추정과 임계값 미만 제거를 엄격히 분리
