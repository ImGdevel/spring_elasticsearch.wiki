# 초기 세팅 트러블슈팅 기록

> 날짜: 2026-02-25
> 대상: `spring-elasticsearch` 프로젝트 초기 구성 중 발생한 문제들

---

## 문제 1. `elasticsearch-vs-rdb` 앱 기동 시 ES 연결 오류

### 증상

```
elasticsearch-vs-rdb` 앱을 `./gradlew :elasticsearch-vs-rdb:bootRun`으로 실행하면
ES에 연결을 시도하다 기동 실패:

org.springframework.beans.factory.BeanCreationException:
  Error creating bean with name 'elasticsearchClient'
  Connection refused: localhost/127.0.0.1:9200
```

### 원인

`elasticsearch-core`의 `build.gradle`에서 `spring-boot-starter-data-elasticsearch`를 **`api` 스코프**로 선언했다.

```groovy
// elasticsearch-core/build.gradle
api 'org.springframework.boot:spring-boot-starter-data-elasticsearch'
```

`api` 스코프는 의존성을 하위 모듈의 compile classpath에 **노출**한다.
→ `elasticsearch-vs-rdb`도 클래스패스에 `spring-data-elasticsearch`가 포함됨
→ Spring Boot AutoConfiguration이 ES 클라이언트 빈을 생성 시도
→ 로컬에 ES가 뜨지 않은 상태면 연결 실패

**`api`를 쓴 이유**: `Post.java`의 `@Document`, `@Field` 어노테이션이 하위 모듈에서도 컴파일 타임에 보여야 하기 때문. `implementation`으로 바꾸면 하위 모듈에서 컴파일 에러 발생.

### 해결

`elasticsearch-vs-rdb`는 JPA만 쓰므로, ES AutoConfiguration 3개를 명시적으로 제외.

```java
// ElasticsearchVsRdbApplication.java
@SpringBootApplication(exclude = {
        ElasticsearchClientAutoConfiguration.class,
        ElasticsearchDataAutoConfiguration.class,
        ElasticsearchRepositoriesAutoConfiguration.class
})
public class ElasticsearchVsRdbApplication { ... }
```

### 배운 점

`api` vs `implementation` 선택 기준:
- **`api`**: 하위 모듈이 해당 라이브러리의 타입을 **소스코드에서 직접 참조**해야 할 때
- **`implementation`**: 내부 구현에만 사용하고 외부에 노출 불필요할 때

`api` 스코프는 AutoConfiguration도 함께 전파된다는 점을 기억해야 한다.
Spring Boot 앱 모듈에서 불필요한 AutoConfiguration은 반드시 `exclude`로 차단.

---

## 문제 2. 클러스터 상태가 Yellow — 장애인가?

### 증상

```bash
curl http://localhost:9200/_cluster/health
# "status": "yellow"
```

빨간색도 아니고 초록색도 아닌 노란색이라 불안함.

### 원인

Yellow = **Primary Shard 정상, Replica Shard 미할당** 상태.

단일 노드에서 Replica를 할당하려면 Primary와 **다른 노드**가 필요하다.
노드가 하나밖에 없으면 Replica를 배치할 곳이 없어 미할당(UNASSIGNED) 상태가 된다.

```bash
curl http://localhost:9200/_cat/shards/posts?v
# posts  0  p  STARTED    (Primary 정상)
# posts  0  r  UNASSIGNED (Replica 미할당 — 단일 노드에서 정상)
```

### 해결

단일 노드 개발환경에서는 Yellow가 **정상**이다. 아무 조치 불필요.

운영 환경에서 Green을 원한다면:
```json
PUT /posts/_settings
{
  "number_of_replicas": 0
}
```
→ Replica 0으로 설정하면 Green (단, 고가용성 없음 — 운영 권장 아님)

혹은 노드를 2개 이상으로 구성하면 자동으로 Replica가 배치되어 Green 전환.

### 배운 점

ES 클러스터 상태:
- **Green**: Primary + Replica 모두 정상 할당
- **Yellow**: Primary 정상, Replica 일부 미할당 (단일 노드 개발 환경에서 정상)
- **Red**: Primary 미할당 — 실제 데이터 손실 위험, 즉시 조사 필요

---

## 문제 3. `@Setting` 경로로 nori 분석기가 적용되지 않음

### 증상

```bash
POST /posts/_analyze
{
  "analyzer": "nori",
  "text": "한국어 검색 테스트"
}
# 에러: No analyzer found for [nori]
```

또는 앱 기동 시 인덱스 생성 오류:
```
ElasticsearchStatusException: analyzer [nori] not found
```

### 원인 후보 A: `@Setting` 경로 오타

`Post.java`:
```java
@Setting(settingPath = "elasticsearch/settings.json")
```

이 경로는 **클래스패스 루트 기준** 상대 경로다.
파일 위치: `elasticsearch-core/src/main/resources/elasticsearch/settings.json`

경로가 맞는지 확인:
```bash
# JAR 내부 경로 확인
jar tf elasticsearch-core/build/libs/elasticsearch-core-*.jar | grep settings
# elasticsearch/settings.json 가 보여야 함
```

### 원인 후보 B: `settings.json` JSON 문법 오류

```json
// 잘못된 예 — 마지막 항목 뒤 쉼표
{
  "analysis": {
    "analyzer": {
      "nori": { ... },   ← 뒤에 항목 없는데 쉼표
    }
  }
}
```

ES는 trailing comma를 허용하지 않는다. JSON 검증 후 수정.

### 원인 후보 C: 인덱스가 이미 존재 (설정 변경 미반영)

`@Setting`/`@Mapping`은 **인덱스 최초 생성 시**에만 적용된다.
인덱스가 이미 존재하면 새 설정이 반영되지 않는다.

```bash
# 기존 인덱스 삭제 후 앱 재기동
curl -X DELETE http://localhost:9200/posts
./gradlew :elasticsearch-study:bootRun
```

### 해결 순서

1. 클래스패스 경로 확인 (`jar tf`로 검증)
2. `settings.json` JSON 문법 검증 (JSONLint 등)
3. 기존 인덱스 삭제 후 재기동

### 배운 점

`@Setting`/`@Mapping` 어노테이션 변경 후에는 반드시 인덱스를 삭제하고 재기동해야 한다.
운영 환경에서는 Alias + Reindex 패턴으로 무중단 교체. → [19. 재색인과 Alias](reindex-and-alias)

---

## 문제 4. Testcontainers 테스트 실행 실패

### 증상

```bash
./gradlew :elasticsearch-study:test

