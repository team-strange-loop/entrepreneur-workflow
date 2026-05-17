---
name: entrepreneur-workflow
description: "This skill should be used when the user asks to 'entrepreneur-workflow', 'business idea', 'venture', 'startup idea', '사업 아이디어', '벤처', '창업', 'ABC framework', 'card combination', '카드 조합', 'benchmarking', '벤치마킹', 'collect cards', 'combine cards', '카드 수집', or wants to generate and evaluate business ideas using the ABC card combination framework."
version: 0.1.0
user-invocable: true
---

# 앙트러프러너 워크플로우 스킬

ABC 프레임워크 기반 사업 아이디어 생성기. 손정의의 카드 조합 방식에서 영감을 받아 — 벤치마킹 카드를 수집하고, 3장을 조합해 새로운 사업 아이디어를 만들고, "쉽게 금방" 점수로 평가하고, 실행 가능한 실행 계획을 만드는 도구.

## 핵심 철학

이것은 순차적 워크플로우가 아닙니다. 공유 카드 덱으로 연결된 **3개의 독립적인 폐 루프**로 구성됩니다. 사용자는 언제든 아무 루프에나 진입 가능합니다:

```
           ┌─────────────────────┐
           │  .venture/cards/    │
           │  (공유 카드 덱)       │
           └──┬────────┬──────┬──┘
              │        │      │
     ┌────────▼──┐ ┌───▼────┐ │
     │ 수집      │ │ 조합    │ │
     │ 루프      │ │ 루프    │ │
     │ 리서치    │ │ 셔플    │ │
     │ → 카드    │ │ → ABC  │ │
     │ → 덱      │ │ → 평가  │ │
     │ → 반복    │ │ → GO?  │ │
     └───────────┘ └───┬────┘ │
                       │      │
                  ┌────▼──────▼──┐
                  │ 실행 루프      │
                  │ GO 조합        │
                  │ → 1주차 계획    │
                  │ → 실행 & 학습   │
                  │ → 새 카드       │
                  └───────────────┘
```

## 트리거

- `/entrepreneur-workflow` — 대시보드 (덱 현황, 조합 수, 활성 계획)
- `/entrepreneur-workflow init` — `.venture/` 워크스페이스 초기화
- `/entrepreneur-workflow collect` — 수집 루프 진입 (주제 자유)
- `/entrepreneur-workflow collect [topic]` — 특정 주제로 수집
- `/entrepreneur-workflow cards` — 카드 덱 조회
- `/entrepreneur-workflow combine` — 조합 루프 진입 (자동 셔플)
- `/entrepreneur-workflow combine [A] [B] [C]` — 특정 카드 ID로 조합
- `/entrepreneur-workflow evaluate` — 미평가 조합 평가
- `/entrepreneur-workflow plan [combo-id]` — 특정 조합의 실행 계획 생성
- `/entrepreneur-workflow status` — 전체 현황
- `/entrepreneur-workflow learn [text]` — 배운 것을 새 카드로 추가 (실행→수집 피드백)

## 허용 도구

Read, Write, Edit, Bash, Glob, Grep, Task, AskUserQuestion, WebSearch, WebFetch

## ABC 마인드셋 원칙 (전 루프 적용)

1. 모든 카드는 "왜 되는가?"에 답해야 함 — 메커니즘 없는 설명은 무용
2. 조합은 새로운 것을 만들어야 함 — "A를 B 가격에 파는 건" 조합이 아님
3. "쉽게 금방" 점수 7.0 미만이면 GO 판정 불가
4. **피봇은 기능이지 실패가 아님** — 모든 선택지에 "다른 거 해보기" 포함
5. 1주차 액션이 7일 안에 시작 불가하면 계획 실패
6. 매몰비용 방지: "버리고 다른 거" 항상 유효한 옵션

## 워크플로우

### Step 0: 초기화 (`.venture/`가 없을 때만)

