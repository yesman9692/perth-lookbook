# 퍼스 룩북 조사 — 오케스트레이터 지침 (tools/)

> 이 디렉토리(`D:/호주/tools`)에서 퍼스 렌트 매물 조사·룩북 작업을 할 때 **먼저 읽는 문서.**
> 목적: 오케스트레이터(`perth_lookbook.py`)의 **전체 로직과 단계간 상태 전이**를 숙지해, 한 단계의 단일 신호를 잘못 일반화하는 오판을 막는다.
> 상세는 아래 "📚 상세 문서 참조 맵" 의 각 문서로.

---

## ⭐ 진입점 — `perth_lookbook.py` (단일 명령, 권장)

```
python perth_lookbook.py <group> [--beds 2,3] [--max N] [--type ...] [--floor any|bare|nocarpet]
    [--no-red] [--no-cap] [--deploy] [--slug NAME] [--skip-judge] [--no-sync]
    [--workers 6] [--cap 14] [--judge-workers 3] [--judge-cap 14] [--judge-model opus]
```
- `group`: `cat`(코어 $750) / `inner`($700) / `river`($650) / `joondalup`($850 — 준달럽 2~3BR 시세가 $700~920이라, 통근 목적지 = ECU Joondalup 캠퍼스. 존 하드캡에 잘리므로 `--no-cap` 권장) / `all`(cat+inner 병합) / `first3` / `gallery` / `"Suburb, WA 60xx"`.
- 통근 목적지: 기본 ECU City Campus. `perth_lookbook.py`의 `GROUP_DEST`가 그룹별로 `PERTH_DEST` 환경변수를 세팅 → `perth_commute.py`가 읽는다. 단독 실행 시 `PERTH_DEST="..." python perth_commute.py ...`.
- 대표 풀런: `python perth_lookbook.py all --deploy --workers 2 --slug cat-inner-MMDD` (beds 기본 = `1,2,3`)
- ⭐**2026-12-07 원석 규칙**
  - **C존(기차외곽)은 안 본다 — A·B만.** C는 검색 출처(`_src=outer`)로만 정해지므로 **외곽 suburb를 검색에 넣지 않는 것**으로 계산 전에 뺀다(다 돌리고 마지막에 제외 금지). `cat`·`inner`·`all`은 C를 만들지 않는다.
  - **이미 본 매물은 다시 계산하지 않는다.** 사진·상세(파일 캐시)·판정(verdict+rubric 버전)·편의시설(Places 캐시)에 더해 **통근도 `places_cache.json`의 `commute[목적지]` 캐시**(같은 좌표일 때). 강제 재계산 = `perth_commute.py --refresh-commute`. 점수 합산은 로컬 산수라 비용 0.
  - **1BR도 같은 회차에 같이 본다.** 1BR 상한·하드캡·검색캡 = 2BR 값 **−$50**(`BR1_OFFSET`·`BR1_CAP_OFFSET`, `--max1`) · 가격점수는 1BR가 **+$90**을 2BR 환산가로(`perth_score.BR1_SCORE_ADD`) · 룩북에 🛏1BR/2BR/3BR+ 필터. 근거 = 2026-12-07 호가 실측(1BR vs 욕실1 2BR 같은 건물 차 ~$88), 원자료 `D:/호주/logs/br1-1207/`.
- 7개 빌딩블록을 **사람 개입 0**으로 릴레이. 내가 스크립트를 하나씩 부르는 게 아니라 **이 한 줄이 1→7 자동 진행**.

---

## 🔁 7단계 전체 흐름 (perth_lookbook.py 기준)

