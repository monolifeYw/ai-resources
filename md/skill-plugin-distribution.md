# 스킬을 플러그인으로 패키징·배포하기

> 작성일: 2026-06-28 | 분류: AI 협업 운영 | 관련: [ai-session-retro-skill.md](./ai-session-retro-skill.md), [lessons-skill.md](./lessons-skill.md)

개인 스킬(`~/.claude/skills/`)을 **플러그인**으로 묶어 **마켓플레이스(git repo)** 로 배포해 팀이 설치하게 하는 방법. `retro`·`lessons` 두 스킬 기준으로 정리.
(출처: Claude Code 공식 문서 — 하단 References)

---

## 1. 큰 그림

```
스킬(SKILL.md) → 플러그인(여러 스킬 묶음) → 마켓플레이스(플러그인 카탈로그, git repo) → 팀이 설치
```

- 배포의 최소 단위는 **플러그인**.
- 남이 설치하려면 플러그인을 **마켓플레이스(git 저장소)** 에 올려야 한다.
- **저장소 하나가 플러그인 + 마켓플레이스를 겸할 수 있다** → 단순하게 끝낼 수 있음.

## 2. 디렉터리 구조 (한 repo로 끝내는 권장 구성)

```
weolbu-ai-skills/                 ← git repo (이게 곧 마켓플레이스)
├── .claude-plugin/
│   ├── plugin.json               ← 플러그인 정의
│   └── marketplace.json          ← 카탈로그 (이 repo의 플러그인 목록)
└── skills/                       ← ⚠️ .claude-plugin 밖, repo 루트에
    ├── retro/SKILL.md
    └── lessons/SKILL.md
```

> **핵심 규칙**: `.claude-plugin/` 안에는 `plugin.json`(과 `marketplace.json`)만 둔다. `skills/`·`agents/`·`hooks/`·`commands/`는 **repo 루트**에 둬야 인식된다.

## 3. `plugin.json` (`.claude-plugin/plugin.json`)

```json
{
  "name": "weolbu-ai-skills",
  "description": "AI 회고(retro) · 실수 통합 정리(lessons) 스킬",
  "version": "1.0.0",
  "author": { "name": "Jeff", "email": "jeff@weolbu.com" }
}
```

| 필드 | 의미 | 비고 |
|---|---|---|
| `name` | 플러그인 ID = 스킬 네임스페이스 | 필수, kebab-case |
| `description` | `/plugin` UI 표시 | 필수 |
| `version` | semver | 생략 시 git 커밋 SHA가 버전이 됨(커밋마다 자동 갱신) |
| `author`, `homepage`, `repository`, `license`, `keywords` | 메타 | 선택 |

## 4. `marketplace.json` (`.claude-plugin/marketplace.json`)

`source: "./"` = 이 repo 루트가 곧 플러그인.

```json
{
  "name": "weolbu-skills",
  "owner": { "name": "Jeff", "email": "jeff@weolbu.com" },
  "plugins": [
    {
      "name": "weolbu-ai-skills",
      "source": "./",
      "description": "AI 회고 · 실수 통합 정리 스킬"
    }
  ]
}
```

**source 종류**: 같은 repo 루트 `"./"` / 서브디렉터리 `"./plugins/foo"` / GitHub `{"source":"github","repo":"user/repo","ref":"main"}` / git URL `{"source":"url","url":"..."}`.

스킬은 현재 `~/.claude/skills/retro|lessons/SKILL.md`를 repo의 `skills/` 아래로 **복사만** 하면 된다(형식 동일).

## 5. 설치·테스트·배포 명령

```bash
# 1) 로컬 테스트 (배포 전)
claude --plugin-dir ./weolbu-ai-skills      # 이 안에서 /weolbu-ai-skills:retro 호출
/reload-plugins                              # SKILL.md 수정 즉시 반영
claude plugin validate ./weolbu-ai-skills    # 구조 점검

# 2) git push 후, 팀원이 설치
/plugin marketplace add <github-id>/weolbu-ai-skills
/plugin install weolbu-ai-skills@weolbu-skills
```

설치 scope: `user`(기본, 어디서나) / `project`(`.claude/settings.json`로 팀 공유) / `local`(개인, gitignore).

## 6. ⚠️ 꼭 알아둘 것

| 항목 | 내용 |
|---|---|
| **명령어 이름이 바뀜** | 플러그인 설치 시 `/retro`가 아니라 **`/weolbu-ai-skills:retro`** 로 호출(네임스페이스 강제). 개인용 `/retro`와는 별개 |
| **버전 관리** | `version`을 적으면 올릴 때마다 직접 bump해야 업데이트 전파. 생략하면 커밋 SHA가 버전이 되어 push마다 자동 갱신(개발 중 편함) |
| **개인용과 중복** | 개인 `/retro` + 플러그인 `/plugin:retro`는 이름이 달라 공존 가능. 헷갈리면 개인용 제거 |
| **`.claude-plugin/` 오배치** | 그 안에 skills 등을 넣으면 인식 안 됨 → repo 루트로 |
| **단일 플러그인 = 단일 마켓플레이스?** | 가능. 단 한 `marketplace.json`에 여러 플러그인 나열도 됨 |
| **메모리 경로** | retro/lessons는 `~/.claude/projects/<slug>/`(개인 영역)에 저장하므로 팀원이 써도 각자 개인 영역에 저장 — 안전 |

## 7. 처음부터 끝까지 (요약 절차)

```bash
mkdir -p weolbu-ai-skills/.claude-plugin weolbu-ai-skills/skills/{retro,lessons}
cp ~/.claude/skills/retro/SKILL.md   weolbu-ai-skills/skills/retro/
cp ~/.claude/skills/lessons/SKILL.md weolbu-ai-skills/skills/lessons/
# .claude-plugin/plugin.json, marketplace.json 작성 (위 예시)
cd weolbu-ai-skills && git init && git add . && git commit -m "init plugin"
git remote add origin https://github.com/<id>/weolbu-ai-skills.git && git push -u origin main
# 팀원: /plugin marketplace add <id>/weolbu-ai-skills → /plugin install weolbu-ai-skills@weolbu-skills
```

---

## References

- [Claude Code — Create plugins](https://code.claude.com/docs/en/plugins)
- [Claude Code — Plugins reference (full schema)](https://code.claude.com/docs/en/plugins-reference)
- [Claude Code — Create and distribute a plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces)
