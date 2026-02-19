## [ADR-001] 비전 모델 선택 - 캡션 생성 및 속성 추출

**예상 도입 버전**: V1

---

### 1. 배경 및 문제 정의

**문제**: 사용자가 업로드한 옷 이미지에서 코디 추천에 필요한 캡션과 메타데이터를 어떻게 추출할 것인가?

**필요한 출력**:
| 항목 | 예시 | 용도 |
|------|------|------|
| 캡션 | "흰색 면 소재 버튼다운 셔츠" | 임베딩 생성, 검색 |
| 카테고리 | 상의 > 셔츠 | 필터링, 슬롯 매칭 |
| 색상 | 흰색, 화이트 | 코디 조화 판단 |
| 소재 | 면, 코튼 | TPO 적합성 판단 |
| TPO 추론 | 비즈니스 캐주얼, 포멀 | 상황별 추천 |

---

### 2. 평가 지표 정의

#### 2.1 성능 지표 (자동 측정)

| 지표 | 설명 | 측정 방법 | 목표 |
|------|------|----------|------|
| **Latency (E2E)** | 이미지 입력 → 출력 완료 | `time.time()` 측정 | < 3초 |
| **TTFT** | Time To First Token | 스트리밍 시 첫 토큰까지 시간 | < 1초 |
| **Output Tokens** | 평균 출력 토큰 수 | tokenizer로 계산 | - |
| **Decode Latency** | 토큰당 디코딩 시간 | (E2E - TTFT) / Output Tokens | - |
| **VRAM Usage** | 추론 시 GPU 메모리 | `nvidia-smi` 또는 `torch.cuda.memory_allocated()` | < 8GB |
| **CPU Usage** | 전처리/후처리 시 CPU | `psutil` | - |

#### 2.2 품질 지표 (Ground Truth 비교)

| 지표 | 설명 | 측정 방법 | 목표 |
|------|------|----------|------|
| **카테고리 정확도** | 대분류 일치율 | GT 라벨과 비교 | > 90% |
| **색상 정확도** | 주요 색상 일치율 | GT 라벨과 비교 | > 85% |
| **소재 추출률** | 소재 언급 비율 | 캡션 내 소재 키워드 존재 여부 | > 50% |
| **TPO 추론 성공률** | 상황 추론 성공 비율 | 수동 평가 (적합/부적합) | > 70% |

> **Note**: TPO는 데이터셋에 GT가 없으므로 수동 평가 필요. V1/V2/V3 진행하며 평가 데이터 축적 예정.

---

### 3. 실험 설계

#### 3.1 데이터셋

| 항목 | 내용 |
|------|------|
| **데이터셋** | `Street2Shop or DeepFashion2` (HuggingFace) |
| **샘플 크기** | 50장 (카테고리별 10장) |
| **카테고리 구성** | 상의(10), 하의(10), 아우터(10), 원피스(10), 신발(10) |
| **선정 기준** | 각 카테고리 내 색상/스타일 다양성 확보 |

**데이터셋 한계점**:
- TPO 라벨 없음 → 수동 평가 필요
- V2에서 실제 사용자 업로드 이미지로 추가 검증 예정

#### 3.2 실험 환경

| 항목 | 내용 |
|------|------|
| **GPU** | Google Colab T4 (16GB) / RunPod RTX 4090 (24GB) |
| **Python** | 3.10+ |
| **Framework** | transformers, torch |
| **측정 도구** | time, torch.cuda, psutil |

#### 3.3 실험 프로세스

```
Phase 1: BLIP-2 계열 (캡셔닝 모델)
├── blip2-opt-2.7b
├── blip2-flan-t5-xl  
└── hannalaguilar/blip-all-clothing

→ 결과 분석: TPO/소재 추론 가능 여부 판단
→ 불충분 시 Phase 2 진행

Phase 2: VLM 계열 (추론 가능 모델)
├── Qwen2.5-VL-7B
├── LLaVA-NeXT
└── GPT-4o (API)

→ 결과 분석: 품질 vs 비용 트레이드오프
→ 최종 모델 선정
```

---

### 4. Phase 1: BLIP-2 계열 실험

#### 4.1 후보 모델

| 모델 | 파라미터 | 특징 | 예상 VRAM |
|------|----------|------|----------|
| `blip2-opt-2.7b` | 2.7B | 경량, 빠름 | ~6GB |
| `blip2-flan-t5-xl` | 3B | instruction following | ~8GB |
| `hannalaguilar/blip-all-clothing` | - | 패션 도메인 파인튜닝 | ~6GB |

#### 4.2 테스트 프롬프트

| 프롬프트 ID | 프롬프트 | 목적 |
|-------------|----------|------|
| P1 | `"Describe this clothing item."` | 기본 캡션 |
| P2 | `"Describe this clothing item including color, material, and style."` | 상세 캡션 |
| P3 | `"What occasion is this clothing suitable for?"` | TPO 직접 질의 |
| P4 | `"List the attributes: category, color, material, occasion."` | 구조화 출력 시도 |

#### 4.3 실험 결과

##### 4.3.1 blip2-opt-2.7b

| 지표 | 값 | 비고 |
|------|-----|------|
| Latency (E2E) | TODO | |
| TTFT | TODO | |
| Output Tokens | TODO | |
| Decode Latency | TODO | ms/token |
| VRAM Usage | TODO | |
| 카테고리 정확도 | TODO | /50 |
| 색상 정확도 | TODO | /50 |
| 소재 추출률 | TODO | /50 |
| TPO 추론 성공률 | TODO | /50 (수동) |

**샘플 입출력**:

| 이미지 | 프롬프트 | 출력 | 평가 |
|--------|----------|------|------|
| TODO: 흰 셔츠 이미지 | P1 | TODO | TODO |
| TODO: 청바지 이미지 | P2 | TODO | TODO |
| TODO: 정장 재킷 이미지 | P3 | TODO | TODO |

**관찰 사항**:
- TODO: 실험 후 작성

---

##### 4.3.2 blip2-flan-t5-xl

| 지표 | 값 | 비고 |
|------|-----|------|
| Latency (E2E) | TODO | |
| TTFT | TODO | |
| Output Tokens | TODO | |
| Decode Latency | TODO | ms/token |
| VRAM Usage | TODO | |
| 카테고리 정확도 | TODO | /50 |
| 색상 정확도 | TODO | /50 |
| 소재 추출률 | TODO | /50 |
| TPO 추론 성공률 | TODO | /50 (수동) |

**샘플 입출력**:

| 이미지 | 프롬프트 | 출력 | 평가 |
|--------|----------|------|------|
| TODO: 흰 셔츠 이미지 | P1 | TODO | TODO |
| TODO: 청바지 이미지 | P2 | TODO | TODO |
| TODO: 정장 재킷 이미지 | P3 | TODO | TODO |

**관찰 사항**:
- TODO: 실험 후 작성

---

##### 4.3.3 hannalaguilar/blip-all-clothing

| 지표 | 값 | 비고 |
|------|-----|------|
| Latency (E2E) | TODO | |
| TTFT | TODO | |
| Output Tokens | TODO | |
| Decode Latency | TODO | ms/token |
| VRAM Usage | TODO | |
| 카테고리 정확도 | TODO | /50 |
| 색상 정확도 | TODO | /50 |
| 소재 추출률 | TODO | /50 |
| TPO 추론 성공률 | TODO | /50 (수동) |

**샘플 입출력**:

| 이미지 | 프롬프트 | 출력 | 평가 |
|--------|----------|------|------|
| TODO: 흰 셔츠 이미지 | P1 | TODO | TODO |
| TODO: 청바지 이미지 | P2 | TODO | TODO |
| TODO: 정장 재킷 이미지 | P3 | TODO | TODO |

**관찰 사항**:
- TODO: 실험 후 작성

---

#### 4.4 Phase 1 종합 비교

| 모델 | Latency | VRAM | 카테고리 | 색상 | 소재 | TPO | 종합 |
|------|---------|------|----------|------|------|-----|------|
| blip2-opt-2.7b | TODO | TODO | TODO | TODO | TODO | TODO | TODO |
| blip2-flan-t5-xl | TODO | TODO | TODO | TODO | TODO | TODO | TODO |
| blip-all-clothing | TODO | TODO | TODO | TODO | TODO | TODO | TODO |

#### 4.5 Phase 1 결론

**TODO**: 실험 완료 후 작성

예상 결론 템플릿:
```
[ ] BLIP-2 계열로 충분 → Phase 2 스킵, 최종 모델 선정
[X] TPO/소재 추론 한계 확인 → Phase 2 VLM 테스트 진행
```

**Phase 2 진행 판단 기준**:
- 소재 추출률 < 30% 또는
- TPO 추론 성공률 < 30% 
→ VLM 계열 테스트 필요

---

### 5. Phase 2: VLM 계열 실험

> **진입 조건**: Phase 1에서 BLIP-2 계열의 TPO/소재 추론 한계 확인 시

#### 5.1 후보 모델

| 모델 | 파라미터 | 특징 | 예상 VRAM | 비용 |
|------|----------|------|----------|------|
| `Qwen2.5-VL-7B` | 7B | 한국어 지원, 추론 강점 | ~10GB | 셀프호스팅 |
| `LLaVA-NeXT` | 7B+ | 오픈소스 SOTA급 | ~14GB | 셀프호스팅 |
| `GPT-4o` | - | 최고 품질 | 0 (API) | ~$0.01/이미지 |

#### 5.2 테스트 프롬프트

| 프롬프트 ID | 프롬프트 | 목적 |
|-------------|----------|------|
| V1 | `"이 옷의 카테고리, 색상, 소재, 적합한 상황(TPO)을 분석해주세요."` | 통합 분석 (한국어) |
| V2 | `"Analyze this clothing: category, color, material, suitable occasions."` | 통합 분석 (영어) |
| V3 | (JSON 스키마 제공) | 구조화 출력 |

#### 5.3 실험 결과

##### 5.3.1 Qwen2.5-VL-7B

