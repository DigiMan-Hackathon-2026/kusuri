# kusuri（くすり）

> DigiMan クリとも의 의약품 모듈입니다.
> 일본인 여행자가 한국에서 받은 **약 이름이나 약 포장 사진**을 받아, **식약처 허가정보**로 어떤 약인지 확인하고, 성분·효능·주의사항을 **일본어**로 돌려줍니다.

약국에서 받은 약봉투와 상자에는 한국어만 적혀 있어서, 여행자는 내가 먹는 약이 어떤 성분이고 무엇을 조심해야 하는지 알기 어렵습니다. kusuri는 약 이름을 식약처 품목과 표준 성분에 연결하고, 허가문서의 정해진 항목만 일본어로 옮깁니다. 궁금한 점을 더 물으면 그 약의 허가문서를 찾아 근거와 함께 답합니다.

> **면책 조항**
> 공공데이터를 바탕으로 성분 정보와 허가문서 내용만 안내하며, 의학적 진단이나 복용 가능 여부는 판단하지 않습니다. 구매와 복용은 약사 또는 의사와 상담해야 합니다.

## 어떻게 동작하나요

```mermaid
flowchart LR
    U["사용자<br/>(LINE)"] <--> L["LINE 모듈<br/>(line-agent)"]
    L <-->|"약 이름 · 품목기준코드<br/>HTTP + JSON"| K["kusuri<br/>의약품 모듈"]
    L -->|"이름을 확정 못 했을 때"| ML["약 매칭 모델"]
    K -->|"사진 읽기 · 번역 · 답변"| G["Gemini API"]
    K -->|"허가문서"| M["식약처 API"]
```

LINE 모듈은 사진과 메시지를 받고, 매칭 모델을 부르고, 답장과 대화 상태를 맡습니다. kusuri는 상태를 저장하지 않고 약을 확인하고 설명하는 일만 합니다. 두 모듈은 약을 품목기준코드(`item_seq`)로 주고받습니다.

```mermaid
sequenceDiagram
    actor U as 사용자
    participant L as LINE 모듈
    participant K as kusuri
    participant ML as 매칭 모델

    U->>L: 약 사진
    alt 약 포장 사진을 고른 경우 (설정 시)
        L->>K: POST /v1/drug/photo {image}
    else 그 밖
        Note over L: 사진에서 약 이름 읽기
        L->>K: POST /v1/drug/prescription {drugs}
    end
    K-->>L: drugs[] (성분, item_seq 또는 후보)
    opt 제품이 확정되지 않음
        L->>ML: 약 이름
        ML-->>L: 품목코드 또는 후보
    end
    L->>K: POST /v1/drug/info {item_seq}
    K-->>L: 효능, 주의사항 (일본어)
    L-->>U: 안내 메시지
```

## 모듈 구성

kusuri는 네 가지 기능으로 나뉩니다. 약을 확인하는 단계에는 AI를 쓰지 않고, 사진 읽기·번역·답변에만 Gemini를 씁니다.

| 기능 | 엔드포인트 | 처리 방식 | AI 사용 |
| :--- | :--- | :--- | :--- |
| 약 확인 | `/v1/drug/prescription` | 약 이름 규칙 매칭 + 식약처 데이터 + 성분 사전 | 없음 |
| 약 안내 | `/v1/drug/info` | 허가문서의 정해진 항목을 번역 | 번역 (Gemini) |
| 추가 질문 | `/v1/drug/ask` | 그 약의 허가문서를 벡터 검색해 답변 (RAG) | 임베딩, 답변 (Gemini) |
| 사진 읽기 | `/v1/drug/photo` | 사진에서 약 이름과 함량을 읽고 약 확인으로 넘김 | Gemini |

### 약 확인

약 이름 목록을 받아 약마다 표준 성분과 품목기준코드를 돌려줍니다. 「타이레놀정500mg」처럼 적힌 이름을 규칙으로 정리해 식약처의 일반의약품·전문의약품 목록과 맞추고, 일·한·영 성분 사전으로 성분 이름을 붙입니다. 제품을 하나로 정할 수 없으면 `item_seq`를 `null`로 두고 후보(`candidate_items`)를 함께 보내며, LINE 모듈이 매칭 모델이나 사용자 선택으로 확정합니다.

### 약 안내

확정된 약의 허가문서를 식약처 API에서 받아 효능·효과와 주의사항 조항을 일본어로 옮깁니다. 번역 뒤에는 빠진 줄, 원문의 숫자·영문 약어 누락, 남은 한글을 검사해 걸리면 한 번 더 번역합니다. 품목이 정해지지 않았으면 `ambiguous`와 후보를, 성분만 확인되면 `no_product`를, 설명서를 받지 못하면 `no_document`와 원문 링크를 돌려줍니다. 번역에 실패하면 한국어 원문(`source`)을 그대로 씁니다.

### 추가 질문

「임신 중에도 먹어도 되나요?」 같은 질문을 받으면, 그 약의 허가문서 조각을 Qdrant 벡터 DB(`embeddinggemma`)에서 찾아 Gemini가 답합니다. 답변에는 근거가 된 원문 발췌(`sources`)가 함께 오고, 답을 만들지 못하면 발췌만 보여 줍니다. 인터넷 검색은 쓰지 않습니다.

### 사진 읽기 (선택)

LINE 모듈에서 `ANSIM_KUSURI_OCR=on`을 켜면, 사용자가 약 포장 사진을 고른 경우 사진을 `/v1/drug/photo`로 보냅니다. Gemini가 약 이름과 함량을 읽고, 읽은 이름은 곧바로 약 확인 단계로 넘어갑니다. 인식에 실패하면 LINE 모듈이 직접 글자를 읽어 `/v1/drug/prescription`을 부릅니다.

