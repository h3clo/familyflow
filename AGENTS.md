# Family Flow — AI 작업 규칙

개발은 **진행 중**이다. v0.1 일시 중단은 해제되었다.

우리 집 가정 운영 도우미. Haze(개인 생산성/운동)가 아니다. 입력량을 늘리지 않고, 가족을 챙기는 판단·조작 부담을 줄인다. 기준: `docs/PRODUCT_DIRECTION.md`, 결정: `docs/DECISIONS.md`, UX: `docs/DESIGN_SYSTEM.md`.

이 저장소(`h3clo/familyflow`)만 작업한다. **Haze Flow 코드·문서·DB·설정·배포를 읽거나 수정하지 않는다.** 별도 앱·별도 Supabase·포트 **5174** (`npm run dev`, Haze는 5173). 공통 DB·계정 통합은 지금 하지 않는다. 장기 검토만 [ARCHITECTURE.md](docs/ARCHITECTURE.md) §8 · [DECISIONS.md](docs/DECISIONS.md) §1.

시작 시 `docs/PROJECT_GUIDE.md`의 **현재 시작점**과 `docs/DECISIONS.md`를 읽는다. 구조 복원은 `docs/ARCHITECTURE.md`. 상세 문서는 필요할 때만. 현황은 `docs/PROJECT_STATUS.md`.

## 명령·승인

코드 변경 시 `npm test` · `npm run build` · `git diff --check`. 미리보기 `npm run preview`는 `:4174`. GitHub push·Pages 설정·운영 계정 변경은 **사용자 승인 후**만.

“이어서”는 시작점의 **가장 작은 검증 가능 묶음**만. 새 기능 발명·전면 UI 교체·실계정 조작은 자동 승인이 아니다. 문서에 있는 결정은 재질문하지 않는다. 데이터 삭제·비용·권한 확대·큰 UX 변경만 사용자 결정을 받는다. 설계만/코드 금지/문서만이면 구현하지 않는다.

## 데이터·비밀

장보기·재고·식단·가구·동기화 데이터를 기능보다 우선 보존한다. 비밀키·토큰·비밀번호·개인 기록을 문서·커밋·채팅에 남기지 않는다. `.env.local`과 Edge Secrets만.

규칙/AI는 도메인을 직접 쓰지 않는다. **ActionProposal → 미리보기 → 승인 → 적용**만 (`docs/ACTION_PROPOSAL.md`). **승인 ≠ 사실 확인.** 확인되지 않은 값을 `enough`/`quantity:1`처럼 추정해 저장하지 않는다. 추정은 제안에만 두고, 저장 payload에는 확인된 값만 넣는다. 파괴적 점검은 `?sandbox&device=작업이름`에서만. 운영 클라우드를 시험·삭제하지 않는다. 오프라인 cloud-primary는 읽기 전용 (`docs/S5B_SYNC.md`).

## 검증·도구

사용자는 UX만 판단한다. 기술 QA를 넘기지 않는다. 미검증은 완료가 아니다. 가이드에 구현됨/검증됨/미검증을 구분한다. 테스트는 정상 경로와 **금지 동작**(추정 저장, 승인 전 mutate, 취소 후 변경)을 함께 본다. 통과 개수를 고정 규칙으로 문서에 박지 않는다. 문서만 바꾼 변경은 앱 코드 diff가 없는지 확인한다.

GUI computerUse는 기본으로 쓰지 않는다. 스크립트·테스트·sandbox로 충분하면 직접 처리한다. 사용자가 GUI 증적을 명시했거나, 자동화로 재현 불가한 UI 회귀의 **최종 확인 1회**만. 같은 GUI 검증을 Subagent에 반복 위임하지 않는다. 읽기 전용 탐색은 Subagent를 쓸 수 있다.

## 문서

`AGENTS.md` 규칙, `docs/PROJECT_GUIDE.md` 지금 상태, `docs/DECISIONS.md` 확정 결정, `docs/ARCHITECTURE.md` 구조, `docs/DESIGN_SYSTEM.md` UX, `docs/PROJECT_STATUS.md` 인계, `README.md` 실행. 주제 상세는 `docs/`에 두고 복제하지 않는다. 종료·인계 시 가이드의 시작점과 대기열을 갱신한다.

## 중앙 설계

원본: https://github.com/h3clo/haze-and-co (비공개). 이 저장소 가이드와 Git을 먼저 읽는다. 읽기 권한이 있을 때만 중앙 `AGENTS.md`, `docs/ROADMAP.md`, `docs/RELEASES.md`, `docs/modules/FAMILY_FLOW.md`를 필요한 만큼 본다. 접근 실패를 읽은 것처럼 쓰지 않는다. 중앙은 비전·경계·우선순위, 이 저장소는 구현·검증·배포·다음 작업의 기준이다. 충돌하면 코드와 최신 사용자 승인을 확인하고 차이를 보고한다. 로드맵 후보는 승인이나 완료 증거가 아니다. 최신 사용자 지시가 이전 자동 실행 규칙보다 우선한다. 비공개 원문·개인 데이터를 이 저장소로 복사하지 않는다. 앱 지침을 중앙 문서로 바꾸지 않는다.