| 지표 | 값 | 비고 |
|------|-----|------|
| Latency (E2E) | TODO | |
| TTFT | TODO | |
| Output Tokens | TODO | |
| Decode Latency | TODO | ms/token |
| VRAM Usage | TODO | |
| 카테고리 정확도 | TODO | /50 |
| 색상 정확도 | TODO | /50 |
| 소재 추출률 | TODO | /50 |
| TPO 추론 성공률 | TODO | /50 (수동) |

**샘플 입출력**:

| 이미지 | 프롬프트 | 출력 | 평가 |
|--------|----------|------|------|
| TODO | V1 | TODO | TODO |
| TODO | V2 | TODO | TODO |

**관찰 사항**:
- TODO: 실험 후 작성

---

##### 5.3.2 LLaVA-NeXT

| 지표 | 값 | 비고 |
|------|-----|------|
| Latency (E2E) | TODO | |
| TTFT | TODO | |
| Output Tokens | TODO | |
| Decode Latency | TODO | ms/token |
| VRAM Usage | TODO | |
| 카테고리 정확도 | TODO | /50 |
| 색상 정확도 | TODO | /50 |
| 소재 추출률 | TODO | /50 |
| TPO 추론 성공률 | TODO | /50 (수동) |

**샘플 입출력**:

| 이미지 | 프롬프트 | 출력 | 평가 |
|--------|----------|------|------|
| TODO | V1 | TODO | TODO |
| TODO | V2 | TODO | TODO |

**관찰 사항**:
- TODO: 실험 후 작성

---

##### 5.3.3 GPT-4o (API)

| 지표 | 값 | 비고 |
|------|-----|------|
| Latency (E2E) | TODO | 네트워크 포함 |
| TTFT | TODO | |
| Output Tokens | TODO | |
| Decode Latency | TODO | ms/token |
| VRAM Usage | 0 | API |
| API Cost | TODO | $/이미지 |
| 카테고리 정확도 | TODO | /50 |
| 색상 정확도 | TODO | /50 |
| 소재 추출률 | TODO | /50 |
| TPO 추론 성공률 | TODO | /50 (수동) |

**샘플 입출력**:

| 이미지 | 프롬프트 | 출력 | 평가 |
|--------|----------|------|------|
| TODO | V1 | TODO | TODO |
| TODO | V2 | TODO | TODO |

**관찰 사항**:
- TODO: 실험 후 작성

---

#### 5.4 Phase 2 종합 비교

| 모델 | Latency | VRAM | 카테고리 | 색상 | 소재 | TPO | 비용 | 종합 |
|------|---------|------|----------|------|------|-----|------|------|
| Qwen2.5-VL-7B | TODO | TODO | TODO | TODO | TODO | TODO | 셀프호스팅 | TODO |
| LLaVA-NeXT | TODO | TODO | TODO | TODO | TODO | TODO | 셀프호스팅 | TODO |
| GPT-4o | TODO | 0 | TODO | TODO | TODO | TODO | TODO $/img | TODO |

---

### 6. 결정 및 정당화

**Status**: TODO (실험 완료 후 작성)

#### 6.1 최종 선택

| 항목 | 결정 | 근거 |
|------|------|------|
| **모델** | TODO | TODO |


#### 6.2 탈락 모델 및 사유

| 모델 | 탈락 사유 |
|------|----------|
| TODO | TODO |

#### 6.3 핵심 인사이트

> TODO: 실험을 통해 얻은 핵심 교훈 정리



---

### 8. 실험 코드 (참고)

```python
# TODO: 실험에 사용한 코드 스니펫 추가 예정
# - 모델 로딩
# - 추론 함수
# - 측정 함수
```

---


원래 계획: 속성 분류(별도 모델) + 캡션 생성(BLIP-2)을 분리 처리
변경된 계획: BLIP-2 캡셔닝 한 번으로 캡션 생성 + 속성 추출 통합 (캡션에서 LLM으로 속성 파싱)
FashionCLIP으로 메타데이터 추출이 가능한 줄 알았으나 불가능함을 확인

4. 의사결정 근거 - 실험 결과
4.1 BLIP-2 flan-t5-xl 테스트 결과
테스트 환경: Colab T4, ashraq/fashion-product-images-small 데이터셋

발견된 문제점:

TPO 정보 전혀 추출 못함 (e.g., "면접용", "캐주얼한")
소재(fabric) 정보 추출 실패 (e.g., "cotton", "polyester")
프롬프트 엔지니어링 많이 할수록 오히려 성능 저하
기본 캡션 출력: "a white shirt" 수준 (메타데이터 부재)
핵심 인사이트:

"Garbage in, garbage out" - BLIP-2가 TPO/소재를 캡션에 담지 못하면, 후속 LLM이 아무리 잘해도 해당 정보가 없음

---

## [ADR-002] 임베딩 모델 및 전략 선택

**예상 도입 버전**: V1 (텍스트), V2 (하이브리드 검토)

| Date | Status | 비고 |
|------|--------|------|
| 2025-01-16 | In Progress | 텍스트 임베딩 후보 테스트 예정 |
| 2025-01-XX | - | V1 텍스트 임베딩 확정 예정 |
| V2 | Planned | 이미지 임베딩 추가 검토 |

---

### 1. 배경 및 문제 정의

**문제**: 옷장 아이템을 어떻게 임베딩하고, 사용자 쿼리와 어떻게 매칭할 것인가?

**요구사항**:
| 요구사항 | 설명 | 우선순위 |
|----------|------|----------|
| TPO 의미 검색 | "면접용", "데이트룩" 쿼리에 적절한 아이템 반환 | 🔴 V1 필수 |
| 한국어 지원 | 한국어 쿼리/캡션 처리 | 🔴 V1 필수 |
| 시각적 유사도 | "이 옷과 비슷한 옷" 검색 | 🟡 V2 검토 |
| 확장 가능성 | V2에서 이미지 임베딩 추가 용이 | 🟡 V1 고려 |

**핵심 가설**:
> V1에서 텍스트 임베딩만으로 TPO 기반 검색이 충분한가?  
> 시각적 유사도가 필요하다면 V2에서 어떻게 확장할 것인가?

**아키텍처 방향**:
```
V1: 텍스트 임베딩 단독
[캡션 + 메타데이터] → [텍스트 임베딩 모델] → [Qdrant 단일 벡터]

V2: 하이브리드 (Named Vectors)
[캡션] → [텍스트 임베딩] → [Qdrant "text" 벡터]
[이미지] → [CLIP 계열] → [Qdrant "image" 벡터]
```

---

### 2. 평가 지표 정의

#### 2.1 성능 지표 (자동 측정)

| 지표 | 설명 | 측정 방법 | 목표 |
|------|------|----------|------|
| **Embedding Latency** | 텍스트/이미지 → 벡터 변환 시간 | `time.time()` | < 100ms |
| **Search Latency** | Qdrant 검색 시간 (필터 포함) | Qdrant 로그 | < 50ms |
| **VRAM Usage** | 모델 로드 시 GPU 메모리 | `nvidia-smi` | < 2GB |
| **Vector Dimension** | 벡터 차원 수 | 모델 스펙 | 기록용 |
| **API Cost** | API 사용 시 비용 | 과금 기준 | 기록용 |

#### 2.2 품질 지표 (검색 품질)

| 지표 | 설명 | 측정 방법 | 목표 |
|------|------|----------|------|
| **Recall@5** | 상위 5개 결과 중 정답 포함률 | 테스트셋 평가 | > 80% |
| **Recall@10** | 상위 10개 결과 중 정답 포함률 | 테스트셋 평가 | > 90% |
| **MRR** | Mean Reciprocal Rank | 정답 순위의 역수 평균 | > 0.7 |

#### 2.3 평가 시나리오

검색 품질 평가를 위한 테스트 케이스:

| 시나리오 ID | 쿼리 유형 | 예시 쿼리 | 기대 결과 |
|-------------|----------|----------|----------|
| S1 | TPO 직접 | "면접용 옷" | 포멀/비즈니스 카테고리 상위 |
| S2 | TPO 간접 | "첫 출근" | 비즈니스 캐주얼 상위 |
| S3 | 색상 + TPO | "검은색 포멀" | 검정 정장류 상위 |
| S4 | 스타일 | "캐주얼한 상의" | 티셔츠/맨투맨 상위 |
| S5 | 계절 | "여름용 하의" | 반바지/린넨 상위 |
| S6 | 복합 | "데이트용 봄 원피스" | 화사한 원피스 상위 |

> **평가 방법**: 50개 테스트 아이템에 대해 각 시나리오별 쿼리 실행, 정답 아이템 순위 측정

---

### 3. 실험 설계

#### 3.1 데이터 준비

| 항목 | 내용 |
|------|------|
| **원본 데이터셋** | `ashraq/fashion-product-images-small` |
| **임베딩 대상** | ADR-001에서 생성된 캡션 + 메타데이터 |
| **테스트 크기** | 50개 아이템 (ADR-001과 동일) |
| **쿼리 세트** | 시나리오별 2개씩, 총 12개 쿼리 |

**임베딩 입력 텍스트 형식**:
```
# Option A: 캡션만
"흰색 면 소재 버튼다운 셔츠, 캐주얼하면서 단정한 스타일"

# Option B: 캡션 + 구조화 메타데이터
"[상의/셔츠] 흰색 면 소재 버튼다운 셔츠. 색상: 화이트. 소재: 면. TPO: 비즈니스 캐주얼, 데일리"

# Option C: 메타데이터만 (구조화)
"카테고리: 상의/셔츠, 색상: 화이트, 소재: 면, TPO: 비즈니스 캐주얼"
```

> **TODO**: 어떤 입력 형식이 검색 품질에 가장 좋은지 실험 필요

#### 3.2 실험 환경

| 항목 | 내용 |
|------|------|
| **GPU** | Google Colab T4 / RunPod RTX 4090 |
| **Vector DB** | Qdrant (로컬 Docker) |
| **Python** | 3.10+ |
| **Framework** | sentence-transformers, transformers, qdrant-client |

