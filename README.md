# VibeMUD

<p align="center">
  <img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Claude_Code-191919?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code" />
  <img src="https://img.shields.io/badge/npm-CB3837?style=for-the-badge&logo=npm&logoColor=white" alt="npm" />
  <img src="https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white" alt="macOS" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

<p align="center">
  <strong>Claude Code 옆에서 조용히 돌아가는 로컬 터미널 방치형 RPG</strong><br />
  Rust 런타임 · SQLite 저장소 · Claude Code slash command · HUD side pane
</p>

---

VibeMUD는 Claude Code 옆에서 조용히 돌아가는 **로컬 터미널 방치형 RPG**입니다. 게임은 별도 Rust 런타임, SQLite DB, HUD 화면에서만 진행되며, 코딩 중인 소스 파일·프롬프트·대화 기록·에디터 버퍼를 게임 상태로 읽지 않습니다.

<span style="color:#ff6b00"><strong>코딩으로 토큰을 태우는 순간, 후킹된 피버타임이 켜지고 당신의 모험도 함께 가속됩니다.</strong></span>

## 데모

![VibeMUD demo](assets/vibe_and_play_ad.gif)

GitHub README에서 바로 움직이는 미리보기는 GIF로 제공하며, 전체 화질 영상은 [데모 영상 MP4](assets/vibe_and_play_ad.mp4)를 직접 열어보세요.

## 시나리오

당신은 코드의 균열 속 미지의 던전에 떨어진 개발자입니다. 몬스터를 사냥하고 성장해 최종 토너먼트에서 승리하면 지구로 돌아갈 수 있습니다.

## 빠른 시작: Claude Code

현재 README의 사용자용 실행 가이드는 **Claude Code slash command 경로만** 유효합니다. Codex, iTerm2, 기타 미검증 터미널을 지원 경로처럼 안내하지 않습니다.

### 1) 설치

Claude Code에서 사용할 때는 CLI가 먼저 `PATH` 또는 `VIBEMUD_BIN_DIR`에 있어야 합니다.

공개 npm 패키지(`latest`는 2026-07-06 확인 기준 `0.1.27`):

```bash
npm install -g vibemud
```

로컬 개발 설치:

```bash
scripts/install.sh --for claude --scope local
```

Claude Code marketplace 사용 시:

```bash
claude plugin marketplace add angelyrlove40-svg/vibe-and-play
claude plugin install vibemud@vibemud
```

### 2) 게임 시작

Claude Code를 재시작한 뒤, 아래 가이드만 기본 사용법으로 안내합니다.

```text
/vibemud:mud start   # 자동 사냥 시작 + 가능한 경우 HUD pane 열기
/vibemud:mud c       # 캐릭터/능력치
/vibemud:mud i       # 장비/소지품
/vibemud:mud m       # 지도/던전
/vibemud:mud q       # 퀘스트
/vibemud:mud set     # 설정 / 오프닝 다시보기
/vibemud:mud end     # 종료/정리
```

플러그인 hook은 VibeMUD slash command를 Claude 본문 프롬프트로 넘기기 전에 처리합니다. 명시적으로 verbose/live 출력을 요청하지 않으면 안전한 확인 메시지만 반환합니다.

### HUD / 메뉴 pane 동작

- `start`/`panel`은 가능한 경우 Claude Code 옆에 VibeMUD HUD pane을 열거나 이미 열린 HUD를 재사용합니다.
- `c`, `i`, `m`, `q`, `set` 같은 선택형 메뉴는 검증된 기존 VibeMUD HUD pane/surface가 있으면 그 안에서 메뉴로 전환합니다. HUD가 없을 때만 fallback으로 새 pane을 만듭니다.
- `set`의 초기화 후에는 다음 시작 시 오프닝/초기 설명을 다시 볼 수 있고, 캐릭터 진행은 0세부터 시작됩니다.

## 게임 진행 / 장비 드롭

장비 드롭은 지역·던전 난이도에 맞춰 단계적으로 올라가도록 구성합니다.

- 초반 훈련/숲/고블린 구간: `일반`·`고급` 중심으로 기본 장비를 맞추는 구간
- 깊은 굴길/수정 동굴: `희귀` 장비가 다음 난이도 진입 목표가 되는 구간
- 저주받은 전선/아틀라스 해안: `영웅` 장비가 낮은 확률로 등장하기 시작하는 구간
- 티탄 고원/메두사 신전: `영웅` 장비를 안정화하는 구간
- 올림포스 전선/티탄 금고: `전설` 장비가 드물지만 실제로 노출되는 최종 구간

모든 지역/던전 몬스터는 장비 드롭 규칙을 가져야 하며, 드롭 규칙은 전체 장비 슬롯 후보로 연결되어야 합니다. 이 계약은 DB seed 테스트와 런타임 드롭 시뮬레이션 테스트로 잠급니다.

