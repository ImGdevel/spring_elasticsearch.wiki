# Phase 4~5 실행 트러블슈팅 기록

> 날짜: 2026-02-26
> 대상: `docker compose up` + `bootRun` + 통합 테스트 실행 중 발생한 문제들

---

## 문제 1. nori 분석기를 인식하지 못함

### 증상

앱 기동 시 인덱스 생성 단계에서 즉시 실패:

```
Caused by: co.elastic.clients.elasticsearch._types.ElasticsearchException:
  [es/indices.create] failed: [illegal_argument_exception]
  Unknown filter type [nori_part_of_speech] for [nori_part_of_speech]
```

### 원인

공식 Elasticsearch Docker 이미지(`docker.elastic.co/elasticsearch/elasticsearch:8.13.0`)에는
`analysis-nori` 플러그인이 **기본 포함되어 있지 않다**.

확인:
```bash
docker exec spring-elasticsearch-elasticsearch-1 elasticsearch-plugin list
# 출력 없음 (플러그인 없음)
```

공식 문서에는 "bundled plugin"이라고 표현하지만, 8.x 기준으로 별도 설치가 필요하다.

### 해결

nori 플러그인을 설치한 커스텀 이미지를 빌드:

**`Dockerfile.elasticsearch`**:
```dockerfile
FROM docker.elastic.co/elasticsearch/elasticsearch:8.13.0
RUN elasticsearch-plugin install --batch analysis-nori
```

**`docker-compose.yml`**:
```yaml
elasticsearch:
  build:
    context: .
    dockerfile: Dockerfile.elasticsearch
  # image: ... 를 제거하고 build로 교체
```

```bash
docker compose build   # 이미지 빌드 (최초 1회, ~10초)
docker compose up -d
```

플러그인 설치 확인:
```bash
docker exec spring-elasticsearch-elasticsearch-1 elasticsearch-plugin list
# analysis-nori
```

### 배운 점

**번들드(bundled) ≠ 기본 설치(pre-installed)**

Elastic 공식 문서에서 "bundled"는 별도 저장소 없이 설치 가능하다는 의미이지,
Docker 이미지에 미리 설치된 것은 아니다.

nori 외에도 `analysis-icu`, `analysis-kuromoji` 등 언어 분석기들은 모두 별도 설치 필요.

---

## 문제 2. 검색 API 호출 시 `MappingException: Parameter does not have a name`

### 증상

앱 기동은 성공하고 샘플 데이터 색인(`DataInitializer`)도 완료됐지만,
`GET /api/posts/search` 요청 시 500 에러:

```
org.springframework.data.mapping.MappingException:
  Parameter org.springframework.data.mapping.Parameter@5f889cf5
  does not have a name
```

### 원인

Spring Data Elasticsearch가 ES 응답 JSON을 `Post` 객체로 역직렬화할 때
생성자 파라미터 이름을 찾지 못했다.

`Post.java`의 구조:

```java
@Getter
@Builder             // 전체 인자 생성자를 내부적으로 생성하지만
@Document(...)       // 파라미터 이름 정보가 런타임에 없음
public class Post {
    private String id;
    private String title;
    // ...
}
```

`@Builder`만 있으면 역직렬화에 필요한 기본 생성자(no-args constructor)가 없다.
Spring Data는 기본 생성자 또는 파라미터 이름이 있는 생성자 둘 중 하나가 필요하다.

Java 컴파일러는 기본적으로 생성자 파라미터 이름을 바이트코드에 보존하지 않는다.
(`-parameters` 플래그를 주면 보존되지만 이 프로젝트에서는 미설정)

### 해결

`Post.java`에 `@NoArgsConstructor`와 `@AllArgsConstructor` 추가:

```java
@Getter
@Builder
@NoArgsConstructor    // 역직렬화용 기본 생성자
@AllArgsConstructor   // @Builder가 필요로 하는 전체 인자 생성자
@Document(indexName = "posts")
public class Post { ... }
```

`@Builder` + `@NoArgsConstructor`만 쓰면 Lombok이 충돌한다.
`@Builder`는 내부적으로 전체 인자 생성자를 생성하는데, `@NoArgsConstructor`가 있으면
Lombok이 혼동하기 때문에 `@AllArgsConstructor`를 함께 명시해야 한다.

### 배운 점

