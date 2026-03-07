# Elasticsearch 개요
## 핵심 질문
**Elasticsearch는 왜 필요한가? RDBMS와 무엇이 다른가?**

---

## Elasticsearch가 해결하는 문제

RDBMS의 `LIKE '%keyword%'` 검색은 세 가지 근본적인 한계가 있다.

| 한계 | 원인 | 결과 |
|---|---|---|
| 느린 속도 | 인덱스 사용 불가, 풀테이블 스캔 | 대용량 데이터에서 수초 이상 |
| 형태소 처리 없음 | 문자열 패턴 매칭만 | "검색하다" ≠ "검색" |
| 관련도 점수 없음 | 단순 일치/불일치 | 가장 관련 높은 결과를 상단 배치 불가 |

Elasticsearch는 **역인덱스(inverted index)** 기반으로 이 세 가지를 모두 해결한다.

---

## RDBMS vs Elasticsearch 대응 개념

| RDBMS | Elasticsearch | 비고 |
|---|---|---|
| Database | Cluster | 최상위 단위 |
| Table | Index | 데이터 저장 단위 |
| Row | Document | JSON 형태 |
| Column | Field | 타입 정보 포함 |
| Schema | Mapping | 필드 타입 + 분석기 설정 |
| SQL SELECT | Search API | DSL(JSON) 기반 |

---

## Elasticsearch의 강점

1. **전문 검색(Full-text Search)**: 형태소 분해 후 역인덱스 조회 → 밀리초 단위
2. **관련도 점수**: BM25 알고리즘으로 가장 관련 높은 결과를 상단 배치
3. **분산 확장**: 데이터를 샤드로 분산, 노드 추가로 수평 확장
4. **근사 검색**: fuzzy 쿼리로 오타 허용 ("Sping" → "Spring" 히트)
5. **집계 분석**: 검색 + 집계를 하나의 쿼리에서 처리

---

## 이 프로젝트에서의 역할

```
elasticsearch-study (port 8080)    ← ES 기반 검색
elasticsearch-vs-rdb (port 8081)   ← JPA LIKE 검색 (한계 체감)
```

`GET /api/posts/search?keyword=Spring`을 두 앱에 동시에 보내 차이를 직접 확인한다.
→ [20. Elasticsearch vs RDBMS 비교](elasticsearch-vs-rdb) 참고

---

## 다음 단계

→ [02. 핵심 개념: 인덱스/도큐먼트/샤드/레플리카](core-concepts)
