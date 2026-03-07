# Elasticsearch 문서 인덱스

이 저장소 실습 기준으로 정리한 문서 모음이다.

학습 메모를 다시 볼 때 바로 열 수 있도록, 주제별 링크만 남긴다.

<br />

## 시작 지점

- [이 프로젝트의 Spring Data ES 코드 읽기](spring-data-es-in-this-project)
- [로컬 실행 가이드](local-dev-docker)
- [Elasticsearch 개요](overview)

<br />

## 기본 개념

- [핵심 개념: 인덱스/도큐먼트/샤드/레플리카](core-concepts)
- [역인덱스 원리](inverted-index)
- [매핑과 필드 타입](mapping-and-field-types)
- [분석기/토크나이저/필터와 nori](analyzers-tokenizers)

<br />

## 쿼리/검색 실습

- [쿼리 타입: match vs term vs match_phrase](query-types-match-term)
- [BoolQuery: must/should/filter/must_not](bool-query)
- [range/fuzzy/wildcard 쿼리](range-fuzzy-wildcard)
- [Aggregation 집계](aggregations)
- [페이지네이션과 정렬](pagination-and-sorting)
- [하이라이트와 Suggest 자동완성](highlight-and-suggest)

<br />

## 운영/설계 주제

- [인덱스 생명주기 관리 (ILM)](index-lifecycle)
- [복제와 샤딩](replication-and-sharding)
- [성능 튜닝](performance-tuning)
- [nested와 parent-child 관계](nested-and-parent-child)
- [모니터링](monitoring)
- [재색인과 Alias](reindex-and-alias)
- [Elasticsearch vs RDBMS 비교](elasticsearch-vs-rdb)

<br />

## 장애/실패 기록

- [초기 세팅 트러블슈팅 기록](initial-setup-troubleshooting)
- [Phase 4~5 실행 트러블슈팅 기록](phase4-5-execution-troubleshooting)

<br />

## 문서 계획과 변경 기준

- [ROADMAP](ROADMAP)
- [Home](Home)
