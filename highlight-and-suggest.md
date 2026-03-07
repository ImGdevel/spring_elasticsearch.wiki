# 하이라이트와 Suggest 자동완성

## 핵심 질문
**키워드 하이라이트, completion suggester로 자동완성**

---

## 하이라이트

검색 결과에서 매칭된 키워드를 강조 표시.

```json
GET /posts/_search
{
  "query": { "match": { "title": "Elasticsearch" } },
  "highlight": {
    "pre_tags": ["<em>"],
    "post_tags": ["</em>"],
    "number_of_fragments": 3,
    "fields": {
      "title": {},
      "content": { "fragment_size": 150 }
    }
  }
}
```

응답:
```json
"highlight": {
  "title": ["<em>Elasticsearch</em> 역인덱스 원리"],
  "content": ["<em>Elasticsearch</em>는 역인덱스를 사용해..."]
}
```

---

## 이 프로젝트의 HighlightQuery

`ElasticsearchSearchService.java`:

```java
List<HighlightField> highlightFields = List.of(
        new HighlightField("title"),
        new HighlightField("content")
);
HighlightParameters params = HighlightParameters.builder()
        .withPreTags("<em>")
        .withPostTags("</em>")
        .withNumberOfFragments(3)
        .build();
HighlightQuery highlightQuery = new HighlightQuery(
        new Highlight(params, highlightFields), Post.class);
```

결과에서 하이라이트 추출:
```java
List<String> titleHighlights = hit.getHighlightField("title");
// → ["<em>Elasticsearch</em> 역인덱스 원리"]
```

---

## Completion Suggester 자동완성

검색창 자동완성 구현. 특수 필드 타입 `completion` 사용.

### 매핑 설정

```json
PUT /posts
{
  "mappings": {
    "properties": {
      "title_suggest": {
        "type": "completion"
      }
    }
  }
}
```

### 색인

```json
POST /posts/_doc
{
  "title": "Spring Boot 입문",
  "title_suggest": {
    "input": ["Spring Boot 입문", "Spring Boot", "스프링 부트"]
  }
}
```

### 자동완성 쿼리

```json
GET /posts/_search
{
  "_source": false,
  "suggest": {
    "title_autocomplete": {
      "prefix": "Spr",
      "completion": {
        "field": "title_suggest",
        "size": 5
      }
    }
  }
}
```

응답에서 `suggest.title_autocomplete[0].options`에 자동완성 후보 목록 반환.

---

## 다음 단계

→ [14. 인덱스 생명주기 관리 (ILM)](index-lifecycle)
