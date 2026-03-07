# 분석기/토크나이저/필터와 nori

## 핵심 질문
**분석기·토크나이저·필터가 검색에 미치는 영향, nori 한국어 분석기**

---

## 분석기(Analyzer) 구성

```
Analyzer = Character Filter(s) + Tokenizer + Token Filter(s)
```

| 구성 요소 | 역할 | 예 |
|---|---|---|
| Character Filter | 텍스트 전처리 | HTML 태그 제거, 특수문자 변환 |
| Tokenizer | 텍스트를 토큰으로 분리 | `standard`, `nori_tokenizer` |
| Token Filter | 토큰 후처리 | lowercase, stop words 제거, 동의어 확장 |

---

## 내장 분석기

| 분석기 | 특징 | 적합한 언어 |
|---|---|---|
| `standard` | 공백/구두점으로 분리, 소문자화 | 영어, 유럽어 |
| `nori` | 한국어 형태소 분해 | 한국어 |
| `english` | 어간 추출 ("searching" → "search") | 영어 |
| `keyword` | 분석 없음, 전체 문자열 하나의 토큰 | keyword 타입 |

---

## nori 분석기

한국어 전문 검색을 위한 분석기. ES 8.x 기본 이미지에 포함.

```json
// Kibana Dev Tools에서 nori 분석 확인
POST /posts/_analyze
{
  "analyzer": "nori",
  "text": "Elasticsearch로 한국어 검색 최적화하기"
}
```

예상 토큰: `["elasticsearch", "한국어", "검색", "최적화"]`
- "로", "하기" 같은 조사/어미 제거

---

## 이 프로젝트의 nori 설정 (`elasticsearch/settings.json`)

```json
{
  "analysis": {
    "analyzer": {
      "nori": {
        "type": "custom",
        "tokenizer": "nori_tokenizer",
        "filter": ["lowercase", "nori_part_of_speech"]
      }
    },
    "filter": {
      "nori_part_of_speech": {
        "type": "nori_part_of_speech",
        "stoptags": ["E", "J", "MAG", "SP", ...]
      }
    }
  }
}
```

`stoptags`: 품사 태그로 불필요한 토큰(조사, 어미, 구두점 등) 제거.

---

## 분석기 차이 실습

```json
// 일반 standard 분석기
POST /_analyze
{
  "analyzer": "standard",
  "text": "스프링 부트로 개발하기"
}
// 결과: ["스프링", "부트로", "개발하기"] — 형태소 미분해

// nori 분석기
POST /_analyze
{
  "analyzer": "nori",
  "text": "스프링 부트로 개발하기"
}
// 결과: ["스프링", "부트", "개발"] — 조사 제거, 어근 추출
```

→ "개발"로 검색 시 standard는 미히트, nori는 히트.

---

## 다음 단계

→ [07. 이 프로젝트의 Spring Data ES 코드 읽기](spring-data-es-in-this-project)
