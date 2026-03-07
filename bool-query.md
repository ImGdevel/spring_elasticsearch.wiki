# BoolQuery: must/should/filter/must_not

## 핵심 질문
**must/should/filter/must_not 조합, filter context에서 score 없는 이유**

---

## BoolQuery 구성 요소

| 절 | Score 영향 | 일치 필수 여부 | 용도 |
|---|---|---|---|
| `must` | O (점수 계산) | 필수 | 관련도에 영향을 주는 조건 |
| `filter` | X (점수 무시) | 필수 | 단순 필터링 (캐싱 효율적) |
| `should` | O | 선택적 | "있으면 더 좋은" 조건, 점수 부스팅 |
| `must_not` | X | 제외 | 해당 조건 도큐먼트 제외 |

---

## Query Context vs Filter Context

**Query Context** (must, should): 점수(score) 계산
- "이 도큐먼트가 쿼리와 얼마나 관련 있는가?"
- BM25 알고리즘으로 계산
- 캐싱 불가

**Filter Context** (filter, must_not): 점수 계산 없음
- "이 도큐먼트가 조건을 만족하는가? (yes/no)"
- 결과를 **비트셋(bitset)으로 캐싱** → 반복 쿼리에서 성능 우수
- 날짜 범위, keyword 필터, status 체크 등에 적합

---

## 이 프로젝트의 BoolQuery 패턴

`ElasticsearchSearchService.java`:

```java
BoolQuery.Builder boolQuery = new BoolQuery.Builder();

// must: 키워드는 관련도에 영향 → query context
if (keyword != null) {
    boolQuery.must(Query.of(q -> q
            .multiMatch(m -> m.query(keyword).fields("title^2", "content"))
    ));
}

// filter: author/tags는 단순 조건 → filter context (캐싱 활용)
if (author != null) {
    boolQuery.filter(Query.of(q -> q
            .term(t -> t.field("author").value(author))
    ));
}
```

키워드는 `must`(점수 반영), author/tags는 `filter`(캐싱 효율)로 분리한 이유가 있다.

---

## Kibana에서 BoolQuery 실습

```json
GET /posts/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "title": "Elasticsearch" } }
      ],
      "filter": [
        { "term": { "author": "devon" } },
        { "term": { "tags": "java" } }
      ],
      "must_not": [
        { "term": { "tags": "deprecated" } }
      ],
      "should": [
        { "term": { "tags": "performance" } }
      ],
      "minimum_should_match": 0
    }
  }
}
```

`minimum_should_match: 1`로 설정하면 should 조건 중 최소 1개 필수.

---

## 다음 단계

→ [10. range/fuzzy/wildcard 쿼리](range-fuzzy-wildcard)
