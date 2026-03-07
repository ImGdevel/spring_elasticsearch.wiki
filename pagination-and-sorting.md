# 페이지네이션과 정렬

## 핵심 질문
**from/size 10,000건 한계, search_after로 깊은 페이지 처리**

---

## from/size 기본 페이지네이션

```json
GET /posts/_search
{
  "from": 0,   // 시작 오프셋
  "size": 10,  // 반환 건수
  "query": { "match_all": {} }
}
```

Spring Data ES에서:
```java
NativeQuery.builder()
    .withPageable(PageRequest.of(page, size))
    .build();
```

---

## from/size의 10,000건 한계

ES 기본값: `index.max_result_window = 10000`

- `from=9990, size=10` → 마지막 페이지 (총 10,000건까지만)
- `from=10000` → **에러**: `Result window is too large`

**이유**: 분산 환경에서 각 샤드가 `from + size` 건을 모두 가져와 코디네이터 노드에서 병합.
페이지가 깊어질수록 메모리/네트워크 비용이 선형 증가.

---

## search_after: 깊은 페이지 처리

커서 기반 페이지네이션. 이전 페이지의 마지막 도큐먼트 값을 기준으로 다음 페이지 조회.

```json
// 1페이지
GET /posts/_search
{
  "size": 10,
  "sort": [
    { "createdAt": "desc" },
    { "_id": "asc" }          // 동점 정렬 기준 (유일성 보장)
  ]
}

// 2페이지: 이전 응답의 마지막 항목의 sort 값을 search_after에 전달
GET /posts/_search
{
  "size": 10,
  "sort": [
    { "createdAt": "desc" },
    { "_id": "asc" }
  ],
  "search_after": ["2025-01-15T10:00:00", "abc123"]
}
```

**주의사항**:
- 반드시 정렬 기준이 필요
- 정렬 기준에 유일한 필드(_id 등) 포함 필수 (동점 시 일관성 보장)
- 이전 페이지로 이동 불가 (단방향)

---

## 정렬

```json
GET /posts/_search
{
  "sort": [
    { "_score": "desc" },          // 관련도 점수 (기본)
    { "viewCount": "desc" },       // 숫자 내림차순
    { "createdAt": "desc" }        // 날짜 내림차순
  ]
}
```

**주의**: text 필드는 정렬 불가. keyword 또는 multi-field의 `.keyword` 사용.

---

## from/size vs search_after 비교

| | from/size | search_after |
|---|---|---|
| 최대 범위 | 10,000건 | 무제한 |
| 이전 페이지 | 가능 | 불가 |
| 성능 | 깊은 페이지에서 저하 | 일정 |
| 적합한 경우 | 일반 페이지 UI | 무한 스크롤, 대량 Export |

---

## 다음 단계

→ [13. 하이라이트와 Suggest 자동완성](highlight-and-suggest)
