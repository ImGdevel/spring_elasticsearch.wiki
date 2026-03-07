# 성능 튜닝

## 핵심 질문
**slow log 진단, bulk indexing 전략, refresh_interval 조정**

---

## slow log 설정

어떤 쿼리가 느린지 진단하는 첫 번째 도구.

```json
PUT /posts/_settings
{
  "index.search.slowlog.threshold.query.warn": "1s",
  "index.search.slowlog.threshold.query.info": "500ms",
  "index.search.slowlog.threshold.fetch.warn": "500ms",
  "index.indexing.slowlog.threshold.index.warn": "500ms",
  "index.indexing.slowlog.threshold.index.info": "200ms"
}
```

느린 쿼리는 ES 로그 파일에 기록됨.

---

## refresh_interval 조정

ES는 기본적으로 1초마다 새로 색인된 도큐먼트를 검색 가능하게 만든다 (Near Real-Time).

| 상황 | 권고 값 | 이유 |
|---|---|---|
| 일반 운영 | `1s` (기본값) | NRT 검색 |
| 대량 색인 중 | `-1` (비활성) | refresh 비용 제거 → 처리량 향상 |
| 대량 색인 완료 후 | `1s`로 복원 | 검색 가능 상태로 전환 |
| 분석용 (실시간 불필요) | `30s` or `60s` | 리소스 절약 |

```json
// 대량 색인 전
PUT /posts/_settings
{ "index.refresh_interval": "-1" }

// 대량 색인 후 복원
PUT /posts/_settings
{ "index.refresh_interval": "1s" }
```

---

## Bulk Indexing

단건 색인 vs 배치 색인 성능 차이가 극적으로 다름.

```
단건 1만 회: ~10초
bulk 1,000건 × 10회: ~0.5초
```

Spring Data ES `ElasticsearchOperations.bulkIndex()` 활용:

```java
List<IndexQuery> queries = posts.stream()
    .map(post -> new IndexQueryBuilder()
            .withId(post.getId())
            .withObject(post)
            .build())
    .toList();

operations.bulkIndex(queries, Post.class);
```

**권고 배치 크기**: 5~15MB 또는 1,000~5,000건.

---

## 기타 성능 포인트

| 항목 | 권고 | 이유 |
|---|---|---|
| `_source` 제외 | 필요 없으면 `"_source": false` | 반환 데이터 크기 감소 |
| filter context 활용 | 점수 불필요 조건 → filter | 캐싱 + 점수 계산 비용 제거 |
| 와일드카드 선두 사용 금지 | `*keyword` 대신 `keyword*` | 역인덱스 스캔 범위 축소 |
| JVM 힙 | 전체 RAM의 50%, 최대 30GB | 나머지는 OS 파일 캐시로 |

---

## 다음 단계

→ [17. nested와 parent-child 관계](nested-and-parent-child)
