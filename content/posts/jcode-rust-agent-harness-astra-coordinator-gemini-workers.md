---
title: "jcode 실험기 — Rust 코딩 에이전트에 GPT-6.3 조정자와 Gemini 작업자를 붙여 봤다"
date: 2026-12-14T14:10:59+09:00
draft: false
tags: ["jcode", "ai-agent", "rust", "multi-agent", "coding-agent"]
description: "Rust로 만든 코딩 에이전트 하네스 jcode를 격리 설치해 RAM을 실측하고, GPT-6.3 Astra 조정자와 Gemini 4 Neon 작업자 스웜으로 실제 PR을 재연해 본 기록. swarm_model 설정이 무시되던 원인과 ACP 권한 거부 해결까지."
---

GitHub 트렌딩에 jcode라는 저장소가 계속 보였다. 별이 2만 2천 개를 넘었고 YC S26 배지도 달려 있었다. 설명은 "Run dozens of agents in parallel without melting your machine" 한 줄이다. 요즘 에이전트를 여러 개 띄워 일을 나누는 방식을 자주 쓰다 보니 메모리 문제가 실제로 신경 쓰이던 참이었다. Claude Code나 Codex CLI 세션을 대여섯 개 띄우면 노트북 팬이 바로 돈다.

그래서 하루 날 잡고 조사부터 실험까지 해 봤다. 단순히 설치해서 "안녕"만 시켜 보는 게 아니라, 이미 사람이 끝낸 PR 하나를 명세만 주고 다시 만들게 해서 결과를 나란히 비교했다. 중간에 설정이 먹지 않는 문제, 작업자가 파일을 하나도 못 고치는 문제를 만났고, 둘 다 소스를 읽어서 원인을 찾았다.

이 글은 그 과정을 순서대로 정리한 기록이다. 여러 에이전트를 병렬로 돌릴 때 만나는 함정은 [병렬 AI 에이전트 git branch 함정 글](/posts/ai-parallel-agents-git-branch-pitfalls-worktree-pin/)에 따로 정리해 뒀다.

---

## jcode가 뭔가

jcode는 Rust로 작성한 터미널 코딩 에이전트 하네스다. Claude Code, Codex CLI, OpenCode와 같은 자리에 있는 도구다. MIT 라이선스이고 2026년 1월에 시작했다. 내가 받은 버전은 v1.7.0이다.

README가 내세우는 숫자는 두 가지다.

| 도구 | 첫 세션 RAM | 세션 추가당 RAM | 첫 입력까지 |
|---|---|---|---|
| jcode | 71.3 MB | 약 3.3 MB | 19.1 ms |
| OpenCode | 637.1 MB | 약 5.9 MB | 1047.9 ms |
| Claude Code | 272.9 MB | 약 169.3 MB | 3512.8 ms |
| Codex CLI | 398.6 MB | 약 194.1 MB | 905.8 ms |

세션을 하나 더 띄울 때 드는 메모리가 다른 도구보다 수십 배 적다는 주장이다. 구조를 보면 이유가 납득된다. 서버 데몬 하나가 여러 세션을 품고, 클라이언트는 그 서버에 붙는다. 세션마다 런타임을 통째로 새로 띄우지 않는다.

또 하나 눈에 띄는 기능은 **스웜(swarm)** 이다. 같은 저장소에서 에이전트를 여러 개 돌리면 서버가 누가 어떤 파일을 읽고 썼는지 추적한다. 에이전트 A가 B가 읽은 파일을 고치면 B에게 알림이 간다. 에이전트끼리 DM이나 브로드캐스트도 한다. 그리고 에이전트가 `swarm` 도구로 스스로 작업자를 띄울 수 있다. 이때 띄운 쪽은 조정자(coordinator)가 되고, 띄워진 쪽은 작업자(worker)가 된다.

공급자는 40개 가까이 붙는다. OpenAI, DeepSeek, Z.ai, OpenRouter, Ollama, Gemini, Antigravity까지 있다.

---

## 설치부터 조심했다

공식 설치 방법은 `curl -fsSL https://jcode.sh/install | bash` 다. 처음 보는 도구에 이걸 바로 쓰고 싶지는 않았다. 문서를 먼저 읽어 보니 걸리는 게 몇 가지 있었다.

