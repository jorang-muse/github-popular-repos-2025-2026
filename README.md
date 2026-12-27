# GitHub 최근 1년 인기 저장소 조사 (2025-12-27 ~ 2026-12-27)

> **상태: 업로드 전 로컬 초안 패키지.** 이 문서는 최종 보고서 레포(예: `jorang-muse/github-popular-repos-2025-2026`)의 README 초안이다. 보고서 본문은 아직 이 패키지에 들어 있지 않으며, 코디네이터가 [`REPORT.md`](REPORT.md) 자리에 넣을 예정이다. 아래 "실행 블로커"를 먼저 읽을 것 — 포크와 레포 업로드는 아직 실행되지 않았다.

- **조사 기간:** 2025-12-27 ~ 2026-12-27 (양 끝 포함 366일) · **기준일:** 2026-12-27
- **한 줄 결론:** 2026년의 GitHub 인기는 "새 모델·새 에이전트"에서 "기존 에이전트에 얹는 스킬·하네스, 그리고 그것을 싸게·안전하게·내 기기에서 돌리는 방법"으로 이동했다. 다만 스타는 극소수에 집중되고, 일별 1위는 매일 바뀌며, 스타 자체가 사용·매출·생존을 보장하지 않는다.

## 요약

### 조사 규모

| 항목 | 값 |
|---|---:|
| 병합 입력 | jsonl 172개, 전체 23,202행, 저장소 행 21,978행 |
| 중복제거 고유 저장소 풀 | **5,968개** |
| 연간생성 코호트 (2025-12-27~2026-12-27 생성) | **4,151개** — 분석의 기본 분모 |
| 기간 이전 생성 / 생성일 미상 | 622개 / 1,195개 (풀의 20.0%) |
| 연간 코호트 스타 합계 / 중앙값 / 평균 | 22,737,028 / 1,136 / 5,477.5 |
| 일별 트렌딩 1위 확정 | **366/366일, 고유 저장소 180개** |
| 주·월 1위 | GitHub Trending 기준 **확정 0건**; Trendshift 모멘텀 프록시 주 52건 + 월 12건 (고유 43개) |
| 포크 후보 합집합 | 원 합집합 242개 → Wave23 v2에서 신규 재량 40개를 더한 **282개** |
| 실제 포크 실행 | **0건** (아래 블로커 참조) |

**읽는 법:** 이 풀은 전수조사가 아니라 검색 쿼리·트렌딩·카테고리 스노우볼로 모은 인기 저장소 표본이다. 모든 비중·중앙값·지니는 "풀 내부" 값이며 GitHub 전체 분포가 아니다. 연간 4,151개는 생성일 미상 1,195개 때문에 하한으로 읽어야 하고, 스타/포크는 2026-12-27 전후 스냅샷의 관측 최댓값이라 실시간 값과 다를 수 있다.

### 주요 발견 (요약)

