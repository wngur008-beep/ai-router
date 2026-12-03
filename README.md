# ai-router (한국어 포크)

Claude Code에서 프롬프트마다 모델과 Effort를 자동으로 골라 주는 도구입니다.

[DoctorPok42/ai-router](https://github.com/DoctorPok42/ai-router)를 포크해서 한국어 사용과 사용량 절약에 맞게 고쳤습니다. 원본과 같은 MIT 라이선스를 따릅니다.

메시지를 보낼 때마다 Claude Haiku(Effort `low`)가 요청을 분류해서 모델과 Effort 조합을 고릅니다(`haiku | sonnet | opus` × `low | medium | high | xhigh | max`). 실제 답변은 그 조합으로 만들어집니다. `/model`과 `/effort`를 직접 바꾸지 않아도 간단한 작업은 가벼운 모델로, 어려운 작업은 강한 모델로 처리됩니다.

## 원본과 달라진 점

- **한국어 후속 메시지 인식**: `ㅇㅋ`, `ㄱㄱ`, `응`, `네`, `좋아요`, `고마워`, `계속해줘`, `진행해 줘`, `그렇게 해줘` 같은 짧은 답은 Haiku를 부르지 않고 이전 결정을 그대로 씁니다. 뒤에 다른 요청이 붙으면(`응 근데 테스트도 추가해줘`) 평소처럼 다시 판단합니다.
- **한국어 안내**: 상태줄, `/auto-route` 명령 결과, 플러그인 설정 화면이 한국어로 나옵니다.
- **사용량 절약형 기본값**:
  - Effort 상한 기본값을 `max`에서 `xhigh`로 낮췄습니다.
  - 두 단계 사이에서 애매하면 낮은 쪽을 고릅니다. 단, 여러 파일에 걸친 작업, 원인이 불분명한 버그, 틀리면 손해가 큰 작업은 높은 쪽을 고릅니다.
  - `max`는 가장 신중한 작업을 직접 요청했거나 문제가 유난히 어려울 때만 씁니다.

## 구성

| | 폴더 | 용도 |
|---|---|---|
| `auto-route` Claude Code 플러그인 (권장) | `plugin/` | Claude Code가 실행되는 곳이면 어디서나 동작: 터미널, VS Code, 데스크톱 앱, `claude -p` |
| 단독 실행 `ai` CLI | `src/` | Agent SDK로 만든 작은 명령줄 클라이언트 (한국어화하지 않음, 안내 문구는 영어) |

## 준비물

- Claude Code 설치 및 로그인 (`claude --version`으로 확인)
- Node.js (단독 실행 CLI를 쓸 때만 필요)

## Claude Code 플러그인 (권장)

### 설치

`auto-route`는 일반 Claude Code 플러그인처럼 설치합니다. `plugin/` 폴더가 로컬 마켓플레이스 역할을 합니다(매니페스트는 `plugin/.claude-plugin/marketplace.json`, 마켓플레이스 이름은 `ai-router-ko`).

```sh
git clone https://github.com/wngur008-beep/ai-router.git
cd ai-router
claude plugin marketplace add "$(pwd)/plugin"
claude plugin install auto-route@ai-router-ko
```

Windows PowerShell에서는 `"$(pwd)/plugin"` 대신 `"$PWD\plugin"`을 쓰세요.

명령 하나로 설치할 수도 있습니다.

```sh
claude plugin install auto-route --marketplace "$(pwd)/plugin"
```

원본 플러그인을 이미 설치했다면 먼저 `claude plugin uninstall auto-route`로 지우세요.

**설치 범위**

- 기본값은 사용자의 모든 세션에 설치하는 `--scope user`입니다.
- 특정 프로젝트에만 쓰려면 `--scope project`(프로젝트 저장소를 통해 공유) 또는 `--scope local`(그 프로젝트에서 나만 사용)을 붙이세요.
- 설치 상태는 `claude plugin list`로 확인합니다.

**업데이트와 삭제**

- 플러그인은 이 폴더에서 바로 읽힙니다. 코드를 고친 뒤에는 세션에서 `/reload-plugins`만 실행하면 됩니다.
- 이 포크의 새 버전을 받으려면 폴더에서 `git pull`을 실행한 뒤 `/reload-plugins`를 실행하세요.
- 삭제는 `claude plugin uninstall auto-route`로 합니다.

### 사용법

- 상태줄에 현재 결정이 표시됩니다: `auto: opus/xhigh - <이유>`
- 켜고 끄기:
  - `/auto-route off`: 자동 선택을 끄고 `/model`과 `/effort`로 직접 조절합니다.
  - `/auto-route on`: 다시 켭니다.
  - `/auto-route`: 켜짐과 꺼짐을 번갈아 바꿉니다.
- `/auto-route status`: 켜짐 여부, 현재 결정, 최소·최대 범위, 프롬프트 기록 여부를 보여 줍니다.
- 고정하기:
  - `/auto-route pin <모델> <effort>`(예: `pin opus high`): 세션이 끝날 때까지 그 조합을 쓰고 라우터를 부르지 않습니다. 최소·최대 범위는 그대로 적용됩니다.
  - `/auto-route unpin`: 다시 자동 선택을 시작합니다. `off`를 해도 고정이 풀립니다.
- 기록 보기:
  - `/auto-route log`: 기록된 결정을 요약합니다(모델/Effort별 횟수, 최근 5개).
  - `/auto-route log clear`: 기록을 지웁니다.
- **짧은 후속 메시지**는 라우터를 부르지 않고 이전 결정을 유지해서 지연 시간과 비용을 줄입니다.
  - 메시지 전체가 아래 말들로만 이루어졌을 때만 해당합니다. 하나만 써도 되고 여러 개를 이어 써도 됩니다(예: `ㅇㅋ 고마워~`, `ok merci`).
  - 한국어: `ㅇㅋ`, `ㅇㅇ`, `ㄱ`/`ㄱㄱ`, `고고`, `응`, `웅`, `어`, `네`, `넹`, `넵`, `예`, `옙`, `오케이`, `오키`, `좋아(요)`, `좋네(요)`, `좋습니다`, `굿`, `완벽(해요)`, `확인(했어요)`, `고마워(요)`, `감사(합니다)`, `땡큐`, `그래(요)`, `다음`, `계속(해/해줘/하자)`, `진행(해/해줘/하자)`, `그렇게 해(줘)`
  - 영어·프랑스어: `ok`, `okay`, `go`, `go on`, `go ahead`, `next`, `yes`, `y`, `thanks`, `thank you`, `thx`, `lgtm`, `looks good`, `sounds good`, `perfect`, `great`, `oui`, `merci`, `vas-y`, `d'accord`, `parfait`, `super`, `top`, `nickel`, `allez`, `continue`, `suite`
- 모델을 바꾸면 프롬프트 캐시가 깨지기 때문에, 모델은 두 번 연속으로 더 낮은 판정이 나와야 내려갑니다. 올라갈 때는 바로 바뀌고, Effort는 항상 라우터의 판정을 따릅니다.
- 라우터는 프롬프트마다 작업 규모에 대한 힌트도 함께 받습니다: 글자 수, 언급된 파일 수(`@경로` 또는 `폴더/파일.확장자`), 첨부 파일(이미지, 문서).

### 플러그인 설정

설정에서 라우터가 고를 수 있는 범위를 정할 수 있습니다.

| 항목 | 기본값 | 설명 |
|---|---|---|
| 최소 모델 | `haiku` | 라우터가 고를 수 있는 가장 낮은 모델 |
| 최대 모델 | `opus` | 라우터가 고를 수 있는 가장 높은 모델 |
| 최소 Effort | `low` | 라우터가 고를 수 있는 가장 낮은 Effort |
| 최대 Effort | `xhigh` | 라우터가 고를 수 있는 가장 높은 Effort (원본은 `max`) |
| 프롬프트 기록 | 켜짐 | 결정 기록에 프롬프트 내용도 남길지 여부. 끄면 모델과 Effort만 기록 |

최소와 최대가 서로 충돌하면 최대 쪽이 우선합니다.

### 프로젝트별 규칙

프로젝트 루트(작업 폴더)의 `.claude/auto-route.md`에 나만의 규칙을 적을 수 있습니다.

- 이 규칙은 기본 규칙 뒤에 덧붙여지고, 기본 규칙보다 우선합니다.
- 프롬프트를 판단할 때마다 다시 읽습니다(앞 4000자까지).
- 파일이 없으면 아무 영향이 없습니다. CLI도 작업 폴더에서 같은 파일을 읽습니다.

예시:

```md
- `billing/` 아래 작업은 opus, Effort는 최소 high.
- 문서와 변경 기록 수정은 haiku.
```

### 동작 방식

플러그인은 Claude Code의 이벤트 네 가지에 연결됩니다(`plugin/hooks/register.ts`).

1. `prompt.submit`: 프롬프트를 Haiku에 보냅니다. 최근 대화 3개도 잘라서 함께 보냅니다.
   - Haiku는 JSON `{model, effort, reason}`으로 답합니다. 형식이 잘못됐거나 모르는 모델이면 무시합니다.
   - 결정마다 플러그인 전용 저장소에 기록합니다. 이 저장소는 내 컴퓨터에만 있고 최근 500개를 보관하며, `logPrompts`가 켜져 있으면 프롬프트도 500자까지 남깁니다.
   - 라우터가 8초 안에 답하지 않으면 이전 결정이나 세션 모델로 진행합니다. 라우터가 실패해도 프롬프트는 막히지 않습니다.
2. `turn.step`: 메인 대화의 모델과 Effort를 고른 조합으로 바꿉니다. 서브에이전트는 자기 설정을 그대로 씁니다.
3. `command.run`: `/auto-route` 명령을 처리합니다.
4. `session.start`: `/auto-route` 명령을 등록합니다.

어떤 작업에 어떤 모델을 쓸지에 대한 라우팅 규칙은 `plugin/hooks/rules.ts`에 있습니다. 동작을 조정하려면 이 파일만 고치면 됩니다. 플러그인과 CLI가 모두 이 파일을 가져다 씁니다.

모델 ID는 같은 파일의 `MODELS` 상수에 있습니다. 새 모델이 나오면 여기를 고치세요.

### 테스트와 검증

```sh
npm test                      # claude plugin test plugin 과 같음
claude plugin validate plugin # 문법과 매니페스트만 검사, 훅의 타입은 검사하지 않음
```

## 단독 실행 CLI

```sh
npm install
npm link        # 어디서든 `ai` 명령을 쓸 수 있게 함
cd my-project && ai
```

`npm link` 없이 쓰려면 이 폴더에서 `npm start`를 실행하세요.

- 종료: 입력 대기 중에 `/exit` 또는 Ctrl+C. 답변 중에 Ctrl+C를 누르면 답변만 멈춥니다.
- 도구 사용 허락: `y`는 허락, `a`는 이 세션 동안 항상 허락, 그 밖의 입력은 거절입니다.
- 모든 결정이 `logs/routing.jsonl`에 기록됩니다(입력, 모델, Effort, 이유, 비용).
  - 이 폴더는 git에서 제외됩니다. 내 프롬프트가 들어 있으니 공유하지 마세요.
- 매 턴마다 답변 비용 옆에 라우터 비용이 표시됩니다.

CLI는 플러그인과 같은 라우팅 규칙(`plugin/hooks/rules.ts`)을 씁니다. `src/router.ts`는 출력 형식만 추가합니다.

## 폴더 구조

```plaintext
ai-router/
├── plugin/                    Claude Code 플러그인
│   ├── .claude-plugin/        매니페스트 (plugin.json, marketplace.json)
│   ├── hooks/                 hooks.json, register.ts (동작 코드), rules.ts (라우팅 규칙, 공용)
│   └── tests/                 플러그인 테스트
├── src/
│   ├── cli.ts                 CLI 대화 루프
│   └── router.ts              Haiku 호출 (규칙은 plugin/hooks/rules.ts에서 가져옴)
├── bin/ai                     `ai` 명령의 시작점
└── logs/                      CLI 결정 기록 (git에서 제외)
```

## 개발

```sh
npm run typecheck   # src/만 검사: plugin/hooks/register.ts와 테스트는 타입 검사하지 않음
npm test            # 플러그인 테스트
```

## 원본

- 원본 저장소: [DoctorPok42/ai-router](https://github.com/DoctorPok42/ai-router)
- 라이선스: MIT (`LICENSE` 파일에 원작자 표기 유지)
