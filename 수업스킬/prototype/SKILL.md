---
name: prototype
description: AI 중급반 3단계 화면·흐름·디자인. 제품 설명서를 바탕으로 학생이 직접 눌러볼 클릭 시안 HTML 하나를 만들고 같은 파일을 계속 고친다. (원본 Matt Pocock skills, MIT, 수업용으로 수정)
disable-model-invocation: true
---
# 수업용 규칙 (AI 중급반 · 이 규칙이 원본보다 우선)
- 이 파일은 AI 중급반 수업용으로 고친 사본이다. 아래 "수업용 규칙"이 원본 지침보다 우선한다. 충돌하면 수업용 규칙을 따른다.
- 순서 안내는 진행 스킬(/class-guide)이 한다. 이 스킬이 끝나면 다음 단계로 스스로 넘어가지 말고, 결과 파일 경로를 알려주고 학생 확인을 기다린다.
- 한 번에 한 가지 결정만 묻고 기다린다. AI의 제안과 학생의 결정을 구분해 적는다. 한국어로 짧게 쓴다.
- 결과는 프로젝트의 `수업결과/` 폴더에 저장한다. 원본 지침에 나오는 다른 저장 위치(spec/, tasks/ 등)는 쓰지 않는다.
- 실행하지 않은 검사·확인은 통과로 쓰지 않고 "미확인"으로 남긴다.
- 시안은 수업결과/클릭시안.html 하나만 만든다. 원본 UI.md의 "여러 개의 서로 다른 변형"은 만들지 않는다. 같은 파일을 배치 → 이동 순서 → 글자·색·간격 순서로 발전시킨다.
- 더블클릭으로 바로 열리는 단일 HTML 파일로 만든다(원본 LOGIC.md 방식). 별도 서버·패키지 설치·라우트 추가를 요구하지 않는다.
- 저장은 하지 않는다(원본 규칙 3 유지). 화면에 "가짜 데이터 · 실제 저장 아님"을 표시한다.
- 입력 전·처리 중·성공·빈 결과·실패 후 다시 시도 상태를 해당하는 범위에서 보여준다.
- 원본 규칙 6(버리는 브랜치에 커밋, 이슈에 연결)은 이 단계에서 하지 않는다. 시안은 수업결과/ 폴더에 그대로 둔다.
- 참고 화면은 베끼지 않는다. 학생이 고른 행동(입력·결과·복귀)에 맞는 부분만 빌린다.

출처: https://github.com/mattpocock/skills/blob/6f7f7831a625f040a8e06a0e7954826b87ce775a/skills/engineering/prototype/SKILL.md
수정 내용: 이 "수업용 규칙" 절과 맨 위 설명(frontmatter)을 추가·변경했다. 아래 원본 지침 본문은 바꾸지 않았다.

---

# 원본 지침

# Prototype

A prototype is **throwaway code that answers a question**. The question decides the shape.

## Pick a branch

Identify which question is being answered, using the user's prompt, the surrounding code, or by asking if the user is around:

- **"Does this logic / state model feel right?"** → [LOGIC.md](LOGIC.md). Build a single shareable HTML file (free-play buttons plus tabbed guided walkthroughs) that pushes the state machine through cases that are hard to reason about on paper, and that a non-developer can drive.
- **"What should this look like?"** → [UI.md](UI.md). Generate several radically different UI variations on a single route, switchable via a URL search param and a floating bottom bar.

The two branches produce very different artifacts, so getting this wrong wastes the whole prototype. If the question is genuinely ambiguous and the user isn't reachable, default to whichever branch better matches the surrounding code (a backend module → logic; a page or component → UI) and state the assumption at the top of the prototype.

## Rules that apply to both

1. **Throwaway from day one, and clearly marked as such.** Locate the prototype code close to where it will actually be used (next to the module or page it's prototyping for) so context is obvious, but name it so a casual reader can see it's a prototype, not production. For throwaway UI routes, obey whatever routing convention the project already uses; don't invent a new top-level structure.
2. **Trivial to run.** A UI prototype starts from one command in the project's task runner: `pnpm <name>`, `python <path>`, `bun <path>`, etc. A logic demo is a single HTML file the user double-clicks. Either way, no thinking required to start it.
3. **No persistence by default.** State lives in memory. Persistence is the thing the prototype is _checking_, not something it should depend on. If the question explicitly involves a database, hit a scratch DB or a local file with a clear "PROTOTYPE, wipe me" name.
4. **Skip the polish.** No tests, no error handling beyond what makes the prototype _runnable_, no abstractions. The point is to learn something fast.
5. **Surface the state.** After every action (logic) or on every variant switch (UI), print or render the full relevant state so the user can see what changed.
6. **Capture it when done.** Fold any validated decision into the real code, then capture the prototype itself as a **primary source**: commit it to a throwaway branch, out of main, and leave a context pointer to that branch on the implementation issue. Capture the answer too (the verdict and the question it settled) in the issue or a commit. The main branch keeps only the validated decision.
