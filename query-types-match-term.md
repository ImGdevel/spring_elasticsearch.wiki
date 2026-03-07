# 쿼리 타입: match vs term vs match_phrase

## 핵심 질문
**match vs term vs match_phrase 차이, full-text vs exact match**

---

## 쿼리 분류

| 쿼리 | 분석기 적용 | 사용 필드 | 용도 |
|---|---|---|---|
| `match` | O | text | 전문 검색 (가장 일반적) |
| `term` | X | keyword | exact match |
| `match_phrase` | O | text | 어순을 지킨 전문 검색 |
| `multi_match` | O | 여러 text 필드 | 여러 필드 동시 검색 |

---

## match 쿼리

```json
GET /posts/_search
{
  "query": {
    "match": {
      "title": "Spring Boot 개발"
    }
  }
}
```

- "Spring Boot 개발"을 토큰으로 분해: `["spring", "boot", "개발"]`
- 각 토큰이 포함된 도큐먼트 검색 (OR 조건이 기본)
- `operator: "and"` 옵션으로 모든 토큰 필수 조건 변경 가능

---

## term 쿼리

```json
GET /posts/_search
{
  "query": {
    "term": {
      "author": "devon"
    }
  }
}
```

- `author`는 keyword 타입 → 분석 없이 그대로 비교
- **주의**: text 필드에 term 쿼리를 쓰면 저장된 토큰과 다를 수 있어 예상치 못한 결과 발생
  - text 필드 `title`에 `term: "Spring Boot"`는 미히트 (저장된 토큰은 소문자 `spring`, `boot`)

---

## match_phrase 쿼리

```json
GET /posts/_search
{
  "query": {
    "match_phrase": {
      "content": "Spring Boot 개발"
    }
  }
}
```

- 토큰 **순서와 인접성** 보장
- "Spring Boot 개발"은 히트, "Boot Spring 개발"은 미히트
- `slop` 파라미터로 토큰 간 거리 허용 가능

---

## multi_match: 이 프로젝트의 패턴

`ElasticsearchSearchService.java`에서 사용:

```java
boolQuery.must(Query.of(q -> q
    .multiMatch(m -> m
        .query(request.getKeyword())
        .fields("title^2", "content")  // title 가중치 2배
    )
));
```

`title^2`: Boost — title에서 매칭된 결과의 점수를 2배 올려 상단 배치.

---

## Kibana에서 직접 비교

```json
# match: "검색"을 포함하는 모든 포스트
GET /posts/_search
{ "query": { "match": { "title": "검색" } } }

# term: author가 정확히 "devon"인 포스트
GET /posts/_search
{ "query": { "term": { "author": "devon" } } }

# match_phrase: 어순을 지킨 검색
GET /posts/_search
{ "query": { "match_phrase": { "content": "한국어 검색" } } }
```

---

## 다음 단계

→ [09. BoolQuery: must/should/filter/must_not](bool-query)