1. **텔레메트리가 기본으로 켜져 있다.** 프롬프트와 코드는 안 보낸다고 하지만 사용 통계는 보낸다. `JCODE_NO_TELEMETRY=1` 이나 `DO_NOT_TRACK=1` 로 끈다.
2. **다른 도구의 인증 파일을 찾아 읽는다.** `~/.codex/auth.json`, `~/.claude/.credentials.json`, macOS 키체인의 Claude Code 항목까지 후보에 있다.
3. **bash 실행과 파일 쓰기를 기본으로 묻지 않는다.** 도구 정책 문서에도 "This is a tool invocation policy, not a filesystem sandbox"라고 적혀 있다.

그래서 릴리스 바이너리를 직접 받아 해시를 대조했다.

```bash
gh release download v1.7.0 -R 1jehuang/jcode \
  -p 'jcode-macos-aarch64.tar.gz' -p SHA256SUMS
grep macos-aarch64.tar.gz SHA256SUMS
shasum -a 256 jcode-macos-aarch64.tar.gz
# 86126a18...74f50b6 두 줄이 일치
codesign -dv jcode-macos-aarch64
# Signature=adhoc
```

바이너리는 168MB이고 정식 서명이 아닌 adhoc 서명이었다. 실행은 홈 폴더를 따로 떼고, 텔레메트리를 끈 채로 했다.

```bash
export HOME=$PWD/jcode-home JCODE_NO_TELEMETRY=1 DO_NOT_TRACK=1
./jcode-macos-aarch64 telemetry status
# Usage telemetry: disabled
# Opt-out source: environment
# Installation telemetry ID: not assigned
```

홈을 따로 뗐는데도 `auth status` 에는 환경변수에 있던 DeepSeek, OpenRouter 키와 PATH에 있던 `agy` 로그인이 "available"로 잡혔다. 설치된 도구와 환경변수를 알아서 훑는다는 뜻이다. 편한 기능이지만 알고 쓰는 게 좋다.

---

## 실측 1: 정말 가벼운가

먼저 DeepSeek 키로 간단한 시험을 했다. 일부러 버그 세 개를 심은 파이썬 저장소를 만들었다. 평균에 `+ 1`을 붙이고, 짝수 길이 중앙값을 틀리게 하고, 빈 리스트 처리를 빼 두었다.

```bash
jcode -p deepseek run "Run the tests with python3 -m pytest -q, fix the bugs \
in calc.py so all tests pass (mean of empty list must raise ValueError), \
then re-run tests and report briefly."
```

4.5초 만에 시험 4개가 모두 통과했다. `/usr/bin/time -l` 로 잰 최대 RSS는 48MB였다. 첫 요청의 업로드 토큰이 약 1만 개였는데, 시스템 프롬프트가 그 정도라는 뜻이다.

다음은 README의 "세션 추가당 3.3MB" 주장이다. 처음에는 `run` 을 5개 동시에 띄웠다. 그런데 각각 44MB 정도가 따로 잡혔다. `run` 은 서버를 거치지 않는 단독 프로세스였다. 서버에 세션을 붙이려면 `serve` 데몬을 띄우고 디버그 소켓으로 세션을 만들어야 했다.

```bash
jcode -p deepseek serve &
jcode debug create_session
# Error: Debug control is disabled. Set JCODE_DEBUG_CONTROL=1, ...
```

`JCODE_DEBUG_CONTROL=1` 을 켜고 다시 쟀다.

| 상태 | 서버 RSS | 세션당 증가 |
|---|---|---|
| 데몬만 | 36.8 MB | — |
| 빈 세션 21개 | 43.6 MB | 약 0.16 MB |
| 세션 10개가 파일 읽고 요약까지 | 66.9 MB | 약 2.2 MB |

대화를 실제로 주고받은 세션 기준으로 2.2MB였다. README 숫자와 같은 수준이다. 이 부분은 과장이 아니었다.

---

## 실측 2: 스웜이 실제로 나눠서 일하는가

같은 저장소에 `mode()` 와 `variance()` 함수를 각각 테스트와 함께 추가하라고 했다. 작업자 두 명에게 나눠 맡기라는 조건을 붙였다.

