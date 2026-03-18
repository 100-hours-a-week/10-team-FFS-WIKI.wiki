# AI Service API 설계 

## 0. 목차
- [1. 서비스 소개](#1-서비스-소개)
  - [1.1 디지털 옷장 등록](#11-디지털-옷장-등록-이미지-검증--ai-분석)
  - [1.2 자연어 기반 코디 추천](#12-자연어-기반-코디-추천)
  - [1.3 스타일 기반 쇼핑 검색](#13-스타일-기반-쇼핑-검색)
  - [1.4 옷장 벡터 관리](#14-옷장-벡터-관리-임베딩-저장삭제)
- [2. 전체 API 목록](#2-전체-api-목록)
- [3. API 상세 설명](#3-api-상세-설명)
  - [3.1 이미지 어뷰징 체크 API](#31-이미지-어뷰징-체크-api)
  - [3.2 이미지 분석 시작 API](#32-이미지-분석-시작-api)
  - [3.3 분석 상태 조회 API (Polling)](#33-분석-상태-조회-api-polling)
  - [3.4 임베딩 저장 API](#34-임베딩-저장-api)
  - [3.5 아이템 삭제 API](#35-아이템-삭제-api)
  - [3.6 코디 추천 API](#36-코디-추천-api)
  - [3.7 쇼핑 검색 API](#37-쇼핑-검색-api)
  - [3.8 S3 Presigned URL 발급 API (내부 통신용)](#38-S3-Presigned-URL-발급-api)

- [4. 통신 방식 비교 및 프로젝트 적용](#4-통신-방식-비교-및-프로젝트-적용)
  - [4.6 Polling 방식 선정 이유](#46-polling-방식-선정-이유)
- [5. 시스템 내 AI 서버의 위치와 역할](#5-시스템-내-ai-서버의-위치와-역할)
- [6. AI API 설계 시 고려 사항](#6-ai-api-설계-시-고려-사항)

---

## 1. 서비스 소개

### 1.1 디지털 옷장 등록 (이미지 검증 + AI 분석)

본 서비스는 사용자가 옷 사진을 업로드하면 AI가 자동으로 분석하여 디지털 옷장을 구축합니다. 하지만 업로드된 이미지가 실제로 패션 아이템인지, 중복된 옷은 아닌지, 품질이 적절한지를 일일이 판단하기는 어렵습니다. 이를 AI가 자동으로 수행합니다.

AI 모델은 다음을 수행합니다.
- 업로드 이미지가 패션 아이템인지 검증(어뷰징 체크)
- 중복 이미지 및 유사 아이템 감지(벡터 유사도)
- NSFW 및 품질 불량 이미지 필터링
- 세그멘테이션 후 카테고리/색상/소재/스타일 자동 분석
- 분석 결과를 BE로 전달 → 사용자가 수정 가능한 UI 제공(FE)
- 장시간 처리 작업은 비동기(Polling)로 처리하여 사용자 경험을 방해하지 않음

바로가기:
- [3.1 이미지 어뷰징 체크 API](#31-이미지-어뷰징-체크-api)
- [3.2 이미지 분석 시작 API](#32-이미지-분석-시작-api)
- [3.3 분석 상태 조회 API (Polling)](#33-분석-상태-조회-api-polling)

---

### 1.2 자연어 기반 코디 추천

본 서비스의 코디 추천은 단순 카테고리 매칭이 아니라, 사용자의 자연어 요청을 이해하고 개인 옷장에서 TPO(시간/장소/상황)에 맞는 코디를 추천합니다.

AI 모델 동작:
- 자연어 요청 입력(예: “내일 면접인데 깔끔한 코디 추천해줘”)
- LLM(Qwen-2.5-14B)이 의도 파싱(TPO/스타일/시즌 추출)
- 벡터DB(Qdrant)에서 사용자 옷장 내 후보 검색
- LLM이 코디 조합 생성 및 평가
- 상위 3개 코디를 BE로 전달 → UI 표시(FE)
- 아이템 부족 시 대체 구성 및 안내 메시지 제공

바로가기:
- [3.6 코디 추천 API](#36-코디-추천-api)

---

### 1.3 스타일 기반 쇼핑 검색

자연어 검색어를 이해하고(스타일/가격/브랜드), 외부 쇼핑몰 상품으로 코디 조합을 추천합니다.

AI 모델 동작:
- 자연어 쇼핑 검색 입력(예: “3만원 이하 Y2K 크롭탑 코디”)
- LLM이 필터 조건(가격/브랜드 등) 자동 파싱
- 벡터DB에서 사전 크롤링 상품 검색
- LLM이 코디 조합 생성
- 상위 3개 코디를 구매 링크와 함께 BE로 전달
- 결과가 없으면 빈 배열 반환(에러가 아닌 정상 응답)

바로가기:
- [3.7 쇼핑 검색 API](#37-쇼핑-검색-api)

---

### 1.4 옷장 벡터 관리 (임베딩 저장/삭제)

코디 추천과 쇼핑 검색은 벡터 유사도 기반으로 동작합니다. 등록/수정 시 임베딩을 생성하여 벡터DB에 저장하고, 삭제 시 벡터DB에서도 제거합니다.

AI 모델 동작:
- BE가 임베딩 저장 API 호출
- 메타데이터를 조합하여 캡션 생성
- sentence-transformers로 768차원 임베딩 생성
- Qdrant에 벡터와 메타데이터를 upsert 저장
- 삭제 요청 시 Qdrant에서 벡터 제거
- RDB와 벡터DB 간 일관성 유지

바로가기:
- [3.4 임베딩 저장 API](#34-임베딩-저장-api)
- [3.5 아이템 삭제 API](#35-아이템-삭제-api)

---

## 2. 전체 API 목록

| 분류 | Method | Endpoint | 설명 | 처리 방식 |
|------|:------:|----------|------|:---------:|
| 이미지 검증 | POST | `/ai/v1/closet/validate` | 이미지 어뷰징 체크 | 동기 |
| 이미지 분석 | POST | `/ai/v1/closet/analyze` | 세그멘테이션 + AI 분석 시작 | 비동기 |
| 분석 상태 조회 | GET | `/ai/v1/closet/batches/{batchId}` | 진행률 및 결과 조회 | Polling |
| 임베딩 저장 | POST | `/ai/v1/closet/embedding` | 벡터 생성 및 Qdrant 저장 | 동기 |
| 아이템 삭제 | DELETE | `/ai/v1/closet/{clothesId}` | Qdrant 벡터 삭제 | 동기 |
| 코디 추천 | POST | `/ai/v1/closet/outfit` | 내 옷장 기반 코디 추천 | 동기 |
| 쇼핑 검색 | POST | `/ai/v2/shop/outfit` | 상품 기반 코디 추천 | 동기 |
| URL 발급 | POST | `/api/internal/presigned-url` | 백엔드 내부 S3 업로드 URL 발급 | 동기 |

---

## 3. API 상세 설명

### 3.1 이미지 어뷰징 체크 API

#### 개요
| 항목 | 내용 |
|------|------|
| Endpoint | `/ai/v1/closet/validate` |
| Method | `POST` |
| 설명 | 이미지 포맷/용량/중복/유사/패션 여부/NSFW/품질 검증 |
| 처리 방식 | 동기 (즉시 반환) |

#### Request
```json
{
    "userId":123,
    "images":[
        "https://s3.example.com/image1.jpg",
        "https://s3.example.com/image2.jpg",
        "https://s3.example.com/image3.jpg",
        "https://s3.example.com/image4.jpg",
        "https://s3.example.com/image5.jpg"
    ]
}
```



| 필드 | 타입 | 필수 | 설명 | 제약조건 |
|------|------|:----:|------|----------|
| `user_id` | string | o| 사용자 고유 식별자 | UUID 권장 |
| `images` | string[] | o | 검증할 이미지 URL 목록 | 최대 10개 |

#### Response (200 OK)
> 주의: validate는 “검증 결과”만 반환하며, 비동기 작업 식별자는 analyze에서 발급합니다.



```json

{
    "success":true,
    "validationSummary":{
        "total":5,
        "passed":3,
        "failed":2
    },
    "validationResults":[
        {
            "originUrl":"https://s3.example.com/image1.jpg",
            "passed":true
        },
        {
            "originUrl":"https://s3.example.com/image2.jpg",
            "passed":true
        },
        {
            "originUrl":"https://s3.example.com/image3.jpg",
            "passed":true
        },
        {
            "originUrl":"https://s3.example.com/image4.jpg",
            "passed":false,
            "error":"DUPLICATE"
        },
        {
            "originUrl":"https://s3.example.com/image5.jpg",
            "passed":false,
            "error":"NSFW"
        }
    ]
}
```

#### 에러 코드
| Step | 코드 | HTTP | 설명 |
|:----:|------|:----:|------|
| 1 | `INVALID_FORMAT` | 400 | 지원하지 않는 이미지 포맷 |
| 1 | `FILE_TOO_LARGE` | 400 | 파일 크기 10MB 초과 |
| 2a | `EXACT_DUPLICATE` | 422 | 완전 동일 이미지 존재 |
| 2b | `SIMILAR_ITEM` | 422 | 유사 아이템 존재 (similarity ≥ 0.95) |
| 3 | `NOT_FASHION` | 422 | 패션 아이템 아님 |
| 4 | `NSFW_DETECTED` | 422 | 부적절 콘텐츠 감지 |
| 5 | `TOO_BLURRY` | 422 | 이미지 품질 불량 |
| - | `ALL_VALIDATION_FAILED` | 422 | 모든 이미지 검증 실패 |

---

### 3.2 이미지 분석 시작 API

#### 개요
| 항목 | 내용 |
|------|------|
| Endpoint | `/ai/v1/closet/analyze` |
| Method | `POST` |
| 설명 | 검증 통과 이미지 배경 제거 및 AI 분석 시작 |
| 처리 방식 | 비동기 (즉시 202 반환) |

#### 시퀀스 다이어그램
```mermaid
sequenceDiagram
    participant BE as Spring Backend
    participant AI as AI Service
    participant GPU as GPU Worker (RunPod)
    participant S3 as S3 Storage
    BE->>AI: POST /ai/v1/closet/analyze (images)
    AI-->>BE: 202 Accepted (task_id 즉시 반환)

    Note over AI,GPU: 백그라운드 처리 시작

    loop 각 이미지
        AI->>GPU: 배경 제거 요청 (rembg)
        GPU-->>AI: 배경 제거된 이미지
        AI->>S3: 처리 이미지 저장

        AI->>GPU: BLIP-2 이미지 분석
        GPU-->>AI: 카테고리/색상/소재/스타일/캡션

        AI->>AI: 결과 저장 (상태 갱신)
    end
```

#### Request
```json
{
    "userId":123,
    "batchId":"123e4567-e89b-12d3-a456-426614174000",
    "images":[
        {
            "sequence":0,
            "targetImage":"https://s3.example.com/image1.jpg",
            "taskId":"123e4567-e89b-12d3-a456-426614174001",
            "fileUploadInfo":{
                "fileId":45,
                "objectKey":"sample1.jpg",
                "presignedUrl":"https://s3.example.com/sample-upload1.jpg"
            }
        },
        {
            "sequence":1,
            "targetImage":"https://s3.example.com/image2.jpg",
            "taskId":"123e4567-e89b-12d3-a456-426614174002",
            "fileUploadInfo":{
                "fileId":46,
                "objectKey":"sample2.jpg",
                "presignedUrl":"https://s3.example.com/sample-upload2.jpg"
            }
        },
        {
            "sequence":2,
            "targetImage":"https://s3.example.com/image3.jpg",
            "taskId":"123e4567-e89b-12d3-a456-426614174003",
            "fileUploadInfo":{
                "fileId":47,
                "objectKey":"sample3.jpg",
                "presignedUrl":"https://s3.example.com/sample-upload3.jpg"
            }
        }
    ]
}
```

| 필드 | 타입 | 필수 | 설명 |
|------|------|:----:|------|
| `user_id` | string | o | 사용자 식별자 |
| `images` | array | o | 분석할 이미지 목록(통과된 것만) |
| `images[].origin_url` | string | o | 원본 이미지 URL |
| `images[].upload_url` | string | o | S3 업로드된 이미지 URL |

#### Response (202 Accepted)
```json
{
  "batchId": "123e4567-e89b-12d3-a456-426614174000",
  "status": "IN_PROGRESS",
  "meta": {
    "total": 3,
    "completed": 1,
    "processing": 2
  },
  "results": [
    {
        "taskId" : "123e4567-e89b-12d3-a456-426614174001",
        "status": "PREPROCESSING"
    },
    {
        "taskId" : "123e4567-e89b-12d3-a456-426614174002",
        "status": "PREPROCESSING"
    },
    {
        "taskId" : "123e4567-e89b-12d3-a456-426614174003",
        "status": "PREPROCESSING"
    }
  ]
}
```

#### 에러 코드
| 코드 | HTTP | 설명 |
|------|:----:|------|
| `INVALID_REQUEST` | 400 | 필수 필드 누락/형식 오류 |
| `ALREADY_PROCESSING` | 409 | 이미 처리 중인 작업 |
| `NO_VALID_IMAGES` | 422 | 분석할 이미지 없음 |

---

### 3.3 분석 상태 조회 API (Polling)

#### 개요
| 항목 | 내용 |
|------|------|
| Endpoint | `/ai/v1/closet/batches/{batchId}` |
| Method | `GET` |
| 설명 | 분석 작업 진행 상태 및 결과 조회 |
| 처리 방식 | Polling |

#### Polling 정책 (권장)
- 기본 간격: **5초**
- 변화 없음(진행률 미변경) 시: **10초 → 20초로 백오프**
- 최대 폴링: **5분(또는 60회)** 초과 시 FE는 TIMEOUT 처리(UI 안내)
- FE 제약: **화면 활성 상태에서만 폴링**, 비활성 시 중단/완화

#### 시퀀스 다이어그램
```mermaid
sequenceDiagram
    participant BE as Spring Backend
    participant AI as AI Service
    loop Polling (기본 5초, 백오프 적용)
        BE->>AI: GET /ai/v1/closet/tasks/{taskId}
        alt 처리 중
            AI-->>BE: status: PROCESSING, progress/meta
        else 완료
            AI-->>BE: status: COMPLETED, results
        else 실패
            AI-->>BE: status: FAILED, error
        end
    end
```

#### Request
| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:----:|------|
| `batchId` | path | string | o | 작업 식별자 |

#### Response - 진행 중 (200 OK)
```json
{
    "batchId":"123e4567-e89b-12d3-a456-426614174000",
    "status":"IN_PROGRESS",
    "meta":{
        "total":3,
        "completed":1,
        "processing":2,
        "isFinished":false
    },
    "results":[
        {
            "taskId":"123e4567-e89b-12d3-a456-426614174001",
            "status":"PREPROCESSING"
        },
        {
            "taskId":"123e4567-e89b-12d3-a456-426614174002",
            "status":"ANALYZING",
            "fileId":2
        },
        {
            "taskId":"123e4567-e89b-12d3-a456-426614174003",
            "status":"COMPLETED",
            "fileId":3,
            "major":{
                "category":"TOP",
                "color":[
                    "빨강"
                ],
                "material":[
                    "니트"
                ],
                "styleTags":[
                    "캐주얼",
                    "따뜻한"
                ]
            },
            "extra":{
                "metaData":{
                    "gender":"남녀공용",
                    "season":[
                        "봄",
                        "가을"
                    ],
                    "formality":"세미 포멀",
                    "fit":"오버핏",
                    "occasion":[
                        "면접",
                        "비즈니스 미팅",
                        "출근"
                    ]
                },
                "caption":"골드 버튼 디테일이 들어간 캐주얼한 스타일의 빨간색 니트입니다."
            }
        }
    ]
}
```

#### Response - 완료 (200 OK)
```json
{
    "batchId":"123e4567-e89b-12d3-a456-426614174000",
    "status":"COMPLETED",
    "meta":{
        "total":3,
        "completed":3,
        "processing":0,
        "isFinished":true
    },
    "results":[
        {
            "taskId":"123e4567-e89b-12d3-a456-426614174001",
            "status":"COMPLETED",
            "fileId":1,
            "major":{
                "category":"TOP",
                "color":[
                    "네이비"
                ],
                "material":[
                    "코튼"
                ],
                "styleTags":[
                    "캐주얼",
                    "베이직"
                ]
            },
            "extra":{
                "metaData":{
                    "gender":"남성",
                    "season":[
                        "봄",
                        "여름"
                    ],
                    "formality":"캐주얼",
                    "fit":"레귤러",
                    "occasion":[
                        "일상",
                        "데이트"
                    ]
                },
                "caption":"심플한 네이비 코튼 티셔츠입니다."
            }
        },
        {
            "taskId":"123e4567-e89b-12d3-a456-426614174002",
            "status":"COMPLETED",
            "fileId":2,
            "major":{
                "category":"BOTTOM",
                "color":[
                    "블랙"
                ],
                "material":[
                    "데님"
                ],
                "styleTags":[
                    "캐주얼",
                    "베이직"
                ]
            },
            "extra":{
                "metaData":{
                    "gender":"남녀공용",
                    "season":[
                        "봄",
                        "가을"
                    ],
                    "formality":"캐주얼",
                    "fit":"슬림",
                    "occasion":[
                        "일상",
                        "출근"
                    ]
                },
                "caption":"블랙 슬림핏 데님 팬츠입니다."
            }
        },
        {
            "taskId":"123e4567-e89b-12d3-a456-426614174003",
            "status":"COMPLETED",
            "fileId":3,
            "major":{
                "category":"TOP",
                "color":[
                    "빨강"
                ],
                "material":[
                    "니트"
                ],
                "styleTags":[
                    "캐주얼",
                    "따뜻한"
                ]
            },
            "extra":{
                "metaData":{
                    "gender":"남녀공용",
                    "season":[
                        "봄",
                        "가을"
                    ],
                    "formality":"세미 포멀",
                    "fit":"오버핏",
                    "occasion":[
                        "면접",
                        "비즈니스 미팅",
                        "출근"
                    ]
                },
                "caption":"골드 버튼 디테일이 들어간 캐주얼한 스타일의 빨간색 니트입니다."
            }
        }
    ]
}
```

#### 에러 코드
| 코드 | HTTP | 설명 |
|------|:----:|------|
| `TASK_NOT_FOUND` | 404 | 존재하지 않는 task_id |
| `TASK_EXPIRED` | 410 | 만료된 작업(예: 24시간 후 삭제) |

---

### 3.4 임베딩 저장 API

#### 개요
| 항목 | 내용 |
|------|------|
| Endpoint | `/ai/v1/closet/embedding` |
| Method | `POST` |
| 설명 | 메타데이터 캡션 생성 → 임베딩 → Qdrant 저장 |
| 처리 방식 | 동기 (~200ms) |

#### 시퀀스 다이어그램
```mermaid
sequenceDiagram
    participant BE as Spring Backend
    participant AI as AI Service
    participant EMB as Embedding Model
    participant Qdrant as Qdrant
    BE->>AI: POST /ai/v1/closet/embedding
    AI->>AI: 메타데이터 → 캡션 조합
    AI->>EMB: 캡션 텍스트 임베딩
    EMB-->>AI: 768차원 벡터 반환
    AI->>Qdrant: upsert (item_id, vector, payload)
    Qdrant-->>AI: 저장 완료
    AI-->>BE: 200 OK (caption, indexed: true)
```

#### Request
```json
{
    "userId":123,
    "clothesId":10,
    "imageUrl":"https://s3.example.com/asdfasdfasdfasdf.png",
    "major":{
        "category":"TOP",
        "color":[
            "빨강"
        ],
        "material":[
            "니트"
        ],
        "styleTags":[
            "캐주얼",
            "따뜻한"
        ]
    },
    "extra":{
        "metaData":{
            "gender":"남녀공용",
            "season":[
                "봄",
                "가을"
            ],
            "formality":"세미 포멀",
            "fit":"오버핏",
            "occasion":[
                "면접",
                "비즈니스 미팅",
                "출근"
            ]
        },
        "caption":"골드 버튼 디테일이 들어간 캐주얼한 스타일의 빨간색 니트입니다."
    }
}
```

#### Response (200 OK)
```json
{
  "clothesId": "10",
  "indexed": true
}
```

#### 에러 코드
| 코드 | HTTP | 설명 |
|------|:----:|------|
| `INVALID_REQUEST` | 400 | 필수 필드 누락/파싱 실패 |
| `INVALID_METADATA` | 400 | 메타데이터 형식 오류 |
| `INVALID_CATEGORY` | 400 | 지원하지 않는 카테고리 |
| `USER_NOT_FOUND` | 404 | 존재하지 않는 user_id |
| `EMBEDDING_ERROR` | 500 | 임베딩 생성 실패 |
| `VECTOR_STORE_ERROR` | 500 | Qdrant 저장 실패 |
| `SERVICE_UNAVAILABLE` | 503 | Qdrant 장애 |

---

### 3.5 아이템 삭제 API

#### 개요
| 항목 | 내용 |
|------|------|
| Endpoint | `/ai/v1/closet/{clothesId}` |
| Method | `DELETE` |
| 설명 | Qdrant 벡터DB에서 아이템 삭제 |
| 처리 방식 | 동기 (~50ms) |

#### 시퀀스 다이어그램
```mermaid
sequenceDiagram
    participant BE as Spring Backend
    participant AI as AI Service
    participant Qdrant as Qdrant
    BE->>AI: DELETE /ai/v1/closet/{itemId}?user_id=xxx
    AI->>Qdrant: 소유권 확인 (user_id 매칭)
    alt 소유권 확인 성공
        AI->>Qdrant: delete point (item_id)
        Qdrant-->>AI: 삭제 완료
        AI-->>BE: 200 OK (deleted: true)
    else 소유권 없음
        AI-->>BE: 403 Forbidden
    else 아이템 없음
        AI-->>BE: 404 Not Found
    end
```

#### Request
| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:----:|------|
| `clothesId` | path | string | o | 삭제할 아이템 ID |
| `user_id` | query | string | o | 사용자 식별자(소유권 확인) |

#### Response (204 OK)

#### 에러 코드
| 코드 | HTTP | 설명 |
|------|:----:|------|
| `INVALID_REQUEST` | 400 | user_id 누락 |
| `FORBIDDEN` | 403 | 타 사용자 아이템 삭제 시도 |
| `ITEM_NOT_FOUND` | 404 | 존재하지 않는 item_id |
| `VECTOR_DELETE_ERROR` | 500 | Qdrant 삭제 실패 |
| `SERVICE_UNAVAILABLE` | 503 | Qdrant 장애 |

---

### 3.6 코디 추천 API

#### 개요
| 항목 | 내용 |
|------|------|
| Endpoint | `/ai/v1/closet/outfit` |
| Method | `POST` |
| 설명 | 자연어 요청 분석 → 내 옷장에서 코디 추천 |
| 처리 방식 | 동기 (5~15초) |

#### Request
```json
{
    "userId":123,
    "query":"내일 면접인데 깔끔하면서 너무 딱딱하지 않은 코디 추천해줘",
    "sessionId":null,
    "weather":{
        "temperature":15,
        "condition":"sunny"
    },
    "urls":[
        {
            "fileId":46,
            "objectKey":"sample100.jpg",
            "presignedUrl":"https://s3.example.com/sample-upload100.jpg"
        },
        {
            "fileId":47,
            "objectKey":"sample101.jpg",
            "presignedUrl":"https://s3.example.com/sample-upload101.jpg"
        },
        {
            "fileId":48,
            "objectKey":"sample102.jpg",
            "presignedUrl":"https://s3.example.com/sample-upload102.jpg"
        }
    ]
}
```

#### Response (200 OK)
```json
{
    "querySummary":"면접에 어울리는 세미포멀 코디입니다",
    "outfits":[
        {
            "outfitId":"outfit_001",
            "description":"네이비 블레이저와 슬랙스로 구성한 정돈된 느낌의 코디",
            "fallbackNotice":null,
            "items":[
                {
                    "clothesId":50
                },
                {
                    "clothesId":51
                },
                {
                    "clothesId":52
                }
            ],
            "fileId":46
        },
        {
            "outfitId":"outfit_002",
            "description":"니트와 면바지로 구성한 편안하면서 깔끔한 코디",
            "fallbackNotice":"정장 바지가 없어서 면바지로 대체했어요",
            "items":[
                {
                    "clothesId":53
                },
                {
                    "clothesId":54
                }
            ],
            "fileId":47
        },
        {
            "outfitId":"outfit_003",
            "description":"예쁜 옷으로 구성한 멋진 코디",
            "fallbackNotice":null,
            "items":[
                {
                    "clothesId":55
                },
                {
                    "clothesId":56
                }
            ],
            "fileId":48
        }
    ],
    "sessionId":null
}
```


필드 | 타입 | 설명
-- | -- | --
result_message | string \| null | 코디 구성 시 제약사항 안내 메시지. 요청한 아이템이 부족하여 대체했거나, 일부 조건을 충족하지 못한 경우 사용자에게 안내할 내용. 정상 구성 시 null



#### 에러 코드
| 코드 | HTTP | 설명 |
|------|:----:|------|
| `INVALID_REQUEST` | 400 | 필수 필드 누락/파싱 실패 |
| `INVALID_QUERY` | 400 | query가 비어있거나 너무 짧음 |
| `USER_NOT_FOUND` | 404 | 존재하지 않는 user_id |
| `EMPTY_CLOSET` | 422 | 옷장에 등록된 옷 없음 |
| `INSUFFICIENT_ITEMS` | 422 | 코디 구성 불가(아이템 부족) |
| `NO_MATCHING_ITEMS` | 422 | 조건에 맞는 옷 없음 |
| `LLM_ERROR` | 500 | LLM 호출 실패 |
| `VECTOR_SEARCH_ERROR` | 500 | Qdrant 검색 실패 |
| `SERVICE_UNAVAILABLE` | 503 | 외부 의존성 장애 |

---

### 3.7 쇼핑 검색 API

#### 개요
| 항목 | 내용 |
|------|------|
| Endpoint | `/ai/v2/shop/outfit` |
| Method | `POST` |
| 설명 | 자연어 검색 → 상품 기반 코디 조합 추천 |
| 처리 방식 | 동기 (3~10초) |

#### Request
```json
{
    "userId": 123,
    "query": "3만원 이하 Y2K 감성 크롭탑 코디",
    "sessionId": null
}
```
#### Response (200 OK)
```json
{
    "querySummary":"Y2K 감성의 크롭탑 코디입니다 (3만원 이하)",
    "outfits":[
        {
            "outfitId":"outfit_s001",
            "items":[
                {
                    "productId":"prod_001",
                    "title":"Y2K 빈티지 크롭탑",
                    "brand":"무신사스탠다드",
                    "price":29000,
                    "imageUrl":"https://image.musinsa.com/images/goods_img/001.jpg",
                    "link":"https://www.musinsa.com/app/goods/001",
                    "source":"musinsa",
                    "category":"상의"
                },
                {
                    "productId":"prod_002",
                    "title":"로우라이즈 와이드 데님",
                    "brand":"무신사스탠다드",
                    "price":45000,
                    "imageUrl":"https://image.musinsa.com/images/goods_img/002.jpg",
                    "link":"https://www.musinsa.com/app/goods/002",
                    "source":"musinsa",
                    "category":"하의"
                }
            ]
        },
        {
            "outfitId":"outfit_s002",
            "items":[
                {
                    "productId":"prod_001",
                    "title":"Y2K 빈티지 크롭탑",
                    "brand":"무신사스탠다드",
                    "price":29000,
                    "imageUrl":"https://image.musinsa.com/images/goods_img/001.jpg",
                    "link":"https://www.musinsa.com/app/goods/001",
                    "source":"musinsa",
                    "category":"상의"
                },
                {
                    "productId":"prod_002",
                    "title":"로우라이즈 와이드 데님",
                    "brand":"무신사스탠다드",
                    "price":45000,
                    "imageUrl":"https://image.musinsa.com/images/goods_img/002.jpg",
                    "link":"https://www.musinsa.com/app/goods/002",
                    "source":"musinsa",
                    "category":"하의"
                }
            ]
        },
        {
            "outfitId":"outfit_s001]3",
            "items":[
                {
                    "productId":"prod_001",
                    "title":"Y2K 빈티지 크롭탑",
                    "brand":"무신사스탠다드",
                    "price":29000,
                    "imageUrl":"https://image.musinsa.com/images/goods_img/001.jpg",
                    "link":"https://www.musinsa.com/app/goods/001",
                    "source":"musinsa",
                    "category":"상의"
                },
                {
                    "productId":"prod_002",
                    "title":"로우라이즈 와이드 데님",
                    "brand":"무신사스탠다드",
                    "price":45000,
                    "imageUrl":"https://image.musinsa.com/images/goods_img/002.jpg",
                    "link":"https://www.musinsa.com/app/goods/002",
                    "source":"musinsa",
                    "category":"하의"
                }
            ]
        }
    ],
    "sessionId":null
}
```

#### Response - 검색 결과 없음 (200 OK)
```json
{
  "query_summary": "검색 결과가 없습니다",
  "outfits": [],
  "session_id": null
}
```

#### 에러 코드
| 코드 | HTTP | 설명 |
|------|:----:|------|
| `INVALID_REQUEST` | 400 | 필수 필드 누락/파싱 실패 |
| `INVALID_QUERY` | 400 | query가 비어있거나 너무 짧음 |
| `USER_NOT_FOUND` | 404 | 존재하지 않는 user_id |
| `INSUFFICIENT_PRODUCTS` | 422 | 코디 구성할 상품 부족 |
| `LLM_ERROR` | 500 | LLM 호출 실패 |
| `VECTOR_SEARCH_ERROR` | 500 | Qdrant 검색 실패 |
| `SERVICE_UNAVAILABLE` | 503 | 외부 의존성 장애 |

---

### 3.8 S3 Presigned URL 발급 API (내부 통신용)

이 API는 V2 개발 과정 중 새롭게 추가됐습니다. 카프카 메시지 큐로 전환하면서 기존 API Request body에 S3 Presign### 3.7 쇼핑 검색 API
ed url을 포함해서 통신하던 방식 대신, AI 서버가 Spring Backend에 1회용 업로드용 서명된 Presigned URL 발급을 요청하기 위한 백엔드 전용 API 입니다.


#### 개요
| 항목 | 내용 |
|------|------|
| Request to | Spring Backend Server |
| Endpoint | `/api/internal/presigned-url` |
| Method | `POST` |
| 설명 | AI가 세그멘테이션, 상품화한 전처리 이미지들을 S3에 즉시 업로드하기 위해, 업로드 권한이 부여된 서명된 URL을 N개 일괄 요청합니다. |
| 처리 방식 | 동기 HTTP 요청 (AI Service -> Spring Backend) |

### Request (from AI to Spring BE)
```json
{
    "userId": 123,
    "purpose": "CLOTHES",
    "files": [
        {
            "name": "item_0.png",
            "type": "image/png"
        },
        {
            "name": "item_1.png",
            "type": "image/png"
        }
    ]
}
```

### Response (from Spring BE to AI)
```json
{
  "success": true,
  "data": [
    {
      "fileId": 100,
      "objectKey": "segmentation/123/uuid1.jpg",
      "presignedUrl": "https://s3.example.com/segmentation/...",
      "presignedGetUrl": "https://s3.example.com/segmentation/get/..."
    },
    {
      "fileId": 101,
      "objectKey": "segmentation/123/uuid2.jpg",
      "presignedUrl": "https://s3.example.com/segmentation/...",
      "presignedGetUrl": "https://s3.example.com/segmentation/get/..."
    }
  ]
}
```


---

## 4. 통신 방식 비교 및 프로젝트 적용
### 4.1 개요

AI 모델 추론은 수 초에서 수십 초가 소요될 수 있어, 통신 방식 선택이 중요하다.

| 방식 | 설명 | 적합한 경우 |
|------|------|-------------|
| **동기 (Sync)** | 요청 후 응답까지 대기 | 짧은 처리 시간 (~수 초) |
| **Polling** | 클라이언트가 주기적으로 상태 조회 | 긴 처리 시간, 단순 구현 |
| **Webhook (Callback)** | 서버가 완료 시 클라이언트에 알림 | 긴 처리 시간, 실시간성 필요 |
| **하이브리드** | 상황에 따라 혼합 사용 | 다양한 처리 시간 |

### 4.2 Polling 방식

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant Worker
    Client->>Server: POST /start-task
    Server->>Worker: 작업 큐에 추가
    Server-->>Client: 202 Accepted (task_id)
    
    loop 5초 간격
        Client->>Server: GET /tasks/{task_id}
        alt 처리 중
            Server-->>Client: status: PROCESSING
        else 완료
            Server-->>Client: status: COMPLETED + result
        end
    end
```

#### 장점

| 장점 | 설명 |
|------|------|
| 구현 단순 | 클라이언트가 HTTP GET만 반복 |
| 방화벽 친화적 | 단방향 통신 (Client → Server) |
| 상태 확인 용이 | 언제든 진행률 조회 가능 |
| 연결 유지 불필요 | 네트워크 끊김에 강함 |

#### 단점

| 단점 | 설명 |
|------|------|
| 불필요한 요청 | 완료 전까지 반복 호출 |
| 지연 발생 | Polling 간격만큼 지연 |
| 서버 부하 | 다수 클라이언트 시 부하 증가 |


### 4.3 Webhook (Callback) 방식

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant Worker
    Client->>Server: POST /start-task (callback_url 포함)
    Server->>Worker: 작업 큐에 추가
    Server-->>Client: 202 Accepted (task_id)
    
    Note over Worker: 백그라운드 처리 중...
    
    Worker->>Client: POST callback_url (result)
    Client-->>Worker: 200 OK
```

#### 장점

| 장점 | 설명 |
|------|------|
| 즉시 알림 | 완료 즉시 결과 전달 |
| 효율적 | 불필요한 Polling 없음 |
| 실시간성 | 최소 지연 |

#### 단점

| 단점 | 설명 |
|------|------|
| 클라이언트 엔드포인트 필요 | 콜백 받을 서버 필요 |
| 방화벽 이슈 | 역방향 호출 필요 |
| 실패 처리 복잡 | 콜백 실패 시 재시도 로직 필요 |


### 4.4 하이브리드 방식

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant Worker
    Client->>Server: POST /start-task
    Server->>Worker: 작업 큐에 추가
    Server-->>Client: 202 Accepted (task_id)
    
    par Polling (백업)
        loop 10초 간격
            Client->>Server: GET /tasks/{task_id}
            Server-->>Client: status
        end
    and Webhook (우선)
        Worker->>Client: POST callback_url (result)
        Client-->>Worker: 200 OK
    end
```

#### 장점

| 장점 | 설명 |
|------|------|
| 안정성 | Webhook 실패 시 Polling으로 백업 |
| 실시간성 | Webhook으로 즉시 알림 |
| 유연성 | 클라이언트 환경에 따라 선택 |

### 4.5 본 프로젝트 적용

| API | 방식 | 이유 |
|-----|------|------|
| `/ai/v1/closet/validate` | 동기 | 1~2초 소요, 즉시 결과 필요 |
| `/ai/v1/closet/analyze` | Polling | 수십 초~수 분 소요, 진행률 표시 필요 |
| `/ai/v1/closet/embedding` | 동기 | ~200ms 소요 |
| `/ai/v1/closet/{itemId}` | 동기 | ~50ms 소요 |
| `/ai/v1/closet/outfit` | 동기 | 5~15초 소요, HTTP 타임아웃 내 처리 가능 |
| `/ai/v2/shop/outfit` | 동기 | 3~10초 소요, HTTP 타임아웃 내 처리 가능 |

---

### 4.6 Polling 방식 선정 이유 및 한계점 (V2 전환의 계기)

본 기능은 비동기 작업의 처리 상태를 사용자에게 전달하는 것이 목적이며, 초단위 이하의 실시간성이 필수 요구사항은 아니었습니다. 사용자는 작업 완료 여부를 확인하는 수준의 응답을 기대하므로, 일정 주기의 상태 확인으로도 충분한 사용자 경험을 제공할 수 있다고 판단했습니다.

Polling 방식은 구현이 단순하고 안정적이며, 별도의 수신 엔드포인트를 운영하지 않아도 되기 때문에 초기 개발 단계에서 보안 및 운영 리스크를 최소화할 수 있습니다. Callback/Webhook 방식은 인증/재시도/중복 처리 등 추가 설계가 필요해 초기 구현 복잡도가 상대적으로 높다고 판단했습니다.

단, 고정 주기 Polling은 서버 부하로 이어질 수 있으므로 변화가 없을 경우 폴링 간격을 늘리는 백오프와 화면 활성 상태에서만 폴링하는 정책을 적용하여 불필요한 요청을 줄입니다. 향후 트래픽 증가나 실시간 요구가 높아질 경우, 상태 조회 API를 기반으로 SSE 또는 Callback 방식으로 확장할 수 있도록 설계했습니다.

그러나 프로젝트 고도화 단계에서 진행한 부하테스트(k6, VU 400) 결과 한계를 확인했습니다.
 - 트래픽의 89%가 낭비 : 정상적인 분석 요청 대비 나머지 89%가 의미없는 상태 확인(Polling) 트래픽으로 밝혀졌습니다.
 - 연쇄적 자원 고갈 : 이러한 폴링 부하는 단순 네트워크 낭비에 그치지 않고, Backend(Spring)dhk AI Server(FastAPI) 양측의 이벤트 루프와 커넥션 풀을 순식간에 고갈 시키는 주원 으로 작용했습니다. 

이에 따라 V2 아키텍처에서는 HTTP Polling 방식을 폐기하고, AI 서버는 Kafka 기반 비동기 메시지 큐로 전환 했습니다.

---

## 5. 시스템 내 AI 서버의 위치와 역할

### 5.1 AI 서버의 역할
| 역할 | 설명 | 관련 API |
|------|------|----------|
| 이미지 품질 게이트 | 부적절한 이미지 필터링 | `/ai/v1/closet/validate` |
| 이미지 프로세싱 | 세그멘테이션, 분석, 캡셔닝 | `/ai/v1/closet/analyze`, `/ai/v1/closet/tasks/{taskId}` |
| 벡터 관리 | 임베딩 생성, Qdrant CRUD | `/ai/v1/closet/embedding`, `DELETE /ai/v1/closet/{itemId}` |
| 지능형 검색 | 자연어 → 벡터 검색 | `/ai/v1/closet/outfit`, `/ai/v2/shop/outfit` |
| 코디 추론 | LLM 기반 코디 조합/평가 | `/ai/v1/closet/outfit`, `/ai/v2/shop/outfit` |

### 5.2 책임 분리
| 구분 | Spring Backend | AI Service |
|------|----------------|------------|
| 외부 요청 진입점 |  (API Gateway/JWT) o |  (내부 전용) X |
| 데이터 저장 | RDB (PostgreSQL) | VectorDB (Qdrant) |
| 비즈니스 로직 | 사용자/권한/도메인 정책 | AI 추론/벡터 연산 |
| 인증/인가 | JWT, OAuth | 내부 인증(API Key 등) |
| 확장 전략 | 수평 확장(Stateless) | GPU 스케일링(RunPod) |

---

## 6. AI API 설계 시 고려 사항

| 항목 | 고려 사항 | 대응 전략 |
|------|-----------|-----------|
| 서비스 내 역할 | AI 서버는 추론 전용 서비스, BE가 전체 요청 흐름 제어 | AI 서비스 직접 호출은 제한(Backend 경유), JSON 스키마 표준화 |
| 추론 지연 | 이미지 분석은 수십 초~수 분, LLM은 3~10초 | 분석은 비동기+Polling, 추천/검색은 동기(타임아웃 내) |
| 동시 요청 처리 | GPU 리소스 제한 | 큐 기반 처리(분석), 워커 수/배치 전략 조정 |
| 콜드스타트 | 서버리스 GPU 콜드스타트 10~30초 가능 | 모델 preload/warm-up(후순위) |
| API 표준화 | 입력 경량화/응답 포맷 일관성 | 공통 에러 포맷 정의, 엔드포인트 역할 분리 |

---



<br class="Apple-interchange-newline">