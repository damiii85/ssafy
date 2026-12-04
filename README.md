# SSAFY · Python 프로젝트

## 대구 상권 분석 · SPOT CHECK

대구 다섯 권역의 상가 데이터와 보고서 PDF를 활용해 상권에 관한 질문에 답하는 프로젝트입니다.

- [분석 반경 처리](aiproject2/src/services/distance_scope.py) — ‘500m 이내’처럼 질문에 들어간 거리를 미터로 통일하고 좌표 간 거리로 점포를 걸러, 집계 범위를 질문과 맞춥니다.
- [보고서 근거 조회](aiproject2/src/services/pdf_evidence.py) — 수성못은 6쪽처럼 지역과 보고서 쪽을 연결해 답변의 근거를 원문에서 확인할 수 있게 합니다.

[실행 방법과 데이터 안내](aiproject2/README.md)

## 증권 커뮤니티 댓글 분석

회사명으로 수집한 댓글을 정제한 뒤 문장 증강과 감성 분석 결과를 확인하는 Django 프로젝트입니다.

- [댓글 전처리](05-pjt/crawling/services/clean.py) — 문자열만 선별하고 이모티콘과 특수문자를 정리한 뒤, 정제된 길이가 5~76자인 댓글을 후속 분석에 사용합니다.

[기능 설명과 결과 화면](05-pjt/README.md)