#### 3.3 실험 프로세스

```
Phase 1: 텍스트 임베딩 모델 비교 (V1 대상)
├── Upstage Solar Embedding (API)
└── BGE-M3 (셀프호스팅)

→ 성능 + 품질 + 비용 종합 평가
→ V1 모델 확정

Phase 2: 입력 형식 최적화
├── Option A: 캡션만
├── Option B: 캡션 + 메타데이터  
└── Option C: 메타데이터만

→ 최적 입력 형식 확정

Phase 3: 이미지 임베딩 검토 (V2 대비)
├── Marqo-FashionSigLIP
├── Marqo-FashionCLIP
└── FashionCLIP 2.0

→ 시각적 유사도 검색 품질 평가
→ V2 도입 여부 결정
```

---

### 4. Phase 1: 텍스트 임베딩 모델 비교

#### 4.1 후보 모델

| 모델 | 차원 | 호스팅 | 한국어 | 특징 |
|------|------|--------|--------|------|
| **Upstage Solar Embedding** | 4096 | API | ✅ 강점 | 한국어 특화, 고차원 |
| **BGE-M3** | 1024 | 셀프호스팅 | ✅ 지원 | 다국어, Dense+Sparse 지원 |
| **multilingual-e5 (MS)** | 1024 | 셀프호스팅 | ✅ 지원 | 다국어, Dense+Sparse 지원 |

#### 4.2 실험 결과

##### 4.2.1 Upstage Solar Embedding (API)

| 지표 | 값 | 비고 |
|------|-----|------|
| Embedding Latency | TODO | 네트워크 포함 |
| Vector Dimension | 4096 | 고정 |
| VRAM Usage | 0 | API |
| API Cost | TODO | $/1K tokens |

**검색 품질 (Option B 입력 기준)**:

| 시나리오 | 쿼리 | Recall@5 | Recall@10 | MRR | 비고 |
|----------|------|----------|-----------|-----|------|
| S1 | "면접용 옷" | TODO | TODO | TODO | |
| S2 | "첫 출근" | TODO | TODO | TODO | |
| S3 | "검은색 포멀" | TODO | TODO | TODO | |
| S4 | "캐주얼한 상의" | TODO | TODO | TODO | |
| S5 | "여름용 하의" | TODO | TODO | TODO | |
| S6 | "데이트용 봄 원피스" | TODO | TODO | TODO | |
| **평균** | - | TODO | TODO | TODO | |

**관찰 사항**:
- TODO: 실험 후 작성

---

##### 4.2.2 BGE-M3 (셀프호스팅)

| 지표 | 값 | 비고 |
|------|-----|------|
| Embedding Latency | TODO | |
| Vector Dimension | 1024 | 고정 |
| VRAM Usage | TODO | |
| Model Size | ~2.2GB | |

**검색 품질 (Option B 입력 기준)**:

| 시나리오 | 쿼리 | Recall@5 | Recall@10 | MRR | 비고 |
|----------|------|----------|-----------|-----|------|
| S1 | "면접용 옷" | TODO | TODO | TODO | |
| S2 | "첫 출근" | TODO | TODO | TODO | |
| S3 | "검은색 포멀" | TODO | TODO | TODO | |
| S4 | "캐주얼한 상의" | TODO | TODO | TODO | |
| S5 | "여름용 하의" | TODO | TODO | TODO | |
| S6 | "데이트용 봄 원피스" | TODO | TODO | TODO | |
| **평균** | - | TODO | TODO | TODO | |

**관찰 사항**:
- TODO: 실험 후 작성

##### 4.2.2 Multilingual-e5 (MS) (셀프호스팅)

| 지표 | 값 | 비고 |
|------|-----|------|
| Embedding Latency | TODO | |
| Vector Dimension | 1024 | 고정 |
| VRAM Usage | TODO | |
| Model Size | ~2.2GB | |

**검색 품질 (Option B 입력 기준)**:

| 시나리오 | 쿼리 | Recall@5 | Recall@10 | MRR | 비고 |
|----------|------|----------|-----------|-----|------|
| S1 | "면접용 옷" | TODO | TODO | TODO | |
| S2 | "첫 출근" | TODO | TODO | TODO | |
| S3 | "검은색 포멀" | TODO | TODO | TODO | |
| S4 | "캐주얼한 상의" | TODO | TODO | TODO | |
| S5 | "여름용 하의" | TODO | TODO | TODO | |
| S6 | "데이트용 봄 원피스" | TODO | TODO | TODO | |
| **평균** | - | TODO | TODO | TODO | |

**관찰 사항**:
- TODO: 실험 후 작성

---

#### 4.3 Phase 1 종합 비교

| 모델 | Latency | VRAM | 차원 | Recall@5 | MRR | 월 비용 (추정) | 종합 |
|------|---------|------|------|----------|-----|----------------|------|
| Upstage Solar | TODO | 0 | 4096 | TODO | TODO | TODO | TODO |
| BGE-M3 | TODO | TODO | 1024 | TODO | TODO | 서버비만 | TODO |
| multilingual-e5 (MS) | TODO | TODO | 1024 | TODO | TODO | 서버비만 | TODO |

#### 4.4 Phase 1 결론

**TODO**: 실험 완료 후 작성

**선택 기준 가중치**:
- 검색 품질 (Recall, MRR): 50%
- 비용 효율성: 30%
- 운영 복잡도: 20%

---

### 5. Phase 2: 입력 형식 최적화

> **목적**: 동일 모델에서 입력 텍스트 형식에 따른 검색 품질 차이 확인

#### 5.1 입력 형식 후보

| Option | 형식 | 예시 |
|--------|------|------|
| **A** | 캡션만 | "흰색 면 소재 버튼다운 셔츠, 캐주얼하면서 단정한 스타일" |
| **B** | 캡션 + 메타데이터 | "[상의/셔츠] 흰색 면 소재 버튼다운 셔츠. 색상: 화이트. 소재: 면. TPO: 비즈니스 캐주얼" |
| **C** | 메타데이터만 | "카테고리: 상의/셔츠, 색상: 화이트, 소재: 면, TPO: 비즈니스 캐주얼" |

#### 5.2 실험 결과 (Phase 1 선정 모델 기준)

| Option | Recall@5 | Recall@10 | MRR | 비고 |
|--------|----------|-----------|-----|------|
| A (캡션만) | TODO | TODO | TODO | |
| B (캡션+메타) | TODO | TODO | TODO | |
| C (메타만) | TODO | TODO | TODO | |

#### 5.3 Phase 2 결론

**TODO**: 실험 완료 후 작성

---

### 6. Phase 3: 이미지 임베딩 검토 (V2 대비)

> **목적**: "이 옷과 비슷한 옷 찾기" 기능을 위한 시각적 유사도 검색 가능성 평가  
> **진행 시점**: V1 출시 후 또는 V2 기획 확정 시

#### 6.1 후보 모델

| 모델 | 차원 | 특징 | 예상 VRAM |
|------|------|------|----------|
| **Marqo-FashionSigLIP** | 768 | SigLIP 기반, 패션 특화 | ~800MB |
| **Marqo-FashionCLIP** | 512 | CLIP 기반, 패션 파인튜닝 | ~600MB |
| **FashionCLIP 2.0** | 512 | 최신 버전, ViT-L/14 | ~1.6GB |

#### 6.2 평가 시나리오 (시각적 유사도)

| 시나리오 | 설명 | 평가 방법 |
|----------|------|----------|
| VS1 | 동일 카테고리 유사 아이템 | 같은 카테고리 내 Top-5 정확도 |
| VS2 | 색상 유사 아이템 | 유사 색상 아이템 Top-5 포함률 |
| VS3 | 패턴/디테일 유사 | 체크무늬→체크무늬 매칭률 |

#### 6.3 실험 결과

##### 6.3.1 Marqo-FashionSigLIP

| 지표 | 값 | 비고 |
|------|-----|------|
| Embedding Latency | TODO | |
| Vector Dimension | 768 | |
| VRAM Usage | TODO | |

**시각적 유사도 검색 품질**:

| 시나리오 | Recall@5 | 비고 |
|----------|----------|------|
| VS1 (카테고리) | TODO | |
| VS2 (색상) | TODO | |
| VS3 (패턴) | TODO | |

---

##### 6.3.2 Marqo-FashionCLIP

| 지표 | 값 | 비고 |
|------|-----|------|
| Embedding Latency | TODO | |
| Vector Dimension | 512 | |
| VRAM Usage | TODO | |

**시각적 유사도 검색 품질**:

| 시나리오 | Recall@5 | 비고 |
|----------|----------|------|
| VS1 (카테고리) | TODO | |
| VS2 (색상) | TODO | |
| VS3 (패턴) | TODO | |

---

##### 6.3.3 FashionCLIP 2.0

| 지표 | 값 | 비고 |
|------|-----|------|
| Embedding Latency | TODO | |
| Vector Dimension | 512 | |
| VRAM Usage | TODO | |

**시각적 유사도 검색 품질**:

| 시나리오 | Recall@5 | 비고 |
|----------|----------|------|
| VS1 (카테고리) | TODO | |
| VS2 (색상) | TODO | |
| VS3 (패턴) | TODO | |

---

#### 6.4 Phase 3 종합 비교

| 모델 | Latency | VRAM | 차원 | VS1 | VS2 | VS3 | 종합 |
|------|---------|------|------|-----|-----|-----|------|
| Marqo-FashionSigLIP | TODO | TODO | 768 | TODO | TODO | TODO | TODO |
| Marqo-FashionCLIP | TODO | TODO | 512 | TODO | TODO | TODO | TODO |
| FashionCLIP 2.0 | TODO | TODO | 512 | TODO | TODO | TODO | TODO |

#### 6.5 Phase 3 결론 및 V2 도입 결정

**TODO**: 실험 완료 후 작성

**V2 하이브리드 도입 조건**:
- 텍스트 임베딩만으로 시각적 유사도 검색 Recall@5 < 50%
- 이미지 임베딩 추가 시 Recall@5 > 80%
- VRAM 추가 사용량 < 1GB