| 단계 | 호출 | 핵심 동작 | 상태 부작용 |
|---|---|---|---|
| `[0] sync-pull` | `_sync_pull()` (git) | `_deploy` git pull → `data/detail/*` 중 **tools에 없는 것만 복사**, verdicts/micro는 pull성공+더 최신일 때만 | detail 파일 **birth=오늘** 될 수 있음(복사라서). `--no-sync`로 끔 |
| `[1] search` | `perth_search.py` | RapidAPI 라이브 검색(존별 캡). `all`=cat+inner 각각 검색 후 **id dedup 병합** → `auto_<slug>_manifest.json` | **라이브 호출**(캐시층 없음). 0건이면 조기종료 |
| `[2] download` | `perth_download.py` | manifest의 id별 detail+사진(≤14장) 병렬. **`detail_{id}.json` 있으면 RapidAPI skip(dedup)** | `RapidAPI신규 N` = **이번 run에서 캐시에 없어 새로 받은 수** |
| `[3] commute` | `perth_commute.py` | Google Maps 도보가중 통근 + amenity_profile → manifest에 기록 | Directions/Places API 사용 |
| `[4] pdf(1차)+배포` | `perth_pdf.py` → `deploy()` | **점수 없이** 자동항목+사진만으로 룩북 즉시 렌더·배포(빠른 확인) | `--deploy`시 GitHub Pages **1차 push** |
| `[5] verdicts 캐시 확인` | (로컬) | `verdicts.json` 등 캐시 경로 확인(judge `--cache`로 전달) | Drive 캐시 폐기, git sync로 대체 |
| `[6] judge` | `perth_judge.py` (claude -p) | 사진 직접 보고 floor 4키 **+ 주관 8항목** 채점 → `verdicts_partial_<slug>.json`. **`--cache`로 기존 verdict 재사용** | `--skip-judge`로 끔. 격리 스폰 + `--model opus` 핀 |
| `[7] merge+score+pdf(2차)+배포+push` | merge_verdicts → score → pdf → deploy → `_sync_push()` | partial 머지(slug 한정) → 59점 합산·순위 → **점수 포함 2차 렌더·배포** → data/ git commit+push | GitHub Pages **2차 push** + `_deploy/data/` 자산 커밋 |

---

## ⚠️ 단계간 상태 gotcha (오판 방지 — 2026-06-23 실수의 교훈)

1. **`RapidAPI신규 0`을 "데이터 없음/stale"로 읽지 말 것.** download dedup 때문에, **직전 run(또는 sync-pull)이 이미 캐시를 채웠으면 재실행은 당연히 0.** 신선도는 **per-run 로그의 `RapidAPI신규 N`**으로 본다. 같은 세션 2회차의 0은 1회차가 받았다는 뜻.
2. **detail 파일 birth=오늘 ≠ 신규 페치.** `[0] sync-pull`이 git `data/`에서 복사해도 birth가 오늘이 된다. 신규 여부는 로그의 신규 카운트로 판정.
3. **search는 항상 라이브.** `perth_search.py`엔 캐시층이 없고 `ra_client.ra_get`을 직접 호출. 결과가 반환됐으면(에러 안 났으면) **살아있는 키로 라이브 호출 성공한 것.**
4. **churn(주간 변동) 측정**: **다른 날** manifest와 ID diff. 같은 세션/같은 날 두 run을 비교하면 당연히 동일 → 무의미.
5. **commute(3)에서 멈추면 GitHub 무변경.** 배포는 `[4]`와 `[7]`에서만. 중간 stop은 배포·채점 안 됨.
6. **judge는 adaptive·캐시 게이트.** verdict 있고 `rubric_version`(SCORING.md 첫줄 vN) 일치하면 재채점 skip. SCORING.md 버전 올리면 다음 judge가 8항목 전건 자동 재판정. 토큰은 **신규/버전불일치 건수만큼만**.
7. **commute(3) amenity/grocery = Places API (New) + 3중 비용통제 (2026-07-16 전환).** ⚠️ **amenity가 전부 D·grocery 전부 빈값이면 "동네가 나빠서"가 아니라 캐시미스+한도** 의심. ① `perth_commute.py`는 레거시 nearbysearch 폐기하고 **Places New(필드마스크 id·location·types만 → Nearby Search Pro SKU, 월 5,000 무료)** 사용. ② **listingId 캐싱**(`places_cache.json`) — 재실행 무과금, 좌표 동일 시 skip. **강제 재조회는 `--refresh`**. ③ **월 하드스톱 4,500**(`_deploy/data/places_usage.json`, git 동기화, 월 자동리셋) 도달 시 호출 skip→폴백 + 경고. ④ 콘솔 `SearchNearbyRequest per day=1,000`(폭주 백스톱). 레거시 25/일 캡은 미사용이라 방치. 상세: 메모리 `project_perth_maps_api_cost`.
8. **RapidAPI 키가 1개뿐이면 `--workers 2`** (2026-10-15 실측). 기본 6병렬은 분당 한도(429)에 걸려 일부 매물의 detail·사진이 통째로 빠진다(`imgs=-1 ERR:모든 키 사용불가: ('429'...)`). ⚠️ 그 상태로 judge가 돌면 사진 없이 "판정불가" verdict가 **캐시에 박혀 다음 run에서 재사용**된다 → 해당 id를 `verdicts.json`(tools·`_deploy/data` 둘 다)에서 지우고 재실행해야 사진으로 다시 판정한다.
9. **`tools/_deploy` = `perth-lookbook` 저장소 정션** (2026-10-15 생성, 이사 후 끊겨 있었음). 배포 직전 `src/` 수정이 미커밋이면 `pull --rebase`가 막혀 "배포 실패(수동 push 필요)"가 뜬다 → 코드 수정은 실행 전에 커밋. 바뀐 게 없어 빈 커밋이 거부되면 "데이터 git sync: 실패"로 찍히지만 실제론 정상.

