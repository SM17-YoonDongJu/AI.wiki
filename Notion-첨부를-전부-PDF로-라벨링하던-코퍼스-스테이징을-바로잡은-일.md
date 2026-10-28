# Notion 첨부를 전부 PDF로 라벨링하던 코퍼스 스테이징을 바로잡은 일

| 기간 | 2026-07-29 ~ 08-13 (KST) |
|---|---|
| 상태 | 해결 |
| 유형 | 버그 · 정책 전환 |
| 근거 | 이슈 #35 · PR #36 · #37 · #57 · #59 · 팀 설계 문서 "corpus_worker 파이프라인 설계 문서" |
| 영향 | S3에 HWP·zip·txt·md·json 30건이 `.pdf` 확장자와 `application/pdf` ContentType으로 저장돼, 확장자나 ContentType으로 타입을 판별하는 다운스트림을 속였다. 개발 과정에서 첫 실호출 404, 공유 첨부의 UNIQUE 위반, 일시 오류의 재시도 폭주도 차례로 나왔다 |

> 세 문장 요약: corpus_worker는 Notion에 쌓이는 약관 첨부를 PG에 미러링하고 우선순위대로 S3에 내용주소(sha256)로 올리는 상시 데몬인데, S3 키 접미사·ContentType·임시파일 확장자 세 곳이 `.pdf`로 하드코딩돼 있어 PDF가 아닌 첨부 30건이 거짓 PDF로 올라갔다. 진짜 파일명은 DB까지 저장돼 있었지만 업로드 시점에 읽는 경로가 없었으므로, 파일명에서 타입을 한 곳(`filetype.detect()`)에서 판정하게 바꾸고 판정할 수 없으면 추측하지 않고 실패시켰다. 그 실패 덕분에 섞여 있던 것이 법령 원문·분쟁조정사례 메타 같은 정식 자료임을 확인했지만, 코퍼스를 PDF 전용으로 확정하면서 30건은 DB 정리 → S3 삭제 순서로 지웠다.

|  | 전 | 후 |
|---|---|---|
| S3 키·ContentType 결정 | `.pdf` / `application/pdf` 하드코딩 3곳 | `filetype.detect(notion_file_name)` 한 곳 |
| 거짓 PDF로 올라간 객체 | 30건 (`.txt` 9, `.hwp.zip` 6, `.zip` 4, `.md` 6, `.json` 5) | 0 (dry-run 30 → 0, HeadObject 404 확인) |
| 판정 불가 첨부 | PDF로 가정 | 다운로드 전에 `CorpusSyncError` |
| 일시 오류 재시도 | 즉시 재큐, 5초마다 재시도 → 시도 예산 소진 | 지수 백오프 |

<p align="center"><img src="images/corpus/corpus-worker-pipeline.png" width="90%" alt="Notion → S3 동기화 파이프라인: 1 sync(증분 6h/전수) → PostgreSQL corpus_source·corpus_file·corpus_file_part → 2 drain(priority DESC, SKIP LOCKED claim) → 스트리밍 다운로드 + SHA256 → 3 dedup(HeadObject) → S3 corpus/{category}/{sha256}.pdf → 4 mark done → embed_worker가 폴링"></p>
<p align="center"><sub>corpus_worker 전체 흐름. 이 기록의 문제는 3단계 S3 키의 확장자(`.pdf` 고정)와 그 앞 단계에서 파일명을 넘기지 않던 것에서 나왔다. 조각들은 서로 호출하지 않고 PG·S3 공유 상태로만 이어진다</sub></p>

## 1. 증상과 영향

- 업로드 경로의 `_KEY_SUFFIX = ".pdf"`, `CORPUS_CONTENT_TYPE = "application/pdf"`, `_TEMP_SUFFIX = ".pdf"`가 고정이었다. 실제 첨부는 PDF뿐 아니라 HWP·txt·zip·법령 md·판례 메타 json까지 있었다.
- Notion 첨부의 진짜 파일명은 sync가 `corpus_file_part.notion_file_name`에 저장하고 있었다. 업로드 함수(`_stage_one_part`)가 그 값을 조회하지 않았을 뿐이다.
- 이미 `status='uploaded'`로 커밋된 파트는 멱등 재개 로직상 다시 처리되지 않는다. 코드만 고쳐서는 잘못 올라간 객체가 그대로 남는다.

## 2. 타임라인