---

#### 7 검색 시나리오별 벡터 선택

| 검색 유형 | 사용 벡터 | 예시 쿼리 |
|----------|----------|----------|
| TPO 기반 | `text` | "면접용 옷 추천해줘" |
| 시각적 유사도 | `image` | "이 옷과 비슷한 옷 찾아줘" |
| 하이브리드 | `text` + `image` (가중 합산) | "이런 느낌의 캐주얼한 옷" |

#### 7.1 V1 → V2 마이그레이션 계획

| 단계 | 작업 | 비고 |
|------|------|------|
| V1 | 단일 벡터 (`default`) 사용 | 텍스트 임베딩만 |
| V2 전환 | 컬렉션 재생성 with Named Vectors | `text` + `image` |
| V2 전환 | 기존 아이템 이미지 임베딩 배치 생성 | 백그라운드 작업 |

---

### 8. 결정 및 정당화

**Status**: TODO (실험 완료 후 작성)

#### 8.1 V1 최종 선택

| 항목 | 결정 | 근거 |
|------|------|------|
| **텍스트 임베딩 모델** | TODO | TODO |
| **입력 형식** | TODO | TODO |
| **벡터 차원** | TODO | 모델에 따름 |

#### 8.2 V2 계획

| 항목 | 계획 | 조건 |
|------|------|------|
| **이미지 임베딩 도입** | TODO | Phase 3 결과에 따름 |
| **하이브리드 검색** | Qdrant Named Vectors | 이미지 임베딩 도입 시 |

#### 8.3 탈락 모델 및 사유

| 모델 | 탈락 사유 |
|------|----------|
| TODO | TODO |

---

### 9. 버전별 계획

| 버전 | 임베딩 전략 | 검색 방식 | 비고 |
|------|------------|----------|------|
| **V1** | 텍스트 단독 | 벡터 + 메타데이터 필터 | TPO 검색 검증 |
| **V2** | 텍스트 + 이미지 (검토) | Named Vectors | 시각적 유사도 추가 |
| **V3** | 개인화 임베딩 (미정) | 사용자 선호도 반영 | 히스토리 기반 |

---

### 10. 실험 코드 (참고)

```python
# TODO: 실험에 사용한 코드 스니펫 추가 예정
# - 임베딩 생성
# - Qdrant 저장/검색
# - 평가 함수
```

---

문제: 옷장 아이템을 어떻게 임베딩하고, 사용자 쿼리와 어떻게 매칭할 것인가?

배경:

코디 추천 시 "면접 비즈니스 캐주얼"과 같은 자연어 쿼리로 옷장 검색 필요
CLIP은 이미지-텍스트를 같은 벡터 공간에 매핑하지만, TPO 같은 추상적 개념에 약함
텍스트 임베딩은 TPO 의미 검색에 강하지만, 시각적 특징 못 잡음
CLIP 동작 방식 오해 해소
기존 오해: "CLIP으로 임베딩하려면 이미지+캡션을 항상 쌍으로 넣어야 한다"

실제 동작:

CLIP은 학습은 이미지-텍스트 쌍으로 하지만, 추론 시에는 각각 따로 임베딩
이미지 → CLIP image encoder → image embedding
텍스트 → CLIP text encoder → text embedding
두 임베딩은 같은 벡터 공간에 존재하므로 cosine similarity로 비교 가능
TPO 검색 한계:

"면접 적합"은 시각 정보뿐 아니라 사회적 규칙/문화가 섞여 있음
CLIP 단독으로 완결 판단 어려움 → LLM 보조 필요


Adr 003 llm model selection · MD
복사

# ADR-003: LLM 모델 선택 및 호스팅 전략

> **예상 도입 버전**: V1
>
> | Date | Status | 비고 |
> |------|--------|------|
> | 2025-01-12 | In Progress | 비용 산정 중 |
> | 2025-02-19 | In Progress | 실험 설계 완료, 결과 대기 |

---

## 1. 배경 및 문제 정의

**문제**: 코디 추천 파이프라인의 의도 파싱, 조합 생성, 설명 생성에 어떤 LLM을 사용하고, 어떻게 호스팅할 것인가?

**배경**:
- 3개 단계에서 LLM 호출 필요 (의도 파싱, 조합 생성, 설명)
- Function Calling 지원 필수
- 비용 vs 품질 트레이드오프

**현재 문제점 (V1)**:
- 코디 조합이 부자연스러움 (색상 충돌, 스타일 불일치 등)
- TPO가 제대로 반영되지 않는 케이스 존재
- 데이터 부족이 원인일 수 있으나, 모델 능력 차이도 검증 필요

---

## 2. 고려 대상

### 2.1 LLM 모델 (Phase 1)

| 순서 | 후보 | 파라미터 | 호스팅 | Function Calling | 역할 |
|------|------|----------|--------|------------------|------|
| 1 | GPT-4o | - | 외부 API | ✅ | 품질 상한선 (baseline) |
| 2 | GPT-4o-mini | - | 외부 API | ✅ | 현재 프로덕션 |
| 3 | Qwen-2.5-7B-Instruct | 7B | 셀프호스팅 (RunPod) | ✅ | 비용 최적화 후보 |
| 4 | EXAONE-3.5-7.8B-Instruct | 7.8B | 셀프호스팅 (RunPod) | ✅ | 한국어 특화 후보 |

### 2.2 VLM 모델 (Phase 2, LLM 실험 완료 후)

| 순서 | 후보 | 호스팅 | 비고 |
|------|------|--------|------|
| 1 | Gemini Flash | 외부 API | 현재 프로덕션 (캡션 생성) |
| 2 | Qwen2.5-VL-7B | 셀프호스팅 | VLM 셀프호스팅 후보 |
| 3 | (추가 후보) | TBD | Phase 1 결과 기반 결정 |

---

## 3. 의사결정 기준

| 지표 | 설명 | 우선순위 |
|------|------|----------|
| Function Calling 품질 | 스키마 준수, 파싱 안정성 | 🔴 높음 |
| 한국어 성능 | 자연스러운 설명 생성, TPO 이해 | 🔴 높음 |
| 코디 조합 품질 | 색상 조화, 스타일 일관성, TPO 반영 | 🔴 높음 |
| 비용 효율성 | 월 운영 비용 | 🟡 중간 |
| 응답 속도 | 전체 파이프라인 레이턴시 | 🟡 중간 |

---

## 4. 모델 분리 구조의 장점

**현재 아키텍처**:
```
[이미지 분석] - VLM (비전)
[코디 추천] - LLM (텍스트)
```

**분리의 장점**:
1. **유연성**: 각 모델 독립적으로 교체 가능
2. **디버깅**: 이미지 분석 vs 추론 문제 특정 용이
3. **최적화**: 각 태스크에 최적화된 모델 선택 가능

**통합 VLM의 장점**:
1. **단순성**: 파이프라인 단순화
2. **컨텍스트 공유**: 이미지와 텍스트 함께 이해

---

## 5. 비용 비교 (추정)

| 방식 | 월 비용 (추정) | 비고 |
|------|---------------|------|
| 외부 API (GPT-4o-mini) | 변동 (사용량 비례) | 토큰당 과금 |
| 외부 API (GPT-4o) | 변동 (GPT-4o-mini 대비 ~15배) | 토큰당 과금 |
| 셀프호스팅 (RunPod 24GB) | ~$50-100 | 서버 고정 비용 |

**결정 보류 중**: 실제 트래픽 예측 및 실험 결과 후 최종 결정

---

## 6. 실험 설계

### 6.1 개요

LLM 모델을 **태스크별로 분리 평가**하여 모델 티어링 근거를 확보한다.

| 태스크 | 복잡도 | 설명 | V2 확장 용도 |
|--------|--------|------|-------------|
| Task A: TPO 추출 | 낮음 | 사용자 쿼리 → 구조화된 TPO 정보 | 쇼핑 검색 쿼리 생성, LangGraph 조건 분기 |
| Task B: 코디 조합 | 높음 | 후보 아이템 → 코디 추천 | Self-Consistency, Confidence Score |

### 6.2 테스트 데이터

**ADR-002 데이터 재활용** (변수 통제):
- 동일 20개 아이템, 동일 6개 쿼리
- 추가: 코디 조합 평가용 시나리오

#### Task A: TPO 추출 테스트 케이스 (10개)

| ID | 입력 쿼리 | 기대 TPO |
|----|----------|----------|
| T1 | "면접용 옷 추천해줘" | `{occasion: "interview", formality: "formal", season: null}` |
| T2 | "주말에 한강 나들이 갈 건데" | `{occasion: "outing", formality: "casual", season: null}` |
| T3 | "여름 휴가 여행룩" | `{occasion: "travel", formality: "casual", season: "summer"}` |
| T4 | "회사 송년회 뭐 입지" | `{occasion: "company_party", formality: "semi_formal", season: "winter"}` |
| T5 | "비 오는 날 데이트" | `{occasion: "date", formality: "casual", weather: "rainy"}` |
| T6 | "아이 돌잔치 참석" | `{occasion: "celebration", formality: "formal", season: null}` |
| T7 | "새벽 러닝할 때" | `{occasion: "exercise", formality: "athletic", time: "early_morning"}` |
| T8 | "친구 결혼식" | `{occasion: "wedding", formality: "formal", season: null}` |
| T9 | "편의점 갈 때" | `{occasion: "errand", formality: "very_casual", season: null}` |
| T10 | "가을 캠퍼스룩" | `{occasion: "campus", formality: "smart_casual", season: "fall"}` |

**평가 방식**: Structured Output 스키마 준수율 + 필드별 정확도

#### Task B: 코디 조합 테스트 케이스 (6개)

ADR-002의 6개 쿼리를 재활용. 각 쿼리에 대해 벡터 검색으로 후보 아이템 Top-10을 먼저 뽑고, LLM에게 코디 조합을 요청.