## HTTP API

| 엔드포인트 | 보내는 것 | 받는 것 | 제한 시간 | 연동 |
| :--- | :--- | :--- | :--- | :--- |
| `POST /v1/drug/prescription` | `drugs` (이름 목록) | 약마다 성분과 `item_seq` | 5초 | 사용 |
| `POST /v1/drug/info` | `item_seq` 또는 `name` | 성분, 효능, 주의사항 | 30초 이상 | 사용 |
| `POST /v1/drug/ask` | `question`, `item_seq` | 답변, 근거 원문 | 60초 | 제공 |
| `POST /v1/drug/photo` | `image` (base64) | 읽은 이름, 약마다 성분과 `item_seq` | 30초 | 사용 (설정 시) |
| `GET /health` | - | 서버 상태 | - | - |

"사용"은 2026-11-28 22시 기준 LINE 모듈(`line-agent`)의 코드가 호출하는 API입니다.

부르는 쪽이 지켜야 할 약속은 다섯 가지입니다.

1. HTTP 200이어도 `status`로 분기합니다. 못 찾음, 읽기 실패도 200입니다.
2. 약은 `item_seq`로 주고받습니다. `null`이면 후보에서 고르게 합니다.
3. kusuri는 상태를 저장하지 않습니다. 부르는 쪽이 보관합니다.
4. `notes_ja`와 원문 링크를 함께 보여 줍니다.
5. 인증이 없으므로 내부에서만 부릅니다.

전체 필드, 상태값, 예시는 [docs/api.md](docs/api.md)에 있습니다.

## 빠른 시작

Python 3.14, macOS에서 확인했습니다.

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env                 # 열어서 키 입력
python3 scripts/build_index.py       # 설명서 질문용 색인 (모델 약 1.2GB, 약 3분)
uvicorn app.main:app --port 8100     # 로컬 Qdrant를 쓰므로 워커는 1개
python3 -m unittest                  # 테스트
```

## 설정

| 환경 변수 | 용도 | 없으면 |
| :--- | :--- | :--- |
| `GEMINI_API_KEY` | 사진 읽기, 번역, 답변 | 사진은 `read_failed`, 안내·질문은 한국어 원문 |
| `MFDS_API_KEY` | 설명서 받기 ([공공데이터포털 15095677](https://www.data.go.kr/data/15095677/openapi.do)) | 안내는 성분까지만, 질문은 색인된 약만 |
| `GEMINI_MODEL` | Gemini 모델 | 기본 `gemini-3.8-flash` |
| `RAG_EMBED_MODEL` | 임베딩 모델 (바꾸면 색인을 다시 만듦) | 기본 `google/embeddinggemma-300m` |

## LINE 클라이언트(line-agent) 연동

LINE 봇에서는 [clients/line-bot](clients/line-bot/)의 TypeScript 호출·메시지 코드를 씁니다. Node.js 20.12 이상에서 동작합니다.

```ts
const drug = createDrugClient();
const res = await drug.prescription({ drugs: ["타이레놀정500mg"] });
const message = prescriptionMessage(res);
```

## 데이터 출처

| 파일 | 내용 | 출처 |
| :--- | :--- | :--- |
| `seed/kr_otc.json`, `seed/kr_rx.json` | 한국 일반의약품·전문의약품 목록 | 식품의약품안전처 (공공데이터포털 15095677) |
| `seed/kr_docs.json` | 시연용 한국 약 62개의 허가문서 (653개 조각) | 식품의약품안전처 |
| `seed/ingredients.json` | 일·한·영 성분 이름 사전 | 자체 작성 (`scripts/ingredients_table.tsv`) |

데이터 갱신 방법, 처리 상세와 시험 결과는 [docs/internals.md](docs/internals.md)에 있습니다.

## 개인정보와 제한 사항

설명서 내용, 질문과 문서 발췌, `/photo`로 받은 사진은 Google Gemini API로 전송됩니다. 사진은 서버에 저장하지 않고 로그에도 남기지 않으며, 약봉투의 이름과 생년월일은 가리고 찍도록 안내합니다.

- AI 번역과 답변은 틀리거나 빠질 수 있으며 약사 검수를 받지 않았습니다.
- `/photo`는 직접 만든 이미지로만 시험했습니다.
- 안내에는 부작용, 상호작용, 소아·고령자 항목이 포함되지 않습니다.
- 약물 상호작용 검사와 약 추천은 지원하지 않습니다.

추후 작업(미확정)으로 새로 허가된 약의 이름 조회, 자주 쓰는 약 미리 색인, 약봉투 전문을 받는 `text` 입력 제거와 사용 전 동의 안내를 검토하고 있습니다.

## 프로젝트 구조

```text
app/
  main.py           API 엔드포인트
  prescription.py   약 이름 → 성분, 품목 확인
  info.py           약 안내
  permit.py         식약처 허가문서 받기
  translate.py      번역과 검사
  photo.py          약 사진 읽기
  rag/              허가문서 검색과 답변
  rules/, data/     성분명 정규화, 약 데이터
  messages.py       한국어·일본어 안내 문구
clients/line-bot/   LINE 봇용 TypeScript 호출·메시지 코드
scripts/            데이터 수집·변환, 색인, 정확도 검사
seed/               서비스 데이터
tests/              테스트
experiments/        임베딩 모델 비교
docs/               호출 규약, 내부 처리, 트러블슈팅
```

## 문서

- [docs/api.md](docs/api.md): 호출 규약, 필드와 상태값
- [docs/internals.md](docs/internals.md): 내부 처리, 시험 결과, 데이터 갱신
- [docs/troubleshooting.md](docs/troubleshooting.md): 문제 해결
