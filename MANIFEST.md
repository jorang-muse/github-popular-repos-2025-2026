# MANIFEST — repo-package

GitHub 보고서 레포 업로드용 로컬 패키지 목록. 기준일 2026-12-27, 조사 기간 2025-12-27~2026-12-27.

> 상태: **로컬 준비 완료, 업로드 미실행.** 커넥터 403(`Resource not accessible by integration`)으로 레포 생성·포크가 막혀 있어, 이 패키지는 아직 GitHub에 올라가지 않았다. 자세한 내용은 [`README.md`](README.md)의 "실행 블로커" 절 참조.
>
> 보고서 본문([`REPORT.md`](REPORT.md))은 현재 placeholder이며 코디네이터가 삽입 예정이다. 본문 삽입 후에는 아래 표의 `REPORT.md` 행(행 수·크기·해시)과 총합을 갱신할 것.

## 파일 목록

| 파일 | 행 수 | 크기 (bytes) | SHA-256 |
|---|---:|---:|---|
| `README.md` | 135 | 11,736 | `f6dab11206bb0912cb3f7b0fdae0e3834c0e15864ce74ba97bef9e6cbf2b3dba` |
| `REPORT.md` (placeholder) | 11 | 713 | `4cef2fce444260f300d77d5ba3f96f9f1fba1d93ab4735267fb9095e2f34b96e` |
| `data/fork-daily-final.jsonl` | 366 | 54,154 | `dfa7f0a5d95a9c5ad2aea6b361ea9c131d997e987eda3ec3f716aa01defa4243` |
| `data/fork-weekly-monthly.jsonl` | 64 | 15,058 | `db28c5119739fe9811f3bdaef160ab84f81ece7aaddce2583fadc802b0efff7e` |
| `data/fork-union-v2.jsonl` | 282 | 41,438 | `4e97be22ccdc7ef2dc4bfc5286afc4407059434602980c68010b84a5cfe916ed` |
| `data/category-reps.jsonl` | 90 | 30,512 | `7afd765cdcc648d67d7075a2b1bec38de14548ee1455b184522729f93fba4323` |
| `data/merged-repos.jsonl` | 5,968 | 2,957,653 | `224d24eee8a0bb1e1df68d5732439fbc4e1f7a0b59cb9f0697f3098996fb60dd` |
| `MANIFEST.md` (이 파일) | — | — | 자기 해시는 표에 넣지 않음 |

- 위 7개 파일 합계: **3,111,264 bytes** (약 3.0 MiB), 데이터 행 합계 6,770행 (`data/*.jsonl`).
- 데이터 파일 5개는 원본과 바이트 단위 동일함을 `cmp`로 검증했다 (복사본 = 원본).

## 데이터 출처 (로컬 원본 경로)

| 패키지 파일 | 로컬 원본 |
|---|---|
| `data/fork-daily-final.jsonl` | `~/workspace/goals/github-1/hidden_files/fork-daily-final.jsonl` |
| `data/fork-weekly-monthly.jsonl` | `~/workspace/goals/github-1/hidden_files/fork-weekly-monthly.jsonl` |
| `data/fork-union-v2.jsonl` | `~/workspace/goals/github-1/hidden_files/wave23/fork-union-v2.jsonl` |
| `data/category-reps.jsonl` | `~/workspace/goals/github-1/hidden_files/wave22/category-reps.jsonl` |
| `data/merged-repos.jsonl` | `~/workspace/goals/github-1/hidden_files/wave22/merged-repos.jsonl` |

README 요약의 근거: `hidden_files/wave24/exec-summary.md`, `hidden_files/wave23/key-numbers.md`, `hidden_files/wave22/final-stats.md`, `hidden_files/state.md` (403 블로커 기록).

## 내용 요약

- `README.md` — 초안: 조사 요약(규모·주요 발견 10개) + 데이터 안내(파일별 스키마·해석 주의) + 403 블로커(포크 0건·레포 생성 불가·대안).
- `REPORT.md` — **placeholder.** 코디네이터가 보고서 본문 전문을 이 자리에 삽입한다.
- `data/fork-daily-final.jsonl` — 일별 트렌딩 1위 366일 확정 (고유 180개, 출처 antonkomarev-archive).
- `data/fork-weekly-monthly.jsonl` — 주 52건 + 월 12건, 전부 Trendshift 프록시 (고유 43개, `confidence: proxy`).
- `data/fork-union-v2.jsonl` — 포크 후보 합집합 282개 (일별·주월 프록시·재량 55 + 재량 v2 40 등, 중복제거). **실제 포크 실행 0건.**
- `data/category-reps.jsonl` — 카테고리 대표 90행 (30개 카테고리 × 3개, anchor 38행).
- `data/merged-repos.jsonl` — 중복제거 병합 풀 5,968행 (연간생성 4,151개, 생성일 미상 1,195개).

## 업로드 전 체크리스트 (코디네이터용)

- [ ] `REPORT.md` placeholder를 보고서 본문 전문으로 교체
- [ ] 본문 삽입 후 이 MANIFEST의 `REPORT.md` 행·총합 갱신
- [ ] 레포 생성·업로드 경로 확보 (커넥터 403 → 브라우저 UI 위임 또는 수동)
- [ ] 업로드 후 작성자/커미터가 jorang-muse인지 검증
- [ ] 포크 282개 실행 여부와 결과를 README 블로커 절에 반영 (실행 전까지 "포크 완료" 표기 금지)

## 최종 통합 후 갱신 (2026-12-27)

REPORT.md 플레이스홀더를 최종 보고서 전문으로 교체했다.

| 파일 | 행수 | 바이트 | SHA-256 |
|---|---:|---:|---|
| README.md | 135 | 11,736 | f6dab11206bb0912cb3f7b0fdae0e3834c0e15864ce74ba97bef9e6cbf2b3dba |
| REPORT.md | 2,667 | 393,538 | d124382dfbc5868aa41977fc02a365c8f364752cd12bd71bb63d92b415ebaff4 |
| data/category-reps.jsonl | 90 | 30,512 | 7afd765cdcc648d67d7075a2b1bec38de14548ee1455b184522729f93fba4323 |
| data/fork-daily-final.jsonl | 366 | 54,154 | dfa7f0a5d95a9c5ad2aea6b361ea9c131d997e987eda3ec3f716aa01defa4243 |
| data/fork-union-v2.jsonl | 282 | 41,438 | 4e97be22ccdc7ef2dc4bfc5286afc4407059434602980c68010b84a5cfe916ed |
| data/fork-weekly-monthly.jsonl | 64 | 15,058 | db28c5119739fe9811f3bdaef160ab84f81ece7aaddce2583fadc802b0efff7e |
| data/merged-repos.jsonl | 5,968 | 2,957,653 | 224d24eee8a0bb1e1df68d5732439fbc4e1f7a0b59cb9f0697f3098996fb60dd |

## 재병합 반영 (2026-12-27 16:48 KST)

| 파일 | 행수 | 바이트 | SHA-256 |
|---|---:|---:|---|
| REPORT.md | 2,682 | 394,917 | f210889d3c3863f44ec0245951a6b39ff956103e7b688ba6715889b46294fa89 |
| data/merged-repos.jsonl | 6,032 | 3,229,123 | 3571024b6d6c3bce732dfb5278dcacd9aed4f1bea8587bbdd168e4f29d9be971 |
