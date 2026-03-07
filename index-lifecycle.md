# 인덱스 생명주기 관리 (ILM)

## 핵심 질문
**ILM으로 오래된 인덱스 자동 관리 (Kafka 로그 컴팩션 대응)**

---

## Kafka 로그 컴팩션과의 대응

| Kafka | Elasticsearch | 목적 |
|---|---|---|
| 로그 세그먼트 롤링 | 인덱스 롤오버(Rollover) | 특정 크기/기간 초과 시 새 인덱스 생성 |
| 로그 보존 기간 (`retention.ms`) | ILM Delete Phase | 오래된 데이터 자동 삭제 |
| 로그 컴팩션 | ILM Shrink/Force Merge | 저장 공간 절약 |

---

## ILM 4단계

```
Hot → Warm → Cold → Delete
```

| 단계 | 특징 | 작업 |
|---|---|---|
| **Hot** | 활발한 쓰기/읽기 | Rollover (크기·기간 초과 시 새 인덱스) |
| **Warm** | 읽기 위주 | Shrink (샤드 수 축소), Force Merge |
| **Cold** | 드문 읽기 | 검색 가능하나 성능 저하 허용 |
| **Delete** | 삭제 | 인덱스 완전 삭제 |

---

## ILM 정책 설정 예시

```json
// 정책 생성
PUT /_ilm/policy/posts-policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_age": "30d",
            "max_size": "50gb"
          }
        }
      },
      "warm": {
        "min_age": "30d",
        "actions": {
          "shrink": { "number_of_shards": 1 },
          "forcemerge": { "max_num_segments": 1 }
        }
      },
      "delete": {
        "min_age": "90d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

---

## ILM + Index Template + Alias 패턴

로그성 인덱스(날짜별 인덱스)에서 표준 패턴:

```
인덱스 이름: posts-000001, posts-000002, ...
Alias: posts (항상 현재 활성 인덱스를 가리킴)
```

```json
// 인덱스 템플릿
PUT /_index_template/posts-template
{
  "index_patterns": ["posts-*"],
  "template": {
    "settings": {
      "index.lifecycle.name": "posts-policy",
      "index.lifecycle.rollover_alias": "posts"
    }
  }
}
```

→ [19. 재색인과 Alias](reindex-and-alias)에서 Alias 활용 상세 설명

---

## 다음 단계

→ [15. 복제와 샤딩](replication-and-sharding)
