# range/fuzzy/wildcard 쿼리

## 핵심 질문
**숫자/날짜 범위, 오타 허용(fuzzy), 와일드카드 성능 주의사항**

---

## range 쿼리

숫자, 날짜 범위 조회에 사용. filter context에 두면 캐싱 효율적.

```json
GET /posts/_search
{
  "query": {
    "bool": {
      "filter": [
        {
          "range": {
            "viewCount": { "gte": 100, "lte": 1000 }
          }
        },
        {
          "range": {
            "createdAt": {
              "gte": "2025-01-01",
              "lte": "now",
              "format": "yyyy-MM-dd"
            }
          }
        }
      ]
    }
  }
}
```

`now`, `now-7d`, `now/d` 같은 날짜 수식 지원.

---

## fuzzy 쿼리

오타를 허용하는 검색. 편집 거리(Levenshtein distance) 기반.

```json
GET /posts/_search
{
  "query": {
    "fuzzy": {
      "title": {
        "value": "Sping",     // "Spring"의 오타
        "fuzziness": "AUTO"   // 문자열 길이에 따라 자동 설정
      }
    }
  }
}
```

| fuzziness | 의미 |
|---|---|
| `0` | 오타 허용 없음 (exact) |
| `1` | 1글자 차이 허용 |
| `2` | 2글자 차이 허용 |
| `AUTO` | 길이 0-2: 0, 3-5: 1, 6+: 2 |

match 쿼리에서도 `fuzziness` 파라미터 지원:
```json
{ "match": { "title": { "query": "Sping", "fuzziness": "AUTO" } } }
```

---

## wildcard 쿼리

패턴 매칭. `*`(0개 이상), `?`(1개 문자).

```json
GET /posts/_search
{
  "query": {
    "wildcard": {
      "author": { "value": "dev*" }
    }
  }
}
```

### 성능 주의사항

| 패턴 | 성능 | 이유 |
|---|---|---|
| `dev*` (접두사) | 비교적 양호 | 역인덱스 범위 스캔 |
| `*dev` (접미사) | **매우 느림** | 전체 역인덱스 스캔 |
| `*dev*` (포함) | **매우 느림** | 전체 역인덱스 스캔 |

**권장**: 가능하면 wildcard 대신 `match`나 `prefix` 쿼리 사용.
`allow_leading_wildcard: false` 설정으로 접두사 와일드카드 차단 가능.

---

## 다음 단계

→ [11. Aggregation 집계](aggregations)