1. 프로젝트 루트에 `.venture/` 디렉토리 존재 확인
2. **존재하면**: `.venture/state.json` 읽고 대시보드 표시 (아래 대시보드 섹션으로 이동)
3. **없으면**:
   a. AskUserQuestion으로 관심 분야 질문:
      - 선택지: "Tech/SaaS", "E-commerce/D2C", "Content/Media", "기타 (직접 설명)"
      - 선택적 컨텍스트 — 사용자가 건너뛸 수 있음
   b. `.venture/` 디렉토리 구조 생성:
      ```
      .venture/
      ├── state.json
      ├── cards/
      ├── combinations/
      ├── evaluations/
      └── plans/
      ```
   c. `state.json` 초기화:
      ```json
      {
        "version": "0.1.0",
        "venture_name": "",
        "deck": { "total": 0, "by_type": {}, "by_category": {}, "suggested_topics": [] },
        "combinations": { "total": 0, "go": 0, "iterate": 0, "pivot": 0, "drop": 0 },
        "plans": { "total": 0, "active": null },
        "history": [],
        "created_at": "<ISO-8601>",
        "updated_at": "<ISO-8601>"
      }
      ```
   d. 환영 메시지 표시 후 `/entrepreneur-workflow collect`으로 시작 제안

### 대시보드 표시

사용자가 `/entrepreneur-workflow` 또는 `/entrepreneur-workflow status` 실행 시 표시:

```
## 벤처 대시보드

### 카드 덱
- 전체: N장
- 유형별: product(X) | trend(Y) | person(Z) | model(W)
- 카테고리별: practice(X) | steal(Y) | combine(Z)

### 조합
- 전체: N개
- 판정: GO(X) | ITERATE(Y) | PIVOT(Z) | DROP(W)
- 미평가: N개

### 실행 계획
- 전체: N개
- 활성: plan-NNN (또는 "없음")

### 최근 활동
- [타임스탬프] 액션: 상세
- [타임스탬프] 액션: 상세
- ...
```

이후 AskUserQuestion으로 다음 행동 질문:
- "카드 더 수집하기" → Step 1로
- "카드 조합하기" → Step 2로
- "조합 평가하기" → Step 3으로
- "실행 계획 만들기" → Step 4로

### Step 1: 수집 루프

1. 주제 결정:
   - 사용자가 주제 제공 시 (예: `/entrepreneur-workflow collect 구독 모델`), 해당 주제 사용
   - 주제 없으면: AskUserQuestion으로 리서치 주제 질문
2. `.venture/cards/`에서 기존 카드 읽어 현재 덱 상태 파악
3. 기존 파일에서 다음 카드 번호 계산
4. Task 도구로 **benchmarker** 에이전트 실행:

   | 에이전트 | 모델 | 목적 |
   |---------|------|------|
   | benchmarker | sonnet | 주제 리서치 후 벤치마킹 카드 생성 |

   에이전트에 전달:
   - `topic`: 리서치 주제
   - `project_root`: 현재 프로젝트 루트 경로
   - `existing_cards`: 기존 카드 제목 목록
   - `card_start_number`: 다음 사용 가능한 카드 번호
   - `deck_composition`: state.json의 현재 `deck.by_type` 및 `deck.by_category` (공백 분석용)

5. 에이전트 완료 후 새로 생성된 카드를 테이블로 표시:

   ```
   ## 수집된 카드

   | ID | 유형 | 제목 | 훔칠 만한 포인트 |
   |----|------|------|----------------|
   | card-001 | product | 샤오미 미 밴드 | 초저가 전략으로... |
   | card-002 | trend | ... | ... |
   ```

6. **탐색 제안**: 업데이트된 state.json에서 `deck.suggested_topics`를 읽습니다. 제안이 있으면 표시:

   ```
   ## 탐색 제안

   "[주제]" 리서치와 현재 덱 ([총수]장: [유형별 구성]) 기반:
   - **심화 탐구**: [주제] — [이유]
   - **인접 영역**: [주제] — [이유]
   - **공백 채우기**: [주제] — [이유]
   ```

   `suggested_topics`에 존재하는 제안 유형만 표시합니다.