```bash
jcode debug -S $SESSION -w "swarm_message:In this repo, (1) add a mode(xs) \
function ... (2) add a variance(xs) function ... Split into two parallel \
workers, then run python3 -m pytest -q and report."
```

40초 걸렸다. 두 작업자가 같은 파일 두 개를 동시에 고쳤는데 충돌 없이 합쳐졌다. 조정자는 작업자 보고를 그대로 믿지 않고 직접 시험을 다시 돌려 확인했다. 시험은 14개 모두 통과했다.

여기까지 보고 판단이 섰다. 가볍고, 스웜도 동작한다. 그러면 남은 질문은 "실제 일에서 쓸 만한가"였다.

---

## 조정자를 GPT-6.3으로 바꿀 수 있나

jcode의 설정 타입을 읽어 보니 조정자와 작업자 모델을 따로 줄 수 있었다.

```toml
[agents]
swarm_model = "openai-oauth:gpt-6.1-terra"   # 작업자 기본 모델
swarm_effort = "medium"                      # 작업자 추론 강도(기본 low)
swarm_root_effort = "high"                   # 조정자 추론 강도
```

`swarm_model` 을 비워 두면 작업자는 조정자 모델을 물려받는다. `swarm_model_selection` 과 허용 목록을 켜면 조정자가 작업마다 모델을 고를 수도 있다. 소스의 모델 목록에는 `gpt-6.3-astra` 와 `gpt-6.2-sol` 이 들어 있었다.

비싼 모델은 계획과 검증에만 쓰고, 손이 많이 가는 구현은 싼 모델에 맡기는 구조다. 내가 평소 쓰는 방식과 같다.

### 인증에서 한 번 멈췄다

OpenAI는 기존 Codex CLI 로그인(`~/.codex/auth.json`)을 읽어 쓸 수 있다. 문제는 OAuth 갱신 토큰이다. jcode가 토큰을 갱신하면 갱신 토큰이 회전하고, 원래 Codex CLI에 남은 토큰은 무효가 될 수 있다. 실험하다가 매일 쓰는 도구 로그인이 끊기는 건 피하고 싶었다.

접근 토큰 만료까지 234시간이 남아 있어서, 갱신 토큰을 빈 문자열로 바꾼 사본만 jcode 쪽에 넣었다.

```python
d = json.load(open(os.path.expanduser("~/.codex/auth.json")))
d["tokens"]["refresh_token"] = ""   # 갱신 불가 사본
```

jcode는 이 경로를 쓰려면 명시적인 동의가 필요하다. 환경변수 `JCODE_ALLOW_CODEX_LEGACY_AUTH=1` 로 허용했다. 실험이 끝난 뒤 원래 파일의 `last_refresh` 가 그대로인 것도 확인했다.

---

## 실측 3: 끝난 PR을 명세만 주고 재연시켰다

실험 대상은 진행 중인 Rust 데스크톱 프로젝트에서 골랐다. 방금 다른 에이전트 세션이 끝낸 PR이 하나 있었다. 목록 창에 즐겨찾기를 붙이는 기능이고, 규모는 코드 기준 +546줄 정도였다.

그 PR의 바로 앞 커밋에서 작업 트리를 새로 만들고, jcode에게는 **동작 명세만** 줬다. 구현 diff는 보여 주지 않았다. 명세는 8개 항목이었다.

1. F6으로 방문 목록과 즐겨찾기 목록을 전환
2. Ctrl+D 또는 Cmd+D로 선택한 항목을 즐겨찾기에 저장
3. 읽어 온 기록이 그사이 바뀌었으면 저장 거부
4. 같은 URL이 이미 있으면 기존 제목과 순서 유지
5. 두 목록의 개수·길이 한도를 따로 적용
6. 즐겨찾기 전체 삭제 요청은 거부
7. Esc 취소는 아무것도 바꾸지 않음
8. 기존 저장 방식(원자적 쓰기)을 따라 영속화

실행 전에 바탕 커밋에서 기준선을 쟀다. 시험 258개가 62초 만에 통과했다.

결과는 이랬다.

