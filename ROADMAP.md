# Elasticsearch 문서 로드맵

현재 문서셋은 기초 검색 실습에는 충분하지만, 운영/장애 대응까지 보려면 심화 트랙이 필요하다.
이 로드맵은 "기초 -> 실전 검색 -> 분산 운영 -> 장애 대응" 순서로 학습 경로를 고정한다.

<br />

## Phase 1. 기초 이해

- [Elasticsearch 개요](overview)
- [핵심 개념: 인덱스/도큐먼트/샤드/레플리카](core-concepts)
- [역인덱스 원리](inverted-index)
- [로컬 실행 가이드](local-dev-docker)
- [매핑과 필드 타입](mapping-and-field-types)
- [분석기/토크나이저/필터와 nori](analyzers-tokenizers)

완료 기준:
- text/keyword, analyzer 차이를 예제 쿼리로 설명 가능
- `_analyze` 결과와 검색 결과를 연결해서 해석 가능

<br />

## Phase 2. 쿼리/정확도/성능

- [쿼리 타입: match vs term vs match_phrase](query-types-match-term)
- [BoolQuery: must/should/filter/must_not](bool-query)
- [range/fuzzy/wildcard 쿼리](range-fuzzy-wildcard)
- [Aggregation 집계](aggregations)
- [페이지네이션과 정렬](pagination-and-sorting)
- [하이라이트와 Suggest 자동완성](highlight-and-suggest)
- [query 내부 동작과 스코어링](query-internals-and-scoring)

완료 기준:
- `_explain`, `_profile`로 점수/지연 원인 분석 가능
- filter 분리와 쿼리 재작성으로 지연 개선 재현 가능

<br />

## Phase 3. 분산 운영/배포

- [인덱스 생명주기 관리 (ILM)](index-lifecycle)
- [복제와 샤딩](replication-and-sharding)
- [성능 튜닝](performance-tuning)
- [모니터링](monitoring)
- [재색인과 Alias](reindex-and-alias)
- [nested와 parent-child 관계](nested-and-parent-child)
- [클러스터 운영과 장애 복구](cluster-operations-and-failure-recovery)

완료 기준:
- alias 기반 무중단 인덱스 교체 절차 수행 가능
- 핫샤드/디스크 워터마크/할당 실패 원인 추적 가능

<br />

## Phase 4. 장애 대응/리스크 관리

- [트러블슈팅 플레이북](troubleshooting-playbook)
- [초기 세팅 트러블슈팅 기록](initial-setup-troubleshooting)
- [Phase 4~5 실행 트러블슈팅 기록](phase4-5-execution-troubleshooting)

완료 기준:
- RED/YELLOW/OOM/매핑 충돌 시 대응 순서 고정
- 임시 조치/근본 조치/재발 방지 항목을 분리해 기록 가능

<br />

## Phase 5. 프로젝트 통합

- [이 프로젝트의 Spring Data ES 코드 읽기](spring-data-es-in-this-project)
- [Elasticsearch vs RDBMS 비교](elasticsearch-vs-rdb)
- [Elasticsearch 심화 로드맵](advanced-roadmap)

완료 기준:
- 코드 구조와 운영 지표를 함께 설명 가능
- 검색 품질/지연/운영 복잡도의 트레이드오프 설명 가능

<br />

## 우선 보강 순서

1. `query-internals-and-scoring` 실습 결과(`_profile`)를 실제 쿼리별로 추가
2. `cluster-operations-and-failure-recovery`에 노드 장애 주입 실험 추가
3. `troubleshooting-playbook`에 운영 로그 샘플과 명령 모음 추가
4. `monitoring`에 임계치 템플릿(p95, heap, disk watermark) 추가

<br />

## 문서 업데이트 기준

1. 코드 변경이 생기면 관련 위키 링크를 먼저 갱신한다.
2. 설정값 설명은 설정명 그대로 두고 괄호로 의미를 보완한다.
3. 장애 기록은 "증상/원인/즉시 조치/근본 조치" 형식으로 남긴다.
4. 다이어그램이 필요할 때만 Mermaid를 사용한다.

<br />

## 재검토 루틴

- [위키 재검토 루프](wiki-review-loop)
- [위키 재검토 로그](wiki-review-log)

<br />

## 빠른 진입 링크

- [Home](Home)
- [README](README)
- [GitHub Wiki](https://github.com/ImGdevel/spring_elasticsearch/wiki)