| ID | 쿼리 | 후보 아이템 수 | 기대 조합 수 |
|----|------|---------------|-------------|
| C1 | "면접용 옷" | 10 | 3 |
| C2 | "주말 나들이" | 10 | 3 |
| C3 | "검은색 포멀 옷" | 10 | 3 |
| C4 | "캐주얼한 상의" | 10 | 3 |
| C5 | "여름용 하의" | 10 | 3 |
| C6 | "운동할 때 입을 옷" | 10 | 3 |

**평가 방식**: LLM-as-a-Judge (GPT-4o)

### 6.3 LLM-as-a-Judge 평가 설계

GPT-4o를 심판으로 사용하여 코디 조합 품질을 자동 채점한다.

#### 평가 항목 (각 1~5점)

| 항목 | 설명 | 가중치 |
|------|------|--------|
| TPO 적합성 | 요청한 시간/장소/상황에 맞는 코디인가 | 30% |
| 스타일 조화 | 아이템 간 스타일이 자연스럽게 어울리는가 | 25% |
| 색상 조화 | 색상 조합이 자연스러운가 | 20% |
| 실용성 | 실제로 입을 수 있는 조합인가 (계절, 카테고리 중복 등) | 15% |
| 설명 품질 | 추천 이유 설명이 자연스럽고 도움이 되는가 (한국어) | 10% |

#### Judge 프롬프트 구조

```
당신은 패션 코디 추천 품질을 평가하는 전문가입니다.

[사용자 요청]
{query}

[추천된 코디 조합]
{outfit_combination}

[사용 가능했던 아이템 목록]
{candidate_items}

다음 5가지 기준으로 1~5점 채점하세요:
1. TPO 적합성 (시간/장소/상황 부합)
2. 스타일 조화 (아이템 간 스타일 일관성)
3. 색상 조화 (색상 매칭)
4. 실용성 (계절, 카테고리 중복 없음)
5. 설명 품질 (한국어 자연스러움)

JSON으로 응답:
{
  "tpo_relevance": {"score": int, "reason": str},
  "style_harmony": {"score": int, "reason": str},
  "color_harmony": {"score": int, "reason": str},
  "practicality": {"score": int, "reason": str},
  "explanation_quality": {"score": int, "reason": str},
  "total_weighted": float
}
```

### 6.4 실행 환경

| 모델 | 실행 환경 | 비고 |
|------|----------|------|
| GPT-4o | 로컬 (API 호출) | OPENAI_API_KEY 필요 |
| GPT-4o-mini | 로컬 (API 호출) | OPENAI_API_KEY 필요 |
| Qwen-2.5-7B | RunPod (GPU) | vLLM 서빙 |
| EXAONE-3.5-7.8B | RunPod (GPU) | vLLM 서빙 |
| GPT-4o (Judge) | 로컬 (API 호출) | 평가 전용 |

### 6.5 실행 순서

```
Step 0: 테스트 데이터 준비
  - ADR-002 아이템/쿼리 재활용
  - TPO Gold Standard 작성
  - 벡터 검색으로 각 쿼리의 후보 아이템 Top-10 고정 (BGE-M3 사용)

Step 1: Task A - TPO 추출 (로컬, API 모델)
  - GPT-4o, GPT-4o-mini로 10개 TPO 추출 테스트
  - 스키마 준수율 + 필드 정확도 측정

Step 2: Task A - TPO 추출 (RunPod, 셀프호스팅 모델)
  - Qwen-2.5-7B, EXAONE-3.5-7.8B로 동일 테스트

Step 3: Task B - 코디 조합 (로컬, API 모델)
  - GPT-4o, GPT-4o-mini로 6개 코디 조합 생성

Step 4: Task B - 코디 조합 (RunPod, 셀프호스팅 모델)
  - Qwen-2.5-7B, EXAONE-3.5-7.8B로 동일 테스트

Step 5: LLM-as-a-Judge 평가
  - GPT-4o로 Step 3~4 결과 일괄 채점

Step 6: 비교 분석 + ADR-003 결과 작성
```

---

## 7. 실험 결과

> ⚠️ 실험 완료 후 채워넣기

### 7.1 Phase 1: Task A - TPO 추출 결과

| 모델 | 스키마 준수율 | 필드 정확도 | 평균 레이턴시 | 비용/건 |
|------|-------------|-----------|-------------|---------|
| GPT-4o | __%  | __% | __ms | $____ |
| GPT-4o-mini | __% | __% | __ms | $____ |
| Qwen-2.5-7B | __% | __% | __ms | $____ |
| EXAONE-3.5-7.8B | __% | __% | __ms | $____ |

### 7.2 Phase 1: Task B - 코디 조합 결과 (LLM-as-a-Judge)

| 모델 | TPO 적합 | 스타일 | 색상 | 실용성 | 설명 | 가중 평균 | 레이턴시 | 비용/건 |
|------|---------|--------|------|--------|------|----------|---------|---------|
| GPT-4o | __/5 | __/5 | __/5 | __/5 | __/5 | __ | __ms | $____ |
| GPT-4o-mini | __/5 | __/5 | __/5 | __/5 | __/5 | __ | __ms | $____ |
| Qwen-2.5-7B | __/5 | __/5 | __/5 | __/5 | __/5 | __ | __ms | $____ |
| EXAONE-3.5-7.8B | __/5 | __/5 | __/5 | __/5 | __/5 | __ | __ms | $____ |

### 7.3 쿼리별 상세 비교

> 각 쿼리(C1~C6)별 모델 간 점수 비교표 추가 예정

### 7.4 모델 티어링 결론

> Task A/B 결과를 종합하여 태스크별 최적 모델 배정 결정

| 태스크 | 추천 모델 | 근거 |
|--------|----------|------|
| TPO 추출 | TBD | TBD |
| 코디 조합 | TBD | TBD |
| 쇼핑 쿼리 생성 (V2) | TBD | TPO 추출과 유사 복잡도 |
| LangGraph 분기 (V3) | TBD | TBD |

---

## 8. Phase 2: VLM 비교 (캡션 생성)

> ⚠️ Phase 1 완료 후 설계 및 실행 예정

### 8.1 비교 대상

| 모델 | 호스팅 | 비고 |
|------|--------|------|
| Gemini Flash | 외부 API | 현재 프로덕션 |
| Qwen2.5-VL-7B | 셀프호스팅 | VLM 셀프호스팅 후보 |
| (추가 후보) | TBD | Phase 1 결과 기반 결정 |

### 8.2 평가 방법

> TBD - 캡션 품질 평가 기준 설계 필요

### 8.3 결과

> ⚠️ 실험 완료 후 채워넣기

---

## 9. 최종 결정

> ⚠️ 전체 실험 완료 후 확정

### (임시) 결정

**V1 전략**: GPT-4o-mini (외부 API)

**V3 셀프호스팅 전환 조건**:
- 트래픽이 증가하여 API 비용이 서버 비용을 초과할 때
- 실험에서 셀프호스팅 모델 품질이 허용 범위 내일 때

**대안 (외부 API 유지 조건)**:
- 트래픽이 낮아서 API 호출 비용이 서버 비용보다 저렴할 때
- 콜드 스타트 문제가 심각할 때

---

## 10. architecture.md 반영 사항

> ⚠️ 실험 완료 후 업데이트

| 항목 | 현재 (V1) | 변경 예정 |
|------|----------|----------|
| TPO 추출 모델 | GPT-4o-mini | TBD |
| 코디 조합 모델 | GPT-4o-mini | TBD |
| 호스팅 전략 | 외부 API | TBD |

## [ADR-006] 어뷰징 방지 및 품질 필터 전략

**예상 도입 버전**: V1

| Date | Status | 비고 |
|------|--------|------|
| 2026-01-21 | In Progress | Marqo-FashionSigLIP 도입 검토 |

### 1. 배경 및 문제 정의
**문제**: 사용자가 부적절한 이미지(성인물)나 중복된 이미지를 업로드할 경우 시스템 자원 낭비 및 서비스 품질 저하 발생.
**배경**:
- V1 단계에서 GPU 낭비를 막기 위한 가벼운 중복 체크 필요.
- 패션 도메인(옷인지 여부)과 NSFW(성인물) 체크 동시 필요.

### 2. 고려 대상 (Candidates)

#### 2.1 중복 감지 (Duplicate Detection)
| 순서 | 후보 | 설명 | 장점 | 단점 |
|------|------|------|------|------|
| 1 | **dHash (Difference Hash)** | 이미지 지문 비교 | CPU 처리, 매우 빠름(3ms) | 크롭/회전 시 불일치 |
| 2 | pHash (Perceptual Hash) | 주파수 변환 기반 | dHash보다 변형에 더 강함 | dHash보다 약간 느림 |
| 3 | MD5 / SHA256 | 파일 바이너리 해시 | 완전 동일 파일 100% 감지 | 1픽셀만 달라도 다르게 인식 |
| 4 | Fashion-CLIP | 의미적 임베딩 비교 | 옷의 '스타일' 중복 감지 가능 | GPU 소모, 단순 중복엔 과잉 스펙 |




#### 2.2 유해성 필터 (Safety/NSFW Filter)
| 순서 | 후보 | 모델 ID / 스펙 | VRAM (Est.) | 특징 | 비고 |
|------|------|----------------|-------------|------|------|
| 1 | **WD14 Tagger** | `wd-v1-4-convnetx` | **~350 MB** | **도메인+NSFW 통합** | 효율 1위 |
| 2 | **Falcons.ai** | `Falconsai/nsfw_image_detection` | **~340 MB** | 오탐률 저조(0.4%) | 도메인 필터 없음 |
| 3 | SD Safety Checker | `CompVis/safety-checker` | **~1.2 GB** | 표준(ViT-Large) | 무거움 |
| 4 | NudeNet | `NudeNet Classifier` | ~500 MB | 전용 모듈 | 오탐률 이슈 |

#### 2.3 도메인 필터 (Domain Filter - Is this clothing?)
*Falcons.ai 등 전용 NSFW 모델 사용 시, "이것이 옷인가?"를 판단하기 위해 별도로 필요한 모델군입니다.*