---

## 🔑 ra_client 폴백 모델 (`ra_client.py`)

- 키 파일 `rapidapi_key.txt` 여러 줄 → **역순(맨 아래=최신 먼저)** 시도. 줄 추가하면 풀 자동 합류.
- **월 한도 소진** → `.ra_key_state.json`에 reset초만큼 **park**(다음 실행도 리셋까지 skip, "건너뜀" 출력). **RPM 429** → 이번 실행만 회피, park 안 함.
- **park 키만 "건너뜀" 로그 출력. 성공 키는 침묵.** → 로그에 한 키만 보여도 폴백은 작동 중일 수 있음.
- **전 키 사망 시에만 `RuntimeError` raise.** 결과 반환 = 라이브 성공.
- 키 추가: `rapidapi_key.txt`에 새 줄. 현재 4키, 1개만 월한도 park 상태(~22일 리셋).

---

## 📋 채점·배포 핵심

- **채점 = 59점 v4** (자동6 33점 + 판정8 26점). 루브릭 전문 = `SCORING.md`. 면적 5→3, 수납=붙박이 중심, 인테리어=밝기(0~3.5)+마감(0~1.5), 안전·소음·동네 0/1/2.
- **judge 모델 = opus 핀 필수**(격리가 user settings 기본을 떨굼). Sonnet은 14사진 판정서 실패율·오류 높아 기각.
- **배포 = slug 하위폴더** `_deploy/<slug>/` → `https://yesman9692.github.io/perth-lookbook/<slug>/`. **메인 `_deploy/index.html`(마당 룩북) 불변** — slug 폴더만 staging.
- **존(zone) 2단계 설계는 의도적**: 검색은 suburb를 넓게(cat $750), 룩북 `classify_zone`은 **실제 best 통근 첫 탑승수단**으로 A/B/C 재판정. suburb 기준으로 "고치지" 말 것.
- **데이터 백업 = GitHub 단일화**(Drive 폐기). `verdicts.json`·detail·manifest·micro = `_deploy/data/`에 git 커밋. 코드 = `_deploy/src/`(수동 커밋). 새 PC = `git clone` + 키 2개 로컬 생성.

---

## 🧭 작업 태도 (상세 = 메모리 perth-rental-workflow-rules)

- **톤**: 2027.2 입주 전 탐색은 **재미로 흐름파악.** 확정·과최적화 압박 금지. 본격 수집은 2026.10-11.
- **선별 관대**: floor "?"·borderline·RED도 미리 제외 금지. **전수로 보여주고 좁히는 건 사용자.** cat 그룹도 넓게(기능, 위험 아님).
- **꼼수 금지**: `perth_detail` 요약/일괄 모드 금지, 사진 전수. 일 자체를 줄이지 말 것.
- **기존 도구 재사용**: 룩북 HTML은 `perth_pdf.py`로. 손으로 HTML 짜지 말 것. 부족하면 고쳐서 재사용.
- **산출물 렌더 확인**: 배포·완료 선언 전 브라우저로 사진·정렬 실제 확인.
- **무거운 작업 백그라운드**: 긴 run은 `run_in_background`로 띄우고 도는 동안 대화.

---

## 📚 상세 문서 참조 맵

| 문서 | 내용 |
|---|---|
| `README.md` | 5종 스크립트 사용법, 케이스①②③ 워크플로, 데이터 스키마, 변경이력 |
| `SCORING.md` | 59점 v4 루브릭 전문(14항목 단계·기준), rubric_version |
| `SETUP.md` | 새 PC 복원 절차(git clone + 키) |
| `ra_client.py` (헤더 주석) | 키 폴백·park 로직 |
| `perth_lookbook.py` (헤더 주석) | 7단계 오케스트레이션·git sync |
| 메모리 `feedback_perth_orchestrator_full_logic` | **본 CLAUDE.md의 출처가 된 2026-06-23 오판 사례 + 체크리스트** |
| 메모리 `perth-rental-workflow-rules` | 작업 태도·5종 파이프라인·케이스③ 절차 |
| 메모리 `user_perth_rental_preferences` | 카펫 🟡 등 개인 선호 |
| 메모리 `feedback_perth_realestate_session_rule` | 산출물 보존(GitHub 단일화) |
| 메모리 `reference_github_library` | GitHub Pages 도서관 패턴·PC별 인증 |

> 키 파일(`*_key.txt`)·`.gcreds`는 로컬 전용(.gitignore). 커밋 금지.
