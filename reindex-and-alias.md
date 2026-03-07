# 재색인과 Alias

## 핵심 질문
**매핑 변경 시 alias를 활용한 zero-downtime 인덱스 교체**

---

## 문제: 매핑은 변경 불가

ES에서 필드 타입을 변경하거나 분석기를 교체하려면 인덱스를 새로 만들어야 한다.

```
posts (현재) → posts_v2 (새 매핑) → 데이터 이전 → alias 전환
```

---

## Alias 기본 개념

Alias는 하나 이상의 인덱스를 가리키는 논리적 이름.
애플리케이션은 alias 이름만 사용 → 실제 인덱스 교체를 애플리케이션 재시작 없이 처리.

```json
// 초기 설정: posts alias → posts_v1
POST /_aliases
{
  "actions": [
    { "add": { "index": "posts_v1", "alias": "posts" } }
  ]
}
```

---

## Zero-Downtime 인덱스 교체 절차

```bash
# 1. 새 매핑으로 인덱스 생성
PUT /posts_v2
{ "mappings": { ... 새 매핑 ... } }

# 2. _reindex로 데이터 복사
POST /_reindex
{
  "source": { "index": "posts_v1" },
  "dest":   { "index": "posts_v2" }
}

# 3. Alias를 atomic하게 교체 (순간적으로 두 인덱스 모두 alias 대상)
POST /_aliases
{
  "actions": [
    { "remove": { "index": "posts_v1", "alias": "posts" } },
    { "add":    { "index": "posts_v2", "alias": "posts" } }
  ]
}

# 4. 검증 후 구버전 삭제
DELETE /posts_v1
```

Step 3의 `actions` 배열은 **원자적(atomic)**으로 실행됨 → 다운타임 없음.

---

## Reindex 성능 최적화

대량 데이터 재색인 시:

```json
POST /_reindex?wait_for_completion=false
{
  "source": {
    "index": "posts_v1",
    "size": 1000            // 배치 크기
  },
  "dest": {
    "index": "posts_v2"
  }
}
```

`wait_for_completion=false`: 비동기 실행, task ID 반환.
```bash
GET /_tasks/{task_id}    # 진행 상황 확인
```

---

## Write Alias + Read Alias

실시간 색인이 계속 진행 중인 경우:

```json
// 쓰기는 항상 최신 인덱스로
POST /_aliases
{
  "actions": [
    { "add": { "index": "posts_v2", "alias": "posts_write", "is_write_index": true } },
    { "add": { "index": "posts_v1", "alias": "posts_read" } },
    { "add": { "index": "posts_v2", "alias": "posts_read" } }
  ]
}
```

---

## 다음 단계

→ [20. Elasticsearch vs RDBMS 비교](elasticsearch-vs-rdb)
