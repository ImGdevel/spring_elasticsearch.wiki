# 역인덱스 원리

## 핵심 질문
**역인덱스가 LIKE보다 빠른 이유는?**

---

## 정방향 인덱스 vs 역인덱스

**정방향 인덱스 (RDBMS B-Tree)**
```
문서ID → 내용
1 → "Spring Boot 입문 가이드"
2 → "Elasticsearch 검색 최적화"
```
"Spring"을 찾으려면 모든 문서를 순차 스캔 (LIKE '%Spring%' = 풀테이블 스캔)

**역인덱스 (Elasticsearch)**
```
토큰 → 문서ID 목록
"spring" → [1, 3, 7]
"boot"   → [1, 5]
"elasticsearch" → [2, 8]
```
"Spring"을 찾으면 역인덱스에서 즉시 `[1, 3, 7]` 반환 → O(1)에 가까운 속도

---

## 색인(Indexing) 과정

문서를 저장할 때 분석기(Analyzer)가 텍스트를 처리한다.

```
원문: "Spring Boot로 웹 애플리케이션 개발하기"
     ↓ Tokenizer (형태소 분해)
["Spring", "Boot", "로", "웹", "애플리케이션", "개발", "하기"]
     ↓ Filter (소문자화, 불용어 제거 등)
["spring", "boot", "웹", "애플리케이션", "개발"]
     ↓ 역인덱스에 저장
```

nori 분석기는 한국어 형태소를 분해한다:
```
"검색하다" → ["검색", "하다"]  (어근 추출)
"애플리케이션" → ["애플리케이션"]
```

---

## Kibana Dev Tools로 분석기 테스트

```json
POST /posts/_analyze
{
  "analyzer": "nori",
  "text": "Elasticsearch로 한국어 검색 최적화하기"
}
```

응답에서 실제 토큰 목록을 확인하면 검색이 왜 그렇게 동작하는지 이해할 수 있다.

---

## text vs keyword 필드의 역인덱스 차이

| 필드 타입 | 분석기 적용 | 역인덱스 내용 | 사용 목적 |
|---|---|---|---|
| `text` | O (nori, standard 등) | 토큰 분해 후 저장 | 전문 검색 (match 쿼리) |
| `keyword` | X (있는 그대로) | 전체 문자열 | exact match, 집계, 정렬 |

`author` 필드가 keyword인 이유: "devon"으로 정확히 필터링하고 집계에 사용하기 위함.

---

## 다음 단계

→ [04. 로컬 실행: docker-compose (ES + Kibana)](local-dev-docker)