org.testcontainers.containers.ContainerLaunchException:
  Container startup failed for image docker.elastic.co/elasticsearch/elasticsearch:8.13.0
```

또는:
```
Could not find a valid Docker environment
```

### 원인

Testcontainers는 **실제 Docker**가 필요하다.
ES 7.x까지 지원하던 `@EmbeddedElasticsearch`는 7.x 이후 공식 지원 중단.
→ 테스트에도 Docker 데몬이 떠 있어야 함

### 해결

```bash
# Docker Desktop 실행 확인
docker ps

# 정상 실행 후 테스트
./gradlew :elasticsearch-study:test
```

CI 환경(GitHub Actions 등)에서는 `docker` 서비스를 명시적으로 활성화해야 한다:

```yaml
# .github/workflows/test.yml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: ./gradlew :elasticsearch-study:test
    # ubuntu-latest에는 Docker가 기본 탑재되어 있어 별도 설정 불필요
```

### Kafka 프로젝트와 비교

| | Kafka | Elasticsearch |
|---|---|---|
| 테스트 방식 | `@EmbeddedKafka` (인메모리) | `@Testcontainers` (Docker) |
| 테스트에 Docker 필요 | ❌ | ✅ |
| 테스트 속도 | 빠름 | 상대적으로 느림 (컨테이너 기동) |
| CI 설정 난이도 | 낮음 | 중간 (Docker 필요) |

### 배운 점

ES 테스트 환경 구성 시 항상 Docker 의존성을 팀/CI와 먼저 공유해야 한다.
컨테이너 재사용으로 속도 개선 가능:
```java
// static 선언으로 테스트 클래스 전체에서 컨테이너 1회만 기동
@Container
static ElasticsearchContainer es = new ElasticsearchContainer(...);
```
`static` 없으면 테스트 메서드마다 컨테이너를 새로 띄워 매우 느려짐.

---

## 문제 5. `text` 필드에 `term` 쿼리를 쓰면 미히트

### 증상

```json
GET /posts/_search
{
  "query": {
    "term": { "title": "Spring Boot" }
  }
}
// hits: 0 — 분명히 "Spring Boot"가 제목인 포스트가 있는데?
```

### 원인

`title`은 `text` 타입 + nori 분석기.
색인 시 "Spring Boot 입문 가이드"는 토큰으로 분해되어 저장된다:
```
["spring", "boot", "입문", "가이드"]
```

`term` 쿼리는 분석기를 적용하지 않고 입력값 그대로 비교한다.
"Spring Boot"(대문자, 공백 포함)를 역인덱스에서 찾으면 → 없음.

### 해결

| 상황 | 사용할 쿼리 |
|---|---|
| text 필드 전문 검색 | `match`, `match_phrase`, `multi_match` |
| keyword 필드 정확 일치 | `term` |
| text 필드 정확 일치 | multi-field의 `title.keyword` + `term` |

```json
// 올바른 방법: text 필드는 match
GET /posts/_search
{
  "query": {
    "match": { "title": "Spring Boot" }
  }
}

