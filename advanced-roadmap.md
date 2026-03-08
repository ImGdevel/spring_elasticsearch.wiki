# Elasticsearch 심화 로드맵

현재 문서셋으로 기초는 가능한데, 운영/장애 대응까지 커버하기에는 깊이가 부족하다.
이 로드맵은 "검색 구현"에서 "운영 가능한 시스템"으로 올라가는 실습 경로다.

<br />

## 학습 목표

- 검색 정확도와 성능을 동시에 조정할 수 있다.
- 샤드/세그먼트/리프레시/머지 동작을 운영 지표와 연결해서 해석할 수 있다.
- 장애 발생 시 복구 순서를 고정된 절차로 실행할 수 있다.
- 인덱스 변경, 재색인, 롤백을 무중단에 가깝게 수행할 수 있다.

<br />

## 12주 트랙

1주차:
- [Elasticsearch 개요](overview)
- [핵심 개념: 인덱스/도큐먼트/샤드/레플리카](core-concepts)
- [로컬 실행 가이드](local-dev-docker)

2주차:
- [매핑과 필드 타입](mapping-and-field-types)
- [분석기/토크나이저/필터와 nori](analyzers-tokenizers)
- [역인덱스 원리](inverted-index)

3주차:
- [쿼리 타입: match vs term vs match_phrase](query-types-match-term)
- [BoolQuery: must/should/filter/must_not](bool-query)
- [query 내부 동작과 스코어링](query-internals-and-scoring)

4주차:
- [range/fuzzy/wildcard 쿼리](range-fuzzy-wildcard)
- [Aggregation 집계](aggregations)
- [하이라이트와 Suggest 자동완성](highlight-and-suggest)

5주차:
- [페이지네이션과 정렬](pagination-and-sorting)
- [성능 튜닝](performance-tuning)
- [모니터링](monitoring)

6주차:
- [인덱스 생명주기 관리 (ILM)](index-lifecycle)
- [재색인과 Alias](reindex-and-alias)
- [nested와 parent-child 관계](nested-and-parent-child)

7주차:
- [복제와 샤딩](replication-and-sharding)
- [클러스터 운영과 장애 복구](cluster-operations-and-failure-recovery)

8주차:
- [트러블슈팅 플레이북](troubleshooting-playbook)
- [초기 세팅 트러블슈팅 기록](initial-setup-troubleshooting)
- [Phase 4~5 실행 트러블슈팅 기록](phase4-5-execution-troubleshooting)

9주차:
- [이 프로젝트의 Spring Data ES 코드 읽기](spring-data-es-in-this-project)
- 검색 API에 timeout/circuit-breaker/fallback 설계 반영

10주차:
- 대량 색인 부하 실험(배치 크기, refresh_interval, replica 조합)
- slow log 기준선 정리

11주차:
- 장애 주입 실험(노드 종료, 디스크 부족, 매핑 충돌)
- 복구 runbook 시간 측정(RTO/RPO)

12주차:
- [Elasticsearch vs RDBMS 비교](elasticsearch-vs-rdb)
- 운영 관점 비교 보고서 작성(비용, 복잡도, 리스크)

<br />

## 주차별 산출물

- 1~2주차: `_analyze`, `_mapping`, `_settings` 실습 로그
- 3~4주차: `_explain`, `_profile`, query 튜닝 전후 비교 로그
- 5~7주차: shard 분포, slow log, heap/disk 지표 캡처
- 8주차: 장애 대응 기록 1건 이상
- 9~12주차: 무중단 인덱스 교체 리허설 기록과 비교 보고서

<br />

## 완료 기준

- 95p 검색 지연 목표를 숫자로 제시하고 재현 로그를 남긴다.
- 인덱스 버전업(매핑 변경) 절차를 alias 기반으로 문서화한다.
- RED/YELLOW/GC 압박/핫샤드 시나리오에 대해 표준 대응 순서를 갖는다.
- 쿼리 변경 전후에 `_profile`, slow log, `_nodes/stats` 비교 기록을 남긴다.

<br />

## 운영 체크 포인트

- mapping 폭발(필드 수 급증) 감시
- segment merge 과부하 감시
- JVM heap 사용률과 circuit breaker 추이
- shard skew(핫샤드) 분포
- snapshot 성공률과 복구 시간
