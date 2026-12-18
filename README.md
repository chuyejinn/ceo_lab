# CEO LAB V1 - 회사 예산·업무 관리 Agent

자연어로 요청하면 회사 예산을 조회하고, 예상 잔액을 계산하고, 업무를 등록해 주는 LangGraph 기반 Tool Agent입니다.

## 주요 기능

| 도구 | 하는 일 | 데이터 변경 |
|---|---|---|
| `get_company_budget` | 회사 이름과 가용 예산 조회 | 없음 |
| `calculate_budget` | 예상 비용을 뺀 잔액과 집행 가능 여부 계산 | 없음 |
| `create_task` | 새 업무를 `TODO` 상태로 등록 | 업무 1건 추가 |

없는 회사는 `NOT_FOUND`, 잘못된 금액·제목·우선순위는 `INVALID_INPUT`을 반환하고 데이터를 바꾸지 않습니다.

## 사용 예시

```text
요청> COMP-001 예산 알려줘
회사의 이름은 "가상 교육 스타트업"이며, 가용 예산은 3,000,000원입니다.

요청> COMP-001에서 3500000원 쓰면 얼마 남아?
COMP-001에서 3,500,000원을 쓰면 남는 예산은 -500,000원입니다. 즉, 예산이 부족하여 집행이 불가능합니다.

요청> COMP-001에 시장조사 업무를 HIGH로 등록해줘
시장조사 업무가 COMP-001에 HIGH 우선순위로 등록되었습니다. (업무 ID: TASK-002)
```

## 동작 구조

```text
START → model → (도구 요청 있음) → tools → model
              → (도구 요청 없음) → END
```

1. `model`: 요청을 읽고 어떤 도구를 쓸지 판단합니다.
2. `tools`: 모델이 요청한 도구를 실행합니다.
3. 실행 결과를 받은 `model`이 최종 답변을 작성합니다.

## 실행 방법

Python 3.14, Windows PowerShell 기준입니다.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

`.env`의 `OPENAI_API_KEY=` 뒤에 OpenAI API 키를 입력한 뒤 실행합니다.

```powershell
python storage.py   # 초기 데이터로 복원
python main.py      # Agent 실행 (빈 줄을 입력하면 종료)
```

## 파일 구성

| 파일 | 내용 |
|---|---|
| `tools.py` | 도구 함수 3개 (직접 구현) |
| `agent.py` | LangGraph 그래프 (직접 구현) |
| `main.py`, `storage.py` | 실행 화면, 데이터 저장 (수업 제공) |
| `data/initial.json` | 초기 데이터 (수업 제공) |
| `EVALUATION.md` | 평가 사례와 도구 명세 (수업 제공) |

## 테스트 결과

평가 사례 8건(정상 5건, 오류 3건)을 함수 호출과 자연어 요청으로 확인했고 모두 통과했습니다.

## 사용 기술

Python, LangGraph, LangChain, OpenAI `gpt-4o-mini`
