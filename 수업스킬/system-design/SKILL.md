---
name: system-design
description: AI 중급반 4단계 기술 설계. 저장 버튼을 누른 뒤 정보가 어디로 가고 어디에 남는지 작은 개인 앱 범위로 설계한다. (원본 Anthropic knowledge-work-plugins, Apache-2.0, 수업용으로 수정)
disable-model-invocation: true
---
# 수업용 규칙 (AI 중급반 · 이 규칙이 원본보다 우선)
- 이 파일은 AI 중급반 수업용으로 고친 사본이다. 아래 "수업용 규칙"이 원본 지침보다 우선한다. 충돌하면 수업용 규칙을 따른다.
- 순서 안내는 진행 스킬(/class-guide)이 한다. 이 스킬이 끝나면 다음 단계로 스스로 넘어가지 말고, 결과 파일 경로를 알려주고 학생 확인을 기다린다.
- 한 번에 한 가지 결정만 묻고 기다린다. AI의 제안과 학생의 결정을 구분해 적는다. 한국어로 짧게 쓴다.
- 결과는 프로젝트의 `수업결과/` 폴더에 저장한다. 원본 지침에 나오는 다른 저장 위치(spec/, tasks/ 등)는 쓰지 않는다.
- 실행하지 않은 검사·확인은 통과로 쓰지 않고 "미확인"으로 남긴다.
- 범위는 작은 개인 앱이다. 원본 4. Scale and Reliability(부하 추정, 확장, 이중화)와 캐시·큐 설계는 학생이 요청하지 않으면 다루지 않는다.
- 입력: 수업결과/제품설명서.md, 수업결과/클릭시안.html. 저장: 수업결과/설계와계획.md의 "설계" 부분.
- 쉬운 말과 그림으로 설명한다: 필요한 입력 → 처리 규칙 → 어디에 무엇을 남길지 → 보이는 결과. 화면·서버·저장소·외부 AI의 역할을 구분한다.
- 사용 상황(지금 한 번 / 같은 기기 내일 / 다른 기기)에 맞는 대안만 비교하고, 학생이 상황과 이유를 고르게 한다. 비용·권한(누가 볼 수 있나)·실패 처리를 함께 적는다.
- 개발할 때 읽는 네 문서와 완성된 앱 안의 AI가 읽을 정보를 구분한다.
- PRD와 기존 HTML에서 학생이 합의한 화면 동작을 하나도 빠뜨리지 않는다. 각각의 실제 화면·버튼과 연결될 입력·처리·저장·결과를 설계에 적는다. 작동하는 앱에서 확인할 기준과 미정인 항목을 구분한다.
- 이 단계에서 서버 설정·가입·결제·배포·구현은 하지 않는다. 정하지 않은 것은 미정.

출처: https://github.com/anthropics/knowledge-work-plugins/blob/5e504ae11498f2b8daa30d86b7dab97b2ecd8092/engineering/skills/system-design/SKILL.md
수정 내용: 이 "수업용 규칙" 절과 맨 위 설명(frontmatter)을 추가·변경했다. 아래 원본 지침 본문은 바꾸지 않았다.

---

# 원본 지침

# System Design

Help design systems and evaluate architectural decisions.

## Framework

### 1. Requirements Gathering
- Functional requirements (what it does)
- Non-functional requirements (scale, latency, availability, cost)
- Constraints (team size, timeline, existing tech stack)

### 2. High-Level Design
- Component diagram
- Data flow
- API contracts
- Storage choices

### 3. Deep Dive
- Data model design
- API endpoint design (REST, GraphQL, gRPC)
- Caching strategy
- Queue/event design
- Error handling and retry logic

### 4. Scale and Reliability
- Load estimation
- Horizontal vs. vertical scaling
- Failover and redundancy
- Monitoring and alerting

### 5. Trade-off Analysis
- Every decision has trade-offs. Make them explicit.
- Consider: complexity, cost, team familiarity, time to market, maintainability

## Output

Produce clear, structured design documents with diagrams (ASCII or described), explicit assumptions, and trade-off analysis. Always identify what you'd revisit as the system grows.