| 일시 | 사건 |
|---|---|
| 07-29 | 정적 검사·유닛 58개 통과 후 첫 통합 스모크에서 Notion API 404. 설정에 database id가 아니라 data source(collection) id를 넣었음. 둘 다 UUID라 눈으로 구분되지 않음 |
| 07-30 | PR #36 머지. 리뷰에서 공유 첨부의 UNIQUE 위반, 즉시 재큐의 재시도 폭주 지적·수정 |
| 07-31 | 배포 후 `UndefinedTableError` 크래시 루프. Dockerfile에 `COPY migrations` 누락. PR #37 |
| 08-12 | 거짓 PDF 라벨링 발견. 파일명 기반 판정 도입, 백필 dry-run에서 미상 확장자 11건 중 8건이 정식 코퍼스임을 확인. PR #57 |
| 08-13 | 코퍼스 PDF 전용으로 정책 확정. 판정을 PDF만 허용으로 좁히고 비-PDF 30건 삭제(`succeeded=30 failed=0`). PR #59 |

## 3. 측정과 가설

### 가설 1: 유닛 테스트를 통과했으니 실제 호출도 된다 (틀림)

- 유닛 테스트는 `"catalog-ds"` 같은 가짜 id로 페이크 HTTP 클라이언트를 불렀다. 매핑·파싱·큐 로직은 검증되지만 "이 id가 실제 엔드포인트에서 유효한가"는 검증 대상이 아니었다.
- 가짜 값은 외부 시스템과의 계약을 검증하지 못한다. PR 전에 통합 스모크를 돌려 잡았다.

### 가설 2: 문서 키는 전역 UNIQUE여야 한다 (틀림)

- 여러 약관 문서가 공통 특약·별표 같은 첨부를 공유했다. 두 번째 문서를 동기화하는 순간 UNIQUE 위반으로 파트 upsert가 죽었다.
- 중복 방지는 애초에 S3 `HeadObject`(내용이 같으면 키가 같다)가 맡는 설계였다. DB 전역 UNIQUE는 불필요할 뿐 아니라 유효한 데이터를 막았다. 비유니크 인덱스로 낮췄다.

### 가설 3: 실패하면 바로 재시도하는 게 빠르다 (틀림)

- Notion API 레이트리밋 같은 **일시** 오류에서 같은 문서가 5초마다 재시도돼, 오류가 풀릴 시간도 없이 시도 예산을 다 태우고 영구 `failed`가 됐다. 지수 백오프로 재큐 시점을 미뤘다.

### 가설 4: 이상한 확장자는 개발 중 섞인 잡음이다 (대부분 틀림)

- 파일명 판정에서 미상 확장자로 스킵된 11건을 Notion 원본에서 하나씩 확인했다. 8건은 보험업법·개인정보보호법·소비자분쟁해결기준 법령 원문(md), KOICD 질병코드 통계, 금감원 분쟁조정사례 442건의 메타 JSON처럼 정식 라이선스로 등록된 자료였다. 나머지 3건(표 추출 도구 비교 노트)만 잡음이었다.
- 그래도 코퍼스는 PDF로만 한정하기로 정했다. 같은 원본은 로컬 원천 데이터셋에도 있어 유일한 사본을 지우는 것은 아니라고 Notion 기록으로 확인했다.

## 4. 원인

- **근본 원인**: 타입을 판정하지 않고 가정했다. 첨부 타입이 다양하다는 것은 데이터 소스(Notion 카탈로그)에서 이미 드러나 있었다.
- **겹친 약점**: 판정에 필요한 파일명이 저장 단계까지만 흐르고 사용 단계로는 흐르지 않았다. 멱등 재개 로직은 "이미 올라간 것"을 다시 보지 않아, 잘못 올라간 데이터는 별도 정리가 필요했다.
- **트리거**: 다운스트림(청킹·임베딩)을 붙이며 S3 객체의 실제 타입을 열어 본 것.

## 5. 검토한 선택지

결정 요인: (1) 타입을 추측하지 않는다, (2) 정책이 바뀌어도 한 곳만 고친다, (3) 정리 중 실패해도 DB가 존재하지 않는 객체를 가리키지 않는다.

