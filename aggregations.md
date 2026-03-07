# Aggregation 집계

## 핵심 질문
**terms/date_histogram/range 집계로 분석 쿼리 구성**

---

## 집계 분류

| 종류 | 설명 | SQL 대응 |
|---|---|---|
| **Bucket** | 조건으로 버킷(그룹) 생성 | GROUP BY |
| **Metric** | 버킷 내 수치 계산 | AVG, MAX, SUM |
| **Pipeline** | 다른 집계 결과를 입력으로 사용 | - |

---

## terms 집계

keyword 필드의 값별 도큐먼트 수 집계.

```json
GET /posts/_search
{
  "size": 0,
  "aggs": {
    "by_author": {
      "terms": { "field": "author", "size": 10 }
    },
    "by_tag": {
      "terms": { "field": "tags", "size": 20 }
    }
  }
}
```

`size: 0`: 검색 결과 없이 집계 결과만 반환 (성능 최적화).

---

## date_histogram 집계

날짜 필드를 구간별로 집계.

```json
GET /posts/_search
{
  "size": 0,
  "aggs": {
    "posts_per_month": {
      "date_histogram": {
        "field": "createdAt",
        "calendar_interval": "month",
        "format": "yyyy-MM"
      }
    }
  }
}
```

`calendar_interval`: `year`, `quarter`, `month`, `week`, `day`, `hour`

---

## range 집계

숫자 범위별 버킷 생성.

```json
GET /posts/_search
{
  "size": 0,
  "aggs": {
    "view_ranges": {
      "range": {
        "field": "viewCount",
        "ranges": [
          { "to": 100 },
          { "from": 100, "to": 1000 },
          { "from": 1000 }
        ]
      }
    }
  }
}
```

---

## 중첩 집계: bucket + metric

```json
GET /posts/_search
{
  "size": 0,
  "aggs": {
    "by_author": {
      "terms": { "field": "author" },
      "aggs": {
        "avg_views": {
          "avg": { "field": "viewCount" }
        }
      }
    }
  }
}
```

결과: 저자별 평균 조회수 → SQL의 `SELECT author, AVG(viewCount) FROM posts GROUP BY author`

---

## 검색 + 집계 동시 실행

ES의 강점: 하나의 요청에서 검색 + 집계를 동시 처리.

```json
GET /posts/_search
{
  "query": { "match": { "title": "Spring" } },
  "aggs": {
    "by_tag": { "terms": { "field": "tags" } }
  }
}
```

"Spring" 검색 결과에서 태그 분포를 한 번에 확인.

---

## 다음 단계

→ [12. 페이지네이션과 정렬](pagination-and-sorting)