### 밸런스 보정

- 캐릭터가 3레벨마다 재생(regen)이 추가로 성장해, 고레벨 구간에서 방치 사냥 시 회복이 몬스터 공격력 상승을 따라가도록 했습니다. 패치 이전 저장 데이터도 접속 시 자동으로 같은 기준으로 보정됩니다.
- 소지품창(20칸)이 가득 찬 상태에서 더 높은 등급의 장비(필드 드롭·던전 보스 보상 모두)를 얻으면, 잠기지 않고 강화되지 않은 가장 낮은 등급의 여분 장비 하나를 정리하고 새 장비를 보관합니다. 같거나 낮은 등급의 드롭은 기존과 동일하게 버려집니다.

## 배포/검증 상태

2026-07-06 기준 npm `latest`는 `0.1.27`이고, `0.1.28`은 GitHub 릴리스(tag `v0.1.28`)까지만 공개된 상태입니다. 사용자 설치 안내는 `latest` 기준으로 유지합니다.

- npm `latest`는 `vibemud@0.1.27`입니다.
- 6개 optional native package가 모두 `0.1.27`로 공개되어 있습니다: `@vibemud/native-darwin-arm64`, `@vibemud/native-darwin-x64`, `@vibemud/native-linux-arm64-gnu`, `@vibemud/native-linux-x64-gnu`, `@vibemud/native-win32-arm64-msvc`, `@vibemud/native-win32-x64-msvc`.
- clean install smoke에서 `npm install --prefix <tmp> vibemud@latest` 후 `vibemud`, `mudctl`, `vibemud-runtime`, `vibemud-hud`의 `--help` 실행을 확인했습니다.
- `0.1.26`은 npm publish는 성공했지만 일부 macOS 설치에서 native binary 실행 권한이 `0644`로 풀려 `EACCES`가 발생할 수 있어 `0.1.27`로 대체했습니다.
- `0.1.27`은 native/root postinstall에서 실행 권한을 보정하고, pack/test 검증에 회귀 방지를 추가했습니다.
- `0.1.28`은 native Windows CLI/Claude plugin 경로(Node context hook + PowerShell dispatcher)를 추가한 GitHub-only 릴리스입니다. npm publish는 npm 인증 복구 후 진행합니다. Claude plugin은 GitHub marketplace 경로로 이미 0.1.28을 설치합니다.

## 현재 지원 상태

지원 표기는 실제 smoke 결과 기준입니다. **2026-05-18 현재 side-pane/HUD 자동화 검증 완료 대상은 tmux, cmux, macOS Ghostty뿐입니다. Codex와 iTerm2는 동작 실패가 확인되어 현재 미지원입니다.**

| 대상 | 현재 공개 상태 | 메모 |
| --- | --- | --- |
| Claude Code plugin | ✅ 지원 | `/vibemud:mud ...` slash-command + HUD pane 경로 |
| tmux | ✅ 검증 완료 | Claude Code 옆 오른쪽 HUD pane smoke 완료. 메뉴는 검증된 기존 HUD pane 우선 재사용 |
| cmux | ✅ 검증 완료 | Claude Code에서 오른쪽 cmux HUD pane smoke 완료. 메뉴는 검증된 기존 HUD surface 우선 재사용 |
| macOS Ghostty | ✅ 검증 완료 | Ghostty native split/HUD smoke 완료. selector는 기존 HUD split 우선 사용 |
| npm package | ✅ 배포 완료 | npm `latest`는 2026-07-06 확인 기준 `vibemud@0.1.27`; `0.1.28`은 GitHub-only(태그 `v0.1.28`), npm publish는 인증 복구 후 진행 |
| Plain terminal fallback | 보조 경로 | Claude Code plugin이 없을 때의 CLI 보조 경로이며, README의 주 사용 가이드는 아님 |
| Codex `$mud` / `vibemud session codex` | ❌ 현재 미지원 | 실제 Codex 동작 실패. repo-local skill/hook 문서는 향후 재작업용이며 공개 지원 경로가 아님 |
| iTerm2 | ❌ 현재 미지원 | native iTerm 자동화 실패/미구현. 지원 경로로 안내하지 않음 |
| VS Code integrated terminal | 문서화된 gap | native split claim 없음 |
| Windows 네이티브 CLI (Windows Terminal) | 🧪 구현됨 · smoke 미검증 | npm win32 native package + `vibemud session windows-terminal`(wt.exe split) 코드 존재. 실제 Windows smoke 전에는 verified 표기 금지 |
| Windows 네이티브 Claude Code plugin | 🧪 구현됨 · smoke 미검증 | Node context hook + PowerShell dispatcher(`vibemud-claude.ps1`) 경로 구현. Node.js(>=18) 필요. 실제 Windows smoke 전에는 verified 표기 금지 |

