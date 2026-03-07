# 복제와 샤딩

## 핵심 질문
**샤드 수 결정 기준, 레플리카의 읽기 성능 영향**

---

## 샤드(Shard) 기본 개념

- 하나의 인덱스를 여러 조각으로 분산
- 각 샤드는 독립적인 Lucene 인덱스
- 샤드는 여러 노드에 분산 배치 → 병렬 검색 가능

```
Index: posts (primary_shards=3, replica_shards=1)

Node 1: Primary-0, Replica-1
Node 2: Primary-1, Replica-2
Node 3: Primary-2, Replica-0
```

---

## Primary vs Replica Shard

| | Primary | Replica |
|---|---|---|
| 역할 | 쓰기 처리 | 읽기 처리 + 장애 복구 |
| 수 | 인덱스 생성 시 결정 (변경 불가) | 언제든 변경 가능 |
| 고가용성 | Primary 장애 시 Replica가 승격 | Primary 복구 시 다시 Replica로 |

---

## 읽기 성능과 Replica

검색 요청은 Primary 또는 Replica 중 하나로 라우팅 (라운드 로빈).

```
replica_shards=1: 읽기 처리량 2배 (Primary + 1 Replica)
replica_shards=2: 읽기 처리량 3배
```

**이 프로젝트**: `discovery.type=single-node`로 단일 노드.
단일 노드에서 Replica는 할당되지 않음 (Yellow 상태가 정상).

```bash
curl http://localhost:9200/_cluster/health
# "status": "yellow" → Primary는 정상, Replica 미할당 (단일 노드에서 정상)
```

---

## 샤드 수 결정 기준

**일반 권고**: 샤드 1개당 10~50GB, 1~3억 도큐먼트

| 상황 | 권고 샤드 수 |
|---|---|
| 소규모 (< 5GB) | Primary 1개 |
| 중간 (5~50GB) | Primary 3~5개 |
| 대규모 (> 50GB) | Primary 10개 이상 |

**과도한 샤드의 문제**: 샤드 하나당 JVM 힙 메모리 약 1KB + Lucene 오버헤드.
노드당 샤드 수가 너무 많으면 오히려 성능 저하.

---

## 샤드 분포 확인

```bash
# Kibana Dev Tools
GET /_cat/shards/posts?v

# 특정 인덱스의 샤드 상태
GET /_cluster/health/posts
```

---

## 다음 단계

→ [16. 성능 튜닝](performance-tuning)