Spring Data 계열 (JPA, Elasticsearch, MongoDB 등)에서 엔티티/도큐먼트 클래스에
`@Builder`만 쓰면 역직렬화가 실패한다. 세트로 기억:

```java
@Builder
@NoArgsConstructor
@AllArgsConstructor
```

JPA `@Entity`에서는 기본 생성자가 없으면 JPA 스펙 위반이라 빌드 단계에서 경고가 뜨지만,
Spring Data ES는 런타임에야 실패하기 때문에 더 늦게 발견된다.

---

## 문제 3. `LocalDateTime` ↔ ES `date` 포맷 변환 실패

### 증상 A: 색인 시 파싱 실패

```
co.elastic.clients.elasticsearch._types.ElasticsearchException:
  failed to parse field [createdAt] of type [date] in document.
  Preview of field's value: '2026-02-26T10:31:42.892'
```

### 증상 B: 조회 시 변환 실패

```
org.springframework.data.elasticsearch.core.convert.ConversionException:
  Unable to convert value '2026-02-26' to java.time.LocalDateTime for property 'createdAt'
```

### 원인

`LocalDateTime`과 ES `date` 타입 사이의 포맷 불일치.

**시도 1**: `@Field(type = FieldType.Date)` — 포맷 미지정
- ES 기본 date 포맷: `strict_date_optional_time||epoch_millis`
- `strict_date_optional_time`은 timezone 정보를 포함한 포맷
- Java의 `LocalDateTime.now()`은 timezone 없이 `2026-02-26T10:31:42.892` 형태로 직렬화
- 불일치 → 증상 B 발생

**시도 2**: `@Field(type = FieldType.Date, format = DateFormat.date_time)`
- `date_time` 포맷 = `yyyy-MM-dd'T'HH:mm:ss.SSSZZ` (timezone 포함)
- ES가 이 포맷으로 저장하지만, 읽을 때 `LocalDateTime`이 timezone offset을 처리 못함
- `UnsupportedTemporalTypeException: Unsupported field: OffsetSeconds`

**시도 3**: `@Field(format = {}, pattern = "yyyy-MM-dd'T'HH:mm:ss.SSS")`
- 커스텀 패턴으로 timezone 제거
- `LocalDateTime.now()`가 반환하는 정밀도가 시스템마다 다름 (나노초까지 가능)
- `2026-02-26T10:31:42.892123456` 형태면 `SSS` 패턴과 불일치 가능성

### 해결

`LocalDateTime` → **`Instant`** 로 타입 변경 + `epoch_millis` 포맷 사용:

**`Post.java`**:
```java
// Before
@Field(type = FieldType.Date)
private LocalDateTime createdAt;

// After
@Field(type = FieldType.Date, format = DateFormat.epoch_millis)
private Instant createdAt;
```

**`mappings.json`**:
```json
"createdAt": {
  "type": "date",
  "format": "epoch_millis"
}
```

**`ElasticsearchSearchService.java`**:
```java
// Before
.createdAt(LocalDateTime.now())

// After
.createdAt(Instant.now())
```

`epoch_millis`는 날짜를 Unix 타임스탬프(Long)로 저장한다.
timezone 개념이 없어 `Instant`와 1:1 대응되며, 파싱 실패 가능성이 없다.

### 추가 조치: 인덱스 재생성

매핑 변경 후에는 기존 인덱스를 삭제하고 앱을 재기동해야 한다.
인덱스 매핑은 생성 시 확정되고 이후 변경이 불가하기 때문이다.

```bash
# 기존 인덱스 삭제
curl -X DELETE http://localhost:9200/posts

# 앱 재기동 (DataInitializer가 인덱스 재생성 + 데이터 재색인)
./gradlew :elasticsearch-study:bootRun
```

### 배운 점

ES date 타입에 Java 날짜 타입 매핑 기준:

| Java 타입 | 권장 ES 포맷 | 이유 |
|---|---|---|
| `Instant` | `epoch_millis` | timezone 명확, Long 저장으로 파싱 실패 없음 |
| `ZonedDateTime` | `DateFormat.date_time` | timezone 포함 ISO 8601 |
| `LocalDate` | `DateFormat.date` | 날짜만, timezone 무관 |
| `LocalDateTime` | **비권장** | timezone 정보 없어 ES와 불일치 위험 |