7. AskUserQuestion으로 다음 행동 질문:

   **동적 옵션** (`suggested_topics`가 비어있지 않을 때):
   - `suggested_topics`에서 옵션 구성 (AskUserQuestion 4개 제한을 고려해 최대 2개 제안):
     - 라벨 형식: `"[유형 라벨]: [주제]"` (유형 라벨: "심화 탐구", "인접 영역", "공백 채우기")
     - 설명: 제안의 `reason` 필드
   - 항상 포함하는 고정 옵션:
     - `"다른 주제"` — "원하는 다른 주제를 직접 리서치"
     - `"여기서 끝"` — "수집 중단하고 대시보드로 돌아가기"

   **폴백** (`suggested_topics`가 비어있거나 없을 때):
   - "더 수집하기" (다른 주제) → Step 1 반복
   - "직접 카드 추가하기" → 카드 상세 질문 후 카드 JSON 작성
   - "카드 조합하기" → Step 2로
   - "여기서 끝" → 종료

   사용자가 제안된 주제를 선택하면 해당 주제로 Step 1을 반복합니다.
   사용자가 "다른 주제"를 선택하면 AskUserQuestion으로 주제를 물어보고 Step 1을 반복합니다.

### Step 2: 조합 루프

1. `.venture/cards/`에서 전체 카드 읽기 — 최소 3장 확인
   - 3장 미만: 사용자에게 알리고 카드 더 수집 제안
2. AskUserQuestion으로 조합 모드 선택:
   - "자동 셔플" (추천) — 조합당 3장 랜덤 추첨
   - "직접 선택" — 사용자가 카드 ID 지정
   - "혼합" — 1장 고정, 나머지 2장 셔플
3. 직접 선택 또는 혼합 시: AskUserQuestion으로 카드 ID 수집
4. 기존 파일에서 다음 조합 번호 계산
5. Task 도구로 **combinator** 에이전트 실행:

   | 에이전트 | 모델 | 목적 |
   |---------|------|------|
   | combinator | sonnet | 카드 덱에서 ABC 조합 생성 |

   에이전트에 전달:
   - `mode`: "shuffle", "pick", 또는 "hybrid"
   - `card_ids`: (해당 시) 사용자 선택 카드 ID
   - `project_root`: 현재 프로젝트 루트 경로
   - `combo_start_number`: 다음 사용 가능한 조합 번호
   - `num_combinations`: 셔플 모드는 3, 직접 선택은 1

6. 에이전트 완료 후 새로 생성된 조합을 피치로 표시:

   ```
   ## 조합 결과

   ### combo-001: [이름]
   **카드**: card-003 + card-007 + card-012
   **논지**: [thesis]
   **탄생하는 것**: [what_emerges]
   **타겟**: [target_customer]
   ```

7. AskUserQuestion으로 다음 행동 질문:
   - "이것들 평가하기" → Step 3으로
   - "다시 셔플" → Step 2 반복
   - "카드 더 모으기" → Step 1으로
   - "여기서 끝" → 종료

### Step 3: 평가

1. 미평가 조합 찾기:
   - `.venture/combinations/`에서 전체 조합 읽기
   - `.venture/evaluations/`에서 전체 평가 읽기
   - 대응하는 평가가 없는 조합 찾기
2. 미평가 조합 없고 사용자 지정 없으면: 알리고 추가 조합 제안
3. 사용자가 combo-id 지정 시 해당 조합 평가; 아니면 전체 미평가 조합 평가
4. 기존 파일에서 다음 평가 번호 계산
5. Task 도구로 **evaluator** 에이전트 실행:

   | 에이전트 | 모델 | 목적 |
   |---------|------|------|
   | evaluator | sonnet | "쉽게 금방" 필터로 조합 점수 매기기 |

   에이전트에 전달:
   - `combo_ids`: 평가할 조합 ID 목록
   - `project_root`: 현재 프로젝트 루트 경로
   - `eval_start_number`: 다음 사용 가능한 평가 번호

6. 에이전트 완료 후 평가 결과 표시:

   ```
   ## 평가 결과

   ### combo-001: [이름] — **GO** (7.8/10)
   | 항목 | 점수 | 비고 |
   |------|------|------|
   | 시작 비용 | 9 | 무료 Shopify로 $0 |
   | 첫 매출까지 시간 | 8 | 2일 |
   | 필요 스킬 | 7 | 기본 웹 |
   | 피봇 비용 | 9 | 상품만 변경 |
   | 확장성 | 6 | 초기엔 로컬 |

   **시장 증거**: [market_evidence]
   **판정**: GO — [verdict_reasoning]
   ```

