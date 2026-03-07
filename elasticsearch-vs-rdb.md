# Elasticsearch vs RDBMS 비교

## 확인 포인트
**JPA LIKE vs ES NativeQuery 비교, 두 앱 동시 실행으로 체감**

---

## 두 앱 동시 실행

```bash
# Terminal 1: ES 기반 검색 (port 8080)
./gradlew :elasticsearch-study:bootRun

# Terminal 2: JPA LIKE 검색 (port 8081)
./gradlew :elasticsearch-vs-rdb:bootRun
```

동일한 키워드로 두 엔드포인트에 요청:

```bash
# ES 검색
curl "http://localhost:8080/api/posts/search?keyword=Spring"

# JPA LIKE 검색
curl "http://localhost:8081/api/posts/search?keyword=Spring"
```

---

## 비교 포인트

### 1. 한국어 형태소 처리

```bash
# "개발하다" 검색 시
curl "http://localhost:8080/api/posts/search?keyword=개발하다"
# ES: "개발" 토큰을 포함하는 포스트 히트 (nori 어근 추출)

curl "http://localhost:8081/api/posts/search?keyword=개발하다"
# JPA: "개발하다" 문자열이 그대로 포함된 포스트만 히트 (거의 없음)
```

### 2. 관련도 점수

```json
// ES 응답: score 필드 존재
{ "score": 2.456, "title": "Spring Boot 입문 가이드", ... }

// JPA 응답: score 항상 0.0
{ "score": 0.0, "title": "Spring Boot 입문 가이드", ... }
```

### 3. 하이라이트

```json
// ES 응답: 매칭 키워드 강조
{ "highlightedTitle": "<em>Spring</em> Boot 입문 가이드" }

// JPA 응답: null
{ "highlightedTitle": null }
```

---

## 기능 비교 표

| 기능 | Elasticsearch | JPA (RDBMS) |
|---|---|---|
| 전문 검색 | ✅ 역인덱스 + BM25 | ⚠️ LIKE (인덱스 미사용) |
| 한국어 형태소 | ✅ nori 분석기 | ❌ |
| 관련도 점수 | ✅ | ❌ |
| 하이라이트 | ✅ | ❌ |
| 집계(통계) | ✅ Aggregation | ⚠️ GROUP BY (데이터 이동 필요) |
| 오타 허용 | ✅ fuzzy | ❌ |
| 대용량 성능 | ✅ 수평 확장 | ⚠️ 샤딩 필요 |
| ACID 트랜잭션 | ❌ | ✅ |
| 복잡한 조인 | ❌ | ✅ |
| 데이터 정합성 | ⚠️ Near Real-Time | ✅ 즉시 일관성 |

---

## ES를 선택해야 하는 경우

- 사용자가 자연어로 검색하는 경우 (쇼핑몰, 블로그, 뉴스)
- 검색 결과에 관련도 순 정렬이 필요한 경우
- 대량의 로그/이벤트 데이터 분석 (ELK 스택)
- 오타 허용, 자동완성, 하이라이트가 필요한 경우

## RDBMS를 유지해야 하는 경우

- 트랜잭션 보장이 필요한 비즈니스 로직 (주문, 결제)
- 복잡한 조인이 필요한 데이터 관계
- 강한 일관성이 필요한 경우

**실무 패턴**: RDBMS(원본 데이터) + ES(검색 인덱스) 조합.
RDBMS에 쓰고 ES로 동기화 (CDC, 이벤트 기반).

---

## 로드맵 완료

20개 문서를 통해 Elasticsearch의 기초부터 운영까지 학습했다.
다음 단계: `docs/solved/`에 실습 중 발견한 문제와 해결 과정을 직접 기록해보자.