| 항목 | jcode (조정자 Astra) | 원래 PR |
|---|---|---|
| 걸린 시간 | 8분 51초 | — |
| 코드 변경 | 5파일 +595 −78 | 7파일 +546 −51 |
| 시험 | 269개 통과 (+11) | 즐겨찾기 관련 27개 |
| clippy `-D warnings` | 통과 | 통과 |
| fmt | 통과 | 통과 |

에이전트 보고를 그대로 믿지 않고 시험·clippy·fmt를 내가 다시 돌렸다. 숫자는 보고와 같았다.

### 다른 모델에게 두 결과를 나란히 비교시켰다

GPT 계열이 쓴 코드라서 리뷰는 다른 회사 모델에게 맡겼다. 같은 회사 모델끼리 쓰고 검토하면 맹점이 겹친다. 명세, 두 diff, 작업 트리 전체를 주고 항목별로 판정하게 했다.

판정은 **"대체로 동급, P1 없음, P2 두 건을 고치면 병합 가능"** 이었다.

- **명세 8개 중 7개 충족, 1개 부분 충족.** 키를 눌러 저장할 때 Enter 확인을 한 번 더 요구했다. 명세는 "바로 저장"이었다.
- **P2-1:** 즐겨찾기가 1건 남으면 지울 수 없다. "전체 삭제 거부"를 "목록을 비울 수 없음"으로 지나치게 해석했다.
- **P2-2:** 앞의 저장 확인 단계. 명세와 다르고 원래 PR과도 동작이 다르다.
- **jcode가 나은 점:** 시험이 키 입력부터 실제 파일 쓰기까지 관통한다. F6 전환과 Esc 취소를 직접 검증한다. 잠금을 하나로 단순하게 썼다.
- **원래 PR이 나은 점:** 경계값 시험(4999/5000/5001 같은)이 촘촘하다. 저장 시각을 현재로 하고 맨 앞에 넣는 것처럼 제품 감각이 더 낫다.

명세만 보고 9분 만에 이 수준이면 꽤 쓸 만하다는 게 솔직한 느낌이었다. 다만 비용을 보고 생각이 조금 바뀌었다.

---

## 삽질 1: 작업자 모델 설정이 먹지 않았다

세션 기록을 열어 작업자 모델을 확인했다.

```text
session_gorilla  gpt-6.3-astra  reasoning_effort=low  parent=session_parrot
session_jaguar   gpt-6.3-astra  reasoning_effort=low  parent=session_parrot
session_lizard   gpt-6.3-astra  reasoning_effort=low  parent=session_parrot
session_monkey   gpt-6.3-astra  reasoning_effort=low  parent=session_parrot
```

작업자 4명이 전부 Astra였다. `swarm_model = "openai-oauth:gpt-6.1-terra"` 를 넣었는데도 그랬다. effort도 `medium` 이 아니라 기본값 `low` 였다. 설정 파일이 통째로 무시된 것처럼 보였다.

사용량은 요청 271회, 입력 788만 토큰(그중 750만은 캐시), 출력 5만 토큰이었다. 구독 한도에서 빠지는 거라 청구서가 오지는 않는다. 그래도 API 단가로 환산하면 10달러 안팎이다. 작업자까지 가장 비싼 모델로 돌았으니 당연한 결과다.

소스를 따라가 보니 원인은 설정이 아니라 **내가 쓴 실행 경로**였다. 실험에 디버그 명령 `swarm_message` 를 썼는데, 이 경로의 구현이 이렇게 되어 있었다.

```rust
// server/swarm.rs — run_swarm_task
let (provider, registry, session_id, working_dir, coordinator_model, ...) = {
    let agent = agent.lock().await;
    (agent.provider_fork(), ..., agent.provider_model(), ...)
};
let mut session = Session::create(...);
session.model = Some(coordinator_model);   // 작업자를 조정자 모델로 고정
```

설정 파일을 아예 읽지 않는다. 반면 에이전트가 자기 `swarm` 도구로 작업자를 띄우는 경로(`spawn_model_selection.rs`)는 `agents.swarm_model` 을 읽는다.

확인 실험을 했다. 조정자를 Terra, 작업자 설정을 가장 싼 Luna로 두고 일반 대화로 "swarm 도구로 작업자 하나를 띄워 pytest를 돌려라"라고 시켰다.

