# 로컬 실행: docker-compose (ES + Kibana)

## 핵심 질문
**docker-compose로 ES + Kibana 띄우고 첫 문서 색인하기**

---

## 기동 명령

```bash
# 프로젝트 루트에서
docker compose up -d

# 상태 확인
docker compose ps
curl http://localhost:9200
```

정상 응답:
```json
{
  "name": "...",
  "cluster_name": "docker-cluster",
  "version": { "number": "8.13.0", ... }
}
```

---

## docker-compose.yml 설계 결정

| 설정 | 값 | 이유 |
|---|---|---|
| `discovery.type` | `single-node` | 학습용 단일 노드, split-brain 불필요 |
| `xpack.security.enabled` | `false` | TLS/인증서 복잡도 제거 (학습 집중) |
| `ES_JAVA_OPTS` | `-Xms512m -Xmx512m` | 로컬 메모리 절약 |
| Kibana 포함 | O | Dev Tools 콘솔이 쿼리 실험의 핵심 |

> **주의**: `xpack.security.enabled=false`는 학습 전용. 운영 환경에서는 절대 금지.

---

## 첫 번째 실습: Kibana Dev Tools

`http://localhost:5601` 접속 → Dev Tools (좌측 메뉴)

```json
# 인덱스 생성
PUT /test-index
{
  "mappings": {
    "properties": {
      "title": { "type": "text", "analyzer": "nori" },
      "author": { "type": "keyword" }
    }
  }
}

# 도큐먼트 색인
POST /test-index/_doc
{
  "title": "Elasticsearch 학습 시작",
  "author": "devon"
}

# 검색
GET /test-index/_search
{
  "query": {
    "match": { "title": "학습" }
  }
}

# 삭제
DELETE /test-index
```

---

## 이 프로젝트 앱 실행

```bash
# 메인 앱 (posts 인덱스 자동 생성 + 샘플 20건 색인)
./gradlew :elasticsearch-study:bootRun

# 색인 건수 확인
curl http://localhost:9200/posts/_count
# {"count":20,...}
```

---

## 다음 단계

→ [05. 매핑과 필드 타입](mapping-and-field-types)