// 또는 author(keyword) 필드에 term
GET /posts/_search
{
  "query": {
    "term": { "author": "devon" }
  }
}
```

### 배운 점

ES 쿼리 선택 기준:
- **분석기가 적용된 필드(text)** → 분석기를 통과하는 쿼리(`match` 계열)
- **분석기가 없는 필드(keyword)** → 정확 일치 쿼리(`term`)

`term` 쿼리를 `text` 필드에 쓰면 거의 항상 기대와 다른 결과가 나온다.
디버깅 시 먼저 `_analyze` API로 실제 저장된 토큰을 확인하는 습관을 들일 것.

```json
// 실제 저장된 토큰 확인
POST /posts/_analyze
{
  "field": "title",
  "text": "Spring Boot 입문 가이드"
}
```

---

## 문제 6. `DataInitializer` 실행 후 검색 결과가 0건

### 증상

앱 기동 로그에 "샘플 데이터 20건 색인 완료"가 출력됐는데,
바로 검색하면 0건 반환:

```bash
./gradlew :elasticsearch-study:bootRun
# "샘플 데이터 색인 완료" 출력

curl "http://localhost:8080/api/posts/search?keyword=Spring"
# {"totalHits": 0}
```

### 원인

ES는 기본적으로 **1초마다 refresh**를 수행해 색인된 도큐먼트를 검색 가능하게 만든다.
앱 기동 직후 (refresh 전) 에 검색하면 0건.

Near Real-Time(NRT) 특성상 **색인 후 최대 1초 후**에 검색 가능.

### 해결

1초 기다렸다가 재시도하면 정상 반환.

테스트 코드에서는 `refresh` 호출로 즉시 반영:
```java
// 테스트에서 색인 후 바로 검색할 때
operations.indexOps(Post.class).refresh();
```

또는 `PostSearchIntegrationTest`에서 `@BeforeEach` 이후 `Thread.sleep(1100)`으로 회피 가능하나, `refresh()` 호출이 더 명확.

### 배운 점

ES의 NRT 특성:
- 색인(write) → 메모리 버퍼 → refresh(1초) → 세그먼트 → 검색 가능
- `index.refresh_interval` 설정으로 조정 가능 (기본값 `1s`)
- 테스트에서는 반드시 `refresh()` 호출 후 검색 어서션

---

## 요약

| # | 문제 | 핵심 원인 | 해결 키워드 |
|---|---|---|---|
| 1 | vs-rdb ES 연결 오류 | `api` 스코프 AutoConfiguration 전파 | `@SpringBootApplication(exclude=...)` |
| 2 | 클러스터 Yellow | 단일 노드 Replica 미할당 | 정상 상태 (개발 환경) |
| 3 | nori 분석기 미적용 | 인덱스 기존 캐시, 경로 오타 | 인덱스 삭제 후 재기동 |
| 4 | Testcontainers 실패 | Docker 미실행 | Docker Desktop 실행 확인 |
| 5 | term 쿼리 미히트 | text 필드에 분석 없는 쿼리 적용 | `match` 쿼리 사용 |
| 6 | 색인 직후 검색 0건 | NRT: 1초 refresh 지연 | `refresh()` 호출 또는 1초 대기 |