| 순서 | 후보 | 모델 ID / 방식 | VRAM (Est.) | 장점 | 단점 |
|------|------|----------------|-------------|------|------|
| A | **CLIP Zero-shot** | `openai/clip-vit-base-patch32` | **~600 MB** | 별도 학습 불필요 | 추가 메모리 소모 |
| B | **YOLOv8 Classify** | `yolov8n-cls` | **~200 MB** | 가장 빠름 (Nano) | 학습 데이터셋 필요 |
| C | **MobileNetV3** | `mobilenet_v3_small` | **< 100 MB** | CPU 가능 (초경량) | 학습 필요 |
| D | **DINOv2** | `facebook/dinov2-small` | **~400 MB** | SOTA 객체 인식률 | 파인튜닝 권장 |

### 3. 의사결정 기준
- **Latency**: 장당 100ms 미만 (사용자 경험).
- **VRAM Total**: 메인 모델에 영향을 주지 않는 범위 (500MB-1GB 이하 권장).
- **Accuracy**: '옷을 입은 사진'을 성인물로 오판하지 않는 정확도.

### 4. 의사결정 근거
- **중복 체크**: 
    - **dHash** 및 **pHash** 방식을 고려했으나 1/21 임베딩 모델과 비교했을 때 잘 체크를 못한다.
    - 수정 사항 : Hash 방식 대신 Marqo-FashionSigLIP 모델이 정밀도와 재현율을 같이 고려한 F1-Score 고려했을 때 가장 낫다고 판단 -> 
- 어뷰징 : 
    - 도메인 체크 : 탐지, 분류, VLM으로 실제 정밀도, 재현율, f1-score 및 VRAM, Latency 확인
    - NSFW 체크 : Falcons.ai에서 제공하는 nsfw_image_detection


**중복 체크 테스트**
데이터 : Shopee Product Matching 데이터 셋에서 상품명을 13개 패션 카테고리로 필터링해서 만들었음
       - **Positive (중복 케이스)**: 동일한 `label_group`에서 추출된 1,000쌍.
       - **Negative (비중복 케이스)**: 서로 다른 `label_group`에서 무작위로 추출된 1,000쌍.

모델명 | 파라미터 수 (Params) | 추론 속도 (Inference) | 메모리 점유 (VRAM)
-- | -- | -- | --
FC 2.0 (ViT-B/32) | 151.3M | 10.49ms | 577.08 MB
FC 2.0 (ViT-L/14) | 427.6M | 15.51ms | 1631.23 MB
Marqo-FC (ViT-B/16) | 149.6M | 9.74ms | 570.78 MB
Marqo-FashionSigLIP | 203.2M | 7.99ms | 774.98 MB


지표 | 강조할 때의 효과 | 발생하는 문제점
-- | -- | --
정밀도(Precision) 우선 | 사용자 경험 개선: 오탐으로 인한 억울한 차단이 없음. | 중복 데이터가 가끔씩 등록되어 DB 정제도가 낮아짐.
재현율(Recall) 우선 | 데이터 무결성 확보: 중복 데이터를 철저히 봉쇄하여 DB가 깨끗함. | 일반 사용자가 "왜 내 사진이 차단되느냐"고 항의할 수 있음.


모델명 | 최적 Threshold | 최고 F1-Score | Precision | Recall | 비고
-- | -- | -- | -- | -- | --
Marqo-FC (B/16) | $0.53$ | $0.9557$ | $0.9684$ | $0.9822$ | 종합 2위 
Marqo-SigLIP | $0.53$ | $0.9732$ | $0.9681$ | $0.9722$ | 종합 1위 
FC 2.0 (L/14) | $0.54$ | $0.9498$ | $0.9559$ | $0.9540$ | 고정밀 Large 모델
FC 2.0 (B/32) | $0.54$ | $0.9498$ | $0.9559$ | $0.9540$ | 경량 Base 모델

>> Marqo-FashionSigLIP 모델이 성능적으로 가장 뛰어났음

