# query 내부 동작과 스코어링

이 문서는 검색 결과 품질을 올릴 때 실제로 건드리게 되는 내부 동작 포인트를 정리한다.

<br />

## 왜 이 문서가 필요한가

- 쿼리는 맞는데 결과 순서가 기대와 다를 때
- 응답은 빠르지만 품질이 낮을 때
- 품질은 괜찮지만 특정 쿼리에서 급격히 느려질 때

<br />

## 분석 순서

1. 쿼리 해석 확인 (`_analyze`, `explain`)
2. 스코어 구성 확인 (`_explain`, `_profile`)
3. 필터/스코어 분리 확인 (`filter` vs `must`)
4. 데이터 분포 확인 (문서 길이, 용어 빈도)

<br />

## 핵심 포인트

- `match`는 분석기 결과 기준으로 토큰 매칭한다.
- `term`은 분석 없이 정확 일치이므로 text 필드에서 의도와 다를 수 있다.
- `should`는 점수 상승에 쓰고, 강제 조건은 `must`로 둔다.
- 캐시 기대가 있는 조건은 `filter`로 분리한다.

<br />

## 실습 1: explain으로 점수 이유 확인

```bash
GET /posts/_explain/1
{
  "query": {
    "match": {
      "title": "spring search"
    }
  }
}
```

확인할 것:
- 어떤 토큰이 매칭됐는지
- 필드 길이 보정이 어떻게 들어갔는지
- boost가 실제 반영됐는지

<br />

## 실습 2: profile로 느린 구간 찾기

```bash
GET /posts/_search
{
  "profile": true,
  "query": {
    "bool": {
      "must": [
        { "match": { "content": "elasticsearch" } }
      ],
      "filter": [
        { "term": { "author.keyword": "devon" } }
      ]
    }
  }
}
```

확인할 것:
- rewrite 단계 시간
- collector 단계 시간
- shard 별 편차

<br />

## 자주 틀리는 설정

- text 필드를 exact 매칭하려고 `term` 사용
- `must`에 캐시 가능한 조건을 몰아넣음
- fuzziness를 넓게 열어놓고 성능 저하를 방치
- `minimum_should_match` 미설정으로 노이즈 결과 증가

<br />

## 디버깅 체크리스트

- 검색어 토큰 결과를 먼저 본다.
- 분석기와 매핑 조합을 먼저 확정한다.
- 점수 조정 전에 필터 분리를 먼저 끝낸다.
- profile 결과는 단일 샤드/다중 샤드 모두 비교한다.
