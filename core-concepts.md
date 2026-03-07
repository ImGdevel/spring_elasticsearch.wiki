# 핵심 개념: 인덱스/도큐먼트/샤드/레플리카

## 핵심 질문
**인덱스·도큐먼트·샤드·레플리카·노드·클러스터 관계는?**

---

## 계층 구조

```
Cluster
└── Node (물리/가상 서버)
    └── Shard (인덱스의 분산 단위)
        └── Index (데이터 저장 단위)
            └── Document (JSON 레코드)
                └── Field (타입이 있는 값)
```

---

## 핵심 개념 설명

### Index (인덱스)
- RDBMS의 Table에 대응
- 이름은 소문자만 허용 (`posts`, `users`)
- 하나의 인덱스는 여러 샤드로 분산 저장됨

### Document (도큐먼트)
- JSON 형태의 단일 레코드
- `_id` 필드로 식별 (자동 생성 또는 수동 지정)
- 이 프로젝트의 `Post.java`가 하나의 도큐먼트에 대응

### Shard (샤드)
- 인덱스를 물리적으로 나눈 조각
- **Primary Shard**: 실제 데이터 저장
- **Replica Shard**: Primary의 복사본 (고가용성 + 읽기 성능)
- 샤드 수는 인덱스 생성 시 결정, 이후 변경 불가 (→ Reindex 필요)

### Node (노드)
- ES 프로세스 하나 = 노드 하나
- Master 노드: 클러스터 메타데이터 관리
- Data 노드: 실제 샤드 저장 및 검색

### Cluster (클러스터)
- 노드들의 집합
- 이 프로젝트에서는 `discovery.type=single-node`로 단일 노드 클러스터

---

## 클러스터 상태 확인

```bash
# 클러스터 상태
curl http://localhost:9200/_cluster/health

# 인덱스 목록
curl http://localhost:9200/_cat/indices?v

# 샤드 분포
curl http://localhost:9200/_cat/shards?v
```

Kibana Dev Tools에서도 동일하게 실행 가능.

---

## 이 프로젝트의 인덱스 설정

`Post.java`의 `@Document(indexName = "posts")`로 인덱스 이름 지정.
`@Setting`으로 nori 분석기 등록, `@Mapping`으로 필드 타입 정의.

```bash
# 매핑 확인
curl http://localhost:9200/posts/_mapping

# 설정 확인
curl http://localhost:9200/posts/_settings
```

---

## 다음 단계

→ [03. 역인덱스 원리](inverted-index)