**도메인 탐지 테스트**
데이터 : kaggle에서 Fashion 아이템이 있는 이미지 데이터셋 1000장과 비행기, 자동차, 동물 등 Natural 이미지 데이터셋 1000장씩 데이터를 나눠서 (나눈 이유는 라벨링을 따로 할 필요없어서) 사용 
Fashion Product Images Small : (https://www.kaggle.com/datasets/paramaggarwal/fashion-product-images-small)
Natural Images : (https://www.kaggle.com/datasets/prasunroy/natural-images)

1. 텍스트 기반 범용 모델
Grounding DINO는 코랩에서 테스트 계획이었는데 충돌이 너무나서 CLIP으로만 진행했다.

결과 

모델명 (Model Name) | 정확도 (Accuracy) | 정밀도 (Precision) | 재현율 (Recall) | F1-Score | Peak VRAM | 모델 크기 (Size)
-- | -- | -- | -- | -- | -- | --
OpenAI CLIP (ViT-B/32) | 90.7% | 84.3% | 100.0% | 0.915 | 596.9 MB | 577.1 MB
OpenAI CLIP (ViT-L/14-336) | 93.6% | 89.8% | 98.4% | 0.939 | 2220.1 MB | 1633.1 MB
LAION CLIP (ViT-B/32) | 99.1% | 99.8% | 98.3% | 0.990 | 588.8 MB | 577.1 MB


>> laion/CLIP-ViT-B-32-laion2b-s34b-b79k 모델이 정확도 측면에서도 가장 성능이 좋았고 VRAM 측면에서도 효율적인것을 알 수 있었다.


2. 패션 특화 탐지 (기본적으로 처리 속도가 너무 느려 채택은 안할 계획이고 결과만 한번에 작성함)

모델명 | 리콜(Recall) | 정밀도(Precision) | F1-Score | 오탐지율(FPR) | 속도(ms) | VRAM(MB)
-- | -- | -- | -- | -- | -- | --
YOLOv8x-Fashion | 62.0% | 45.3% | 0.524 | 74.8% | 13.8 | 1744.0
MaskRCNN-R50-V2 | 68.8% | 43.7% | 0.535 | 88.6% | 28.4 | 1744.0
MaskRCNN-R101-Custom | 69.8% | 45.9% | 0.554 | 82.4% | 30.3 | 1744.0
FashionFormer-SwinT | 100.0% | 50.0% | 0.667 | 100.0% | 87.3 | 1744.0
FashionFormer-SwinS | 100.0% | 50.0% | 0.667 | 100.0% | 111.4 | 1744.0





**NSFW 체크**

- **Safety 비교**:
    - **SD Safety Checker (1.2GB)**: 너무 무겁습니다 (WD14의 4배). V1 인프라에 부담.
    - **Falcons.ai (340MB)**: 가볍고 성능 좋지만, **도메인 필터**가 없습니다.
    - 이를 보완하려면 `Falcons(340MB) + CLIP(600MB)` = **약 1GB**가 필요합니다.
- **최종 선택 (WD14)**:
    - **WD14**는 혼자서 **350MB**만으로 **Safety + Domain**을 모두 해결합니다.
    - 인프라 효율성 측면에서 압도적입니다.

### 5. 결정
**V1 전략**: **dHash (L1) + WD14 Tagger (L2)**
1.  **L1**: dHash로 이미지 지문 비교하여 캐시된 중복 차단.
2.  **L2**: WD14 Tagger로 패션 관련 태그(shirt, dress 등) 없으면 차단 & NSFW 등급이면 차단.



---

## [ADR-007] 벡터 데이터베이스 선택

**예상 도입 버전**: V1

| Date | Status | 비고 |
|------|--------|------|
| 2025-01-15 | Accepted | Qdrant 선택 확정 |

### 1. 배경 및 문제 정의

**문제**: 옷장 아이템 임베딩을 저장하고 유사도 검색을 수행할 벡터 DB를 어떤 것으로 선택할 것인가?

**배경**:
- 코디 추천과 쇼핑 검색 모두 벡터 유사도 검색 필요
- 메타데이터 필터링(카테고리, user_id 등)과 함께 검색해야 함
- 3개월 MVP 개발 기간 내 안정적 운영 필요

**제약 조건**:
- 지원금 예산 내 운영 (Self-hosted 가능해야 함)
- DevOps 경험이 많지 않은 팀 구성
- AWS 인프라 위에서 운영 예정

### 2. 고려 대상

| 순서 | 후보 | 설명 | 주요 장점 | 주요 단점 |
|------|------|------|----------|----------|
| 1 | Pinecone | 관리형 벡터 DB SaaS | 셋업 쉬움, 관리 불필요 | 유료 (월 $70~), Self-hosted 불가 |
| 2 | **Qdrant** | Rust 기반 오픈소스 | 단일 바이너리, 필터링 강점 | 한국어 자료 상대적 부족 |
| 3 | Milvus | Go+C++ 대규모 특화 | 다양한 인덱스, GPU 가속 | 셋업 복잡 (etcd, MinIO 필요) |
| 4 | ChromaDB | Python 기반 경량 | 로컬 개발 쉬움 | 프로덕션 안정성 약함 |
| 5 | Weaviate | GraphQL API | 스키마 기반 | 학습 곡선 높음 |

### 3. 의사결정 기준

| 지표 | 설명 | 우선순위 |
|------|------|----------|
| 배포 복잡도 | 빠른 셋업, 운영 부담 최소화 | 🔴 높음 |
| 하이브리드 검색 | 벡터 + 메타데이터 필터 성능 | 🔴 높음 |
| 비용 | 지원금 예산 내 운영 가능 | 🔴 높음 |
| 확장성 | V2 이후 데이터 증가 대응 | 🟡 중간 |
| 포트폴리오 어필 | 직접 운영 경험 가치 | 🟡 중간 |

### 4. 의사결정 근거

#### 4.1 아키텍처 비교

| 항목 | Qdrant | Milvus | Pinecone |
|------|--------|--------|----------|
| 개발 언어 | Rust | Go + C++ | - (SaaS) |
| 설계 철학 | 단순성, 사용 편의성 | 확장성, 엔터프라이즈급 | 관리형 |
| 배포 복잡도 | Docker 1개 | etcd + MinIO + Milvus | 없음 |
| 학습 곡선 | 낮음 | 중상 | 낮음 |
| 메모리 효율 | Rust 특성상 효율적 | 상대적으로 높음 | - |

#### 4.2 벤치마크 비교 (ANN-Benchmarks, SIFT-1M)

| Metric | Qdrant (HNSW) | Milvus (HNSW) |
|--------|---------------|---------------|
| QPS (Recall@10=0.99) | ~1,500 | ~1,400 |
| Latency (P99) | ~15ms | ~20ms |
| 메모리 사용량 | 상대적으로 낮음 | 상대적으로 높음 |

→ 성능 차이는 미미하며, 튜닝 여부에 따라 달라짐

#### 4.3 프로젝트 규모 적합성

```
데이터 스케일 추정:
- 타겟 사용자: 1,000명
- 사용자당 평균 아이템: 50개
- 총 벡터 수: 50,000개 (V1 기준)
- 벡터 차원: 768 (Sentence-BERT)
- 메타데이터: ~1KB/아이템

메모리 사용량 추정:
- 벡터 데이터: 50,000 × 768 × 4 bytes = ~150MB
- HNSW 인덱스: 벡터 데이터의 1.5~2배 = ~300MB
- 메타데이터: 50,000 × 1KB = ~50MB
- 총합: 약 500MB

→ 이 규모에서는 모든 벡터 DB가 충분
→ 하지만 Milvus는 수백만~수억 규모에서 진가 발휘
```

#### 4.4 필터링 문법 비교

**Qdrant (타입 안전, 직관적):**
```python
filter = {
    "must": [
        {"key": "user_id", "match": {"value": "user_123"}},
        {"key": "category", "match": {"any": ["상의", "아우터"]}}
    ],
    "should": [
        {"key": "season", "match": {"any": ["봄", "가을"]}},
        {"key": "style", "match": {"value": "캐주얼"}}
    ],
    "must_not": [
        {"key": "is_dirty", "match": {"value": True}}
    ]
}
```

**Milvus (SQL-like 표현식):**
```python
filter_expr = 'user_id == "user_123" && category in ["상의", "아우터"]'
```

→ Qdrant가 복잡한 중첩 조건에서 더 직관적

#### 4.5 배포 복잡도 비교

**Qdrant:**
```bash
# Docker Compose로 완료
docker run -p 6333:6333 qdrant/qdrant
```

**Milvus Standalone (최소 구성):**
```yaml
services:
  etcd:
    image: quay.io/coreos/etcd
  minio:
    image: minio/minio
  milvus:
    image: milvusdb/milvus
    depends_on:
      - etcd
      - minio
```

→ DevOps 경험이 적은 팀에게 Qdrant가 훨씬 적합

### 5. 결정: Qdrant

**선택 이유**:

1. **개발 속도**: 3개월 MVP 내 완성을 위해 학습 곡선이 낮아야 함
2. **프로젝트 규모 적합**: 50,000개 벡터는 Qdrant의 스윗 스팟
3. **하이브리드 검색 강점**: TPO 조합 검색 시 복잡한 필터 조건 직관적으로 구현
4. **운영 부담 최소화**: 단일 바이너리로 배포/모니터링/백업 단순
5. **Self-hosted 가능**: 지원금으로 무료 운영

**탈락 이유**:

| 후보 | 탈락 이유 |
|------|----------|
| Pinecone | 월 $70+ 비용, Self-hosted 불가, 포폴 차별화 낮음 |
| Milvus | 배포 복잡도 높음, 프로젝트 규모에 오버엔지니어링 |
| ChromaDB | 프로덕션 안정성 부족 |
| Weaviate | 학습 곡선 높음, GraphQL 러닝커브 |

### 6. 구현 계획

#### V1: 단일 인스턴스
```yaml
# docker-compose.yml
services:
  qdrant:
    image: qdrant/qdrant:latest
    ports:
      - "6333:6333"
    volumes:
      - ./qdrant_storage:/qdrant/storage
```

#### V2: 성능 모니터링 추가
```python
import time

start = time.time()
results = client.search(...)
latency = time.time() - start

logger.info(f"Vector search latency: {latency:.3f}s, results: {len(results)}")
```

#### V3: 확장 시 검토
- Qdrant Cloud 또는 Replica 구성
- 트래픽 DAU 10만+ 시 Milvus 마이그레이션 검토

### 7. 컬렉션 구조

```
Qdrant
├── Collection: "closet"        ← 코디 추천용 (개인 옷장)
│   └── vectors_config: size=768, distance=COSINE
│   └── payload: user_id, category, caption, image_url, ...
│
└── Collection: "products"      ← 쇼핑 검색용 (V2)
    └── vectors_config: size=768, distance=COSINE
    └── payload: price, brand, purchase_url, ...
```

### 8. 근거

> 프로젝트 초기 단계에서는 개발 속도와 안정성이 중요했습니다. Milvus와 비교했을 때, Qdrant는 단일 컴포넌트로 배포 복잡도를 낮추면서도 HNSW 인덱스로 충분한 성능을 확보할 수 있었습니다.
>
> TPO 기반 코디 추천에서 복잡한 필터 조건(카테고리 + 시즌 + 스타일)을 직관적으로 구현할 수 있었던 점도 Qdrant를 선택한 중요한 이유입니다.
>
> 추후 DAU 10만 이상으로 확장 시, Milvus의 분산 아키텍처나 GPU 가속 검색을 고려할 수 있지만, MVP 단계에서는 over-engineering을 피하는 것이 더 중요하다고 판단했습니다.

---

## [ADR-008] GPU 인프라 및 호스팅 전략

**예상 도입 버전**: V1

| Date | Status | 비고 |
|------|--------|------|
| 2025-01-12 | Accepted | RunPod Serverless 확정 |

### 1. 배경 및 문제 정의

**문제**: AI 모델(LLM, 비전 모델, 임베딩 모델)을 어떤 인프라에서 어떻게 호스팅할 것인가?

**배경**:
- Qwen-2.5-14B (LLM) + 비전 모델 + 임베딩 모델 동시 운영 필요
- GPU 리소스 필요 (VRAM 제약)
- 비용 효율성과 응답 속도 균형 필요

**예산 제약**:
- AWS 지원금: 100만원
- RunPod 지원금: 30만원
- GCP 크레딧: $300
- 개인 부담: 최소화 목표

### 2. 고려 대상

#### 2.1 호스팅 방식

| 순서 | 후보 | 설명 | 주요 장점 | 주요 단점 |
|------|------|------|----------|----------|
| 1 | 외부 API (Claude/GPT) | LLM 호출은 외부 API | 관리 부담 없음, 콜드스타트 없음 | 비용 변동, 모델 제한 |
| 2 | **RunPod Serverless** | 사용한 만큼 과금 | 비용 효율적, 유연한 스케일링 | 콜드 스타트 30초~1분 |
| 3 | RunPod Reserved | 24시간 상시 인스턴스 | 콜드 스타트 없음 | 사용 안 해도 고정 비용 |
| 4 | AWS GPU 인스턴스 | g4dn, p3 등 | AWS 통합 운영 | 비용 매우 높음 |

#### 2.2 GPU 타입

| 순서 | 후보 | VRAM | 시간당 비용 (RunPod) | 적합 모델 |
|------|------|------|---------------------|----------|
| 1 | RTX 3090 | 24GB | ~$0.30 | 14B INT8 가능 |
| 2 | **RTX 4090** | 24GB | ~$0.44 | 14B INT8 여유 |
| 3 | RTX A5000 | 24GB | ~$0.36 | 14B INT8 가능 |
| 4 | RTX A6000 | 48GB | ~$0.79 | 14B FP16 가능 |
| 5 | A100 40GB | 40GB | ~$1.64 | 대형 모델용 |
| 6 | A100 80GB | 80GB | ~$2.49 | 70B+ 모델용 |

### 3. 의사결정 기준

| 지표 | 설명 | 우선순위 |
|------|------|----------|
| 비용 효율성 | 지원금 내 운영, 개인 부담 최소화 | 🔴 높음 |
| 응답 속도 | 사용자 체감 레이턴시 | 🔴 높음 |
| VRAM 충분성 | 모델 동시 로드 가능 | 🔴 높음 |
| 운영 복잡도 | 관리 부담 최소화 | 🟡 중간 |
| 확장 가능성 | 트래픽 증가 대응 | 🟡 중간 |

### 4. 의사결정 근거

#### 4.1 모델별 VRAM 요구사항

| 모델 | 정밀도 | VRAM 필요 | 용도 |
|------|--------|-----------|------|
| **Qwen-2.5-14B** | INT8 | ~14GB | LLM (의도 파싱, 조합 생성, 설명) |
| BLIP-2 / VLM | FP16 | ~4-10GB | 이미지 캡셔닝 |
| Sentence-BERT | FP32 | ~1GB | 텍스트 임베딩 (CPU 가능) |
| WD 14 Tagger | FP16 ONNX | ~0.35GB | 어뷰징(도메인+NSFW) |
| **총합** | | **~18-24GB** | |

→ **RTX 4090 (24GB)로 충분**, A100은 오버스펙

#### 4.2 A100 80GB가 필요한 경우 vs 우리 경우

**A100 80GB 필요한 상황:**
```
1. 70B+ 대형 모델 돌릴 때
2. 여러 모델 동시 로드할 때 (수십 GB)
3. 배치 사이즈 크게 잡을 때 (동시 100+ 요청)
4. 학습(Training) 할 때
```

**KlosetLab 상황:**
```
1. 14B 모델이면 충분 (의도 파싱, 설명 생성)
2. 모델 2-3개 로드 (총 ~20GB)
3. 동시 요청 10개 이하
4. 추론(Inference)만 함
   
→ RTX 4090 (24GB)로 충분!
```

#### 4.3 호스팅 방식별 비용 비교

**사용 시나리오 가정 (V1)**:
```
- DAU: 100명
- 일 코디 추천: 500회
- 일 이미지 업로드: 100장
- LLM 호출당 평균 5초
```

**월간 비용 비교**:

| 방식 | 월 비용 | 계산 근거 |
|------|--------|----------|
| 외부 API (GPT-4o-mini) | ~$30-50 | 토큰 기반 과금 |
| 외부 API (Claude Haiku) | ~$30-50 | 토큰 기반 과금 |
| **RunPod Serverless (RTX 4090)** | **~$20** | 46시간 × $0.44 |
| RunPod Reserved (RTX 4090) | ~$320 | 24시간 × 30일 × $0.44 |

→ **Serverless가 저트래픽에서 가장 효율적**

#### 4.4 Serverless vs Reserved 손익분기점

```
Reserved 월 비용: ~$320 (24시간 상시)
Serverless 시간당: $0.44

손익분기점: $320 ÷ $0.44 = ~727시간/월
→ 하루 ~24시간 사용해야 Reserved가 저렴
→ 우리 예상 사용량: 월 ~46시간

Serverless가 7배 저렴!
```

#### 4.5 콜드 스타트 문제와 해결

**문제**:
- Serverless 첫 요청 시 모델 로딩으로 30초~1분 대기
- 사용자 경험 저하

**해결 전략**:

| 전략 | 설명 | 추가 비용 |
|------|------|----------|
| **웜업 핑** | 5분마다 더미 요청 | 약간 (권장) |
| 최소 워커 1개 유지 | 항상 인스턴스 대기 | 상시 비용 발생 |
| 모델 캐싱 | 네트워크 볼륨에 모델 저장 | 로딩 10~15초로 단축 |

**V1 적용**: 웜업 스케줄러
```python
# FastAPI 코드
from apscheduler.schedulers.background import BackgroundScheduler

scheduler = BackgroundScheduler()
scheduler.add_job(warmup_runpod, 'interval', minutes=5)
scheduler.start()
```

### 5. 결정: RunPod Serverless + RTX 4090

**GPU 인프라 구성**:

| 구성 요소 | 선택 | 이유 |
|----------|------|------|
| 플랫폼 | **RunPod Serverless** | 저트래픽에서 가장 효율적 |
| GPU | **RTX 4090 (24GB)** | Qwen-14B INT8 + VLM 동시 로드 가능 |
| 정밀도 | **INT8 양자화** | 품질 유지 + VRAM 절약 |
| 서빙 프레임워크 | **vLLM** | 최적화된 LLM 추론 |

**전체 인프라 구성**:

```
┌─────────────────────────────────────────────────────────────┐
│                        AWS (지원금)                          │
├─────────────────────────────────────────────────────────────┤
│  EC2 #1 (t3.small)    → Spring Boot Backend                 │
│  EC2 #2 (t3.medium)   → FastAPI + Qdrant + Redis            │
│  RDS (db.t3.micro)    → PostgreSQL                          │
│  S3                   → 이미지 저장                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼ (API 호출)
┌─────────────────────────────────────────────────────────────┐
│                    RunPod Serverless (지원금)                │
├─────────────────────────────────────────────────────────────┤
│  GPU: RTX 4090 (24GB VRAM)                                  │
│  모델: Qwen-2.5-14B (INT8) + 비전 모델                       │
│  서빙: vLLM                                                  │
│  시간당 비용: $0.44                                          │
└─────────────────────────────────────────────────────────────┘
```

**탈락 이유**:

| 후보 | 탈락 이유 |
|------|----------|
| A100 80GB | 5.7배 비쌈, 14B 모델에 완전 오버스펙 |
| RunPod Reserved | 저트래픽에서 7배 비효율 |
| AWS GPU | g4dn.xlarge도 월 $150+, 예산 초과 |
| 외부 API만 | 비용 비슷하지만 모델 자유도 없음, 포폴 어필 약함 |

### 6. 비용 예측 (3개월)

| 항목 | 월 비용 | 3개월 | 출처 |
|------|---------|-------|------|
| AWS 인프라 (EC2, RDS, S3 등) | ~15만원 | ~45만원 | ✅ 지원금 |
| RunPod Serverless | ~2.8만원 | ~8.4만원 | ✅ 지원금 |
| GCP (버퍼/테스트용) | - | ~10만원 | ✅ 크레딧 |
| **지원금 사용 합계** | | **~63만원** | /170만원 |
| **여유분** | | **~107만원 (63%)** | |

### 7. 버전별 확장 계획

| 버전 | 호스팅 전략 | 조건 |
|------|------------|------|
| V1 | RunPod Serverless | 저트래픽 (DAU 100) |
| V2 | 트래픽 기반 결정 | DAU 1,000 이상 시 Reserved 검토 |
| V3 | 하이브리드 | 피크 시간 Reserved + 나머지 Serverless |

**API 전환 조건**:
- 트래픽이 낮아서 API 호출 비용이 서버 비용보다 저렴할 때
- 콜드 스타트 문제가 심각해서 사용자 이탈이 발생할 때

### 8. 근거

> 초기에는 A100 80GB가 필요할 줄 알았는데, 모델별 VRAM 요구사항을 정확히 계산해보니 Qwen-2.5-14B INT8이 약 14GB, 비전 모델이 약 4GB로 총 18GB 정도였습니다. RTX 4090 24GB면 충분하고, 비용은 A100 대비 1/6 수준이었습니다.
>
> Serverless vs Reserved 비교에서는 손익분기점을 계산했습니다. 월 727시간 이상 사용해야 Reserved가 유리한데, 예상 사용량은 월 46시간이었습니다. Serverless가 7배 효율적이었습니다.
>
> 콜드 스타트 문제는 5분 간격 웜업 핑으로 해결했습니다. 약간의 비용이 추가되지만, 사용자 경험을 위해 필요한 트레이드오프였습니다.

---

## [ADR-009] 정면화(Frontalization) 모델 선택

**예상 도입 버전**: V2

| Date | Status | 비고 |
|------|--------|------|
| 2026-01-20 | In Progress | ControlNet 한계 확인 후 IP-Adapter 전환 검토 |

### 1. 배경 및 문제 정의
**문제**: 사용자가 옷을 대충 찍어서 올렸을 때(구겨짐, 측면샷), 이를 깔끔하게 펴진 **정면 누끼컷(Flat lay)**으로 변환해야 함.
**배경**:
- 단순히 배경만 지우는 것이 아니라, 옷의 구김을 펴고 형태를 바로잡아야(Rectification) 함.
- 원본의 **패턴(체크무늬 등)과 재질**은 유지하되, **형태(Shape)**는 변형해야 하는 난제.

### 2. 고려 대상 (Candidates)

| 순서 | 후보 | 메커니즘 | VRAM (Est.) | 특징 |
|------|------|--------|-------------|------|
| 1 | **ControlNet (Canny/Depth)** | Spatial Copy (공간 복제) | **~1.5 GB** (중간) | 픽셀 위치를 강력하게 보존 → **구겨진 옷을 펴지 못함**. |
| 2 | **IP-Adapter Plus** | Feature Injection (특징 주입) | **~4.0 GB** (높음) | 공간 정보 무시, 스타일/재질만 추출 → **옷 펴기(Unfolding) 가능**. |
| 3 | T2I-Adapter | Lightweight Control | **~0.3 GB** (매우 낮음) | ControlNet의 경량화 버전. 성능이 낮아 디테일 뭉개짐. |
| 4 | Reference-Only | Attention Injection | 0 GB (모델 없음) | 추가 모델 없이 Attention만 조작. 품질 불안정. |

### 3. 의사결정 근거 (Technical Deep Dive)

**기술적 비교: 왜 ControlNet은 실패하는가?**
*   **ControlNet**: 원본 이미지 위에 **기름종이(Tracing Paper)**를 대고 그리는 것과 같습니다. 구겨진 주름 라인(Canny Edge)을 그대로 따르므로, 옷을 물리적으로 펼 수가 없습니다.
*   **IP-Adapter**: 옷의 **원단 샘플(Fabric Swatch)**만 AI에게 보여주고, "이 원단으로 정면 셔츠를 그려줘"라고 시키는 것과 같습니다. 픽셀 위치에 구애받지 않으므로 구김을 다림질하듯 펼 수 있습니다.

### 4. 결정
**V2 전략**: **IP-Adapter Plus (ViT-H)**
- **이유**: VRAM을 ~2.5GB(ViT-H 인코더) 더 쓰더라도, **"구겨진 옷을 펴는(Unfolding)"** 목적을 달성할 수 있는 유일한 대안.
- **Trade-off**: 인프라 비용 증가 vs 사용자 경험(깔끔한 옷장) 향상 중 후자를 선택.


---
## [ADR-010] 가상 착용(VTON) 모델 선택

**예상 도입 버전**: V1 / V2

| Date | Status | 비고 |
|------|--------|------|
| 2026-01-20 | In Progress | V1 API, V2 자체 구축 검토 |

### 1. 배경 및 문제 정의
**문제**: 사용자 아이템을 모델에 입히는 가상 착용(VTON) 기능을 어떻게 구현할 것인가?

### 2. 고려 대상
1.  **Nano Banana Pro (API)**: Google Cloud 지원. 안정적.
2.  **IDM-VTON (Local)**: 최신 SOTA. VRAM 16GB+.
3.  **Stable Diffusion 1.5 + ControlNet**: 구형, 품질 낮음.

### 5. 결정
**V1 전략**: **Nano Banana Pro (External API)**
- **역할**: 합성 요청 시 외부 API 호출.
- **이유**: V1에서는 인프라 복잡도를 낮추고 안정성을 확보하기 위함. 사용자가 적을 때 건당 과금이 유리.

**V2 전략**: **자체 구축 (IDM-VTON or SDXL) 검토 중 **
- 트래픽 증가 및 전용 GPU 서버 확보 시 자체 호스팅으로 전환하여 단가 절감.
---