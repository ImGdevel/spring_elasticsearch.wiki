# 매핑과 필드 타입

## 핵심 질문
**text vs keyword 차이는? dynamic mapping의 함정은?**

---

## 주요 필드 타입

| 타입 | 특징 | 사용 예 |
|---|---|---|
| `text` | 분석기로 토큰 분해, 전문 검색 | title, content |
| `keyword` | 분석 없음, exact match + 집계 + 정렬 | author, tags, status |
| `integer` / `long` | 숫자 범위 검색 | viewCount, price |
| `date` | ISO 8601 날짜, 범위 검색 | createdAt |
| `boolean` | true/false | isPublished |
| `nested` | 배열 안의 객체 독립 처리 | 댓글 목록 |

---

## 이 프로젝트의 매핑 (`elasticsearch/mappings.json`)

```json
{
  "properties": {
    "title":   { "type": "text",    "analyzer": "nori" },
    "content": { "type": "text",    "analyzer": "nori" },
    "author":  { "type": "keyword" },
    "tags":    { "type": "keyword" },
    "createdAt": { "type": "date"  },
    "viewCount": { "type": "integer" }
  }
}
```

`author`와 `tags`가 keyword인 이유:
- `author`로 정확히 필터링 (filter context)
- `tags`로 집계: "java 태그 포스트 몇 건?" (terms aggregation)

---

## Dynamic Mapping의 함정

ES는 기본적으로 새 필드를 자동 감지해 타입을 추정한다.

```json
POST /auto-index/_doc
{
  "userId": "12345",    // → keyword로 추정하면 OK
  "count": "100"        // → 문자열이라 long이 아닌 text로 매핑될 수 있음!
}
```

**문제**: 한번 결정된 매핑은 변경 불가.
- `count`가 text로 매핑되면 숫자 범위 쿼리 불가
- 해결: `dynamic: "strict"` 설정으로 자동 매핑 차단, 명시적 매핑만 허용

```json
PUT /posts
{
  "mappings": {
    "dynamic": "strict",
    "properties": { ... }
  }
}
```

---

## multi-fields: text + keyword 동시 사용

하나의 필드에서 전문 검색과 집계를 모두 해야 한다면:

```json
"title": {
  "type": "text",
  "analyzer": "nori",
  "fields": {
    "keyword": { "type": "keyword", "ignore_above": 256 }
  }
}
```

- `title`: 전문 검색용 (match 쿼리)
- `title.keyword`: 정확 일치·집계·정렬용

---

## 다음 단계

→ [06. 분석기/토크나이저/필터와 nori](analyzers-tokenizers)