1. **지도의 중심은 하나의 "에이전트 코어"다.** 연간 코호트 토픽 1위는 `claude-code` 617개(연간의 14.9%)이고, `llm` 528개, `ai-agents` 526개, `mcp` 472개, `codex` 413개, `agent-skills` 259개가 뒤를 잇는다. 특정 에이전트 전용이 아니라 양쪽에 붙는 크로스 에이전트 레이어가 기본값이 됐다.
2. **승자는 소프트웨어보다 "스킬·문서로 포장된 노하우"였다.** 연간생성 상위권은 실행 제품보다 스킬·하네스·문서형 자산이 지배한다: [mattpocock/skills](https://github.com/mattpocock/skills) 358,189★(2위), [affaan-m/ECC](https://github.com/affaan-m/ECC) 329,894★(3위), [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) 243,357★(5위, 단일 CLAUDE.md), [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) 220,177★(6위).
3. **집중도는 극단적이다 — 상위 1%가 스타의 약 4분의 1.** 연간 코호트 내부 지니계수는 약 0.78이고, 상위 1%(42개)가 전체 스타의 26.1%, 상위 10%(415개)가 67.4%, 상위 20%(830개)가 81.4%를 차지한다. 연간 1위 [morluto/rea](https://github.com/morluto/rea) 511,958★는 속도 이상치로 분리 표기되며 진위 검증은 이 조사의 범위 밖이다.
4. **언어는 Python이 수량, TypeScript가 스타 효율, Rust가 후반 부상.** Python 1,045개(25.2%, 스타 점유 24.8%), TypeScript 680개(16.4%, 점유 23.2%), Rust 585개(14.1%, 점유 13.5%), JavaScript 335개(8.1%, 점유 12.1%). 상위 4개 언어의 스타 점유 합계는 약 73.6%다.
5. **일별 1위는 누적 인기가 아니라 "그날의 화제성"을 잰다.** 366일 일별 1위는 180개 저장소가 나눠 가졌고, 95개(52.8%)는 단 하루만 등장했으며, 전일 대비 교체율은 65.0%(238/365)였다.
6. **"월별 1위"는 기준마다 다르고, 주·월 확정 1위는 존재하지 않는다.** GitHub는 과거 Trending weekly/monthly를 제공하지 않아 확정 1위는 0건이며, 주 52건·월 12건은 전부 Trendshift 자체 모멘텀 산식의 프록시다. 프록시 고유 43개 중 21개는 일별 1위 경험이 전무해 두 지표는 서로를 대체하지 못한다.
7. **연중 이동: 새 에이전트·모델에서 보안·컴퓨터유즈·운영으로.** 일별 1위 카테고리 연간 합계는 SKILL 72일(19.7%), CODE 71일(19.4%), AGENT 48일(13.1%), SEC 42일(11.5%)로, 에이전트 생태계(SKILL+CODE+AGENT)만으로 191일(52.2%)을 차지했고 명시적 비AI는 24일(6.6%)뿐이었다.
8. **토큰 경제학이 별도 시장이 됐다 — 절약에서 통제·게이트웨이로.** 토큰 절약·무료 풀링·게이트웨이 계열이 상위권을 반복 점유했으나, 사업 관점에서는 무료 풀링의 지속성이 약하고 돈은 예산·감사·키 통제(control) 쪽에서 발생한다는 가설이 제시됐다 — 측정된 매출이 아니라 웨이브 자료 기반 가설이다.
9. **스타는 사용도, 매출도, 생존도 아니다.** fork/star 비율 중앙값은 0.098이지만 유형별 기준선은 최대 2배 차이가 나 단일 기준선으로 실사용을 판정하면 안 된다. 가짜 스타와 대형 저장소의 쇠퇴·종료 사례도 실재한다.
10. **사업 시사점은 "한국 포맷 × 특정 직업 × 납품형 결과물" 가설로 수렴한다.** 다만 기회·수익 모델은 전부 가설이며, 무료 파일럿→유료 전환 의사 확인을 통과하기 전에는 사업 계획이 아니다.

자세한 근거·방법론·해석 주의는 보고서 본문([`REPORT.md`](REPORT.md), 코디네이터가 삽입 예정)을 참조할 것.

## 데이터 안내

모든 데이터는 JSON Lines(`.jsonl`, 한 줄에 JSON 객체 1개) 형식이며 [`data/`](data/) 아래에 있다. 파일별 행 수·크기·SHA-256은 [`MANIFEST.md`](MANIFEST.md)에 정리했다.

| 파일 | 행 수 | 내용 |
|---|---:|---|
| [`data/fork-daily-final.jsonl`](data/fork-daily-final.jsonl) | 366 | 일별 트렌딩 1위 확정 목록 (2025-12-27~2026-12-27, 고유 180개) |
| [`data/fork-weekly-monthly.jsonl`](data/fork-weekly-monthly.jsonl) | 64 | 주 52건 + 월 12건 1위 — 전부 Trendshift 프록시 (고유 43개) |
| [`data/fork-union-v2.jsonl`](data/fork-union-v2.jsonl) | 282 | 포크 후보 합집합 v2 (일별·주월 프록시·재량, 중복제거) |
| [`data/category-reps.jsonl`](data/category-reps.jsonl) | 90 | 카테고리 대표 저장소 (30개 카테고리 × 3개) |
| [`data/merged-repos.jsonl`](data/merged-repos.jsonl) | 5,968 | 중복제거 병합 풀 전체 (연간생성 4,151개 포함) |

### 파일별 스키마

**`fork-daily-final.jsonl`** — 날짜별 1행.

| 필드 | 설명 |
|---|---|
| `date` | 날짜 (`YYYY-MM-DD`) |
| `full_name` | 저장소 `owner/repo` |
| `url` | GitHub URL |
| `source` | 출처 (전 행 `antonkomarev-archive`) |

**`fork-weekly-monthly.jsonl`** — 기간별 1행. **전부 프록시이며 GitHub Trending 확정 1위가 아니다.**

| 필드 | 설명 |
|---|---|
| `period_type` | `week` 또는 `month` |
| `period` | 기간 (예: `2026-W01`) |
| `full_name` / `url` | 저장소와 GitHub URL |
| `source` | 출처 (Trendshift 모멘텀 프록시임을 명시) |
| `confidence` | 전 행 `proxy` |

**`fork-union-v2.jsonl`** — 포크 후보 저장소별 1행 (282개).

| 필드 | 설명 |
|---|---|
| `full_name` / `url` | 저장소와 GitHub URL |
| `sources` | 선정 근거 목록 (예: `daily:2026-03-08`, `week:…`, `month:…`, `discretionary`, `discretionary-v2`, 웨이브 출처) |

근거 언급 횟수 기준: daily 366건, week 52건, month 12건, discretionary 55건, discretionary-v2 40건, 그 외 웨이브 출처 다수. 건수와 고유 저장소 수(282개)를 혼동하지 말 것.

**`category-reps.jsonl`** — 카테고리 대표 저장소별 1행 (30개 카테고리 × 3개 = 90행, `anchor: true` 38행).

| 필드 | 설명 |
|---|---|
| `full_name` / `url` | 저장소와 GitHub URL |
| `category` | 카테고리명 (한국어) |
| `stars` | 관측 스타 수 (스냅샷) |
| `note` | 선정 이유·해설 |
| `license` | 라이선스 표기 (미상은 `—`) |
| `source` | 근거 웨이브 파일 |
| `anchor` | 앵커(대표 중 대표) 여부 |

**`merged-repos.jsonl`** — 중복제거 병합 풀 저장소별 1행 (5,968행). 병합 규칙: 식별자는 `full_name`→`repo`→URL 순 추출, 소문자 중복제거; stars/forks는 관측 최댓값, `created_at`은 가장 이른 유효 날짜, `language`는 최빈값, `topics`는 합집합.

| 필드 | 설명 |
|---|---|
| `full_name` / `url` | 저장소와 GitHub URL |
| `stars` / `stars_min_obs` | 관측 최댓값 / 최솟값 스타 |
| `forks` | 관측 포크 수 |
| `created_at` | 생성일 (`YYYY-MM-DD`, 미상은 `null` — 1,195행) |
| `language` | 주 언어 (미상은 `null`) |
| `topics` | 토픽 배열 (합집합) |
| `description` | 저장소 설명 |
| `records` / `source_file_count` | 병합 전 등장 행 수 / 출처 파일 수 |

### 해석 주의

- 이 풀은 전수조사가 아닌 인기 저장소 표본이다. 비중·중앙값·지니는 풀 내부 값이다.
- 연간 코호트 4,151개는 생성일 미상 1,195개 때문에 하한이다.
- 스타/포크는 2026-12-27 전후 스냅샷의 관측 최댓값이라 실시간 값과 다를 수 있다.
- 주·월 "1위"는 Trendshift 프록시임을 반드시 병기할 것.
- 상위 극단값(morluto/rea 511,958★ 등)은 기록값 그대로이며, 봇 스타 등 진위 검증은 범위 밖이다.

## 실행 블로커 — 포크와 보고서 레포 생성 (403)

- **포크:** 후보는 확정됐다 — 원 합집합 242개(일별 366건 + 주 52건 + 월 12건 + 재량 55건, 중복제거), Wave23 v2 기준으로는 신규 재량 40개를 더한 282개다([`data/fork-union-v2.jsonl`](data/fork-union-v2.jsonl)). 그러나 실제 포크 실행은 **0건**이다. 테스트 포크([rendercv/rendercv](https://github.com/rendercv/rendercv))가 승인 후에도 커넥터에서 `403 "Resource not accessible by integration"`으로 거부됐고, GitHub App 토큰으로는 jorang-muse 사용자 계정 포크가 불가한 것으로 판단해 재시도를 중단했다.
- **보고서 레포:** 최종 보고서를 jorang-muse 새 공개 레포(예: `github-popular-repos-2025-2026`)에 업로드하는 계획도 같은 벽에 막혔다. 레포 생성 테스트가 승인 후에도 동일한 403으로 거부돼, 커넥터로는 포크/레포생성이 불가함이 확정됐다.
- **대안:** 브라우저에서 jorang-muse로 로그인한 뒤 웹 UI로 포크·레포 생성을 수행하는 경로(브라우저 태스크 위임) 또는 수동 실행이 필요하다. 그전까지 "포크 완료"나 "레포 업로드 완료"로 쓰면 안 되며, 후보 목록과 업로드 패키지를 로컬에 준비한 상태까지가 사실이다. 이 패키지가 그 로컬 준비물이다.

## 패키지 구성

```text
repo-package/
├── README.md                  # 이 파일 (초안)
├── REPORT.md                  # 보고서 본문 자리 — 코디네이터가 삽입 예정 (현재 placeholder)
├── MANIFEST.md                # 파일 목록·행 수·크기·SHA-256
└── data/
    ├── fork-daily-final.jsonl
    ├── fork-weekly-monthly.jsonl
    ├── fork-union-v2.jsonl
    ├── category-reps.jsonl
    └── merged-repos.jsonl
```
