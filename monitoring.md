# 모니터링

## 핵심 질문
**_cat API, Kibana로 클러스터 상태 모니터링, slow log 설정**

---

## _cat API

사람이 읽기 쉬운 형식으로 클러스터 정보 조회.

```bash
# 클러스터 건강 상태
curl http://localhost:9200/_cat/health?v

# 노드 목록
curl http://localhost:9200/_cat/nodes?v

# 인덱스 목록 (크기, 도큐먼트 수 포함)
curl http://localhost:9200/_cat/indices?v

# 샤드 분포
curl http://localhost:9200/_cat/shards?v

# 할당 안 된 샤드 확인
curl http://localhost:9200/_cat/shards?v&h=index,shard,state,unassigned.reason
```

---

## 클러스터 상태 색깔

| 색 | 의미 | 이 프로젝트에서 |
|---|---|---|
| Green | 모든 Primary + Replica 정상 | - |
| Yellow | Primary 정상, Replica 미할당 | **정상** (단일 노드) |
| Red | 일부 Primary 미할당 | 문제 상황 |

```bash
curl http://localhost:9200/_cluster/health/posts
```

---

## Kibana Stack Monitoring

`http://localhost:5601` → Stack Monitoring

- **Node 통계**: CPU, JVM 힙, 디스크 I/O
- **Index 통계**: 색인/검색 처리량, 응답 시간
- **Shard 분포**: 각 노드의 샤드 배치 현황

---

## 주요 메트릭 API

```json
// 인덱스 통계
GET /posts/_stats

// 노드 통계
GET /_nodes/stats

// 인덱스 세그먼트 정보
GET /posts/_segments

// 검색 성능 확인
GET /posts/_stats/search
```

중요 지표:
- `search.query_time_in_millis` / `search.query_total`: 평균 검색 응답 시간
- `indexing.index_time_in_millis` / `indexing.index_total`: 평균 색인 응답 시간
- `jvm.mem.heap_used_percent`: JVM 힙 사용률 (80% 초과 시 주의)

---

## slow log 실습

```json
// 모든 쿼리를 slow log에 기록 (학습용)
PUT /posts/_settings
{
  "index.search.slowlog.threshold.query.info": "0ms"
}

// 검색 실행
GET /posts/_search { "query": { "match_all": {} } }

// 로그 확인 (Docker 환경)
// docker compose logs elasticsearch | grep slowlog
```

---

## 다음 단계

→ [19. 재색인과 Alias](reindex-and-alias)
