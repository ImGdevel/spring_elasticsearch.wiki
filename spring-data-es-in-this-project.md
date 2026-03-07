# 이 프로젝트의 Spring Data ES 코드 읽기

## 핵심 질문
**Strategy 패턴이 왜 여기 어울리나? Testcontainers를 왜 쓰나?**

---

## 프로젝트 구조 한눈에 보기

```
elasticsearch-core (java-library)
├── Post.java              ← @Document: ES 도큐먼트 정의
├── SearchService.java     ← 전략 인터페이스
└── dto/                   ← SearchRequest, SearchResult

elasticsearch-study (port 8080)
├── ElasticsearchSearchService.java  ← ES 구현체 (@ConditionalOnProperty)
└── PostRepository.java              ← ElasticsearchRepository (CRUD)

elasticsearch-vs-rdb (port 8081)
└── JpaSearchService.java  ← JPA 구현체 (LIKE 검색)
```

---

## Strategy 패턴 적용 이유

kafka 프로젝트의 `MessagePublisher` 패턴과 동일:
- `SearchService` 인터페이스 하나로 두 구현체를 교체 가능
- `PostController`는 구현체를 알 필요 없음
- `app.search.type` 프로퍼티 하나로 동작 전환

```java
// elasticsearch-study: application.yaml
app.search.type: elasticsearch  → ElasticsearchSearchService

// elasticsearch-vs-rdb: application.yaml
app.search.type: jpa            → JpaSearchService
```

`@ConditionalOnProperty`가 이 선택을 담당.

---

## ElasticsearchRepository vs ElasticsearchOperations

| | ElasticsearchRepository | ElasticsearchOperations |
|---|---|---|
| 용도 | 단순 CRUD | 복잡한 쿼리 |
| BoolQuery | 불가 | 가능 |
| Highlight | 불가 | 가능 |
| Aggregation | 불가 | 가능 |
| 코드량 | 적음 | 많음 |

이 프로젝트:
- `PostRepository`: save, findById (CRUD)
- `ElasticsearchOperations`: BoolQuery + Highlight 검색

---

## Testcontainers를 쓰는 이유

| | Kafka | Elasticsearch |
|---|---|---|
| 임베디드 방식 | `@EmbeddedKafka` | **없음** (7.x에서 제거) |
| 테스트 방법 | 인메모리 브로커 | 실제 ES 컨테이너 필요 |
| Docker 필요 여부 | 불필요 | **필수** |

```java
@Testcontainers
class PostSearchIntegrationTest {
    @Container
    static ElasticsearchContainer es =
        new ElasticsearchContainer("docker.elastic.co/elasticsearch/elasticsearch:8.13.0")
            .withEnv("xpack.security.enabled", "false");

    @DynamicPropertySource
    static void override(DynamicPropertyRegistry r) {
        r.add("spring.elasticsearch.uris", es::getHttpHostAddress);
    }
}
```

`@DynamicPropertySource`: 컨테이너가 할당받은 랜덤 포트를 Spring 설정에 동적 주입.

---

## 다음 단계

→ [08. 쿼리 타입: match vs term vs match_phrase](query-types-match-term)
