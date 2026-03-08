# 트러블슈팅 플레이북

Elasticsearch를 다루면서 자주 맞닥뜨리는 문제를 "증상 -> 원인 후보 -> 즉시 조치 -> 근본 조치" 순서로 정리한다.

<br />

## 바로 보는 명령

```bash
GET /_cluster/health
GET /_cat/indices?v
GET /_cat/shards?v
GET /_cluster/allocation/explain
GET /_nodes/stats/jvm,fs,indices
GET /_nodes/hot_threads
```

문제가 커지기 전에 이 여섯 개 결과를 먼저 확보해 두면, 뒤에서 원인 추적이 훨씬 빨라진다.

<br />

## 1) cluster status RED

증상:
- 검색/색인 실패 증가
- `_cluster/health`가 RED

원인 후보:
- primary shard 미할당
- 노드 다운 또는 디스크 watermark 초과

즉시 조치:
- 대량 색인 중단
- `_cluster/allocation/explain` 원인 파악
- 디스크 여유 확보
- replica 복구 전까지 추가 배치 작업 보류

근본 조치:
- shard/replica 전략 재조정
- capacity planning 보강

<br />

## 2) 검색 지연 급증

증상:
- p95/p99 지연 급증
- slow log 빈도 증가

원인 후보:
- 비싼 wildcard/fuzzy 쿼리
- 과도한 aggregation
- 캐시 비활성화 구조

즉시 조치:
- 문제 쿼리 제한
- timeout 설정 점검
- profile로 병목 단계 확인
- slow log 상위 쿼리부터 분리

근본 조치:
- 쿼리 DSL 재설계
- 필터 분리
- 인덱스/필드 설계 개선

<br />

## 3) mapping conflict / dynamic mapping 폭발

증상:
- 색인 실패(`mapper_parsing_exception`)
- 필드 수 급격 증가

원인 후보:
- 스키마 없는 이벤트 유입
- 타입 불일치 데이터 혼입

즉시 조치:
- 문제 인덱스 write 차단
- 템플릿/매핑 고정
- 잘못된 문서 샘플 분리

근본 조치:
- ingestion validation 계층 추가
- 동적 필드 제한(`dynamic: strict` 검토)

<br />

## 4) OOM / circuit breaker

증상:
- 노드 재시작
- circuit breaker 예외

원인 후보:
- heap 대비 큰 aggregation
- fielddata 사용 급증
- segment merge 부하

즉시 조치:
- 무거운 쿼리 차단
- heap/GC 상태 점검
- hot thread 확인
- fielddata 사용 필드 우선 확인

근본 조치:
- doc_values 중심 설계
- 집계 쿼리 범위 축소
- JVM/노드 스펙 재산정

<br />

## 5) reindex 중단/실패

증상:
- 재색인 중 오류
- alias 전환 지연

원인 후보:
- 매핑 불일치
- 대상 인덱스 설정 누락
- 스크립트/파이프라인 오류

즉시 조치:
- source/target 매핑 diff 확인
- 샘플 데이터로 리허설
- 실패 문서 로그 분리

근본 조치:
- 표준 마이그레이션 절차 문서화
- 롤백 플랜 고정

<br />

## 6) nori/분석기 기대와 실제 불일치

증상:
- 한국어 검색 정확도 저하
- 기대 토큰과 실제 토큰 불일치

원인 후보:
- analyzer 설정 누락
- 검색 시 analyzer override 미스매치

즉시 조치:
- `_analyze`로 토큰 검증
- 인덱스 매핑 analyzer 재확인

근본 조치:
- analyzer 회귀 테스트 추가
- 신규 필드 추가 시 analyzer 표준 적용

<br />

## 공통 대응 원칙

- 문제 증상보다 먼저 blast radius를 줄인다.
- 임시 조치와 근본 조치를 분리해 기록한다.
- 조치 전후 지표를 숫자로 남긴다.
- 복구 완료 후 동일 증상 재현 테스트를 수행한다.

<br />

## 연계 문서

- [클러스터 운영과 장애 복구](cluster-operations-and-failure-recovery)
- [모니터링](monitoring)
- [성능 튜닝](performance-tuning)
- [초기 세팅 트러블슈팅 기록](initial-setup-troubleshooting)
- [Phase 4~5 실행 트러블슈팅 기록](phase4-5-execution-troubleshooting)