| 세션 | 모델 | effort |
|---|---|---|
| 조정자 | gpt-6.1-terra | — |
| 작업자 | **gpt-6-luna** | **medium** |

설정대로 들어갔다. 정리하면 이렇다. **작업자 모델을 따르게 하려면 디버그 명령이 아니라 일반 대화로 "swarm 도구를 써서 작업자를 띄워라"라고 지시해야 한다.**

---

## 삽질 2: Gemini 작업자는 파일을 하나도 못 고쳤다

작업자를 OpenAI 모델 대신 Gemini 4 Neon으로 바꿔 보기로 했다. jcode에는 Antigravity CLI(`agy`) 로그인을 그대로 쓰는 공급자가 있고, 경로 이름은 `antigravity:gemini-4-neon-high` 였다.

```toml
[agents]
swarm_model = "antigravity:gemini-4-neon-high"
```

작업자는 잘 떴다. 그런데 결과가 이랬다.

```text
Spawned exactly one worker and waited for its result.
The worker reported permission denials for file edits and command execution,
so it made no changes and could not run `python3 -m pytest -q`.
```

이번에도 소스를 봤다. Antigravity 공급자는 다른 공급자와 구조가 다르다. jcode가 모델 API를 직접 부르는 게 아니라 `agy acp` 를 자식 프로세스로 띄우고 **Agent Client Protocol(ACP)** 로 대화한다. 도구도 jcode 것이 아니라 agy 것을 쓴다.

ACP에서는 에이전트가 민감한 작업 전에 클라이언트에게 `session/request_permission` 을 보낸다. jcode는 이걸 이렇게 처리한다.

```rust
if method == "session/request_permission" {
    // Do not silently authorize destructive operations. agy settings
    // govern automatic approvals, interactive approvals fail closed.
    json!({"jsonrpc":"2.0","id":id,"result":{"outcome":{"outcome":"cancelled"}}})
}
```

모든 권한 요청에 `cancelled` 로 답한다. 자동 승인은 agy 쪽 설정으로 하라는 설계다. 보안 측면에서는 맞는 선택이다. ACP v2 명세도 "오류 응답이나 끊긴 연결을 승인으로 취급하면 안 된다"고 명시한다. 문제는 결과적으로 작업자가 아무것도 못 한다는 점이다.

agy 전역 설정을 바꾸면 평소 agy를 쓸 때도 자동 승인이 켜진다. 그건 원하지 않았다. 다행히 jcode는 `JCODE_ANTIGRAVITY_CLI` 로 agy 실행 파일 경로를 바꿀 수 있었다. 그래서 jcode가 부를 때만 옵션을 붙이는 감싸개를 만들었다.

```sh
#!/bin/sh
# jcode 가 부르는 'agy acp' 에만 터미널 샌드박스 + 자동 승인
AGY="/path/to/agy"
if [ "${1:-}" = "acp" ]; then
  shift
  exec "$AGY" acp --sandbox --dangerously-skip-permissions --disable-telemetry "$@"
fi
exec "$AGY" "$@"
```

`--sandbox` 는 터미널 명령을 작업 폴더와 임시 폴더 쓰기로 제한한다. 그 안에서만 자동 승인을 켠 셈이다. 다시 돌리니 Neon 작업자가 함수와 시험을 추가하고 pytest까지 돌렸다. 63초 걸렸다.

한 가지 알아 둘 점이 있다. Neon 작업자는 agy 안에서 자기 도구로 일한다. 그래서 jcode 스웜의 "다른 에이전트가 파일을 고치면 알림" 같은 협업 기능은 이 작업자에게 적용되지 않는다. 결과만 돌려주는 블랙박스 작업자에 가깝다.

---

## 최종 구성

실험이 끝나고 계속 쓸 수 있게 정리했다. 홈 폴더를 통째로 바꾸면 cargo나 git 설정까지 사라진다. jcode에는 데이터 폴더만 바꾸는 `JCODE_HOME` 이 있어서 그걸 썼다. 이 변수를 주면 외부 인증 파일 경로도 `$JCODE_HOME/external/` 아래로 바뀐다.