### Windows에서 실행 (구현됨 · smoke 미검증)

Windows 지원 코드는 저장소에 포함되어 있지만 2026-07-06 기준 실제 Windows 하드웨어 smoke 검증 전입니다. 문제가 있으면 GitHub 이슈로 알려주세요.

가장 안정적인 경로는 여전히 **WSL2 + tmux**(검증 완료된 tmux 경로 그대로)입니다.

네이티브 Windows CLI (Claude 통합 없이):

```powershell
npm install -g vibemud        # win32 x64/arm64 native package 포함
vibemud init
vibemud session windows-terminal   # wt.exe 탭: 왼쪽 CLI + 오른쪽 HUD pane
```

네이티브 Windows + Claude Code plugin (Node.js >=18 필요):

```powershell
# 소스 체크아웃에서
scripts/install.ps1 -For claude -Scope local
```

- HUD pane은 Windows Terminal(wt.exe) split로 열립니다.
- Git Bash가 설치되어 있으면 `c`/`i`/`m`/`q`/`set` 선택창도 pane으로 열립니다. 없으면 HUD 뷰 전환 + `/vibemud:mud a <지역/던전>` 같은 직접 명령으로 조작합니다.

## 기술 스택

<p>
  <img src="https://img.shields.io/badge/Core-Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust core" />
  <img src="https://img.shields.io/badge/Storage-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite storage" />
  <img src="https://img.shields.io/badge/CLI-Cargo-8A2BE2?style=flat-square" alt="Cargo CLI" />
  <img src="https://img.shields.io/badge/Package-npm-CB3837?style=flat-square&logo=npm&logoColor=white" alt="npm package" />
  <img src="https://img.shields.io/badge/Plugin-Claude_Code-191919?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code plugin" />
  <img src="https://img.shields.io/badge/HUD-tmux%20%7C%20cmux%20%7C%20Ghostty-4A90E2?style=flat-square" alt="HUD support" />
</p>

- **Rust workspace**: 게임 엔진, CLI, 세션/HUD 제어 로직
- **SQLite**: 로컬 캐릭터·인벤토리·퀘스트 상태 저장
- **Claude Code plugin**: `/vibemud:mud ...` slash command 진입점
- **npm package**: 현재 npm `latest`는 `0.1.27` multi-platform release (`0.1.28`은 GitHub-only)
- **tmux / cmux / Ghostty HUD**: 검증 완료된 side-pane 표시 경로

## 구현 예정

- 여러 사용자의 캐릭터 전투력을 비교해 겨루는 **다수 인원 토너먼트 모드**를 업데이트할 계획입니다.
- 토너먼트는 장기적으로 “지구로 돌아가기 위한 최종 관문”이라는 게임 목표와 연결될 예정입니다.

## 미지원 항목

- **Codex는 현재 미지원입니다.** `$mud`, Codex hook, `vibemud session codex`를 README 사용법으로 안내하지 않습니다.
- **iTerm2는 현재 미지원입니다.** native iTerm 자동화는 동작 보장을 하지 않습니다.
- VS Code integrated terminal은 아직 verified support claim 대상이 아닙니다.
- Windows 네이티브 경로(CLI/plugin)는 구현되어 있으나 smoke 검증 전이므로 verified support로 표기하지 않습니다.

지원으로 다시 올리려면 install/init/statusline/start/view/cleanup smoke evidence를 PR 또는 GitHub 이슈에 남긴 뒤 README 표기를 바꿔야 합니다.

## 개발/검증

CLI 또는 plugin 변경 후 기본 확인:

```bash
cargo fmt --check
cargo test -p vibemud-db
cargo test -p vibemud-runtime
cargo test -p vibemud-cli
python3 -m py_compile claude-marketplace/plugins/vibemud/scripts/vibemud-context-hook.py
node --check claude-marketplace/plugins/vibemud/scripts/vibemud-context-hook.js
bash -n scripts/install.sh scripts/install-claude-plugin.sh claude-marketplace/plugins/vibemud/scripts/vibemud-claude.sh
```

PowerShell 스크립트(`scripts/*.ps1`, `claude-marketplace/plugins/vibemud/scripts/vibemud-claude.ps1`) 변경 시에는 `pwsh`가 있으면 PowerShell parser로 문법 검증을 함께 실행합니다.

npm package 변경 후:

```bash
node npm/scripts/check-release-metadata.js
(cd npm && npm run test:resolve)
(cd npm && npm pack --dry-run --json | node scripts/check-pack-contents.js)
```

## 라이선스

MIT
