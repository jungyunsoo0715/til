Part 2에 나오는 도구와 기능이 지금 어떤 상태인지 공식 문서 위주로 하나씩 확인해 볼게요.

기획, 리뷰 기준, 보안 같은 개념은 지금도 유효해요. 반대로 **직접 만드는 자동화(01_07, 02_04, 02_07, 04_02)는 대부분 Claude Code 기본 기능으로 대체됐어요.**

영상은 볼 수 없어서 제목과 소개 페이지를 지금 공식 문서와 대조했어요. 이 강의는 5~7월에 촬영됐고, 그 뒤에 바뀐 버전은 반영하지 않는다고 해요.

**그대로 유효**

- **01_01, 01_02, 01_04, 01_10**: MVP 정의, Git, CLAUDE.md·PRD·ADR, 회고
- **01_08** 크로스 리뷰: OpenAI 공식 플러그인을 설치하면 Claude Code 안에서 `/codex:review`로 바로 돼요.
- **02_02, 02_06**: 리뷰 기준 정하기, pre-commit과 GitHub Actions
- **03_01, 03_02, 03_04, 03_06**: OWASP는 2025년판이 올해 1월 확정됐으니 그 기준인지만 확인하세요.
- **03_03**: Supabase를 쓸 때만 해당돼요.
- **04_01, 04_03~04_05**: 실제 사용자가 있는 서비스용이라 급하지 않아요.

**원리는 맞는데 방법이 바뀜**

- **01_03** Codex 소개: 앱이 7월에 ChatGPT 데스크톱 앱으로 합쳐졌고, GPT-5.5는 10월에 빠졌어요. 화면과 모델 이름이 다를 거예요.
- **01_05** Grill-me: 레포에서는 `/grill-with-docs`가 나아요. 같은 인터뷰를 하면서 결과를 파일로 남겨요.
- **01_06** Claude Design: 9월부터 Claude 대화나 Claude Code 안에서도 쓸 수 있어요.
- **01_09** 인증·결제: Supabase의 `anon`·`service_role` 키는 2026년 말 삭제 예정(날짜 미정)이라 publishable·secret 키로 해야 해요.
- **02_05** Security guidance: PR이 아니라 Claude가 코드를 쓰는 세션 안에서 검사해요. 브랜치 단위 검사는 `/security-review`예요.
- **03_05** 하네스 Eval: Eval만 다루는 Part 6이 추가될 예정이니 그걸 보는 게 나아요.

**이제 직접 만들 필요 없음**

- **01_07** execute.py 루프: 조건을 채울 때까지 계속 일하는 `/goal`이 있어요. Anthropic도 새 모델에서는 작업을 쪼개는 단계를 빼고 계획과 마지막 검사만 남겼어요.
- **02_01, 02_03, 02_04, 02_08** PR 리뷰 에이전트: 모든 요금제에서 되는 `/code-review`를 쓰고, 프로젝트 규칙은 `REVIEW.md`에 적으면 돼요.
- **02_07** 자동 승인·머지: 자동 승인은 Team·Enterprise용 기능으로 나왔어요. 돈을 다루는 코드는 직접 머지하는 게 맞아요.
- **04_02** 빌드 실패 자동 수정: `/ship`이 PR을 열고 실패한 체크까지 처리해요. 머지는 직접 해요.

x-commerce 기준으로는 **01_04, 01_05, 02_02, 02_06, 03_01, 03_02만 보면 충분해요(합쳐서 약 2시간).** PRD를 쓰는 지금은 앞의 두 개부터 보세요. 01_09(1시간 39분)는 건너뛰어도 돼요. Polar는 디지털 상품 전용이라 실물 상품을 파는 x-commerce에는 못 써요.

Lighthouse, PostHog, Alert as Code는 최근에 바뀐 게 있는지 따로 확인하지 않았어요.

출처: [/code-review](https://code.claude.com/docs/en/code-review-local), [/ship](https://code.claude.com/docs/en/ship-command), [Claude Ship](https://code.claude.com/docs/en/claude-ship), [Security guidance](https://code.claude.com/docs/en/security-guidance)