```sh
#!/bin/sh
# jcode-lab — 실행기
export JCODE_HOME="$HOME/.jcode-lab"
export JCODE_NO_TELEMETRY=1 DO_NOT_TRACK=1
export JCODE_ALLOW_CODEX_LEGACY_AUTH=1
export JCODE_ANTIGRAVITY_CLI="$HOME/tools/jcode/agy-for-jcode"
# (실행마다 갱신 토큰을 뺀 codex 인증 사본을 $JCODE_HOME/external/.codex/ 에 복사)
# (-p claude 는 거부)
exec "$HOME/tools/jcode/jcode" -p openai -m gpt-6.3-astra "$@"
```

| 역할 | 모델 | effort |
|---|---|---|
| 조정자 | GPT-6.3 Astra | high |
| 작업자 | Gemini 4 Neon(`gemini-4-neon-high`) | medium |

---

## 주의할 점

### Claude 구독 경로는 쓰지 않는다

jcode는 Claude 구독(OAuth)으로도 돌릴 수 있다고 홍보한다. 그런데 저장소 문서를 읽어 보면 이 경로는 요청을 Claude Code처럼 보이게 만든다. `User-Agent: claude-cli`, Claude Code 신원 문구, Claude Code 과금 헤더를 넣어 보낸다. 저장소 안에 "어떤 조합이면 거절되지 않는가"를 실험한 문서까지 있다.

Anthropic 정책은 분명하다. 지원 문서에 "서버에 자기 신원을 속이는 서드파티 도구, 구독 한도로 서드파티 트래픽을 돌리는 사용은 금지되며 제재될 수 있다"고 적혀 있다. 사용 정책(AUP)에도 "소비자 구독을 경유하거나 사용 중인 제품·클라이언트를 속이는 서비스"가 금지 항목으로 들어 있다. 계정이 정지될 수 있으니 이 경로는 쓰지 않았다. Claude 모델을 쓰고 싶으면 API 키 경로(`anthropic-api`)로 가면 된다.

### 기본값이 '묻지 않고 실행'이다

bash도 파일 쓰기도 확인 없이 바로 한다. 샌드박스도 없다. 실험은 언제든 버릴 수 있는 작업 트리에서만 했다.

### 디버그 경로와 일반 경로의 동작이 다르다

`swarm_message` 는 작업자 설정을 무시한다. `debug create_session` 으로 만든 세션의 조정자 모델이 서버에 준 `-m` 과 다르게 잡힌 적도 있다(Terra로 띄운 서버에 Sol 세션이 생겼다). 중요한 실행 전에는 세션 JSON의 `model` 필드를 한 번 확인하는 게 안전하다.

### 비용은 조정자 자리에서 쌓인다

조정자는 계획을 세우고, 작업자 보고를 받고, 결과를 다시 검증한다. 턴을 계속 쓰는 자리다. 비싼 모델을 조정자에 두는 건 괜찮지만, 작업자까지 같은 모델로 돌면 비용이 바로 몇 배가 된다. 위의 삽질 1이 정확히 그 경우였다.

---

## 정리

| 질문 | 답 |
|---|---|
| 정말 가벼운가 | 그렇다. 대화한 세션 기준 약 2.2MB/세션 |
| 스웜이 실제로 나눠 일하나 | 그렇다. 같은 파일 동시 수정도 충돌 없이 합쳐졌다 |
| 실제 PR 수준의 일을 하나 | 명세만 주고 9분, 리뷰 판정 "대체로 동급", P2 두 건 |
| 조정자·작업자 모델을 나눌 수 있나 | 된다. 단 swarm 도구 경로로 지시해야 한다 |
| Gemini 작업자를 쓸 수 있나 | 된다. ACP 권한 거부를 감싸개로 풀어야 한다 |
| Claude 구독으로 써도 되나 | 안 된다. 위장 요청이라 약관 위반 소지 |

Claude Code를 대체할 도구라기보다는, 비싼 모델 하나가 지휘하고 여러 모델이 손을 나눠 쓰는 실험대로 쓸 만하다고 봤다. 메모리를 거의 안 먹으니 작업자를 많이 띄워도 부담이 없다. 다음에는 같은 PR을 "조정자 Astra + 작업자 Neon" 조합으로 다시 돌려, 전부 Astra였던 이번 결과와 품질·시간·토큰을 비교해 볼 생각이다.
