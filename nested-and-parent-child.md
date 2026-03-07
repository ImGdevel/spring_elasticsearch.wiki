# nested와 parent-child 관계

## 핵심 질문
**1:N 관계를 nested vs parent-child vs 비정규화로 모델링**

---

## 문제: 배열 객체의 함정

```json
// 이런 도큐먼트를 색인하면:
{
  "title": "Spring Boot 가이드",
  "comments": [
    { "author": "alice", "text": "좋은 글이에요" },
    { "author": "bob",   "text": "도움이 됐습니다" }
  ]
}
```

기본 object 타입에서는 배열 내 객체의 필드가 **평탄화(flatten)**됨:
```
comments.author: ["alice", "bob"]
comments.text:   ["좋은 글이에요", "도움이 됐습니다"]
```

`author=alice`이고 `text="도움이 됐습니다"` 조건 쿼리 → **잘못된 히트** 발생 (서로 다른 댓글의 필드가 섞임)

---

## 해결책 1: nested 타입

배열 내 각 객체를 독립적인 히든 도큐먼트로 저장.

```json
PUT /posts
{
  "mappings": {
    "properties": {
      "comments": {
        "type": "nested",
        "properties": {
          "author": { "type": "keyword" },
          "text":   { "type": "text" }
        }
      }
    }
  }
}
```

```json
// nested 쿼리
GET /posts/_search
{
  "query": {
    "nested": {
      "path": "comments",
      "query": {
        "bool": {
          "must": [
            { "term": { "comments.author": "alice" } },
            { "match": { "comments.text": "좋은" } }
          ]
        }
      }
    }
  }
}
```

**단점**: 업데이트 시 도큐먼트 전체 재색인 필요.

---

## 해결책 2: parent-child 관계

부모/자식 도큐먼트를 별도로 저장, 같은 샤드에 배치.

```json
PUT /content
{
  "mappings": {
    "properties": {
      "join_field": {
        "type": "join",
        "relations": { "post": "comment" }
      }
    }
  }
}

// 부모 (post)
POST /content/_doc/1
{ "title": "Spring Boot 가이드", "join_field": "post" }

// 자식 (comment) - routing=부모ID 필수
POST /content/_doc/2?routing=1
{ "text": "좋은 글", "author": "alice", "join_field": { "name": "comment", "parent": "1" } }
```

**장점**: 자식만 독립 업데이트 가능.
**단점**: 쿼리 복잡, 같은 샤드 배치 필요, 성능 오버헤드.

---

## 해결책 3: 비정규화 (권장)

검색 성능이 최우선이라면 중복을 감수하고 플랫 구조로 설계.

```json
// 별도 comments 인덱스
{
  "postId": "1",
  "postTitle": "Spring Boot 가이드",  // 비정규화
  "author": "alice",
  "text": "좋은 글이에요"
}
```

**권장**: 대부분의 경우 비정규화가 가장 단순하고 성능이 좋음.
nested나 parent-child는 정말 필요한 경우에만 사용.

---

## 선택 기준

| 방식 | 적합한 경우 |
|---|---|
| 비정규화 | 읽기 중심, 데이터 중복 허용 |
| nested | 배열 내 객체 독립 쿼리 필요, 업데이트 드물음 |
| parent-child | 자식만 빈번히 업데이트, 1:수천 관계 |

---

## 다음 단계

→ [18. 모니터링](monitoring)