| 선택지 | 장점 | 단점 | 채택 |
|---|---|---|---|
| ContentType을 `application/octet-stream`으로 | 거짓 PDF는 아님 | 다운스트림이 여전히 타입을 모름 | 아니오 |
| 다운로드 후 매직 바이트로 판정 | 파일명 오류에 강함 | 다운로드 비용, `.hwp.zip` 같은 복합 확장자 정보 손실 | 아니오 |
| 파일명 기반 판정, 판정 불가 시 즉시 실패 | 다운로드 전에 거름, 기존 재시도·상한 재사용 | 파일명이 틀리면 틀림 | 예 (`filetype.detect()`) |
| 모든 타입을 정직하게 지원 (#57) | 데이터 보존 | 코퍼스 범위와 맞지 않음 | 대체됨 → PDF 전용 (#59) |
| 정리 순서: S3 삭제 → DB 갱신 | — | DB 갱신 실패 시 없는 객체를 가리키는 `uploaded` 행 | 아니오 |
| 정리 순서: DB(`failed`, `s3_key=NULL`) → S3 삭제 | 최악이 무해한 고아 객체 | — | 예 |

재라벨링(백필) 때는 반대로 S3 `CopyObject` → DB 순서였다. 그때 목표는 "복사가 끝나기 전엔 원본을 건드리지 않는다"였고, 삭제에서는 피해야 할 것이 댕글링 참조라 순서가 뒤집혔다.

## 6. 조치

| PR | 내용 |
|---|---|
| #36 | Notion → PG 미러(증분 하루 1회 + 6일 주기 전수 재조정), `FOR UPDATE SKIP LOCKED` 우선순위 claim, 지수 백오프, 좀비 회수(TTL 900초 + 기동 시 복구), 스트리밍 다운로드 + 증분 SHA256, `HeadObject` dedup, 문서 키 비유니크 인덱스 |
| #37 | corpus_worker Dockerfile에 `COPY migrations` |
| #57 | `notion_file_name`을 업로드 경로까지 전달, `filetype.detect()`로 판정 일원화. 다운로드 전에 판정 |
| #59 | PDF 이외 거부. `corpus_worker/purge.py` + `scripts/purge_non_pdf_corpus.py`(기본 dry-run, `--apply`만 삭제). 백필 스크립트의 `asyncpg.PostgresError` 누락 수정 |

<p align="center"><img src="images/corpus/notion-s3-sketch.png" width="80%" alt="Notion → PostgreSQL → 스트리밍 다운로드 + SHA256 → S3 → PostgreSQL, embed_worker가 폴링"></p>
<p align="center"><sub>조각 사이를 PG·S3로만 잇는 구조. corpus_worker가 배포로 잠깐 멈춰도 임베딩은 이미 올라온 것을 계속 소비하고, 임베딩이 없어도 스테이징은 계속 쌓인다</sub></p>

## 7. 검증

| 검증 | 결과 | 출처 |
|---|---|---|
| 비-PDF 삭제 | dry-run 30건 확인 → `--apply` `succeeded=30 failed=0` → 재검증 dry-run 0건, HeadObject 404 | PR #59 |
| 공유 첨부 두 번째 문서 동기화 | 정상 upsert | PR #36 |

스테이징 처리량·실패율은 측정하지 않음. 그 뒤 단계(청킹·임베딩)의 관측 과제는 [약관 데이터와 검색 파이프라인](RAG-Pipeline)에 있다.

## 8. 회고

**잘된 점**
- 판정 불가를 실패로 처리한 덕에 잡음인 줄 알았던 자료가 정식 코퍼스라는 것이 드러났고, 지울 때 무엇을 지우는지 정확히 알았다.
- 되돌릴 수 없는 삭제(버킷 버저닝 꺼짐)를 dry-run 기본값과 DB 우선 순서로 감쌌다.

**아쉬운 점**
- 타입 지원을 넓혔다가(#57) 하루 만에 좁혔다(#59). 코퍼스 범위를 먼저 확정했다면 한 번에 끝났다.
- 같은 Dockerfile 누락을 OCR 워커가 사흘 뒤 다시 겪었다([별도 기록](유닛-테스트-209개를-통과했는데-OCR-결과가-한-건도-저장되지-않던-일)).

**운이 좋았던 점**
- 같은 원본이 로컬 원천 데이터셋에 있어 삭제가 유일한 사본을 지우는 일이 아니었다.

**다음에 한다면**
- 외부 시스템 id는 통합 스모크로 PR 전에 한 번 실호출한다.
- "이 데이터를 받는가"를 코드보다 먼저 정한다.

## 9. 후속 조치

| 항목 | 유형 | 상태 | 이슈 |
|---|---|---|---|
| 우선순위의 긴급도 반감기(5년)·수요도 점수는 초기 추정값 | 개선 | 미착수 | — |

## 참고

- 이슈 #35 / PR #36, #37, #57, #59
- `src/corpus_worker/filetype.py`, `purge.py`, `pipeline.py`, `priority.py`
- 관련 위키: [약관 데이터와 검색 파이프라인](RAG-Pipeline), [결정 로그](Decision-Log)