**결론**: ES에 날짜를 저장할 때는 `LocalDateTime` 대신 `Instant`를 쓰는 것이 가장 안전하다.

---

## 문제 4. 통합 테스트에서 nori 플러그인 없음 오류

### 증상

`./gradlew :elasticsearch-study:test` 실행 시 앱 기동과 동일한 nori 오류 반복:

```
Unknown filter type [nori_part_of_speech] for [nori_part_of_speech]
```

### 원인

통합 테스트(`PostSearchIntegrationTest`)는 `ElasticsearchContainer`를 통해
`docker.elastic.co/elasticsearch/elasticsearch:8.13.0` 이미지를 직접 pull해서 실행한다.

`docker compose build`로 만든 커스텀 이미지는 Testcontainers가 모르는 상태.

```java
// Before: 공식 이미지 → nori 없음
new ElasticsearchContainer("docker.elastic.co/elasticsearch/elasticsearch:8.13.0")
```

### 해결

Testcontainers에서 로컬 빌드한 커스텀 이미지를 사용:

```java
// After: docker compose build로 만든 커스텀 이미지 (nori 포함)
new GenericContainer<>("spring-elasticsearch-elasticsearch:latest")
    .withEnv("discovery.type", "single-node")
    .withEnv("xpack.security.enabled", "false")
    .withEnv("ES_JAVA_OPTS", "-Xms256m -Xmx256m")
    .withExposedPorts(9200)
    .waitingFor(new HttpWaitStrategy()
            .forPort(9200)
            .forPath("/_cluster/health")
            .withStartupTimeout(Duration.ofMinutes(2)));
```

`ElasticsearchContainer` → `GenericContainer` 로 변경한 이유:
- `ElasticsearchContainer`는 이미지 이름에서 ES 버전을 파싱하는 로직이 있어
  커스텀 이미지명(`spring-elasticsearch-elasticsearch:latest`)을 처리하지 못할 수 있음
- `GenericContainer`는 컨테이너 설정을 직접 제어하므로 커스텀 이미지에 안전

호스트 주소도 수동으로 조합:
```java
// ElasticsearchContainer::getHttpHostAddress 대신
() -> "http://" + elasticsearch.getHost() + ":" + elasticsearch.getMappedPort(9200)
```

### 사전 조건

테스트 실행 전 반드시 커스텀 이미지를 빌드해야 한다:

```bash
docker compose build          # spring-elasticsearch-elasticsearch:latest 생성
./gradlew :elasticsearch-study:test
```

이미지가 없으면 `ImageNotFoundException`으로 테스트 실패.

### 배운 점

플러그인이 필요한 ES 통합 테스트는 두 가지 방법 중 선택:

| 방법 | 장점 | 단점 |
|---|---|---|
| 커스텀 이미지 | 운영과 동일 환경 | 사전 빌드 필요 |
| 플러그인 없이 테스트 | 이미지 그대로 사용 | nori 기능 검증 불가 |

팀 프로젝트라면 커스텀 이미지를 Docker Hub 또는 사내 레지스트리에 push해두면
모든 개발자가 `docker compose build` 없이 테스트 가능.

---

## 최종 테스트 결과

```
PostSearchIntegrationTest > 키워드로 한국어 전문 검색 PASSED
PostSearchIntegrationTest > author 필터 + 키워드 조합 검색 PASSED
PostSearchIntegrationTest > 태그 필터 검색 PASSED
PostSearchIntegrationTest > 하이라이트 결과 포함 확인 PASSED
BUILD SUCCESSFUL
```

---

## 요약

| # | 문제 | 핵심 원인 | 해결 |
|---|---|---|---|
| 1 | nori 분석기 미인식 | 공식 이미지에 analysis-nori 미포함 | `Dockerfile.elasticsearch` + `docker compose build` |
| 2 | `MappingException: parameter has no name` | `Post`에 `@NoArgsConstructor` 누락 | `@NoArgsConstructor` + `@AllArgsConstructor` 추가 |
| 3 | `LocalDateTime` 날짜 변환 실패 | timezone 없는 타입 ↔ timezone 포함 포맷 불일치 | `Instant` + `epoch_millis` 사용 |
| 4 | 통합 테스트 nori 오류 | Testcontainers가 기본 이미지 사용 | `GenericContainer` + 커스텀 이미지 참조 |
