# EnergyX 보고서·회의록 표준 양식 스킬

AI가 EnergyX 전사 표준 양식으로 보고서, 회의록, 참고 문서를 md 파일로 쓰게 하는 스킬입니다. Claude(Claude Code, Claude 앱)와 Codex에서 같은 스킬 폴더를 그대로 씁니다.

- **보고서 기본형:** 결론 및 요청 사항 → 핵심 근거 → 방안 비교(또는 현황) → 리스크·확인 필요 → 다음 단계 + 참고
- **짧은 보고:** Teams나 메일로 보내는 3~5줄 보고
- **회의록:** 회의 결과 → 결정 사항 → 업무 지시 → 미결 사항 → 논의 내용 + 첨부
- **참고 문서:** 요약 → 세부 내용 → 팀 의견·확인 필요 + 첨부. 보고서의 참고에 넣기에 긴 내용을 따로 정리할 때 씁니다.

링크는 어느 양식이든 맨 아래(보고서는 참고, 회의록과 참고 문서는 첨부)에만 둡니다.

## 폴더 구조

```text
skills/ex-report-minutes/
├── SKILL.md              # AI가 읽는 규칙 (양식 고르기, 제목·머리말·문체 규칙)
├── templates/
│   ├── report.md         # 보고서 기본형 빈 양식
│   ├── short-report.md   # 짧은 보고 빈 양식
│   ├── minutes.md        # 회의록 빈 양식
│   └── reference.md      # 참고 문서 빈 양식
└── examples/             # 목데이터로 만든 완성 예시 (가상의 이름·숫자)
    ├── EX_270106_참고문서_1인당교육비산정기준_v01.md
    ├── EX_270108_보고서_신입사원입문교육온라인전환_v01.md
    └── EX_270115_회의록_신입사원입문교육개편회의_v01.md
```

## 사용법

스킬을 설치한 뒤에는 평소처럼 요청하면 됩니다. 요청이 보고서, 회의록, 참고 문서면 AI가 알아서 스킬을 불러옵니다.

- "이 메모로 경영지원본부장님께 올릴 결정 요청 보고서 써 줘"
- "이 녹음 스크립트로 회의록 만들어 줘"
- "이 계산 근거를 보고서에 붙일 참고 문서로 정리해 줘"
- "이 보고서를 표준 양식으로 고쳐 줘"
- "Teams로 보낼 짧은 결과 보고로 정리해 줘"

직접 부르려면 Claude Code에서는 `/ex-report-minutes`, Codex에서는 `$ex-report-minutes`를 입력합니다.

결과물에 `[확인 필요]`가 남아 있으면, 원문에 없어서 AI가 지어내지 않은 부분입니다. 직접 채워 넣으면 됩니다.

파일명은 `EX_270115_회의록_제목_v01.md`처럼 여섯 자리 날짜를 씁니다. 최종본을 완료함에 복사할 때는 보고서와 참고 문서를 함께 복사하고, 파일명과 서로 가리키는 링크에서 `_v01`을 같이 뺍니다.

## 설치

먼저 저장소를 받습니다. 이후 업데이트는 이 폴더에서 `git pull` 한 번이면 됩니다.

```bash
git clone https://github.com/EX-Planning/ex-report-minutes-skill.git ~/ex-report-minutes-skill
```

### Claude Code

Claude Code는 `~/.claude/skills/`(내 컴퓨터의 모든 프로젝트) 또는 프로젝트의 `.claude/skills/`(그 저장소만)에서 스킬을 찾습니다.

macOS·Linux (링크로 연결하면 `git pull`만으로 최신 양식이 반영됩니다):

```bash
mkdir -p ~/.claude/skills
ln -s ~/ex-report-minutes-skill/skills/ex-report-minutes ~/.claude/skills/ex-report-minutes
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse "$HOME\ex-report-minutes-skill\skills\ex-report-minutes" "$HOME\.claude\skills\"
```

Windows에서 복사로 설치했다면, 양식이 바뀔 때 `git pull` 뒤에 위 `Copy-Item`을 다시 실행합니다.

설치 후 Claude Code에서 `/ex-report-minutes`가 보이면 끝입니다. 특정 프로젝트에서만 쓰려면 같은 폴더를 그 프로젝트의 `.claude/skills/` 아래에 넣고 커밋합니다.

### Claude 앱 (claude.ai, 데스크톱 앱)

Claude 앱은 스킬 폴더를 zip으로 올려서 씁니다.

1. 스킬 폴더를 zip으로 묶습니다. zip 안에 `ex-report-minutes` 폴더가 통째로 들어가야 합니다.

   macOS·Linux:

   ```bash
   cd ~/ex-report-minutes-skill/skills && zip -r ~/ex-report-minutes.zip ex-report-minutes
   ```

   Windows PowerShell:

   ```powershell
   Compress-Archive -Path "$HOME\ex-report-minutes-skill\skills\ex-report-minutes" -DestinationPath "$HOME\ex-report-minutes.zip"
   ```

2. claude.ai에서 설정의 스킬 메뉴(https://claude.ai/customize/skills/yours)로 가서 zip 파일을 올리고 켭니다.
3. 양식이 바뀌면 zip을 새로 만들어 다시 올립니다.

### Codex (CLI, IDE 확장)

Codex는 `~/.agents/skills/`(내 컴퓨터 전체) 또는 저장소의 `.agents/skills/`(그 저장소만)에서 스킬을 찾습니다. `SKILL.md` 형식은 Claude와 같아서 같은 폴더를 그대로 씁니다.

macOS·Linux:

```bash
mkdir -p ~/.agents/skills
ln -s ~/ex-report-minutes-skill/skills/ex-report-minutes ~/.agents/skills/ex-report-minutes
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
Copy-Item -Recurse "$HOME\ex-report-minutes-skill\skills\ex-report-minutes" "$HOME\.agents\skills\"
```

설치 후 Codex에서 `/skills`를 입력해 목록에 `ex-report-minutes`가 있는지 확인합니다. 보이지 않으면 Codex를 다시 시작합니다. 특정 저장소에서만 쓰려면 그 저장소의 `.agents/skills/` 아래에 넣고 커밋합니다.

## 옵시디언에서 빈 양식으로 쓰기

AI 없이 직접 쓸 때도 같은 양식을 쓸 수 있습니다. 옵시디언 설정 → 핵심 플러그인에서 **템플릿**을 켜고, 템플릿 폴더 위치를 `templates` 폴더로 지정하면 새 문서에 양식을 바로 넣을 수 있습니다. 양식 안의 `<!-- -->` 안내 문구는 읽기 화면에서는 보이지 않습니다.

## 양식 바꾸기

양식을 고칠 때는 `SKILL.md`의 규칙과 `templates/`의 빈 양식, `examples/`의 예시를 함께 고칩니다. 셋이 어긋나면 AI가 헷갈립니다. 고친 뒤 커밋하고, 각자 `git pull`(Claude 앱은 zip 다시 올리기)로 받습니다.
