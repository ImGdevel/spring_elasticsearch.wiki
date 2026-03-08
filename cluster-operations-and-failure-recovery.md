# 클러스터 운영과 장애 복구

운영에서 중요한 것은 장애를 "발견"하는 것보다 "정해진 순서로 복구"하는 것이다.

<br />

## 첫 10분 확인 명령

```bash
GET /_cluster/health
GET /_cat/shards?v
GET /_cat/nodes?v
GET /_cluster/allocation/explain
GET /_nodes/stats/jvm,fs,indices
GET /_nodes/hot_threads
```

처음 10분에는 장애 원인을 확정하려고 오래 붙잡지 않는다.
상태, 할당, 디스크, JVM, hot thread만 먼저 확인한다.

<br />

## 장애 등급

- P1: RED 상태, primary shard 미할당, 쓰기/읽기 영향
- P2: YELLOW 장기 지속, replica 미할당, 장애 내성 저하
- P3: 지연 급증, 핫샤드, GC 압박, 부분 성능 저하

<br />

## RED 대응 순서

1. `_cluster/health`와 `_cat/shards`로 primary 상태 확인
2. `_cluster/allocation/explain`으로 미할당 원인 확인
3. 디스크/노드 가용성 확인
4. 대량 색인과 배치 작업을 먼저 중단
5. 임시 완화 후 검색/색인 smoke test

<br />

## YELLOW 대응 순서

1. 단일 노드 개발환경인지 먼저 확인
2. 운영이면 replica 미할당 이유 확인
3. 인덱스별 replica 전략 점검
4. 노드 추가 또는 replica 재조정

<br />

## 핫샤드 대응 순서

1. shard 별 qps/latency 분포 확인
2. 특정 routing key 편중 여부 확인
3. read-heavy면 replica 확장, write-heavy면 shard 전략 재설계
4. 필요 시 reindex + alias 전환

<br />

## 운영에서 반드시 남길 기록

- 장애 시작/완화/복구 시각
- 조치 전후 cluster health 변화
- 조치 전후 p95/p99 지연
- 원인 분류(용량/쿼리/매핑/노드)
- 재발 방지 액션 아이템

<br />

## 연계 문서

- [모니터링](monitoring)
- [성능 튜닝](performance-tuning)
- [재색인과 Alias](reindex-and-alias)
- [트러블슈팅 플레이북](troubleshooting-playbook)