7. AskUserQuestion으로 다음 행동 질문:
   - "실행 계획 만들기" (GO 조합 대상) → Step 4로
   - "다른 조합 시도하기" → Step 2로
   - "카드 더 수집하기" → Step 1으로
   - "여기서 끝" → 종료

### Step 4: 실행 계획 (실행 루프)

1. GO 판정 조합 찾기:
   - `.venture/evaluations/`에서 평가 읽기
   - `verdict: "GO"` 필터 또는 사용자 강제 선택 허용
2. 사용자가 combo-id 지정 시 해당 사용; 아니면 GO 조합 보여주고 사용자 선택
3. 기존 파일에서 다음 계획 번호 계산
4. Task 도구로 **plan-writer** 에이전트 실행:

   | 에이전트 | 모델 | 목적 |
   |---------|------|------|
   | plan-writer | sonnet | 실행 가능한 1주차 실행 계획 생성 |

   에이전트에 전달:
   - `combo_id`: 계획할 조합 ID
   - `project_root`: 현재 프로젝트 루트 경로
   - `plan_number`: 다음 사용 가능한 계획 번호

5. 에이전트 완료 후 계획을 1주차 액션 강조하며 표시:

   ```
   ## 실행 계획: [한 줄 피치]

   [plan-NNN.md의 전체 계획 내용]
   ```

6. AskUserQuestion으로 다음 행동 질문:
   - "시작!" → state.json에 계획 활성화 표시, 격려와 함께 종료
   - "계획 수정" → 피드백 제공, 노트와 함께 plan-writer 재실행
   - "다른 조합으로" → Step 2로
   - "여기서 끝" → 종료

### Step 5: 학습 (실행→수집 피드백)

`/entrepreneur-workflow learn [text]`로 트리거.

1. 사용자의 학습/인사이트 텍스트 읽기
2. 카드로 변환:
   - `type`: 내용에 따라 (보통 `model` 또는 `trend`)
   - `category`: `practice` (할 것 배움) 또는 `steal` (전이 가능한 원리 발견)
   - `source`: `user_input`
   - `what`: 사용자가 배운 것
   - `why_it_works`: 기저 원리 (불명확하면 사용자에게 질문)
   - `steal_worthy`: 전이 가능한 것 (불명확하면 사용자에게 질문)
3. `.venture/cards/card-NNN.json`에 새 카드 작성
4. state.json 덱 통계 및 히스토리 업데이트
5. 새 카드 표시 후 덱 추가 확인
6. 다음 행동 제안: "이 새 인사이트로 조합해볼까요?" → Step 2

## 카드 조회 (`/entrepreneur-workflow cards`)

1. `.venture/cards/`에서 전체 카드 읽기
2. 생성일 기준 정렬하여 테이블로 표시:

   ```
   ## 카드 덱 (N장)

   | ID | 유형 | 카테고리 | 제목 | 태그 |
   |----|------|----------|------|------|
   | card-001 | product | steal | 샤오미 미 밴드 | wearable, pricing |
   | card-002 | trend | combine | ... | ... |
   ```

3. AskUserQuestion으로 다음 행동 질문:
   - "카드 상세 보기" → 선택한 ID의 전체 카드 JSON 표시
   - "카드 조합하기" → Step 2로
   - "더 수집하기" → Step 1으로
   - "끝" → 종료

## 사용 시기

- 새로운 사업 또는 제품 아이디어 브레인스토밍
- 경쟁사 벤치마킹 및 전이 가능한 원리 추출
- 사업 아이디어의 실용성과 실행 가능성 평가
- 스타트업 아이디어의 1주차 실행 계획 작성
- 카드 조합 연습을 통한 기업가적 사고 훈련

## 사용하지 말 것

- 상세한 재무 모델링이나 전망
- 법률 또는 규제 준수 분석
- 기술 아키텍처나 구현 계획 (대신 gatekeeper/dev-workflow 사용)
- 기존 사업 최적화 (이것은 새로운 아이디어용)
