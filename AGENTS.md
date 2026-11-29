# Family Flow — AI 작업 규칙

우리 집 가정 운영 비서. Haze(개인 생산성/운동)가 아니다. 입력량을 늘리지 않고 가족을 챙기는 판단·조작 부담을 줄인다. `docs/PRODUCT_DIRECTION.md`, 결정: `docs/DECISIONS.md`.

이 저장소만 작업한다. **Haze Flow 코드·문서·DB·설정·배포를 읽거나 수정하지 말 것.**

시작 전 `docs/PROJECT_GUIDE.md`의 **현재 시작점**과 `docs/DECISIONS.md`를 읽는다. 상세는 필요할 때만. 현황은 `docs/PROJECT_STATUS.md`와 최신 사용자 요청이 우선이다.

## 명령·폴더

`npm run dev` → `http://127.0.0.1:5174/` (포트 **5174**, Haze는 5173). 코드 변경 시 `npm test` · `npm run build` · `git diff --check`. 미리보기: `npm run preview` → `:4174`. GitHub push·Pages·운영 계정 변경은 **사용자 승인 후**만. remote가 없거나 push 금지면 로컬 커밋까지.

`src/app.js` 앱, `src/domain/`, `src/cloud/`, `src/ai/`, `src/lib/`. `docs/`, `tests/`, `supabase/`, `scripts/`, `public/`.

## 범위

“이어서”/막연한 위임 = 가이드 시작점의 **가장 작은 검증 가능 묶음**만. 새 기능 발명·전면 UI 교체·실계정 조작은 자동 승인이 아니다. 문서에 있는 결정은 재질문하지 말 것. 데이터 삭제, 비용, 권한 확대, 큰 UX 변경만 사용자 결정을 받는다. 설계만/코드 금지면 구현하지 말 것. 승인 전 UI·도메인·DB·배포를 바꾸지 말 것.

## 데이터·비밀

장보기·재고·식단·가구·동기화 데이터를 기능 추가보다 우선 보존한다. 비밀키·토큰·비밀번호·개인 기록을 문서·커밋·채팅에 남기지 말 것. `.env.local`과 Edge Secrets만 사용한다.

규칙/AI는 도메인을 직접 쓰지 말 것. **ActionProposal → 미리보기 → 승인 → 적용**만 (`docs/ACTION_PROPOSAL.md`). 파괴적 점검은 `?sandbox&device=작업이름`에서만. 실제 공용 계정·운영 클라우드를 시험·삭제하지 말 것. 오프라인 cloud-primary는 읽기 전용 (`docs/S5B_SYNC.md`).

## 검증·인계

사용자는 UX만 판단한다. 기술 QA를 넘기지 말 것. 미검증은 완료가 아니다. 가이드에 구현됨/검증됨/미검증을 구분한다.

GUI computerUse는 기본 금지. 스크립트·테스트·sandbox로 충분하면 직접 처리한다. 사용자가 GUI 증적을 명시했거나 자동화로 재현 불가한 UI 회귀의 **최종 확인 1회**만. 같은 GUI 검증을 Subagent에 반복 위임하지 말 것. 읽기 전용 탐색은 Subagent 가능.

종료·인계 시 `docs/PROJECT_GUIDE.md`의 시작점과 대기열을 갱신한다. 주제 상세는 `docs/`, 실행 안내는 `README.md`. 복제하지 말 것.
