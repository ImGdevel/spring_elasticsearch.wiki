# Elasticsearch 문서 로드맵

현재 저장소 실습 문서를 어떤 축으로 관리할지 정리한 메모다.

<br />

## 문서 축

기초 축:
- [Elasticsearch 개요](overview)
- [핵심 개념: 인덱스/도큐먼트/샤드/레플리카](core-concepts)
- [역인덱스 원리](inverted-index)
- [로컬 실행 가이드](local-dev-docker)
- [매핑과 필드 타입](mapping-and-field-types)
- [분석기/토크나이저/필터와 nori](analyzers-tokenizers)

쿼리 축:
- [쿼리 타입: match vs term vs match_phrase](query-types-match-term)
- [BoolQuery: must/should/filter/must_not](bool-query)
- [range/fuzzy/wildcard 쿼리](range-fuzzy-wildcard)
- [Aggregation 집계](aggregations)
- [페이지네이션과 정렬](pagination-and-sorting)
- [하이라이트와 Suggest 자동완성](highlight-and-suggest)

운영 축:
- [인덱스 생명주기 관리 (ILM)](index-lifecycle)
- [복제와 샤딩](replication-and-sharding)
- [성능 튜닝](performance-tuning)
- [모니터링](monitoring)
- [재색인과 Alias](reindex-and-alias)

모델링/비교 축:
- [nested와 parent-child 관계](nested-and-parent-child)
- [Elasticsearch vs RDBMS 비교](elasticsearch-vs-rdb)
- [이 프로젝트의 Spring Data ES 코드 읽기](spring-data-es-in-this-project)

장애 기록 축:
- [초기 세팅 트러블슈팅 기록](initial-setup-troubleshooting)
- [Phase 4~5 실행 트러블슈팅 기록](phase4-5-execution-troubleshooting)

<br />

## 우선 보강 대상

1. 성능 튜닝 문서에 bulk 색인/refresh 정책별 실측 예시 추가
2. 모니터링 문서에 경보 임계치와 체크 순서 추가
3. 재색인 문서에 alias 전환 실패 복구 시나리오 추가

<br />

## 문서 업데이트 기준

1. 코드 변경이 생기면 관련 위키 링크를 먼저 갱신한다.
2. 설정값 설명은 설정명 그대로 두고 괄호로 의미를 보완한다.
3. 외부 근거를 사용한 문장은 문서 마지막 Reference에 실제 확인한 링크만 남긴다.
4. 다이어그램이 필요할 때만 Mermaid를 사용한다.

<br />

## 빠른 진입 링크

- [Home](Home)
- [README](README)
- [GitHub Wiki](https://github.com/ImGdevel/spring_elasticsearch/wiki)
